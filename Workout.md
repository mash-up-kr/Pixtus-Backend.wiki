## 운동하기
- End point: POST /workout
- Request header

| key | value |
|:---:|:-----:|
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

- Request body

```json
{
  "exerciseId": 3,
  "amount": 630
}
```

- Response body
    - Http status code: 200
```json
{
    "exp" : 80,
    "currExp" : 2500,
    "nextExp" : 3000
}
```

