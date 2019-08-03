## 회원가입(케릭터생성)
- End point: POST /user/sign-up

- Request body

gender의 경우 남자(M), 여자(F)
```json
{
  "uid": "1234",
  "email": "email@gmail.com",
  "name": "메셥",
  "characterName": "픽터스",
  "height": 180,
  "weight": 70,
  "gender": "M"
}
```
- Response
- success
    - Http status code: 204

- fail
    - Http status code: 500
        - 아이디 중복

## 로그인
- End point: POST /user/sign-in

- Request body

```json
{
  "uid": "1234",
  "email": "email@gmail.com"
}
```

- Http status code: 200

- Response header

| key | value |
|:---:|:-----:|
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

**로그인 후 반환되는 토큰을 이후에 사용하지 않거나 잘못된 토큰 사용시 401에러 발생**


- Response body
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

- Http status code: 204

회원가입 페이지로 이동

