The transactor is configured using an AWS CloudFormation template, which was initially generating using the datomic "Appliance" AMI, using instructions from: http://docs.datomic.com/aws.html.

The _transactor_ folder contains all required files. 

The Datomic transactor will run within the WormBase VPC; 
It's important to note that all relevant resources (Security Group(s), Subnet and Availablility Zones) 
should be configured appropriately.

The CloudFormation configuration used by this transactor setup is based upon the JSON template using the Datomic tools, but changed to accommodate the following features:

  * Specification of a VPC
  * Ability to update an existing stack (cfn-init,cfn-hup and cfn-signal commands from CloudFormation:Init)

Please note the following: #5 

## AWS CLI usage
In the alias below, $USER should be the profile name you used to configure the AWS Command Line Interface
(i.e the profile you supplied when running `aws configure`)
This just ensures usage of the correct credentials when interacting with AWS.

```bash
alias wb-aws="aws --profile=$USER"
```

## Tagging
[WormBase AWS policy](https://docs.google.com/document/d/1ZhvyvQcNxNJlpyxXv9MuL_wONNWwRAhwTHqHDFWWgJ0/edit?ts=56a7c5a2#heading=h.fjmgla6sk2ww) requires specification of tags for resources.

Ensure the CloudFormation JSON template contains the appropriate tags as specified.

## Creating roles

The following role creation commands emulate the effect of running the datomic cf-* commands

```bash
wb-aws iam create-role \
    --role-name datomic-aws-peer \
     --assume-role-policy-document=file://./assume-role-policy.json

wb-aws iam put-role-policy \
    --role-name datomic-aws-peer \
    --policy-name wormbase-peer \
    --policy-document=file://./wormbase-peer.json

wb-aws iam create-role \
    --role-name datomic-aws-transactor 
    --assume-role-policy-document=file://./assume-role-policy.json

wb-aws iam put-role-policy --role-name datomic-aws-transactor \
    --policy-name wormbase-transactor \
    --policy-document=file://./wormbase-transactor.json
```

## EC2 Security Group
```
wb-aws ec2 create-security-group \ 
    --group-name datomic \ 
    --description "SG for Datomic transactor" \ 
    --vpc-id vpc-8e0087e9
```

## CloudFormation stack creation
The stack was created the _very first_ time using the datomic tools' _create-cf-stack_ command.

### Creating a new stack

Asuming this repository is checked-out to the home directory of the current user:
```bash
aws s3 cp s3://wormbase/datomic-pro/license.key wb-datomic-pro-license.key
LK=$(cat wb-datomic-pro-license.key)
DDB_TABLE_NAME="WS255"   # same as WormbaseDataVersion
aws cloudformation create-stack \
    --stack-name WBTransactor \
    --template-body file:///${HOME}/git/wormbase-architecture/transactor/wb-cf-ensured.json \
    --parameters "ParameterKey=UserName,ParameterValue=awright" \
                 "ParameterKey=DatomicLicenseKey,ParameterValue=${LK}" \
                 "ParameterKey=WormbaseDataVersion,ParameterValue=DDB_TABLE_NAME"
```

### Updating the CloudFormation stack

```bash
wb-aws cloudformation update-stack \
    --stack-name WBTransactor \
    --template-body "$(cat wb-cf-ensure.template.json)"
```

## After restoring db
TBD: Figure out how to apply a no-op update (Set the AutoScalingGroup's `DesiredCapacity` to 0 and back to 2?)

## References
- https://groups.google.com/forum/#!topic/datomic/5N4XZp4SSwM 
- http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-as-group.html
