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
