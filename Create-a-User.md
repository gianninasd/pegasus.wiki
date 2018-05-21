Perform a POST to the path below with a json object using the fields specified below to create a user.

/users/v1/user

|Field|Data Type|Required|Length|Details|
|---|---|---|---|---|
|userName|STRING|Yes|2-50|Allowable characters: alphanumeric, dash, period, underscore|
|name|STRING|Yes|1-50||
|email|STRING|Yes|1-255||
|status|STRING|Yes|1-10|Enumeration, must be one of these: ENABLED, PENDING, DISABLED|
|password|STRING|Yes|8-50|Must be alphanumeric, contain at least 1 uppercase and 1 lowercase character|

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

#### Sample Successful Response
This will be a full user object
```
{
    "id": "ed0e9135-ef2e-4df9-be99-d7b5d23d9403",
    "userName": "mary",
    "name": "Mary Kane",
    "email": "mary@gmail.com",
    "status": "PENDING",
    "createdBy": "API",
    "creationDate": "2018-05-12T18:59:55.433+0000",
    "modifiedBy": "API",
    "modificationDate": "2018-05-12T18:59:55.433+0000"
}
```
#### Sample Error Response
This will be an error object, with optionally some details depending on the error
```
{
    "error": {
        "code": "2001",
        "message": "Some fields contain errors",
        "details": [
            {
                "field": "status",
                "message": "Must be one of the following: ENABLED, DISABLED, PENDING"
            }
        ]
    }
}
```