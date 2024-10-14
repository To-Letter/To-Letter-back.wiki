request, response data 정리 모음
=================

# response
1. response 데이터 없을 때
```
{
    "responseCode": 200,
    "responseMessage": "로그인 성공",
    "responseData": ""
}
```
2. response 데이터 있을 때
```
{
    "responseCode": 200,
    "responseMessage": "유저 정보 보여주기 성공",
    // responseData는 api마다 다름
    "responseData": {
        "nickname": "test",
        "email": "test@naver.com",
        "address": "서울특별시 종로구 세종대로 172 "
    }
}
```
3. 에러메시지
```
{
    "responseCode": 401,
    "responseMessage": "로그인 실패 / 비밀번호 틀림",
    "responseData": ""
}
```
![image](https://github.com/user-attachments/assets/4dccac7a-b332-4f9f-9747-c3e948bd77ff)
```
{
    "status": 401,
    "code": "UNAUTHORIZED_EXCEPTION",
    "message": "같은 이메일이 존재합니다."
}
```
![image](https://github.com/user-attachments/assets/bc17956f-441a-4d93-a453-4f0028142429)

```
{
    "code": 1003,
    "message": "만료된 토큰입니다.",
    "error": "refreshToken 만료되었습니다. 다시 로그인하세요"
}
```

<br>
<br>

# request
1. accessToken, refreshToken 추가

2. requestBody
```
{
    "password" : "test123",
    "nickname" : "test",
    "address" : "경기도 군포시 한세로 30",
    "email" : "test@naver.com",
    "loginType" : "localLogin"
}
```
