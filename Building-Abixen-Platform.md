#Get it started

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

There are two way to build the project. The first is with docker images, because Abixen Platform has been dockerized. However in order to build with docker images you must have installed and running docker's daemon.
If you meet the above conditions, it's time to run your terminal.

##Build the project with docker images
In a terminal go to the project directory and execute:

```
mvn install
```
Maven should download all required dependencies, both java libraries and using Maven Frontend Plugin trigger the bower ones downloading process.

##Build the project without docker images
In a terminal go to the project directory and execute:

```
mvn install -DskipDocker=true
```
Maven should download all required dependencies, both java libraries and using Maven Frontend Plugin trigger the bower ones downloading process.