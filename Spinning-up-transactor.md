Follow instructions from: http://docs.datomic.com/aws.html

The ensure transactor step has already been done. It will actually create even more groups and other resources if you rerun.

Files you will be requiring are located in the transactor folder. 

Modify these configuration files as desired and then run the following command:

bin/datomic create-cf-template wb-transactor.properties wb-cf.properties wb-template.json


This will produce the wb-template.json file fro the cloud formation and transactor property files. 

