## 회원가입/로그인
### POST /sign-in
- Request
```
```
- Response
    - Success
    ```
    ex)
    {
       "id": 1,
       "email": "abc@naver.com",
       "characterName": "abcd",
       "height": 130,
       "weight": 30,
       "gender": 1
    }
    ```
    - Fail  
    캐릭터 등록 페이지로 이동, /register로 요쳥
    ```
    {
        statusCode : 204
    }
    ```
<br>

## 캐릭터 생성
### POST /register
- Request
```
ex)
{
 "characterName": "string",
 "email": "string",
 "gender": 0,
 "height": 0,
 "weight": 0
}
```
- Response
    - Success
    ```
    {
       "id": 1,
       "email": "def@mail.com",
       "characterName": "abcd",
       "height": 160,
       "weight": 50,
       "gender": 1
    }
    ```
    - Fail
    ```
    {
        "statusCode" : 204
    }
    ```

<br>

## 메인
### GET /main
- Request
```
```
- Response
    - Success
    ```
    {
        
    }
    ```
    - Fail
    ```
    {
    }
    ```

<br>

## 운동리스트
### GET /excercises
- Response
    - Success
    ```
    ex)
    [
       {
           "id": 2,
           "name": "축구",
           "kcal": 100
       },
       {
           "id": 3,
           "name": "자전거",
           "kcal": 100
       }
    ]
    ```

<br>

## 운동 완료하기
### POST /
- Request
```
{
    
}
```
- Response
    - Success
    ```
    ```
    - Fail
    ```
    ```

<br>

##
### 
- Request
```
```
- Response
    - Success
    ```
    ```
    - Fail
    ```
    ```

<br>

## 
### 
- Request
```
```
- Response
    - Success
    ```
    ```
    - Fail
    ```
    ```