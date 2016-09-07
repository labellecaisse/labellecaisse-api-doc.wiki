# API status codes

All of these status responses are returned in JSON format.

```
{
    "errors" : [
        {
            "code": 2,
            "message": "Data validation failed. Property index should be of type number"
        }
    ]
}
```


| Code | HTTP Status | Message |
| --- | --- | --- |
| 1 | 200 | success |
| 2 | 400 | Data validation failed |