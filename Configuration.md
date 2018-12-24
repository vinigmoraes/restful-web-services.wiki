# Spring boot Configuration 

In Spring Boot we can create a class to use application.properties values without use `@Value` annotation

Example: 

```
@Component
@ConfigurationProperties("prefix")

public class Configuration() {
}

```