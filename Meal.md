## Meal 등록하기
- End point: POST /meal
- Request header

| key | value |
|:---:|:-----:|
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

- Request body

순서대로 아침, 점심, 저녁, 야식
```json
{
  "selectedB": false,
  "selectedL": true,
  "selectedD": true,
  "selectedM": false
}
```

- Http status code: 204
- Response body
```json
{
}
```