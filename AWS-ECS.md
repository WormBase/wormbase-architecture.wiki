#AWS ECS

This is where we are attempting to store our docker images. We need to keep the private because we are using datomic-pro (proprietary). 

http://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_GetStarted.html

##Command line
```bash
aws --profile $USER ecr get-login
```
##Create Container Repository

```bash
aws --profile $USER ecr create-repository --repository-name <repo-name>
{
    "repository": {
        "repositoryUri": "357210185381.dkr.ecr.us-east-1.amazonaws.com/<repo-name>",
        "registryId": "357210185381",
        "repositoryName": "<repo-name>",
        "repositoryArn": "arn:aws:ecr:us-east-1:357210185381:repository/<repo-name>"
    }
}
```

##Getting ECS login command
```bash
aws --profile $USER ecr get-login
```
This will print out the `docker login` command for connecting your local docker daemon to ECS

Example output:
```bash
docker login -u AWS -p $BASE64d_CREDENTIALS -e none https://<your-account>.dkr.ecr.us-east-1.amazonaws.com
```
Run this command to authenticate with ECR.

##Put tag on ECS (does not cp image into the repo)
```bash
WB_AWS_ACCOUNT_NUM=
VERSION="0.0.1-$(git describe)"
docker tag wormbase/datomic-to-catalyst:0.0.1-${VERSION} ${WB_AWS_ACCOUNT_NUM}.dkr.ecr.us-east-1.amazonaws.com/wormbase/datomic-to-catalyst:${VERSION}
```
##Push to ECS
```bash
docker push <your-account>.dkr.ecr.us-east-1.amazonaws.com/wormbase:<version or latest>
```
##List images
```bash
aws --profile $USER ecr list-images --repository-name wormbase/datomic-to-catalyst
```

##Fresh pull
```bash
docker pull http://<your-account>.dkr.ecr.us-east-1.amazonaws.com/wormbase/datomic-to-catalyst:0.0.1-33-g24620be
```