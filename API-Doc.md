# REST endpoints so far

Swagger can be found in running project under: [http://localhost:8080/swagger-ui.html#/](http://localhost:8080/swagger-ui.html#/)

### **/api/OrderManager/order** 
Is an endpoint which can be used to CRUD orders (currently not fully implemented).

### **/api/shipArrived/{uuid}** 
Is an endpoint used for updating the status of an ship in our system.

It returns this object at the moment (if you need changes tell us please)
```
{
  "accepted": true,
  "date": "string",
  "message": "string"
}

example:
{
  "message": "Arrival accepted",
  "date": "2021-11-16",
  "accepted": true
}

```