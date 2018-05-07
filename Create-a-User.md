Perform a POST to the path below with a json object using the fields specified below to create a user.

/users/v1/user

|Field|Data Type|Required|Length|Details|
|---|---|---|---|---|
|userName|STRING|Yes|2-50|Allowable characters: alphanumeric, dash, period, underscore|
|name|STRING|Yes|1-50||
|email|STRING|Yes|1-255||
|status|STRING|Yes|1-10|Enumeration, must be one of these: ENABLED, PENDING, DISABLED|

#### Sample Request
```
{
    "userName": "mary",
    "name": "Mary Kane",
    "email": "mary@gmail.com",
    "statusCode": "PENDING"
}
```

#### Sample Response
```
x
```