## 운동리스트
- End point: GET /exercises
- Request header

| key | value |
|:---:|:-----:|
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

- Response body
    - Http status code: 200
```json
[
    {
        "exerciseId" : 2,
        "name" : "축구",
        "kcal" : 10
    },
    {
        "exerciseId" : 3,
        "name" : "자전거",
        "kcal" : 8
    }
]
```
