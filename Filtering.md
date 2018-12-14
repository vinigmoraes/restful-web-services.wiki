# Static Filtering

Some annotation can help us create better filter of your JSON

Example:

`@JsonIgnore
private id: Long
`

`@JsonIgnoreProperties(value={"parameter1", "parameter2"})`

This annotation used in a parameter can ignore this parameter in a request or in a response

# Dynamic Filtering

![](https://i.imgur.com/BpnVfW9.png)
