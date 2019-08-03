## 메인
- End point: GET /main
- Request header

| key | value |
|:---:|:-----:|
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

- Response body
    - Http status code: 200
```json
{
    "characterName" : "픽터스",
    "level" : 2,
    "exp" : 4300,
    "nextExp" : 6000,
    "date" : "2019-07-31",
    "workouts" : [
        {
            "exerciseName" : "축구",
            "totalKcal" : 1600,
        },
        {
            "exerciseName" : "걷기",
            "totalKcal" : 2500,
        }
    ]
}
```
