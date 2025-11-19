# 🛠 Docker MySQL 컨테이너 실습 (네트워크 생성부터)

## 1. 네트워크 생성
```bash
docker network create db-net
```
- 컨테이너 간 통신을 위한 전용 네트워크 생성

---

## 2. MySQL 컨테이너 실행
```bash
docker run -d --name my-mysql \
  --env MYSQL_ROOT_PASSWORD=MyRoot!234 \
  --env MYSQL_DATABASE=appdb \
  --env MYSQL_USER=appuser \
  --env MYSQL_PASSWORD=AppUser!234 \
  --publish 3307:3306 \
  --volume $PWD/mysql/data:/var/lib/mysql \
  --volume $PWD/mysql/backup:/backup \
  --network db-net \
  mysql:8.0
```
- 루트 비밀번호, 기본 DB, 사용자 계정 설정  
- 데이터와 백업 디렉터리를 호스트에 마운트  
- 포트 3307 사용 (호스트 3306 충돌 방지)

---

## 3. 접속 확인
```bash
docker exec -it my-mysql mysql -uappuser -pAppUser!234 -D appdb -e "SELECT VERSION();"
```
-  **결과**: MySQL 8.0.44 정상 접속 확인

---

## 4. 샘플 데이터 삽입
컨테이너 접속:
```bash
docker exec -it my-mysql mysql -uroot -pMyRoot!234
```

SQL 실행 (setup.sql 파일에 포함):
```sql
USE appdb;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50),
  email VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  price DECIMAL(10,2),
  stock INT DEFAULT 0
);

CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  order_date DATE,
  amount DECIMAL(10,2),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE order_items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_id INT,
  product_id INT,
  quantity INT,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);

INSERT INTO users (name, email) VALUES
('Kim', 'kim@example.com'),
('Lee', 'lee@example.com'),
('Park', 'park@example.com');

INSERT INTO products (name, price, stock) VALUES
('Laptop', 1200.00, 10),
('Mouse', 25.00, 100),
('Keyboard', 45.00, 50);

INSERT INTO orders (user_id, order_date, amount) VALUES
(1, '2025-11-01', 1225.00),
(2, '2025-11-02', 45.00);

INSERT INTO order_items (order_id, product_id, quantity) VALUES
(1, 1, 1),
(1, 2, 1),
(2, 3, 1);
```

---

## 5. 데이터 확인
```bash
docker exec -it my-mysql mysql -uroot -pMyRoot!234 -e "SELECT * FROM appdb.users;"
```

** 실행 결과**:
```
+----+------+------------------+---------------------+
| id | name | email            | created_at          |
+----+------+------------------+---------------------+
|  1 | Kim  | kim@example.com  | 2025-11-15 07:26:11 |
|  2 | Lee  | lee@example.com  | 2025-11-15 07:26:11 |
|  3 | Park | park@example.com | 2025-11-15 07:26:11 |
+----+------+------------------+---------------------+
```

---

## 6. 백업 생성

### 전체 DB 백업
```bash
docker exec my-mysql sh -c \
  'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --all-databases --single-transaction' \
  > ./mysql/backup/all_$(date +%F_%H%M).sql
```

### 특정 DB 백업
```bash
docker exec my-mysql sh -c \
  'exec mysqldump -uroot -p"MyRoot!234" appdb --single-transaction' \
  > ./mysql/backup/appdb_$(date +%F_%H%M).sql
```

** 백업 파일 생성 완료**:
- `appdb_2025-11-15_1626.sql` (9992 bytes)
- `appdb_2025-11-15_1628.sql` (9992 bytes)

---

## 7. 파일 이동 (컨테이너 ↔ 호스트)

### 컨테이너 → 호스트
```bash
docker cp my-mysql:/tmp/all.sql ./mysql/backup/all.sql
```

### 호스트 → 컨테이너
```bash
docker cp ./mysql/backup/appdb.sql my-mysql:/tmp/appdb.sql
```

---

## 8. 복구 실행
```bash
docker exec -i my-mysql mysql -uroot -pMyRoot!234 appdb < ./mysql/backup/appdb_2025-11-15_1626.sql
```

---

## 9. 파일 삭제

### 컨테이너 내부 파일 삭제
```bash
docker exec my-mysql rm /tmp/appdb.sql
```

### 호스트 백업 파일 삭제
```bash
rm ./mysql/backup/appdb.sql
```

---

## 10. 자동화 (Windows Task Scheduler 예시)

매일 새벽 3시에 전체 백업 (cron 불가, Task Scheduler 사용):
```powershell
# PowerShell 스크립트로 자동 백업 설정
$date = Get-Date -Format "yyyy-MM-dd_HHmm"
docker exec my-mysql mysqldump -uroot -pMyRoot!234 --all-databases > "C:\backup\all_$date.sql"
```

---


### 주요 포트 정보
- **MySQL**: 3307 (호스트) → 3306 (컨테이너)
- **네트워크**: db-net (컨테이너 간 통신용)
- **컨테이너 이름**: my-mysql

---

## 실습 참고 사항

### MySQL 접속 방법
```powershell
# 컨테이너 내부 접속
docker exec -it my-mysql mysql -uroot -pMyRoot!234

# 특정 데이터베이스 접속
docker exec -it my-mysql mysql -uappuser -pAppUser!234 -D appdb
```

### 자주 사용하는 명령어
```powershell
# 컨테이너 상태 확인
docker ps -a | findstr my-mysql

# 컨테이너 로그 확인
docker logs my-mysql

# 컨테이너 종료
docker stop my-mysql

# 컨테이너 재시작
docker start my-mysql

# 컨테이너 완전 삭제 (데이터 폴더는 유지)
docker rm my-mysql
```

---

## 추가 권장 사항 및 체크리스트 (실습 중 안되던거 정리)

아래 항목들을 확인해두면 실습 중 발생할 수 있는 문제를 빠르게 해결할 수 있습니다.

- 1) MySQL 클라이언트 설치(선택)
  - 호스트에서 직접 `mysql` CLI로 접속하려면 로컬에 MySQL 클라이언트가 필요합니다.
  - Windows: `choco install mysql` 또는 `winget install MySQL.MySQLServer` 등으로 설치 가능.

- 2) 포트 사용 확인 (문제가 발생하면 우선 확인)
  - Windows PowerShell:
    ```powershell
    netstat -ano | findstr ":3307"    # 호스트 포트 사용 여부 확인
    docker ps -a                         # 어떤 컨테이너가 실행 중인지 확인
    ```

- 3) 컨테이너 로그 확인
  - 컨테이너 내부 에러/초기화 상태는 `docker logs`로 확인합니다:
    ```powershell
    docker logs my-mysql
    ```

- 4) 백업 권한 이슈
  - `mysqldump` 실행 시 appuser로 권한 부족(PROCESS 등) 오류가 발생할 수 있습니다. 이 경우:
    - 루트로 백업 실행 (권장): `mysqldump -uroot -p"MyRoot!234" ...`
    - 또는 필요 시 DB 사용자에 `PROCESS` 권한 부여 (루트로 접속하여 실행):
      ```sql
      GRANT PROCESS ON *.* TO 'appuser'@'%';
      FLUSH PRIVILEGES;
      ```

- 5) 백업/복구 검증
  - 백업 파일이 생성되면 파일 크기(`Get-ChildItem`)와 파일 시작 부분(`head`)으로 SQL 헤더가 있는지 확인하세요.
  - 복구 테스트는 별도 테스트 DB(또는 임시 컨테이너)를 사용해 복원이 정상 동작하는지 검증하십시오.

- 6) 데이터 영속성 주의
  - 호스트 폴더를 직접 바인드하면 Windows 권한/소유자 이슈가 발생할 수 있습니다. 장기 실습 시에는 Docker Named Volume 사용도 고려하세요:
    ```powershell
    docker volume create mysql-data
    docker run -v mysql-data:/var/lib/mysql ...
    ```

- 7) 클린업(정리) 권장 명령
  - 컨테이너 정리:
    ```powershell
    docker stop my-mysql
    docker rm my-mysql
    # (필요 시) 백업 폴더 정리
    Remove-Item -Recurse -Force .\7_week\mysql\data\*
    ```
---


