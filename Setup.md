## Getting started
Priam provides several default implementations (AWS, Configuration, credentials etc). You can use these or choose to create your own.  This document assumes you will be running on AWS. 
Overview of steps:

1. Build the code
1. Install Cassandra and web container (such as tomcat) on your instances.
1. Setup aws credentails and SimpleDB properties
1. Copy priam-X.Y.Z.jar into your $CASS_HOME/lib directory
1. Deploy Priam.war in your container

## Getting to build
Checkout the code from git and run:
```text
$mvn clean compile jar:jar war:war
```
This should create both a jar and a war file for your project.  Note that, the default provided log4j.properties assumes tomcat deployment.  Modify this according to your needs.

Priam uses Google Guice. You can override several of the default implementations and bind your implementations in the provided Guice module (see _PriamGuiceModule.java_)

## Providing credentials
The default implementation uses clear text credentials.  To use this provide AWS accessid and secrectkey in -*/etc/awscredentials.properties*_.  You can however, override _ICredential_ to provide a more secure way of obtaining credentials.

## Configuration and Properties
Priam uses SimpleDB to register nodes as well as read properties.  Create the following SimpleDB domains: InstanceIdentity & PriamProperties. Create properties defined in [[Properties Reference]] in PriamProperties domain.  

If you plan to use _PriamConfiguration_, you will need to provide *EC2_REGION* and *ASG_NAME* as JVM properties or environment variables.  These are used by Priam as part of discovering other nodes.


