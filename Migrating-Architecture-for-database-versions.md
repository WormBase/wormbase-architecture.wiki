All work is to be done on the migration machine. These instructions will go through restoring the database to DynamoDB, setting up the development transactor and to change the production transactors to point to the new DynamoDB table.

## Create new DynamoDB table
From Datomic pro
```bash
bin/datomic create-dynamodb-system \
    --region us-east-1 \
    --table-name WS255 \ 
    --read-capacity 300 \
    --write-capacity 1500
```

## Create transactor



# Restore table to DynamoDB table
Change aws-dynamodb-table=<tablename> in wb-cf-ensure.json 



## Rolling update the production transactors
```bash
alias cf="aws --profile=awright cloudformation"
cf update-stack --stack-name WBTransactor --template-body "$(cat wb-cf-ensure.template.json)"
```bash