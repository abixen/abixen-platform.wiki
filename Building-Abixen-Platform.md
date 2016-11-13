#Get it started - build Abixen Platform

##Requirements

* Java 8
* Redis 3.0+
* Maven 3.1.0+
* GIT added to the path
* Internet connection to download maven, npm and bower dependencies 

##Build the project
At the first clone the project from GitHub. 
If you are going to start development process, then the best option will be run from IDE environment.
We recommend IntelliJ IDEA. 
Section **Setup development IDE** aims at showing how to start project in IntelliJ IDEA.
If you wish to only run project, without development, please follow the below steps. 

In a terminal go to the project directory and execute:

```
mvn install
```
Maven should download all required dependencies, both java libraries and using Maven Frontend Plugin trigger the bower ones downloading process.