#How to run Abixen Platform

##Run particular microservices

###Run Eureka

```
java -jar abixen-platform-eureka/target/abixen-platform-eureka.jar
```
In a browser go to address http://localhost:8761 and if you can see the Eureka's page, go to the next step. 
###Run Configuration Server

Go to the abixen-platform-core.yml in the abixen-platform-configuration microservice.
Set a correct absolute path of the imageLibraryDirectory property. In the future this config will be improvement.
In example like this:

```
imageLibraryDirectory: /Users/MariuszKumor/workspace/projects/github/abixen-platform/data/image-library/
```
```
java -jar abixen-platform-configuration/target/abixen-platform-configuration.jar
```
Refresh the Eureka's page and check if the ABIXEN-PLATFORM-CONFIGURATION has been registered. 
(the section Instances currently registered with Eureka)
If yes, go to the next step.
###Run Hystrix Dashboard
This microservice is not required and may be omitted, 
taking into account the Hystrix Dashboard allows to monitor a network traffic between microservices.

```
java -jar abixen-platform-hystrix-dashboard/target/abixen-platform-hystrix-dashboard.jar
``` 
Refresh the Eureka's page and check if the ABIXEN-PLATFORM-HYSTRIX-DASHBOARD has been registered.
If yes, go to the next step.
###Run Gateway

Gateway requires Redis installed and running. On the below URL address there is a sample how to install Redis on Mac OS X
http://jasdeep.ca/2012/05/installing-redis-on-mac-os-x
And here there is a source of Redis for Windows 
https://github.com/MSOpenTech/redis/releases

```
java -Dspring.profiles.active=dev -jar abixen-platform-gateway/target/abixen-platform-gateway.jar
```
Refresh the Eureka's page and check if the ABIXEN-PLATFORM-GATEWAY has been registered.
If yes, go to the next step.

###Run Modules

```
java -Dspring.profiles.active=dev -DcreateDbSchema=true -jar abixen-platform-modules/target/abixen-platform-modules.jar
```
Refresh the Eureka's page and check if the ABIXEN-PLATFORM-MODULES has been registered.
If yes, go to the next step.

###Run Core
 
```
java -Dspring.profiles.active=dev -DcreateDbSchema=true -jar abixen-platform-core/target/abixen-platform-core.jar 
```
Refresh the Eureka's page and check if the ABIXEN-PLATFORM-CORE has been registered.
If yes, go to the next step.
###Run Web Client

```
java -Dspring.profiles.active=dev -jar abixen-platform-web-client/target/abixen-platform.war
```
Refresh the Eureka's page and check if the ABIXEN-PLATFORM-WEB-CLIENT has been registered.
If yes, in a browser go to the address http://localhost:8080 and sign in to the platform.
There are three initial users:

* username *admin* and password *password*
* username *user* and password *password*
* username *editor* and password *password*
