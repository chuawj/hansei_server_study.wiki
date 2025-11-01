# VSCode에서 Ubuntu 서버 운영을 위한 리눅스 기초 가이드

리눅스 서버를 VSCode로 다루려면, 파일·권한·서비스·네트워크의 기본기를 갖추고 SSH로 안정적으로 접속할 수 있어야 합니다. 여기서는 Docker를 제외하고, VSCode에서 원격 Ubuntu 서버를 운영할 만큼의 필수 지식을 기술 블로그 형식으로 정리합니다.

---

## 리눅스 필수 명령어와 파일·권한 기본기

- **위치·목록·이동:**
  - `pwd`, `ls -al`, `cd /etc`로 현재 위치와 파일 상태를 파악하고 설정 디렉토리로 이동합니다.
- **파일·디렉토리 조작:**
  - `mkdir`, `rm -rf`, `cp`, `mv`, `touch`, `cat`, `less`로 생성·삭제·복사·이동·조회 흐름을 익힙니다.
- **권한·소유자:**
  - `chmod 644 파일`, `chmod 755 디렉토리`, `chown 사용자:그룹 파일`로 접근 제어를 관리합니다.
- **구조 이해:**
  - **/etc:** 서비스 설정(예: SSH), **/var/log:** 로그, **/home:** 사용자 홈, **/usr/bin:** 실행 파일 위치가 핵심입니다.

> SSH 키 인증 시 홈 디렉토리의 `~/.ssh`는 700, `authorized_keys`는 600 권한이 필요하며, 과도하게 느슨한 권한은 인증이 거부됩니다.

---

## 패키지와 서비스 관리로 “서버” 운용하기

- **패키지 관리(Apt):**
  - `sudo apt update && sudo apt upgrade -y`로 최신화, `sudo apt install vim net-tools -y`로 편집기·네트워크 도구 설치.
- **서비스 제어:**
  - `sudo systemctl status ssh`, `sudo systemctl start ssh`, `sudo systemctl restart ssh`로 SSH 데몬 상태를 확인·제어합니다.
- **로그로 문제 추적:**
  - 인증 오류는 `sudo tail -f /var/log/auth.log`, 서비스 전반은 `journalctl -u ssh`로 추적합니다.

> VSCode로 원격 개발하려면 서버 측 SSH(sshd)가 활성화돼 있어야 하며, 서비스 상태와 포트 접근성 확인이 선행됩니다.

---

## SSH 접근을 위한 최소 설정

- **사용자·비밀번호:**
  - `sudo adduser <user>`로 계정 생성, `sudo passwd <user>`로 비밀번호 설정.
- **키 인증(권장):**
  - 로컬에서 `ssh-keygen -t ed25519` 생성 후 서버의 `~/.ssh/authorized_keys`에 공개키 추가.
  - 권한 설정: `chmod 700 ~/.ssh`와 `chmod 600 ~/.ssh/authorized_keys`.
- **서버 설정 파일:**
  - `/etc/ssh/sshd_config`에서 필요한 옵션만 조정하고 `sudo systemctl restart ssh`.
  - 실습 편의상 `PasswordAuthentication yes`를 사용할 수 있으나, 운영은 키 인증을 권장합니다.

> VSCode Remote-SSH는 표준 SSH 연결을 사용하므로, 사용자 계정과 포트 접근이 정상이어야 하며 SSH 설정 파일을 통해 정책을 제어합니다.

---

## VSCode에서 Ubuntu 서버를 환경에 포함하는 방법

- **Remote - SSH 확장 설치:**
  - VSCode에서 “Remote - SSH” 설치 후 Command Palette에서 “Remote-SSH: Connect to Host...” 실행.
- **새 호스트 추가:**
  - “Add New SSH Host...” 선택 후 `ssh <username>@<server-ip>` 입력. 기본 포트가 아니면 `-p <port>`를 붙입니다.
- **SSH 설정 파일 편집:**
  - Windows의 경우 `C:\Users\<사용자>\.ssh\config`에서 편집해 호스트를 관리합니다:
    ```
    Host ubuntu-server
        HostName 192.168.1.100
        User ubuntu
        Port 22
    ```
  - 이후 “Remote-SSH: Connect to Host...”에서 위 호스트로 접속하면 VSCode가 원격 파일 탐색·터미널·디버그 환경을 제공합니다.

> VSCode Remote-SSH 연결 절차와 SSH 설정 파일 경로, 호스트 추가 흐름은 실습 가이드에서 단계별로 제시되어 있으며, 호스트별 포트 지정과 설정 파일 관리로 접속을 고정화할 수 있습니다. VSCode 확장으로 SSH를 통해 Ubuntu에 접속해 개발하는 방식이 일반적이며, 확장 설치 → 호스트 추가 → 연결 순서를 따릅니다.

---

## 네트워크·포트·접속 확인 체크리스트

- **포트 확인:** `ss -tlnp | grep ':22'`로 22번 포트 리스닝 확인.
- **방화벽 확인:** Ubuntu UFW를 사용한다면 `sudo ufw status`, 필요 시 `sudo ufw allow 22`.
- **연결 테스트:** 로컬 터미널에서 `ssh <user>@<server-ip>`로 먼저 확인해 VSCode 연결 이전에 문제를 분리합니다.

> VSCode는 내부적으로 SSH 연결을 재사용하므로, 사전의 네트워크·포트 확인이 되어야 원활하게 원격 개발이 진행됩니다.

---

## 운영 중 자주 쓰는 실전 명령어 모음

- **시스템 정보:** `uname -a`, `lsb_release -a`, `hostnamectl`
- **프로세스·자원:** `ps aux`, `top` 또는 `htop`, `df -h`, `free -h`
- **네트워크:** `ip a`, `ping`, `ss -tuln`, `dig`, `nslookup`
- **편집·검색:** `vim`, `nano`, `grep -R "pattern" /etc`

> 원격 편집은 VSCode가 담당하지만, 서버 측 확인·진단은 리눅스 CLI 도구로 즉시 수행하는 것이 빠릅니다.

---

## 트러블슈팅 요약

- **VSCode가 연결 실패:** 서버에서 `systemctl status ssh`와 포트 22 리스닝을 확인, 설정 변경 후 재시작.
- **키 인증 무시:** `~/.ssh`와 `authorized_keys` 권한이 적절한지 확인(700/600), 소유자가 로그인 사용자와 일치해야 합니다.
- **접속 지연·끊김:** 네트워크·방화벽·중간 NAT 환경을 점검하고 VSCode의 SSH 설정에서 `ServerAliveInterval` 등을 조정.

> VSCode 연결 문제는 대부분 SSH 서비스 상태, 키 권한, 네트워크 포트에서 발생하며, 설정 파일과 로그 확인으로 빠르게 원인에 접근할 수 있습니다.

---

출처:  
- VSCode에서 Remote-SSH로 Ubuntu 서버에 연결하는 단계와 SSH 설정 파일 관리 절차 [링크](https://binarylog.tistory.com/entry/VSCode%EC%97%90%EC%84%9C-SSH%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-Ubuntu-%EC%84%9C%EB%B2%84-%EC%9B%90%EA%B2%A9-%EC%A0%91%EC%86%8D-%EB%B0%A9%EB%B2%95) 
- VSCode Remote-SSH로 Ubuntu에 접속해 개발하는 일반 절차와 SSH 서버 준비(설치·활성화) 개요[text](https://junorionblog.co.kr/visual-studio-code%EC%97%90%EC%84%9C-ssh%EB%A1%9C-ubuntu%EC%97%90-%EC%A0%91%EC%86%8D%ED%95%98%EA%B8%B0 ) 
- Ubuntu 환경에서 VSCode 설정과 확장 활용에 대한 운영 팁(에디터 설정·원격 개발 개요) [참고](https://www.linux.digibeatrix.com/ko/development-environment-setup/ubuntu-vscode-install-setup-guide/
)
