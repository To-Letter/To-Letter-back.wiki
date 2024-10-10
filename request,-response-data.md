request, response data 정리 모음
=================

# response
-----------------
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
-----------------
1. token
header - accessToken, refreshToken 추가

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
