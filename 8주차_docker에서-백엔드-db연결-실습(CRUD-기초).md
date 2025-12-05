# Docker + FastAPI + MySQL 팀 실습 가이드 

---

## 목표
Docker Compose로 다음 환경을 빠르게 구성한다:
- FastAPI 백엔드 (포트 8000)
- MySQL 데이터베이스 (포트 3306)
- 공유 네트워크 (컨테이너 간 통신)

---

## 프로젝트 구조
```
tip-community/
├── main.py
├── static/
│   └── index.html
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

---

## Docker & Compose 핵심 개념

- **Docker**: 실행 환경을 컨테이너로 묶어 어디서나 동일하게 실행 가능
- **컨테이너 vs VM**: 컨테이너는 가볍고 빠름 (MB 단위, 초 단위 시작)
- **Docker Compose**: 여러 컨테이너를 하나의 YAML 파일로 정의하고 실행

---

## 실행 절차

### 1. 이미지 빌드
```bash
docker-compose build --no-cache
```

### 2. 컨테이너 실행
```bash
docker-compose up -d
```

### 3. 상태 확인
```bash
docker-compose ps
```
예상 출력:
```
fastapi-mysql   Up (healthy)   0.0.0.0:3308->3306/tcp
fastapi-app     Up             0.0.0.0:8000->8000/tcp
```

### 4. 웹 접속
브라우저에서 `http://localhost:8000`

---

## 컨테이너 간 통신

- FastAPI → MySQL 연결: `mysql:3306`
- Compose 내부 DNS가 `mysql`을 자동으로 IP로 변환
- main.py의 DATABASE_URL:
  ```python
  "mysql+pymysql://appuser:AppUser!234@mysql:3306/appdb"
  ```

---

## 데이터 영속성

- 기본 설정에서는 컨테이너 재시작 시 데이터가 사라짐
- 해결: docker-compose.yml에 볼륨 추가
  ```yaml
  services:
    mysql:
      volumes:
        - mysql_data:/var/lib/mysql

  volumes:
    mysql_data:
  ```

---

## MySQL 초기화 과정

- root 계정 생성
- `appdb` 데이터베이스 생성
- `appuser` 계정 생성 및 권한 부여
- healthcheck로 상태 확인 후 FastAPI 시작

---

## 주요 명령어

```bash
# 실행
docker-compose up -d

# 중지
docker-compose stop

# 재시작
docker-compose restart

# 종료
docker-compose down

# 완전 삭제 (데이터 포함)
docker-compose down -v

# 재빌드
docker-compose build --no-cache
docker-compose up -d
```

로그 확인:
```bash
docker-compose logs fastapi-app
docker-compose logs mysql
docker-compose logs -f
```

컨테이너 접속:
```bash
docker-compose exec fastapi-app bash
docker-compose exec mysql mysql -u appuser -p appdb
```

---

## 문제 해결

### 포트 충돌
- 다른 프로그램이 8000 사용 중 → 종료하거나 docker-compose.yml에서 포트 변경

### MySQL 연결 실패
- MySQL 준비 전 FastAPI가 연결 시도 → `docker-compose down -v` 후 다시 실행
- DATABASE_URL 오타 확인

### 웹페이지가 JSON만 표시
- main.py 또는 Dockerfile 오류 → 로그 확인 후 재빌드

### 데이터 사라짐
- 볼륨 미설정 → docker-compose.yml에 볼륨 추가

---


---

## 체크리스트

- Docker 설치 완료
- 5개 파일 준비
- `docker-compose build --no-cache` 성공
- `docker-compose up -d` 성공
- `docker-compose ps`에서 mysql “healthy”, fastapi “Up”
- `http://localhost:8000` 접속 가능
- 팁 작성/조회/수정/삭제 테스트 완료
- 데이터 영속성 확인 (재시작 후에도 유지)

---

