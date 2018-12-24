# Spring boot Configuration 

In Spring Boot we can create a class to use application.properties values without use `@Value` annotation

**application.properties**

```
limits-service.minimum=1

```

**Configuration class: **

```
@Component
@ConfigurationProperties("prefix")

public class Configuration() {

  private int minimum;
  private int maximum;

}

```