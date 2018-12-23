# Richardson Maturity Model

> A model (developed by Leonard Richardson) that breaks down the principal elements of a REST approach into three steps. These introduce resources, http verbs, and hypermedia controls.

## Level 1 - Resourcers

* /users
* /users/{id}

## Level 2 - Verbs

* GET - /users
* POST - /users
* DELETE - /users/{id}
* PUT - /users/{id}

## Level 3 - hypermedia controls

```
{
    "name": "Joao",
    "birthday": "2018-12-23T03:59:16.000+0000",
    "_links": {
        "self": {
            "href": "http://localhost:8080/users/1"
        },
        "user": {
            "href": "http://localhost:8080/users/1"
        },
        "posts": {
            "href": "http://localhost:8080/users/1/posts"
        }
    }
}
```
