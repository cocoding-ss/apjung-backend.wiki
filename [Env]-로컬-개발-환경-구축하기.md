#### 환경
- Java 11
- Docker CE


#### 1. JAVA와 Docker를 설치합니다!

- [Get Java](https://www.oracle.com/kr/java/technologies/javase-jdk11-downloads.html)
- [Get Docker](https://docs.docker.com/get-docker/)

#### 2. 저장소를 클론 합니다
```bash
# git https는 deprecated될 예정입니다. 이후에는 SSH로 변경해주어야합니다.
$ git clone https://github.com/cocoding-ss/apjung-backend
$ cd apjung-backend
```

#### 3. 로컬 데이터베이스를 설정합니다
```bash
# 도커 컴포즈를 통해 데이터베이스 컨테이너 생성
$ docker-compose up -d
```

#### 4. 발급받은 AWS키를 설정합니다
윈도우의 경우 시스템 환경변수 설정을 통해 설정해주세요! IntelliJ를 통해 설정해주셔도 됩니다. zsh을 사용하실 경우 `~/.zshrc`를 사용해주세요 ㅎ.ㅎ
```bash
$ echo 'export AWS_ACCESS_KEY_ID=EXAMPLEID' >> ~/.bashrc # or ~/.bash_profile
$ echo 'export AWS_SECRET_ACCESS_KEY=EXAMPLEKEY' >> ~/.bashrc # or ~/.bash_profile
$ source ~/.bashrc # or ~/.bash_profile
```

#### 5. 로컬에서 사용하는 포트는 다음과 같습니다
| 이름 | 설명 | 포트 |
|:---:|:---:|:---:|
| SpringBoot | Application | 8080 |
| MySQL | RDBMS | 3306 |
