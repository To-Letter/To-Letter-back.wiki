# aws로 백엔드 로그 확인

***
### 1. aws로 로그인을 합니다.(2차 인증 해야함)

![로그인](https://github.com/user-attachments/assets/8bd99727-677a-4a04-9592-262d511b597d)

> 이때, 오른쪽 위에 서울인지 잘 확인하세요. 서울 아니면 인스턴스가 안볼일거에요


### 2. ec2 인스턴스로 들어갑니다.

![인스턴스](https://github.com/user-attachments/assets/a9b29283-b3a3-4c78-b5af-ac574da5028a)

> toLetter 라는 이름을 가진 인스턴스에 들어갑니다.


### 3. 연결을 누릅시다.

![들어가기](https://github.com/user-attachments/assets/fb8480d8-dd82-4cf2-8664-9c2626cdcf97)


### 4. 연결을 누릅시다.
> 가. EC2 Instance Connect을 사용하여 연결<br>
> 나. 퍼블릭 IPv4 주소 맞는지 확인<br>
> 다. 사용자 이름이 ubuntu 가 맞는지 확인<br>
> 위의 해당되는 내용이 맞다면 오른쪽 아래에 연결을 누르세요.<br>


### 5. 검은 화면이 나오고 이상한 영어가 나옵니다.
> ubuntu@ip-프라이빗 ip 주소: 가 마지막으로 뜨면 준비 완료!


### 6. 해당 코드를 입력하세요.
> 해당 코드는 현재 실행되고 있는(사실 그냥 모든) docker(&redis)를 보여줍니다.
>```
>sudo docker ps -a
>```
> 2개의 docker가 뜨는게 맞습니다.
> 
> 해당 코드는 백엔드 로그 코드를 보는 방법입니다.
>```
> sudo docker logs <container ID> -f
>```
> 이때, 도커가 2개가 나오는데 IMAGE가 redis가 아닌 다른 **container ID**로 하셔야합니다. <br>
> -f를 붙이면 실시간으로 로그 코드를 볼 수 있고 -f를 안붙이면 여태까지의 로그를 볼 수 있습니다.
>
> 예시
>```
> sudo docker logs asd123asd -f
>```

<br><br><br>
따라하기만 하면 백엔드 로그를 볼 수 있습니다!