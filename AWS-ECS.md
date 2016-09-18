#AWS ECS

This is where we are attempting to store our docker images. We need to keep the private because we are using datomic-pro (proprietary). 

http://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_GetStarted.html

#Command line
```bash
aws --profile mrussell ecr get-login
```
