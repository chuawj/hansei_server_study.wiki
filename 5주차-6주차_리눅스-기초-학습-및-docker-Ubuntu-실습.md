# VSCode에서 Ubuntu 서버를 실행하고 운영하기 위한 실무 중심 리눅스 기초

짧고 실용적으로 정리합니다. 목표는 VSCode로 원격 접속해 Ubuntu 서버를 직접 다룰 수 있는 수준을 확실히 갖추는 것입니다. 사전 지식: Windows 또는 다른 호스트에서 VSCode를 사용하고, 서버(또는 향후 Docker 컨테이너)를 띄워 SSH로 접속하는 흐름을 전제로 합니다.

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

출처  
- VSCode Remote-SSH 사용법 및 원격 개발 흐름 가이드.[링크](https://blog.naver.com/dhznsdl/223694425397)  
- Ubuntu에서 SSH 서버 설치·서비스 관리·방화벽·로그 확인 관련 실습 가이드 및 튜토리얼.[링크](https://www.linux.digibeatrix.com/ko/development-environment-setup/ubuntu-vscode-install-setup-guide/)
- Ubuntu 상의 VSCode 설치/원격 개발 환경 관련 종합 안내문과 팁.[링크](https://coms333.com/%EB%A6%AC%EB%88%85%EC%8A%A4%EC%97%90%EC%84%9C-vscode-%EC%84%A4%EC%B9%98%ED%95%98%EA%B3%A0-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/)
