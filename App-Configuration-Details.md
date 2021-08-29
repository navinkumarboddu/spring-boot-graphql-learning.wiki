# App Configuration Details
***

* Database Configuration

1. Downloaded sample movie db from MySQL link
2. Database schema name : graphQL
3. Tables :
* film
* actor
* film_actor

* Add pom.xml with GraphQL dependencies

org.springframework.boot spring-boot-starter
org.springframework.boot spring-boot-starter-data-jpa
org.springframework.boot spring-boot-starter-web
mysql mysql-connector-java runtime
org.projectlombok lombok true
org.springframework.boot spring-boot-starter-test test
For GraphQL

com.graphql-java graphql-spring-boot-starter 5.0.2
com.graphql-java graphql-java-tools 5.2.4
For graphical UI to test GraphQL queries -

com.graphql-java graphiql-spring-boot-starter 5.0.2