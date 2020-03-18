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
The following commands are run to create the dynamodb table, which houses the datomic databases:

```bash
# Set some bogus AWS credentials for use with local service.
AWS_PROFILE="mctester"
AWS_DEFAULT_REGION="us-east-1"
AWS_SECRET_ACCESS_KEY="blahadfgdgfwsgfdsdF"
AWS_ACCSES_KEY_ID="foobararalofsdfsdf"
# note these credentials are should be bogus  
aws dynamodb create-table \
    --table-name datomic-dbs \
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
