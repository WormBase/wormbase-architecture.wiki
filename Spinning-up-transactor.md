Follow instructions from: http://docs.datomic.com/aws.html

The ensure transactor step has already been done. It will actually create even more groups and other resources if you rerun.

Files you will be requiring are located in the transactor folder. 

Modify these configuration files as desired and then run the following command:

bin/datomic create-cf-template wb-transactor.properties wb-cf.properties wb-template.json


This will produce the wb-template.json file for the cloud formation and transactor property files. 

##Adding tags

Go to the Required Tags section of the "AWS Shared Compute and Storage for WormBase: User Guide" (https://docs.google.com/document/d/1ZhvyvQcNxNJlpyxXv9MuL_wONNWwRAhwTHqHDFWWgJ0/edit?ts=56a7c5a2#)

###Add the following Tags to the properties section of the wb-template.json file
```
{"Key":"CreatedBy",
      "Value":{"Ref":"AWS::EC2::UserName"},
      "PropagateAtLaunch":"true"},
{"Key":"Status",
      "Value":"production",
      "PropagateAtLaunch":"true"},
{"Key":"Role",
      "Value":"datomic-server",
      "PropagateAtLaunch":"true"},
{"Key":"Description",
      "Value":"This instance is a transactor machine create through Cloud Formation",
      "PropagateAtLaunch":"true"},
```
###For setting the VPC in the properties section of the wb-template.json

"VPCZoneIdentifier": ["wormbase"],

### Specifying VPC
Add the following to parameters section
```
"MySubnet": {
        "Description" : "My subnet from my VPC",
        "Type": "String",
        "Default": "subnet-a33a2bd5"
    }
```
And Link to MySubnet with the following added to the Properties section:

```
"SubnetId": {"Ref": "MySubnet"},
```

### Adding the following s3 transactor log and cloudwatch settings just before aws-dynamodb-region 

``` 
"aws-s3-log-bucket-id=transactor-logs",
"aws-cloudwatch-dimension-value=your-system=wormbase-transactor",
"aws-cloudwatch-region=us-east-1",
```

##Create roles commands
```
aws iam create-role --role-name datomic-aws-peer --assume-role-policy-document=file://./assume-role-policy.json`

aws iam put-role-policy --role-name datomic-aws-peer --policy-name wormbase-peer --policy-document=file://./wormbase-peer.json`

aws iam create-role --role-name datomic-aws-transactor --assume-role-policy-document=file://./assume-role-policy.json

aws iam put-role-policy --role-name datomic-aws-transactor --policy-name wormbase-transactor --policy-document=file://./wormbase-transactor.json
```

##Create security group

```
aws --profile=mrussell ec2 create-security-group --group-name datomic --description "SG for Datomic transactor" --vpc-id vpc-8e0087e9
```

##Create change-set
```
aws cloudformation create-change-set --stack-name WBTransactor --cli-input-json wb-template.json --parameters <parameters>
aws cloudformation describe-change-set --stack-name WBTransactor --change-set-name $CHANGE_SET_NAME_FROM_PREV_CMD
aws cloudformation execute-change-set --stack-name WBTransactor --change-set-name <change-set-name>

aws cloudformation create-stack --stack-name WBTransactor  --template-body "$(cat $PWD/wb-template.json)" --parameters ParameterKey=UserName,ParameterValue=<your-username>
```
##References
- https://groups.google.com/forum/#!topic/datomic/5N4XZp4SSwM 
- http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-as-group.html

##Create initial stack
```
bin/datomic create-cf-stack --stack-name "WBTransactor" --region "us-east-1" --template-file "wb-cf-ensure.template.json"
```


###Updating transactor
In the alias below, $USER should be the profile name you used to configure the AWS Command Line Interface
(i.e the profile you supplied when running `aws configure`)

```sh
alias cf="aws --profile=$USER cloudformation"
```

```sh
cf update-stack --stack-name WBTransactor --template-body "$(cat wb-cf-ensure.template.json)"
```

## After restoring db
TBD: Figure out how to apply a no-op update (Set the AutoScalingGroup's `DesiredCapacity` to 0 and back to 2?)

## Creating Stack

```bash
cf create-stack --stack-name WBTransactor --template-body file:///home/ec2-user/git/wormbase-architecture/transactor/wb-cf-ensured.json --parameters "ParameterKey=UserName,ParameterValue=awright" "ParameterKey=WormbaseDataVersion,ParameterValue=WS255" "ParameterKey=DatomicLicenseKey,ParameterValue=$(cat /home/ec2-user/datomic-pro/wormbase-license-key)"
```