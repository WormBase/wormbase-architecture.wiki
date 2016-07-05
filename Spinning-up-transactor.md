Follow instructions from: http://docs.datomic.com/aws.html

The ensure transactor step has already been done. It will actually create even more groups and other resources if you rerun.

Files you will be requiring are located in the transactor folder. 

Modify these configuration files as desired and then run the following command:

bin/datomic create-cf-template wb-transactor.properties wb-cf.properties wb-template.json


This will produce the wb-template.json file fro the cloud formation and transactor property files. 

##Adding tags

Go to the Required Tags section of the "AWS Shared Compute and Storage for WormBase: User Guide" (https://docs.google.com/document/d/1ZhvyvQcNxNJlpyxXv9MuL_wONNWwRAhwTHqHDFWWgJ0/edit?ts=56a7c5a2#)

###Add the following to the wb-template.json file

{"Key":"CreatedBy",
      "Value":{"Ref":"AWS::AMI::UserName"},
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
