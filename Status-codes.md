# API status codes

All of these status responses are returned in JSON format.

## Success


```
{
    "data": {
        "id": "xyz",
        "name": "beer"
    }
}
```

## Error

###400: Bad Request

####Data validation failed

```
{
    "error": {
        "code": 400,
        "message": "Validation failed",
        "errors" : [
            {
                "message": "'index' should be of type number"
            }
        ]
    }
}
```