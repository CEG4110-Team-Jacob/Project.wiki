# Initial Dependencies
- [Java 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
- [Database](../Database)

# Setup

# Configuration

Create a file `src/main/resources/application.properties`
This has configuration based off of [Spring](https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html)
- `server.port` the port to host on (default 8080).
- `spring.jpa.hibernate.ddl-auto` is how the program will manage the database during setup and shutdown.  [Docs](https://docs.spring.io/spring-boot/docs/1.1.0.M1/reference/html/howto-database-initialization.html)
- `spring.datasource.url` is where the database is stored via HTTP.  [Docs](https://docs.spring.io/spring-boot/docs/2.1.x/reference/html/howto-data-access.html)
- `spring.datasource.driver-class-name` is the driver for the database.  [Docs](https://docs.spring.io/spring-boot/docs/1.3.0.M2/reference/html/boot-features-sql.html)

# APIs