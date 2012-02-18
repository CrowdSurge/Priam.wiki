## Getting started
Priam's default implementations make use of several AWS features.  This document assumes you will be running on AWS. 
Here is an overview of steps:

1. 
1. 

1. Build the code
1. Install Cassandra and web container (such as tomcat) on your instances.
1. Setup aws credentails and SimpleDB properties
4. Copy priam-X.Y.Z.jar into your $CASS_HOME/lib directory
5. Deploy Priam.war in your container

## Getting to build

Checkout the code from git and run:
```text
$mvn clean compile jar:jar war:war
```
This should create both a jar and a war file for your project.  Note that, the default provided log4j.properties assumes tomcat deployment.  Modify this according to your needs.



