# VSCode에서 Ubuntu 서버를 실행하고 운영하기 위한 실무 중심 리눅스기초

---

## 1. 요구사항(사전 준비)
- 서버(또는 실습용 VM/향후 Docker 컨테이너)에서 Ubuntu가 동작해야 함. VSCode는 로컬에 설치돼 있어야 함.  
- VSCode 확장: Remote - SSH 설치. 이 확장은 VSCode가 SSH로 원격 시스템에 연결해 에디터·터미널·디버깅을 제공한다.  
- 서버에 SSH 데몬(sshd)이 설치·동작해야 함(아래에서 설치·확인 방법 제시).

참고: VSCode 원격 개발 환경 전반과 설정 가이드는 공식 문서가 유용하다.

---

## 2. 핵심 리눅스 명령어(운영에 꼭 쓰이는 것들)
- 위치·조사: `pwd`, `ls -al`, `stat 파일`  
- 이동·생성·삭제: `cd /경로`, `mkdir -p 디렉토리`, `rm -rf 디렉토리`  
- 파일 조작: `touch 파일`, `cat 파일`, `less 파일`, `cp 원본 대상`, `mv 원본 대상`  
- 권한/소유자: `chmod 644 파일`, `chmod 755 디렉토리`, `chown user:group 파일`  
- 프로세스·자원: `ps aux`, `top`/`htop`, `df -h`, `free -h`  
- 네트워크 진단: `ip a`, `ping`, `ss -tuln`, `netstat`(설치시)  
이 명령어들은 서버 운영·문제 진단·파일 편집 전·후 확인에서 가장 자주 사용됩니다.

---

## 3. 패키지·서비스 관리(서버 기본 운영)
- 패키지 관리: `sudo apt update && sudo apt upgrade -y` / `sudo apt install 패키지명 -y`. Ubuntu는 apt 기반으로 패키지를 관리합니다.  
- 서비스 제어(systemd): `sudo systemctl status ssh`, `sudo systemctl start ssh`, `sudo systemctl restart ssh`. SSH 데몬의 활성화 여부는 원격 개발의 필수 확인 항목입니다.  
- 로그 확인: 인증 관련 문제는 `sudo tail -f /var/log/auth.log`, 서비스 전체 로그는 `journalctl -u ssh`로 점검합니다.  
패키지 설치와 서비스 상태 확인은 VSCode로 접속하기 전 반드시 점검해야 할 단계입니다.

---

## 4. SSH 접속 준비(사용자·키·설정)
- 사용자 계정: `sudo adduser <user>`로 계정 생성, `sudo usermod -aG sudo <user>`로 sudo 권한 부여.  
- 비밀번호 방식: `sudo passwd <user>`로 비밀번호 설정(학습용). 운영 환경에서는 비밀번호 방식 대신 키 인증 권장.  
- 공개키 인증(권장 절차):
  1. 로컬에서 키 생성: `ssh-keygen -t ed25519` (또는 rsa)  
  2. 서버에 공개키 추가: 서버의 `~/.ssh/authorized_keys`에 붙여넣기  
  3. 권한 설정: `chmod 700 ~/.ssh` 및 `chmod 600 ~/.ssh/authorized_keys`  
  권한이 느슨하면 SSH가 키 인증을 거부하므로 반드시 권한을 점검해야 합니다.  
- sshd 설정(필요 시):
  - 파일 편집: `sudo nano /etc/ssh/sshd_config`  
  - 자주 사용하는 옵션: `Port`, `PermitRootLogin`, `PasswordAuthentication` 등. 변경 후 `sudo systemctl restart ssh` 적용.  
이 절차는 VSCode Remote-SSH가 요구하는 표준 SSH 연결을 정상화합니다.

---

## 5. VSCode에서 서버를 환경에 포함하는 구체적 단계
1. VSCode에 Remote - SSH 확장 설치. 확장은 원격 서버에 VSCode 서버 구성요소를 설치해 편집·터미널·디버깅을 제공한다.  
2. SSH 접속을 먼저 터미널에서 확인: `ssh user@server_ip` 또는 포트가 다르면 `ssh -p 포트 user@host`. 로컬에서 SSH가 성공해야 VSCode 연결도 성공합니다.  
3. VSCode에 호스트 추가:
   - Command Palette → Remote-SSH: Add New SSH Host...  
   - 입력 예: `ssh user@server_ip` 또는 `ssh -p 2222 user@localhost`  
   - Windows는 `C:\Users\<사용자>\.ssh\config`에 호스트 엔트리가 저장됩니다. 예:
     ```
     Host ubuntu-server
         HostName 192.168.1.100
         User ubuntu
         Port 22
     ```  
4. 연결: Command Palette → Remote-SSH: Connect to Host → 추가한 호스트 선택. 연결 시 VSCode가 원격에 서버 구성요소를 설치하고 새 창을 열어 원격 파일·터미널을 제공합니다.  
5. 원격 환경에서 작업: VSCode의 파일 탐색기·터미널·디버거·확장(리모트에 설치됨)을 통해 개발·운영을 수행합니다.  

참고: VSCode 연결 과정에서 처음 연결 시 호스트 키를 수락하라는 프롬프트가 나오며, 비밀번호 또는 키 인증 방식에 따라 인증을 수행합니다.

---

## 6. 실전 체크리스트 & 트러블슈팅
- 사전 확인
  - SSH 서비스 활성화: `sudo systemctl status ssh`  
  - 포트 리스닝: `ss -tuln | grep :22` (또는 설정한 포트)  
  - 방화벽: `sudo ufw status` → 필요 시 `sudo ufw allow 22`  
- 연결 실패 시 순서
  1. 로컬에서 `ssh user@host`로 접속 시도(터미널에서 실패 원인 분리)  
  2. 서버 로그 확인: `sudo tail -n 200 /var/log/auth.log`  
  3. 키 인증 문제: `ls -ld ~/.ssh` 와 `ls -l ~/.ssh/authorized_keys` 권한(700/600) 및 소유자 확인  
  4. 시스템 로그: `journalctl -xe` 및 `journalctl -u ssh`  
- 연결 안정화 팁
  - 중간 NAT/방화벽이 있으면 포트 포워딩 확인  
  - VSCode가 끊김이 잦으면 SSH 설정에 `ServerAliveInterval 60` 같은 옵션을 클라이언트 SSH config에 추가  
- 보안 권장
  - 운영 환경에서는 `PermitRootLogin no`, `PasswordAuthentication no`로 설정하고 키 기반 인증+개별 사용자로 운영  
  - 필요 시 UFW로 최소한의 포트만 허용

---

## 7. 빠른 실습 시나리오(순서 요약)
1. 서버 준비(설치 또는 VM).  
2. SSH 설치·활성화: `sudo apt update && sudo apt install openssh-server -y` → `sudo systemctl start ssh`.  
3. 사용자 생성 및 키 등록(권장).  
4. 로컬 터미널에서 SSH 접속 테스트.  
5. VSCode에서 Remote - SSH로 호스트 추가 → 연결 → 원격 작업 시작.  

이 순서만 따라도 VSCode로 Ubuntu 서버를 띄워 실무적인 파일 편집·터미널 명령·간단한 디버깅 작업을 수행할 수 있습니다.

---
좋습니다. 팀원들이 한눈에 보고 바로 따라 할 수 있도록 **간단한 단계별 가이드**로 다시 정리해 드릴게요. 불필요한 설명은 줄이고, 꼭 필요한 명령어와 확인 포인트만 남겼습니다.  

---

# 🐳 Docker Ubuntu 개발환경 빠른 가이드

## 1. 사전 준비
- **Docker Desktop 실행 확인**
  ```powershell
  docker version
  ```
- **SSH 키 확인/생성**
  ```powershell
  Test-Path $env:USERPROFILE\.ssh\id_ed25519.pub
  ssh-keygen -t ed25519   # 없으면 생성
  ```
- **작업 폴더**
  ```
  C:\Users\hanmy\docker_study\5+6_week
  ```

---

## 2. 이미지 빌드
```powershell
cd C:\Users\hanmy\docker_study\5+6_week
docker build -t ubuntu-dev .
```
- 성공 확인: `docker images`

---

## 3. 컨테이너 실행
```powershell
docker run -d --name ubuntu-dev -p 2222:22 ubuntu-dev
```
- 확인:  
  ```powershell
  docker ps
  ```
  → `0.0.0.0:2222->22/tcp` 표시

---

## 4. SSH 키 등록
```powershell
docker cp "$env:USERPROFILE\.ssh\id_ed25519.pub" ubuntu-dev:/tmp/id_ed.pub
docker exec -it ubuntu-dev bash -c "mkdir -p /home/vscode/.ssh && cat /tmp/id_ed.pub >> /home/vscode/.ssh/authorized_keys && chown -R vscode:vscode /home/vscode/.ssh && chmod 700 /home/vscode/.ssh && chmod 600 /home/vscode/.ssh/authorized_keys && rm -f /tmp/id_ed.pub"
```

---

## 5. SSH 접속
```powershell
ssh -p 2222 vscode@localhost
```
- 문제 시 디버그:
  ```powershell
  ssh -vvv -p 2222 vscode@localhost
  ```

---


## 6. 정리/재빌드
- 컨테이너 중지/삭제:
  ```powershell
  docker stop ubuntu-dev && docker rm ubuntu-dev
  ```
- 이미지 삭제:
  ```powershell
  docker rmi ubuntu-dev
  ```
- 재빌드 후 실행:
  ```powershell
  docker build -t ubuntu-dev .
  docker run -d --name ubuntu-dev -p 2222:22 ubuntu-dev
  ```

---

## 8. 자주 발생하는 문제
- **Docker 연결 안 됨** → Docker Desktop 실행  
- **포트 매핑 없음** → 컨테이너 삭제 후 `-p 2222:22` 옵션으로 재실행  
- **SSH 인증 실패** → 권한(700/600) 확인, CRLF 제거  
- **sshd 실행 안 됨** → `docker logs ubuntu-dev` 확인  

---
## 실행 과정 요약
```
# 1) 모든 컨테이너 상태 확인
docker ps -a

# 2) 기존 컨테이너 시작 (이름 또는 ID 중 하나 사용)
docker start ubuntu-dev
# 또는
docker start 714b46ced554

# 3) (안될시에) 기존 컨테이너 제거 후 포트 매핑하여 새로 실행
docker rm -f ubuntu-dev
docker run -d --name ubuntu-dev -p 2222:22 ubuntu-dev

# 4) 호스트 공개키를 컨테이너에 복사하고 authorized_keys 덮어쓰기 (CRLF 제거 포함)
docker cp "$env:USERPROFILE\.ssh\id_ed25519.pub" ubuntu-dev:/tmp/id_ed.pub
docker exec ubuntu-dev bash -lc "mkdir -p /home/vscode/.ssh && sed -e 's/\r$//' /tmp/id_ed.pub > /home/vscode/.ssh/authorized_keys && chown -R vscode:vscode /home/vscode/.ssh && chmod 700 /home/vscode/.ssh && chmod 600 /home/vscode/.ssh/authorized_keys && rm -f /tmp/id_ed.pub"

# 5) SSH 접속 테스트 (개인키 명시, 상세 로그)
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -vvv -p 2222 vscode@localhost
```
--- 
출처  
- VSCode Remote-SSH 사용법 및 원격 개발 흐름 가이드.[링크](https://blog.naver.com/dhznsdl/223694425397)  
- Ubuntu에서 SSH 서버 설치·서비스 관리·방화벽·로그 확인 관련 실습 가이드 및 튜토리얼.[링크](https://www.linux.digibeatrix.com/ko/development-environment-setup/ubuntu-vscode-install-setup-guide/)
- Ubuntu 상의 VSCode 설치/원격 개발 환경 관련 종합 안내문과 팁.[링크](https://coms333.com/%EB%A6%AC%EB%88%85%EC%8A%A4%EC%97%90%EC%84%9C-vscode-%EC%84%A4%EC%B9%98%ED%95%98%EA%B3%A0-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/)
