<HTML><HEAD></HEAD><BODY><!--StartFragment --><h1> Docker 이미지 생성과 컨테이너 실행 실습 </h1>

## 1. Docker란 무엇인가? (기본 개념 및 용어 설명)

### 1.1 Docker의 등장 배경과 특징

**Docker**는 컨테이너 기반 가상화 기술을 활용해, 소프트웨어 개발과 운영 환경의 차이에서 발생하는 문제를 근본적으로 줄여주는 오픈소스 솔루션입니다.  
기존 가상머신(Virtual Machine, VM) 방식이 전체 운영체제와 라이브러리까지 가상화하는 데 비해, 도커 컨테이너는 **애플리케이션과 필수 실행환경만을 패키징**해 훨씬 가볍고 빠른 실행이 가능합니다.  
이로 인해 “환경이 달라서 내 PC에서는 잘 되는데 서버에서는 안 돼요”와 같은 문제를 크게 줄일 수 있습니다.

- **환경 일관성**: 어디서든 똑같은 환경으로 실행
- **빠른 배포 및 시작**: 컨테이너 실행·복제가 수 초 이내에 가능
- **격리성**: 각 컨테이너 별로 독립적 환경 보장
- **자원 효율성**: 기존 VM 방식보다 적은 자원
- **버전 관리와 롤백**: 이미지 단위로 관리하므로 손쉬운 버전 관리와 복원

### 1.2 주요 개념 및 용어 정리

**1) 컨테이너(Container)**  
실행 환경(파일시스템·라이브러리 등)과 애플리케이션을 하나의 묶음으로 만들어, OS 내 논리적으로 격리된 프로세스를 뜻합니다.  
컨테이너는 도커 이미지로부터 만들어집니다. 즉, “설치된 프로그램(패키지)”을 실제로 실행한 “인스턴스”와 유사합니다.  
컨테이너는 종료, 일시정지, 시작/재시작/삭제 등의 상태를 갖습니다.

**2) 이미지(Image)**  
컨테이너를 생성하기 위한 “설정이 고정된 패키지”로, 실행에 필요한 모든 파일·라이브러리·설정 등을 읽기전용(Immutable) 계층 형태로 포함합니다.  
이미지는 명령어(docker build 등)로 내 손으로 만들 수도 있고, Docker Hub 등 외부 저장소에서 받아올 수도 있습니다.

**3) Dockerfile**  
이미지를 자동으로 생성하기 위한 일종의 “설명서” 파일입니다. 어떤 베이스 이미지에서 시작할지, 무엇을 설치·설정할지, 컨테이너 시작시 무슨 명령을 수행할지 등을 담습니다.

**4) 레지스트리(Registry)**  
도커 이미지를 저장/관리/공유하는 공간(예: [[Docker Hub](https://hub.docker.com/)](https://hub.docker.com), 개인 사내 레지스트리 등)입니다.

---

## 2. 이미지와 컨테이너의 차이

도커를 이해하는 데 가장 중요한 차이입니다.  
아래 표와 설명을 참고하세요.

| 구분        | 이미지(Image)                          | 컨테이너(Container)                      |
|-------------|----------------------------------------|------------------------------------------|
| 정체        | 실행 환경과 애플리케이션을 담은 '템플릿' | 이미지를 실제로 실행한 '인스턴스'         |
| 상태        | 읽기 전용, 변경 불가                   | 읽기/쓰기 가능, 실행/일시정지/삭제 가능   |
| 생성 방식   | 보통 Dockerfile로 빌드(build)           | 이미지를 docker run으로 실행(run)         |
| 데이터      | 변경사항 불가                          | 변경시 개별 컨테이너에만 반영, 격리됨    |
| 용도        | 복제, 공유, 배포용                     | 실제 서비스 동작 단위                     |

**예시**  
이미지가 ‘클래스’라면, 컨테이너는 '인스턴스'와 비슷합니다.  
하나의 이미지로 여러 개의 서로 다른 컨테이너(개별 서비스 환경)를 동시에 만들 수 있습니다.

---

## 3. Docker 주요 명령어 요약

아래 표로 도커의 핵심 명령어와 옵션들을 정리합니다.  
이 표를 여러 번 읽고, 실습에서 익숙해질 때까지 여러 번 반복해 활용하세요.

| 명령어                           | 설명                                                                      |
|-----------------------------------|---------------------------------------------------------------------------|
| `docker pull <이미지명(:태그)>`         | 도커 레지스트리(주로 Docker Hub)에서 이미지 다운로드                      |
| `docker images`                   | 로컬에 저장된 이미지 목록 확인                                             |
| `docker build -t <이미지:태그> .`      | Dockerfile로 새 이미지 빌드(현재 디렉토리에서)                           |
| `docker run [옵션] <이미지> <명령>`    | 컨테이너 생성 및 실행                                                     |
| `docker ps`                       | 현재 실행중인 컨테이너 목록 확인                                           |
| `docker ps -a`                    | 종료된 컨테이너 포함 전체 목록 확인                                        |
| `docker stop <컨테이너명/ID>`         | 컨테이너 중지(정상종료)                                                    |
| `docker start <컨테이너명/ID>`        | 중지된 컨테이너 재실행                                                    |
| `docker rm <컨테이너명/ID>`           | 컨테이너 삭제                                                             |
| `docker rmi <이미지명/ID>`            | 이미지 삭제                                                               |
| `docker exec -it <컨테이너명> bash`   | 실행 중인 컨테이너에 터미널로 접속                                        |
| `docker logs <컨테이너명/ID>`         | 컨테이너에서 발생한 표준출력/에러 로그 확인                                |
| `docker volume ...`                | 도커 볼륨 생성/관리                                                        |
| `docker network ...`               | 도커 네트워크 생성/연결                                                    |

---

**설명**  
이 표의 명령들은 실습 파트에서 자세히 사용법을 확인해보게 됩니다. 각 명령에 대한 자세한 옵션이나 실제 사용법은 뒷부분에서 실습 예시와 함께 배울 수 있습니다.

---

## 4. 운영체제별 Docker 환경 설정

### 4.1 Windows: Docker Desktop 설치 및 환경 구성

**Docker Desktop**은 Windows 10/11 Home, Pro, Enterprise, Education 등에서 WSL2(Windows Subsystem for Linux 2) 또는 Hyper-V 기반으로 설치해 사용할 수 있습니다.

#### 설치 절차 (WSL2 기반 권장, Pro라면 Hyper-V도 가능)

1. **WSL2(Windows Subsystem for Linux 2) 활성화**
    - Windows PowerShell(관리자 권한) 실행
    - 아래 명령으로 WSL2를 설치
        ```sh
        wsl --install
        ```
    - **Ubuntu** 등 리눅스 배포판이 자동 설치되고, 사용자 등록 진행
    - 재부팅
    - 정상 설치/구동 여부 확인
        ```sh
        wsl -l -v
        ```
    - 결과 예시(WSL2가 정상 동작 중)
        ```
        NAME                   STATE           VERSION
        * docker-desktop       Running         2
        docker-desktop-data    Running         2
        ```

2. **Docker Desktop 설치**
    - [[Docker 공식 다운로드 페이지](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/) 접속
    - `Download for Windows` 클릭 후 인스톨러(Docker Desktop Installer.exe) 다운로드
    - 실행, 설치 과정 안내에 따라 진행 (WSL2 관련 옵션, 바탕화면 아이콘 체크 권장)
    - 설치 완료 후 재부팅(필요시)
    - Docker Desktop을 실행

3. **설정 및 동작 확인**
    - 시스템 트레이(오른쪽 아래) 고래 아이콘 클릭 → 'Settings'
    - 'General'에서 "Use the WSL 2 based engine" 옵션 체크(권장)
    - [실행 예시]
        ```sh
        docker version
        ```
        정상적으로 버전 정보가 출력되어야 합니다.

4. **간단 테스트**
    ```sh
    docker run hello-world
    ```
    결과 예시:
    ```
    Hello from Docker!
    ...
    This message shows that your installation appears to be working correctly.
    ...
    ```

**참고**  
- Windows Home Edition은 WSL2가 필수입니다. Pro/Enterprise/Education는 Hyper-V와 WSL2 중 선택 가능지만, WSL2 환경이 더 보편화되었습니다.
- Docker Desktop에서 리눅스 컨테이너만 사용 가능(Windows Home/교육용은 윈도우 컨테이너 불가)
- ‘docker version’과 ‘docker ps’ 명령의 동작을 반드시 체크하세요.

---

### 4.2 macOS: Docker Desktop 설치 및 기본 설정

1. **Docker Desktop for Mac 다운로드**
    - [[Docker for Mac 다운로드 링크](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/)
    - Apple Silicon(M1/M2/M3 등)과 Intel용 버전 구분, 본인의 Mac 칩셋에 맞게 선택해서 다운로드

2. **설치 및 실행**
    - dmg 파일 실행, Docker.app을 Applications(응용프로그램) 폴더로 드래그 앤 드롭
    - Docker.app 실행(최초 실행시 관리자 비밀번호 필요, 보안 경고 허용)
    - Mac 메뉴바에 고래 아이콘이 표시되면 설치 완료
    - 터미널에서 설치 확인
        ```sh
        docker --version
        ```
    - 일반적으로 최초 실행시 자동 시작(자동 실행 설정 가능)

3. **최초 테스트**
    ```sh
    docker run hello-world
    ```
    출력 예시:
    ```
    Hello from Docker!
    ```
    (Mac에서도 Windows와 거의 동일합니다.)

---


## 5. 간단 Python 애플리케이션용 Docker 이미지 생성 실습

### 5.1 실습 준비: 실습 폴더/파일 구조 예시

```text
project_root/
 ├── app.py
 ├── requirements.txt
 └── Dockerfile
```

- **app.py**: 가장 쉬운 Flask/Python 예제
- **requirements.txt**: 필요한 파이썬 패키지 목록
- **Dockerfile**: 이미지 빌드를 위한 설명서

---

### 5.2 실습용 Python 파일 및 Dockerfile 작성

#### app.py (예시)

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, Docker! (from Flask in a Container)"

if __name__ == "__main__":
    app.run(host="0.0.0.0")
```

#### requirements.txt

```
flask
```

#### Dockerfile

```Dockerfile
# 1. 어떤 환경(베이스 이미지)에서 실행할지 명시
FROM python:3.10-slim

# 2. 작업 폴더 생성 및 설정
WORKDIR /app

# 3. 필요 패키지 파일 먼저 복사 및 설치(캐시 최적화 관점)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 4. 앱 소스 코드 복사
COPY app.py .

# 5. 컨테이너 시작 시 실행할 명령 지정
CMD ["python", "app.py"]
```

> ※ 위 예제는 Python 3.10-slim 이미지를 사용하며, 기본 Flask 웹 서버를 /app에 설치 후 실행합니다.
> ※ 포트 5000이 기본값이므로, 바깥에서 접속하려면 포트 매핑 필요!

---

### 5.3 Docker 이미지 빌드: 명령어와 출력 예시

1. **빌드 명령**
    ```sh
    docker build -t my-python-app .
    ```
    옵션 설명:
    - `-t my-python-app`: 이미지 이름(태그) 지정
    - `.`: 현재 폴더(Dockerfile 경로)

2. **빌드 시 출력 예시**
    ```
    [+] Building 12.8s (9/9) FINISHED
     => [internal] load build definition from Dockerfile
     => [internal] load .dockerignore
     => [internal] load metadata for docker.io/library/python:3.10-slim
     => [1/4] FROM docker.io/library/python:3.10-slim
     => [2/4] WORKDIR /app
     => [3/4] COPY requirements.txt .
     => [4/4] RUN pip install --no-cache-dir -r requirements.txt
     => exporting to image
     => => writing image sha256:abcd...
     => => naming to docker.io/library/my-python-app
    ```

---

### 5.4 컨테이너 실행: 명령어와 출력/접속 예시

#### 1) 컨테이너 실행 명령 (포트 매핑 포함)

```sh
docker run -d -p 5000:5000 --name my-python-container my-python-app
```

- `-d`: 백그라운드(Detached) 모드로 실행
- `-p 5000:5000`: 호스트:컨테이너 포트 맵핑(외부에서 올 때 5000으로 접속)
- `--name my-python-container`: 컨테이너에 쉽게 기억할 수 있는 이름 부여

#### 2) 정상 동작 확인

- 실행중 컨테이너 목록 확인

    ```sh
    docker ps
    ```

    예시 출력:
    ```
    CONTAINER ID   IMAGE            COMMAND        CREATED         STATUS         PORTS                    NAMES
    a12bc3456de7   my-python-app    "python app.py" 7 seconds ago  Up 7 seconds  0.0.0.0:5000->5000/tcp   my-python-container
    ```

- 웹 브라우저에서 [http://localhost:5000/](http://localhost:5000) 접속

    결과:
    ```
    Hello, Docker! (from Flask in a Container)
    ```

- 로그 확인:

    ```sh
    docker logs my-python-container
    ```

    예시 출력:
    ```
     * Serving Flask app 'app'
     * Running on all addresses (0.0.0.0)
     * Running on http://0.0.0.0:5000
    ```

---

### 5.5 실습 과정 정리 (전체 흐름)

1. **실습 파일 작성(app.py, requirements.txt, Dockerfile)**
2. **Docker로 빌드(docker build)**
3. **컨테이너 실행(docker run -d -p ...)**
4. **결과 확인(브라우저 접속, docker ps, docker logs 등)**
5. **컨테이너 종료 후 삭제** (필요 시)
    ```sh
    docker stop my-python-container
    docker rm my-python-container
    ```

---

## 6. 컨테이너 상태 확인 및 관리: 명령어와 출력 예시

### 6.1 컨테이너 목록/상세 확인

```sh
docker ps           # (실행중 컨테이너만)
docker ps -a        # (중지된 컨테이너 포함 전체)
```
출력 예시:
```
CONTAINER ID   IMAGE            COMMAND         CREATED          STATUS             PORTS                    NAMES
a12bc3456de7   my-python-app    "python app.py" 22 minutes ago   Up 22 minutes      0.0.0.0:5000->5000/tcp   my-python-container
```

### 6.2 컨테이너 접속 및 명령 실행

- 컨테이너에서 bash(리눅스 셸) 실행
    ```sh
    docker exec -it my-python-container bash
    ```
    프롬프트가
    ```
    root@6bff4c615958:/app#
    ```
    형태로 바뀌며, 실제 컨테이너 안에서 직접 명령을 내릴 수 있습니다.
- 종료: `exit` 입력

### 6.3 컨테이너 정지/재시작/삭제

- **정지(stop):**
    ```sh
    docker stop my-python-container
    ```
- **재실행(start):**
    ```sh
    docker start my-python-container
    ```
- **삭제(remove):**
    ```sh
    docker rm my-python-container
    ```

### 6.4 컨테이너 로그 확인

```sh
docker logs my-python-container
# 최신 10줄만 보려면
docker logs --tail 10 my-python-container
```
- **실시간 로그 보기**:  
    ```sh
    docker logs -f my-python-container
    ```
- **특정 시점 이후 로그**:  
    ```sh
    docker logs --since 1h my-python-container
    ```

---

## 7. Docker 볼륨과 네트워크: 기본 개념 및 실습

### 7.1 Docker 볼륨(Volumes)란?

- **컨테이너가 삭제되어도 사라지지 않는, 데이터의 '영구 저장 공간'**  
- 여러 컨테이너에서 같은 볼륨을 공유할 수도 있음(데이터베이스 데이터, 로그 등)

#### 사용 예시

```sh
docker volume create mydata
```

컨테이너에 마운트:
```sh
docker run -d -p 5000:5000 --name my-container -v mydata:/app/data my-python-app
```

컨테이너 내 `/app/data` 폴더가 호스트의 `mydata` 볼륨에 매핑됨  
(호스트와 데이터 공유도 가능: `-v /내PC/폴더:/app/data`)

#### 볼륨 상태 확인

```sh
docker volume ls
docker volume inspect mydata
```
볼륨 삭제:
```sh
docker volume rm mydata
```

---

### 7.2 Docker 네트워크

컨테이너 간 통신, 외부 접속 제어, 포트 할당·공유 관리 기능  
기본적으로 `bridge(브릿지 네트워크)` 사용

#### 네트워크 생성 및 연결 예시

```sh
docker network create my-network
docker run -d --name web1 --network my-network my-python-app
docker run -d --name web2 --network my-network my-python-app
```
`web1`, `web2`는 같은 네트워크 상에서 내부적으로 이름/아이피로 서로 접근 가능

네트워크 전체 보기
```sh
docker network ls
```

---


## 8. (심화) 도커 이미지 최적화/베스트 프랙티스

- **작고 경량화된 베이스 이미지 사용 권장**:  
    python:3.11-alpine, node:20-alpine, nginx:alpine 등
- **레이어 최소화, 캐시 활용**:  
    requirements.txt 등 의존성 파일을 먼저 복사/설치
- **불필요 파일 COPY 안 하기**:  
    `.dockerignore` 파일을 활용해, .git, __pycache__ 등 배제
- **환경 변수/시크릿 관리 주의**:  
    중요한 정보(패스워드 등)는 build/run 시점에 ARG/ENV로 주입, .env 파일 활용

---

## 9. (FAQ) 실습 중 자주 묻는 질문 Q&A

- **Q. Docker 빌드 시 "permission denied"가 발생해요!**
    - A: Linux에서는 `sudo` 권한(또는 docker 그룹 유저) 필수. Windows/Mac은 권한 별 이슈 드뭄.
- **Q. 컨테이너를 지웠는데도 데이터가 남아있나요?**
    - A: 볼륨을 사용한 경우 컨테이너 삭제 시에도(별도 명령으로 rm) 데이터는 남습니다. 완전 삭제하려면 볼륨도 따로 삭제하세요.
- **Q. 컨테이너 실행이 갑자기 종료됩니다**
    - A: 앱(main.py, app.py 등)의 코드를 확인. main문이 즉시 종료되면 컨테이너도 자동 종료됨.

---

## 10. [응용실습] 여러 환경에서 Hello World 실행해 보기

실습: OS별로 아래 명령으로 hello-world 테스트

#### Windows/macOS/Linux 공통

```sh
docker run hello-world
```
출력 예시:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
Thank you for using Docker!
```
이게 성공적으로 나온다면, 도커 환경은 무사히 셋업 완료!


---

## 부록: 자주 사용하는 Docker 명령어 요약 표

| 상황            | 주요 명령어 예시                                   | 설명                        |
|-----------------|--------------------------------------------------|-----------------------------|
| 이미지 목록     | `docker images`                                   | 모든 이미지 확인             |
| 이미지 삭제     | `docker rmi [이미지명/ID]`                         | 이미지 삭제                  |
| 컨테이너 생성+실행 | `docker run -d -p 호스트포트:컨테이너포트 --name name 이미지` | 생성+실행(백그라운드)         |
| 컨테이너 종료   | `docker stop [컨테이너명/ID]`                       | 정상 종료                    |
| 컨테이너 삭제   | `docker rm [컨테이너명/ID]`                         | 삭제(종료된 컨테이너 가능)    |
| 로그 보기       | `docker logs [컨테이너명/ID]`                       | 표준 출력/에러 로그 확인      |
| 볼륨 생성/확인  | `docker volume create 볼륨명 / docker volume ls`    | 볼륨 생성 및 목록            |

---
## 참고: 실습 전체 워크플로우 요약(도식)

```
Dockerfile 작성
      │
docker build -t my-image .
      │
docker run -d -p 5000:5000 --name my-container my-image
      │
  (컨테이너 실행)
      │
브라우저/커맨드로 접근, docker logs, exec 등으로 결과 확인
      │
컨테이너/이미지/볼륨/log 관리
```

---

