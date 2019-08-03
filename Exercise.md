## 운동리스트
- End point: GET /exercises
- Request header

| key | value |
|:---:|:-----:|
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

- Response body
```json
[
    {
        "exerciseId" : 2,
        "name" : "축구",
        "kcal" : 10
    },
    {
        ...
    },
    ...
]
```
