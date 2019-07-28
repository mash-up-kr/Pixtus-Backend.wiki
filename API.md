## 회원가입/로그인
### POST /user/sign-in
- Request Body
    ```
    {
        "uid": "string",
        "name": "string",
        "email": "string"
    }
    ```
- Response
    - Success
    ```
    statusCode : 200
    ex)
    {
        "characterName": "캐릭터 이름",
        "exp": 2300,
        "nextExp": 3000,
        "date": "2019-07-12",
        "workouts": [
            {
                "exerciseName": "축구",
                "totalKcal": 1200
            },
            {
                "exerciseName": "걷기",
                "totalKcal": 1800
            }
        ]
    }
    ```
    - Fail  
    캐릭터 등록 페이지로 이동, /user/sign-up 으로 요쳥
    ```
    statusCode : 204
    ```
<br>

## 회원가입 + 캐릭터생성
### POST /user/sign-up
- Request Body
    ```
    {
        "uid" : "string",
        "characterName": "string",
        "email" : "string",
        "name" : "string",
        "gender": "string", (남자는 "M", 여자는 "W")
        "height": 0,
        "weight": 0
    }
    ```
- Response
    - Success
    ```
    statusCode : 204
    ```
    - Fail  
    이미 회원인 경우
    ```
    statusCode : 500
    ```

<br>

## 메인
### GET /main
- Response
    - Success
    ```
    statusCode : 200
    ex)
    {
        "characterName": "pixtus",
        "level": 1,
        "exp": 1200,
        "nextExp": 3000,
        "date": "2019-07-12",
        "workouts": [
            {
                "exerciseName": "축구",
                "totalKcal": 400
            }
        ]
    }
    ```
    - Fail  
    없는 유저일 경우
    ```
    statusCode : 500
    ```

<br>

## 운동리스트
### GET /exercises
- Response
    - Success
    ```
    statusCode : 200
    ex)
    [
       {
           "exercieId": 2,
           "name": "축구",
           "kcal": 100
       },
       {
           "exerciseId": 3,
           "name": "자전거",
           "kcal": 100
       }
    ]
    ```

<br>

## 운동 완료하기
### POST /workout
- Request Body
    ```
    {
        "exerciseId": "2",
        "time": "2",
    }
    ```
- Response
    - Success
    ```
    statusCode : 200
    ex)  
    {
        "exp": 200
    }
    ```
    - Fail  
    없는 유저일 때
    ```
    statusCode : 500
    ```

<br>

## 히스토리
### GET /history
- Request Param
    ```
    prevWeek : int (없을 경우 현재 주)
    ```
- Response
    - Success
    ```
    statusCode : 200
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

<br>

## 하루에 몇 끼 먹었는지
### POST /meal
- Request Body
    ```
    {
        "mealCnt": 2
    }
    ```
- Response
    - Success
    ```
    statusCode : 204
    ```
    - Fail  
    유저 정보 없는 경우
    ```
    statusCode : 500
    ```