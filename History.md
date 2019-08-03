## 히스토리
- End point: GET /history
- Request header

| key | value |
|:---:|:-----:|
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

- Request Param
```
prevWeek : int (없을 경우 현재 주)
```

- Response body
    - Http status code: 200
```json
{
    "mealHistory": [
        {
            "date": "20190726",
            "type": "B",
            "kcal": 700
        }
    ],
    "workoutHistory": [
        {
            "date": "20190726",
            "exerciseName": "축구",
            "totalKcal": 1800
        },
        {
            "date": "20190726",
            "exerciseName": "자전거",
            "totalKcal": 1800
        }
    ]
}
```