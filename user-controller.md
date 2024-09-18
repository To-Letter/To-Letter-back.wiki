2024-09-18<a id="user240918"></a>
========
### 1. post 통신에 쿼리 문이 포함된 경우가 종종 확인되었는데, 의도하신 부분인지 여쭙고 싶습니다..!

    > /users/su/confirmNickname
    > /users/su/confirmEmai

<br/>

### 2. 이메일 인증 절차(1)
+ `http://43.201.38.97:3000/users/email/auth?toEmail=tamd5971@naver.com` 와 같은 앤드 포인트로 통신 시도시

```
{
    "status": 404,
    "code": "NOT_FOUND_EXCEPTION",
    "message": "이미 인증 메일을 보냈습니다."
}
```
라는 답변이 날아오던데, 회원가입 시도와 동시에 이메일 인증값이 미리 날아가는지 확인하고자 합니다!

<br/>

### 3. 이메일 인증 절차(2)
+ 2번 통신 시도로 메일이 총 두 개 날아왔는데, 이메일 인증 자체는 첫번째 코드(회원가입과 동시에 날아온 코드로 추정)로 성공하였습니다! 이 경우 두번째 시도시 메일이 날아가지 않거나, 두 번째 메일로 인증을 성공하게 하는게 어떨지 의견을 여쭙고싶습니다!
![image](https://github.com/user-attachments/assets/95a7890f-7daa-490d-bc4a-8e9e3cba3275)

<br/>

### 4. 로그인 에러
+ 분명... 이메일 인증까지 잘됐는데,,, 로긴이 안돼여.... 
 1. 닉네임, 이메일 중복 테스트 통과
 2. 회원가입 성공 <br/>
![image](https://github.com/user-attachments/assets/f3809cb9-7663-458d-b759-70cce565150c)
 3. 이메일 인증 성공 <br/>
![image](https://github.com/user-attachments/assets/91b929a3-2c47-4802-bfdf-8253b553f5e7)
 4. 로그인 시도.... <br/>
![image](https://github.com/user-attachments/assets/85de549c-f02b-4c45-b201-e804cbbcdefb)

추정하는 원인은 아래와 같습니다...
    
> 1. "response"에 괴상한 값을 주었다...(사실 string/유저 로그인/token 별별 값을 시도해봤는데 잘 모르겠나이다...) <br/>
> 2. 이메일 인증 과정에서 인증 메일을 두 번 보내는 바람에 문제가 생겼다..!

### 5. 엑세스 토큰 만료 관련 질문
저번 회의 때 토큰 만료 절차가

![image](https://github.com/user-attachments/assets/c3571164-f2a1-4cf5-8c60-b502a7e0a171)
    
    > 1. api 통신
    > 2. 엑세스 토큰 만료 
    > 3. 리프레시 코드 기반 토큰 재발급 처리
    > 4. 리프레시 토큰도 만료시 재로그인

순인 것으로 들었는데, 이 때 2번은 넘어온 코드가 1003인 경우에만 3번 토큰 재발급으로 넘어가는게 맞는지 확인하고자합니다!

이상입니다! 감사합니다!
