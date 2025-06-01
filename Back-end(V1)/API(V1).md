```mermaid
graph TD;
    Front["Front-End"] <--> |"API(V1)"| Back-End["Back-End"]
```
- Front-End와 Back-End 연결 정보 문서
- Request, Response 구조 및 형태 정의

## Request, Response 구조 및 형태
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
        "ex": f"{ex}"
    },
    "data": None
}
```