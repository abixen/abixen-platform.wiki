#Get it run on Docker

##Requirements

* Java 8
* Maven 3.1.0+
* Docker 1.12.1+
* GIT added to the path
* Internet connection to download maven, npm and bower dependencies 

***
Make sure that your **Maven** is in version **3.1.0** or above. If not you may have problems with building particular microservices.
***
Make sure that you have **GIT added to the path** in your operating system. If not you may have problems with downloading bower dependencies in Web Client and Modules microservices.
***
Make sure that your **docker is running**. A running docker is required to a correct build of images of particular microservices.
***

##Build the project
At the first clone the project from GitHub.
In a terminal go to the project directory and execute:

```
mvn install
```
Maven should download all required dependencies, both java libraries and using Maven Frontend Plugin will trigger the bower ones downloading process.

##Run the project
Now, go to the **docker** directory in the root of your clone. In a terminal execute:

```
docker-compose up -d
``` 

Once all containers are up, go to http://platform.abixen.devd.io
The containers you may validate i.e. using Docker Kitematic:

![Abixe Platform Docker Kitematic](https://github.com/abixen/abixen-platform/raw/master/documentation-image/abixen-platform-docker-kitematic.png)

##Kill docker containers
In the **docker** directory in the root of your clone, execute in terminal:

```
docker-compose kill
``` 