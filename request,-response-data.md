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
    "responseCode": 403,
    "responseMessage": "로그인 실패 / 2차 인증 안됨",
    "responseData": ""
}
```
![image](https://github.com/user-attachments/assets/4dccac7a-b332-4f9f-9747-c3e948bd77ff)
<br>

```
{
    "responseCode": 403,
    "responseStatus": "FORBIDDEN_EXCEPTION",
    "responseMessage": "유저 없음."
}
```
![image](https://github.com/user-attachments/assets/96cda846-0808-4a13-bd47-db8b5027459e)
<br>

```
{
    "responseCode": 500,
    "responseStatus": "INTERNAL_SERVER_EXCEPTION",
    "responseMessage": "400 Bad Request: \"{\"error\":\"invalid_grant\",\"error_description\":\"authorization code not found for code=QbM2RkhltUBJZd0vCU-xBwFImF_GygrPySs8kYqARuNTZtJ78RsMuAAAAAQKPXPrAAABko2afyKt1856Xp2T3g\",\"error_code\":\"KOE320\"}\""
}
```
![image](https://github.com/user-attachments/assets/009f7ea8-9ca8-497c-9ee6-b0e6b0b73326)
<br>

```
{
    "code": 1002,
    "message": "빈 문자열 토큰입니다.",
    "error": "빈 문자열입니다. 다시 로그인해주세요."
}
```
![image](https://github.com/user-attachments/assets/12a31724-4cde-4dd4-9b6b-75a63d9548d0)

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
