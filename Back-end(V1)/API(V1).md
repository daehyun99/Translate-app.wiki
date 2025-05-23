- Presentation - Business(service, domain) - Persistence - Database
- `api/`
- `service/`
- `domain/`
- `infrastructure/`

## Layered Architechure
```mermaid
graph TD;
    Manager["Presentation (Manager.py)"] <--> manage["Business (manage.py)"]; 
    manage <--> Persistence["Persistence"]; 
    Persistence <--> Database["Database"];
```

## 계층 간의 Request, Response 형태
### Request
- Success Request Body
```py
{
    "status": f"{StatusCode}",
    "msg": "✅ SuccessRequest",
    "error": None,
    "data": {
        "key1": "value1",
        "key2": "value2",
        ...
        "keyN": "valueN"
    }
}
```

### Response
- Success Response Body
```py
{
    "status": f"{StatusCode}",
    "msg": "✅ SuccessResponse",
    "error": None,
    "data": {
        "key1": "value1",
        "key2": "value2",
        ...
        "keyN": "valueN"
    }
}
```

- Fail Response Body
```py
{
    "status": f"{StatusCode}",
    "msg": "🛑 FailResponse",
    "error": None,
    "data": None
}
```

- Error Response Body
```py
{
    "status": f"{StatusCode}",
    "msg": "❌ ErrorResponse",
    "error": {
        "code": f"{StatusCode}{Service}{DetailCode}",
        "ex": ex
    },
    "data": None
}
```