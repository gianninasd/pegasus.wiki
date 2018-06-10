Perform a PUT to the path below with a json object using the fields specified below to update an existing user.

/users/v1/user

|Field|Data Type|Required|Length|Details|
|---|---|---|---|---|
|userName|STRING|Yes|2-50|Allowable characters: alphanumeric, dash, period, underscore|
|name|STRING|Yes|1-50||
|email|STRING|Yes|1-255||
|status|STRING|Yes|1-10|Enumeration, must be one of these: ENABLED, PENDING, DISABLED|
|password|STRING|Yes|8-50|Must be alphanumeric, contain at least 1 uppercase and 1 lowercase character|
|allowedIPAddresses|STRING|Yes|1-256||
|modifiedBy|STRING|Yes|1-256||

#### Sample Request
```
{
    "userName": "mary",
    "name": "Mary Kane",
    "email": "mary@gmail.com",
    "status": "PENDING",
    "password": "clearText"
}
```