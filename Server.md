# Initial Dependencies
- [Java 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
- [Database](../Database)

# Setup

Install Java 21 from [Oracle](https://www.oracle.com/java/technologies/downloads/) based on your OS.

Install the Database you want to use [MySQL](https://dev.mysql.com/downloads/) and the connector [MySQL Connector](https://dev.mysql.com/downloads/connector/j/).

Set up the database configuration from [here](../Database)

Setup the configuration file as outlined in [configuration](#Configuration)

To run the application, execute the command `./gradlew bootRun`


# Configuration

Create a file `src/main/resources/application.properties`
This has configuration based off of [Spring](https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html).  An example configuration exists in `src/main/resources/application.example.properties`.
- `server.port` the port to host on (default 8080).
- `spring.jpa.hibernate.ddl-auto` is how the program will manage the database during setup and shutdown.  [Docs](https://docs.spring.io/spring-boot/docs/1.1.0.M1/reference/html/howto-database-initialization.html)
- `spring.datasource.url` is where the database is stored via HTTP.  [Docs](https://docs.spring.io/spring-boot/docs/2.1.x/reference/html/howto-data-access.html)
- `spring.datasource.driver-class-name` is the driver for the database.  [Docs](https://docs.spring.io/spring-boot/docs/1.3.0.M2/reference/html/boot-features-sql.html)

For unit and integration tests, create a file `src/test/resources/application.properties`.  This has similar configuration, but with a different database that is in memory.

# APIs