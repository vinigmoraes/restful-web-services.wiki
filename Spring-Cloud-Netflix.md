# Description
> Spring Cloud Netflix provides Netflix OSS integrations for Spring Boot apps through autoconfiguration and binding to the Spring Environment and other Spring programming model idioms

## Feign

Declarative REST Client: Feign creates a dynamic implementation of an interface decorated with JAX-RS or Spring MVC annotations

Feign simplifica a maneira como fazemos requisições HTTP, principalmente em um ecossistema de microserviços onde temos que consumir ou enviar determinadas informações.

### Dependency

`compile group: 'org.springframework.cloud', name: 'spring-cloud-starter-feign', version: '1.4.6.RELEASE'`

**How its works**

* Enable Feign Clients using `@EnableFeignClients(basePackages = [])`

* Implement a interface which have signature of method you want to do a request

```
@FeignClient(name = "currency-exchange-service", url = "localhost:8000")
interface CurrencyExchangeServiceProxy {

    @GetMapping("/currency-exchange/from/{from}/to/{to}")
    fun ExchangeValue(@PathVariable("from") from: String, @PathVariable("to") to: String): CurrencyConversionBean

}
``` 

## Ribbon

Client Side Load Balancer: Ribbon

Effectually distribute the load between all application instances

**How its works ?**

Add `@RibbonClient(name = "currency-exchange-service")` to service which do requests to another app

Example:

```
@FeignClient(name = "currency-exchange-service")
@RibbonClient(name = "currency-exchange-service")
interface CurrencyExchangeServiceProxy {

    @GetMapping("/currency-exchange/from/{from}/to/{to}")
    fun exchangeValue(@PathVariable("from") from: String, @PathVariable("to") to: String): CurrencyConversionBean

}

```

Add the name of application and list of servers in application.properties

`currency-exchange-service.ribbon.listOfServers=http://localhost:8000,http://localhost:8001`

## Eureka Service Discovery

At Netflix, Eureka is used for the following purposes apart from playing a critical part in mid-tier load balancing.

## Zuul

```
@EnableZuulProxy
class NetflixZuulApiGatewayServerApplication
```

**How its works ?**

All request pass to one url address (gateway)

**Request example:**

_server, application name and url_

`http://localhost:8765/currency-exchange-service/currency-exchange/from/USD/to/BRL`

## Sleuth

Spring Cloud Sleuth implements a distributed tracing solution for Spring Cloud

```
Spring Cloud Sleuth can help us keep our sanity when debugging a multi-threaded environment. By identifying each operation in a traceId and each step in a spanId we can really begin to break down our analysis of complex jobs in our logs.
```
### Hystrix

In summary Hystrix is designed to:

Provide protection and control over failures and latency from services typically accessed over the network
Stop cascading of failures resulting from some of the services being down
Fail fast and rapidly recover
Degrade gracefully where possible
Real time monitoring and alerting of command center on failures



