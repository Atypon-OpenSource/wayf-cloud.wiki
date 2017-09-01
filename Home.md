Getting Started
* System Overview
    * Cloud
    * Widget
    * Admin
* [Core Technologies](#core-technologies)
    * [Git](#git)
    * [Maven](#maven)
    * [Mysql](#mysql)
    * [Redis](#redis)
    * [Java 8](#java-8)
    * [Vert.x](#vertx)
    * [Reactive Streams](#reactive-streams)
* Continuous Integration
    * Travis build
    * DB boostrap
    * Test cases
    * Codecov.io


## Core Technologies
The following is intended to serve as a high level overview of the various technologies employed by the WAYF cloud. It is expected that developers have an understanding of the functionality provided by each library as well as how to use it.
### Git
[Guide](https://git-scm.com/documentation)  
Git was chosen as the source control system for WAYF cloud. New functionality should be developed in feature branches. These can then be evaluated in a pull request before merging to a shared branch. 
### Maven
[Guide](https://maven.apache.org/guides/getting-started/)  
Maven is responsible for maintaining the list of dependencies required to build the project. Additionally, instructions on how to package the fat, deployable jar are defined in the Maven pom file.
### MySQL
[Guide](http://www.mysqltutorial.org/)  
A rather straightforward implementation of MySQL serves as the database.
### Redis
[Guide](https://redis.io/topics/quickstart)  
Redis is utilized as a caching layer. A DAO containing the connection information is provided in ```com.atypon.wayf.dao.impl.RedisDaoImpl```.
### Java 8
[Guide](https://github.com/winterbe/java8-tutorial)  
The WAYF cloud makes heavy use of Java 8 lambas. It is strongly recommended that a developer familiarizes themselves with lambdas before working on the cloud.
### Vert.x
[Guide](http://vertx.io/docs/vertx-core/java/)  
Vert.x is a node-eque event loop that provides the HTTP server. More information about the Vert.x implementation is contained in the REST API wiki page.
### Reactive Streams
[Guide](https://github.com/Froussios/Intro-To-RxJava)  
Reactive streams allows for event based development with a strong focus on multi-threading. It is important to understand the Reactive API and it's features before working on the cloud.