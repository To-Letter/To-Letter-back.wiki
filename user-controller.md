2024-09-20<a id="#user240920"></a>
=============
### 1. 응답 헤더 누락의 건
> 각설이 등장!

|오류 사진|
|------|
|<img src="https://github.com/user-attachments/assets/9d68af01-5e34-4811-8dec-1a262fe9ddfd" width="1080" height="1000">|
|<img src="https://github.com/user-attachments/assets/2246280a-507b-49c4-a763-f7370bcfd09f" width="1080" height="500">|
> 위 사진은 참고용입니다! <br/>

+ 로그인 성공 시 크롬 개발자 도구 > network 칸에서는 각각의 토큰이 제대로 읽혀지고 있음에도(첫 번째 사진) 코드상에서 콘솔을 찍으면 null 값이 나오는(두 번째 사진), 그러니까 클라이언트에서는 헤더값이 읽히지 않는 사태가 등장하였습니다...
+ 관련하여 오류를 찾아본 결과 스택 오버플로우에서 같은 사례의 질문을 찾게 되었는데, 백엔드에서 처리해주어야하는 것 같아 적어둡니다..!
+ 아래 링크 확인 부탁드립니다! <br/>
+ [사례1](https://stackoverflow.com/questions/48777244/angular-5-http-client-has-authorization-missing-from-the-response-header) <br/>
+ [사례2](https://stackoverflow.com/questions/72929467/angular-httpresponse-header-authorization-is-null) <br/>

<br/>
<br/>

#### A.
> 해당 내용 파악 후 설정 완료. 프론트 측에서 시도 후 잘 되는지 확인 바람


2024-09-19<a id="#user240919"></a>
=============
### A. 당일 화상 회의로 해결
### 1. CORS 이슈 해결 요청
```
localhost/:1 Access to XMLHttpRequest at 'http://43.201.38.97:3000/users/su/login' from origin 'http://localhost:3000' has been blocked by CORS policy: Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

### 2. 리이슈 토큰 포스트맨 방식 확인 요청

### 3. 당분간 엑세스 토큰 유지 시간 2분으로 줄여줄 것 요청

<br/>
<br/>


2024-09-18<a id="user240918"></a>
========
### 1. post 통신에 쿼리 문이 포함된 경우가 종종 확인되었는데, 의도하신 부분인지 여쭙고 싶습니다..!

    > /users/su/confirmNickname
    > /users/su/confirmEmai
<br/>

#### A.
> 와 아무생각 없이 만들었... 일단 이 부분은 수정이 필요할 것 같습니다..  
<br>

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

#### A.
> 아니요 .. 회원가입 후 email/auth 일때만 보내도록 했습니당..<br>
> 일단 저 오류는 이메일 보내고 만약 한번 더 이메일을 보낼 때 email주소가 있다고 에러 띄우는건뎅...
<br>

### 3. 이메일 인증 절차(2)
+ 2번 통신 시도로 메일이 총 두 개 날아왔는데, 이메일 인증 자체는 첫번째 코드(회원가입과 동시에 날아온 코드로 추정)로 성공하였습니다! 이 경우 두번째 시도시 메일이 날아가지 않거나, 두 번째 메일로 인증을 성공하게 하는게 어떨지 의견을 여쭙고싶습니다!
![image](https://github.com/user-attachments/assets/95a7890f-7daa-490d-bc4a-8e9e3cba3275)
<br/>

#### A.
> 이건 좋은 의견 같습니다.. 이 부분이랑 2번 부분 보강해서 수정할게여
<br>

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

#### A.
> 아 response는 굳이 안해도 되는건데.. swagger 수정한다고 했는디.. 그 부분은 다시 해야할 듯 합니다.. <br>
> 근데 저 에러는 데베에서 이메일이 저장이 안된 거 같은뎅... 인증 부분이랑 해서 확인 한번 해볼게여
<br>

### 5. 엑세스 토큰 만료 관련 질문
저번 회의 때 토큰 만료 절차가

![image](https://github.com/user-attachments/assets/c3571164-f2a1-4cf5-8c60-b502a7e0a171)
    
    > 1. api 통신
    > 2. 엑세스 토큰 만료 
    > 3. 리프레시 코드 기반 토큰 재발급 처리
    > 4. 리프레시 토큰도 만료시 재로그인

순인 것으로 들었는데, 이 때 2번은 넘어온 코드가 1003인 경우에만 3번 토큰 재발급으로 넘어가는게 맞는지 확인하고자합니다!

이상입니다! 감사합니다!

#### A.
> 맞습니다.. 1003번 에러 코드 들어오면 해당 토큰 재발급 하시고 하면 되는데 <br>
> 바뀐게 있습니다..<br>
> accessToken, refreshToken 둘 다 집어넣어주세여

### 답변 확인 후 추가
> 답변 확인하였습니다!! 천천히..!! 안바쁘실때 처리 부탁드립니다..!!! 그리고 제가 잘못집어넣은 메일 친구의 행방을 찾으신다면,,, 연락 부탁드려용 크흡.... 바쁘신와중에 신경써주셔서 감사합니닿ㅎㅎㅎㅎㅎ <br/><br/>
> ++ 말씀해주신 2. 이메일 인증 절차(1) 답변 확인하고 이메일인증 다른 계정으로 재시도 했는데... 잘 됩니다..! 메일인증을 클릭해야 메일 오는 것으로 확인하였습니다..!! 왤까요... 뭔가 착오가 있었던 것 같습니다..! 번거로움을 드려 죄송합니다..!!! <br/><br/>
> `tamd5971@naver.com`, `m_m9874@naver.com`, `tamd5971@gmail.com` 총 3개의 계정으로 회원가입 2차인증까지 완료하였는데, 이메일 인증 절차는 문제 없이 처리되어  `4. 로그인 에러` 부분만 확인해주시면 될 것 같습니다..!!! 다시한번 번거로움을 드려 죄송하고 미리 감사드립니다..! 

<br>
