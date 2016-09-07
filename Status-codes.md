# API status codes

All of these status responses are returned in JSON format.

### Success

```
{
    "data": {
        "id": "xyz",
        "name": "beer"
    }
}
```

### Error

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


| Code | HTTP Status | Message |
| --- | --- | --- |
| 1 | 200 | success |
| 2 | 400 | Data validation failed |