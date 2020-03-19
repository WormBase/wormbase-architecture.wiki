## Motivation
The WormBase datomic database uses DynamoDB, hosted on AWS.

For purposes such as testing (or simply when not wanting to incur AWS costs), 
it's possible to run the WormBase "WS\d+" release database (or any other datomic database) locally, using `DynamoDBLocal` 

## Setting up DynamoDB Local

After following the [official documentation][1], the DDB local server can be started with the following command:

In a new terminal:
```bash
cd /wormbase/dynamodb-local
java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb 
```
The following commands are run to create the dynamodb table, which houses the datomic databases.

_**Specifying the `--endpoint` parameter is important, otherwise this command attempts to create the table in the real DynamoDB AWS service (although, this should fail due to the use of non-valid credentials).**_

```bash
# Set some bogus AWS credentials for use with local service.
AWS_PROFILE="mctester"
AWS_DEFAULT_REGION="us-east-1"
AWS_SECRET_ACCESS_KEY="blahadfgdgfwsgfdsdF"
AWS_ACCSES_KEY_ID="foobararalofsdfsdf"
MyDDBTableName="TableNameHere"
# note these credentials are fictitious, which is intentional  
aws dynamodb create-table \
    --table-name $MyDDBTableName \
    --attribute-definitions AttributeName=id,AttributeType="S" \
    --key-schema KeyType="HASH",AttributeName="id" \
    --endpoint http://localhost:8000 \
    --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

Now we can restore the WormBase database into this storage with the usual datomic commands.
Assuming you have downloaded and extracted a version of datomic-pro to `$HOME/datomic-pro`.
In a new terminal (with your *real* AWS credentials defined):

```bash
# Get a the version of the WormBase database for loading.
# You'll need approx. 22 GB of space free.
aws s3 cp s3://wormbase/db-migration/WS266.tar.xz /tmp/.
mkdir -p ~/datomic-db-backups
pushd ~/datomic-db-backups
tar xf /tmp/WS255.tar.xz .
popd
cd ~/datomic-pro
./bin/datomic restore-db \
   file://${HOME}/datomic-db-backups/WS255
   datomic:ddb-local://localhost:8000/datomic-dbs/WS255
```

## Running a local datomic transactor with DynamoDB local
Alter the configuration file used to start the transactor (typically, a copy of `samples/config/ddb-transactor-template.properties` from a unpacked datomic-pro distribution).

The variables are required to be set. The value of `aws-dynamodb-table` should match the name of the table you create with the `aws dynamodb create-table` command.
Setting the `aws-dynamodb-override-endpoint` is particularly important, otherwise datomic will look for and use a table of the same name in the AWS DynamoDB service.
 
```ini
protocol=ddb-local
aws-dynamodb-table=MyDDBTableName
aws-dynamodb-override-endpoint=localhost:8000
```


## Working with Docker

When you've got an application running docker, 
it needs to communicate with both the transactor and storage back-end,
both of which are atypically set to run on the host.
In order to enable these processes to communicate together,
you'll need to:

  * Find out the address of the docker application container
  * Use this address when configuring the transactor and storage engine

To find out the address of your docker container, do:

```bash
# for "apline" based in images, only the "sh" shell is available
docker exec -i -t "${app-name-or-id}" /bin/sh
```

Once you have a prompt in the container, the following command will
display the container's IP address (instruction taken from the following [article][2]):

```bash
netstat -nr | grep '^0\.0\.0\.0' | awk '{print $2}'
```
Assuming the container address is for example `172.17.0.1`,
add or change the properties file used to start the transactor to contain:

```ini
protocol=ddb-local
host=172.17.0.1
aws-dynamodb-table=datomic-dbs
aws-dynamodb-override-endpoint=localhost:8000
```

When referencing the storage URI in application configuration,
you'll need to update it to use the Docker ip, for example,
in a `.ebextensions/.config` file, you'd need to specify:
```yaml
options_settings:
    option_name: DB_URI
    value: datomic:ddb-local://172.17.0.1:8000/datomic-dbs/my-db-name
```

[1]: http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html
[2]: http://blog.michaelhamrah.com/2014/06/accessing-the-docker-host-server-within-a-container/
