# 2주차 - Raspberry Pi 원격 개발 환경

## 1. 원격 개발 환경의 개념

Raspberry Pi를 개발할 때는 모니터와 키보드를 직접 연결하는 방법 외에도 노트북에서 네트워크를 통해 접속하는 방법을 사용할 수 있습니다.

원격 개발 환경에서는 노트북의 화면과 키보드를 사용하지만, 실제 프로젝트 파일과 Python 프로그램은 Raspberry Pi에서 실행됩니다.

따라서 원격 개발을 할 때는 현재 파일이 저장된 위치와 명령이 실행되는 위치를 구분하는 것이 중요합니다.

### 노트북과 Raspberry Pi의 역할

* 노트북: VS Code 화면, 키보드 입력, 결과 확인
* Raspberry Pi: 프로젝트 파일 저장, Linux 셸, Python 실행
* 하드웨어: GPIO, LED, 센서 등 Raspberry Pi에 연결된 장치

원격 개발 환경을 사용하면 Raspberry Pi를 이동하지 않고도 여러 장치를 관리할 수 있으며, 실제 하드웨어가 연결된 Raspberry Pi에서 프로그램을 실행할 수 있습니다.

<img width="937" height="493" alt="image" src="https://github.com/user-attachments/assets/ee37ff27-272a-48e2-94ec-51018575f9ae" />

---

## 2. Linux 파일 시스템과 경로

Raspberry Pi OS는 Linux 기반 운영체제입니다.

Linux에서는 모든 파일과 폴더가 루트 디렉터리(`/`) 아래의 계층 구조로 관리됩니다.

터미널에서 명령어를 실행하기 전에 현재 작업 중인 폴더를 확인해야 합니다.

### 현재 위치와 파일 목록 확인

```bash
pwd
ls
ls -l
ls -la
```

`pwd`는 현재 작업 디렉터리를 출력합니다.

`ls`는 현재 폴더의 파일과 폴더 목록을 확인할 때 사용합니다.

`ls -la`는 숨김 파일과 권한을 포함한 목록을 보여줍니다.

### 프로젝트 폴더 생성

```bash
cd ~
mkdir -p ~/projects/week02
cd ~/projects/week02
pwd
```

`~`는 현재 사용자의 홈 디렉터리를 의미합니다.

위 명령어를 사용하면 홈 디렉터리 안에 `projects/week02` 폴더를 만들고 해당 폴더로 이동할 수 있습니다.

<img width="931" height="489" alt="image" src="https://github.com/user-attachments/assets/dcf1409b-603c-494c-b32c-a78bc4c2c800" />

---

## 3. 파일 생성과 관리

Linux에서는 명령어를 사용하여 파일을 생성, 복사, 이동, 삭제할 수 있습니다.

### 주요 명령어

```bash
touch hello.py
cp hello.py hello_backup.py
mv hello_backup.py backup.py
cat hello.py
```

`touch`는 빈 파일을 생성합니다.

`cp`는 파일을 복사하고, `mv`는 파일을 이동하거나 이름을 변경합니다.

`cat`은 짧은 텍스트 파일의 내용을 확인할 때 사용할 수 있습니다.

### 파일 삭제 시 주의사항

```bash
ls -l backup.py
rm backup.py
```

`rm`은 파일을 휴지통으로 보내지 않고 바로 삭제합니다.

따라서 삭제하기 전에 `ls -l`을 사용하여 대상 파일과 경로가 맞는지 확인해야 합니다.

---

## 4. Raspberry Pi의 실행 위치 확인

원격 개발에서는 노트북과 Raspberry Pi 중 어느 컴퓨터에서 명령이 실행되는지 확인해야 합니다.

다음 Python 프로그램을 실행하면 호스트 이름, 운영체제, CPU 정보, 현재 시간을 확인할 수 있습니다.

```python
# system_info.py
import platform
import socket
from datetime import datetime

print("호스트:", socket.gethostname())
print("운영체제:", platform.system())
print("CPU:", platform.machine())
print("시간:", datetime.now().isoformat(timespec="seconds"))
```

프로그램은 다음과 같이 실행합니다.

```bash
python3 system_info.py
```

출력된 호스트 이름과 CPU 정보를 통해 코드가 Raspberry Pi에서 실행되었는지 확인할 수 있습니다.

### 확인할 내용

* 현재 터미널이 Raspberry Pi에 연결되어 있는지 확인
* `hostname` 결과가 Raspberry Pi의 장치 이름과 같은지 확인
* `pwd` 결과가 프로젝트 폴더인지 확인
* `python3` 명령이 Raspberry Pi의 Python을 실행하는지 확인

---

## 5. Raspberry Pi 네트워크 연결

원격 접속을 사용하려면 노트북과 Raspberry Pi가 같은 네트워크에 연결되어 있어야 합니다.

Raspberry Pi는 Wi-Fi, Ethernet, 노트북 핫스팟 등으로 네트워크에 연결할 수 있습니다.

### IP 주소 확인

```bash
hostname -I
ip addr show wlan0
```

`hostname -I`는 현재 Raspberry Pi에 할당된 IP 주소를 확인할 때 사용합니다.

IP 주소는 DHCP 설정이나 연결한 네트워크에 따라 바뀔 수 있습니다.

### 네트워크 연결 확인

노트북에서 다음 명령어를 사용하면 Raspberry Pi와의 기본 연결을 확인할 수 있습니다.

```bash
ping 192.168.0.25
```

IP 주소는 예시이므로 실제 Raspberry Pi의 IP 주소를 입력해야 합니다.

<img width="897" height="508" alt="image" src="https://github.com/user-attachments/assets/c56c64ea-4d7f-4664-855a-0a931e8d8a90" />

---

## 6. SSH 원격 접속

SSH는 네트워크를 통해 Raspberry Pi의 터미널에 안전하게 접속하는 방법입니다.

SSH 연결에서는 IP 주소로 Raspberry Pi를 찾고, 기본적으로 TCP 22번 포트를 사용합니다.

### SSH 접속 방법

노트북 터미널에서 다음 명령어를 입력합니다.

```bash
ssh student@192.168.0.25
```

처음 접속할 때는 호스트 키 확인 메시지가 나타날 수 있습니다.

접속한 후에는 다음 명령으로 사용자, 호스트 이름, 현재 경로를 확인합니다.

```bash
hostname
whoami
pwd
hostname -I
```

원격 접속을 종료하려면 다음 명령을 입력합니다.

```bash
exit
```

### SSH 서비스 확인

Raspberry Pi에서 SSH 서비스가 실행 중인지 확인할 수 있습니다.

```bash
systemctl status ssh
ss -ltnp | grep :22
```

SSH 연결이 되지 않는 경우에는 전원, 같은 네트워크 연결 여부, IP 주소, SSH 서비스 상태를 순서대로 확인해야 합니다.

<img width="912" height="486" alt="image" src="https://github.com/user-attachments/assets/93b5015f-85d1-451f-a0f9-ff08951f08cd" />

---

## 7. SSH 별칭과 파일 전송

매번 사용자 이름과 IP 주소를 입력하는 대신 SSH 설정 파일에 별칭을 등록할 수 있습니다.

### SSH 별칭 설정

`~/.ssh/config` 파일에 다음 내용을 작성합니다.

```text
Host rpi-class
    HostName 192.168.0.25
    User student
    Port 22
```

이후에는 다음과 같이 간단하게 접속할 수 있습니다.

```bash
ssh rpi-class
```

IP 주소가 변경되었을 때는 `HostName` 항목만 수정하면 됩니다.

### SCP 파일 전송

SCP는 SSH 연결을 이용하여 노트북과 Raspberry Pi 사이에 파일을 전송하는 명령어입니다.

```bash
# 노트북에서 Raspberry Pi로 전송
scp hello.py student@192.168.0.25:/home/student/projects/week02/

# Raspberry Pi에서 현재 노트북 폴더로 전송
scp student@192.168.0.25:/home/student/projects/week02/hello.py .

# 폴더 전체 전송
scp -r project student@192.168.0.25:~/projects/
```

SCP는 작은 파일을 전송할 때 편리하지만, 프로젝트의 코드와 변경 이력은 Git으로 관리하는 것이 좋습니다.

---

## 8. VS Code Remote-SSH

VS Code Remote-SSH는 노트북의 VS Code 화면으로 Raspberry Pi의 파일을 편집하고 터미널 명령을 실행할 수 있게 해주는 기능입니다.

### 연결 방법

1. 노트북의 VS Code에 `Remote - SSH` 확장을 설치합니다.
2. 명령 팔레트에서 `Remote-SSH: Connect to Host`를 실행합니다.
3. `rpi-class`와 같이 등록한 SSH 호스트를 선택합니다.
4. Raspberry Pi에 연결된 뒤 원격 프로젝트 폴더를 엽니다.
5. 원격 터미널에서 실행 위치를 확인합니다.

원격 터미널에서는 다음 명령을 사용합니다.

```bash
hostname
whoami
pwd
cd ~/projects/week02
python3 --version
which python3
```

VS Code 창은 노트북에 표시되지만, Remote-SSH로 연 폴더의 파일과 터미널 명령은 Raspberry Pi에서 실행됩니다.

<img width="935" height="514" alt="image" src="https://github.com/user-attachments/assets/87d78ce7-35e2-47e5-aed9-26cc984992d0" />

---

## 9. Python 가상환경

Python 가상환경은 프로젝트마다 필요한 패키지와 버전을 분리하기 위한 기능입니다.

가상환경을 사용하면 시스템 Python 환경에 영향을 주지 않고 프로젝트별 실행 환경을 관리할 수 있습니다.

### 가상환경 생성과 활성화

```bash
cd ~/projects/week02
python3 -m venv .venv
source .venv/bin/activate
```

가상환경을 활성화하면 프롬프트 앞에 `(.venv)`가 표시됩니다.

다음 명령으로 현재 선택된 Python 경로를 확인합니다.

```bash
which python
python --version
pip --version
```

`which python`의 결과는 프로젝트 폴더 내부의 `.venv/bin/python`을 가리켜야 합니다.

### 패키지 목록 저장

```bash
pip freeze > requirements.txt
```

`requirements.txt`는 프로젝트에 필요한 Python 패키지와 버전을 기록하는 파일입니다.

가상환경을 종료하려면 다음 명령어를 사용합니다.

```bash
deactivate
```

다른 Raspberry Pi나 컴퓨터에서 같은 환경을 만들 때는 다음과 같이 실행합니다.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

<img width="937" height="511" alt="image" src="https://github.com/user-attachments/assets/423e757f-c600-48b1-8dc3-cbf821b221d1" />

---

## 10. Git과 GitHub

Git은 파일의 변경 이력을 관리하는 도구이고, GitHub는 Git 저장소를 온라인에 저장하고 공유할 수 있는 서비스입니다.

프로젝트를 관리할 때는 변경 내용을 확인한 뒤 필요한 파일만 커밋하고 GitHub에 푸시해야 합니다.

### 저장소 준비

```bash
git --version
git config --global user.name "Student Name"
git config --global user.email "student@example.com"

git clone https://github.com/account/project.git
cd project
git status
git remote -v
```

`git clone`은 GitHub의 저장소와 전체 변경 이력을 처음으로 복제하는 명령어입니다.

`git status`는 현재 변경된 파일을 확인하고, `git remote -v`는 연결된 원격 저장소 주소를 확인합니다.

### 변경 사항 커밋

```bash
git status
git diff
git add remote_check.py README.md .gitignore
git diff --cached
git commit -m "Add week 2 remote check"
git log --oneline -5
```

`git add`는 다음 커밋에 포함할 파일을 선택합니다.

`git commit`은 선택한 변경 내용을 로컬 저장소에 기록합니다.

커밋 메시지는 변경 목적을 알 수 있도록 구체적으로 작성해야 합니다.

### GitHub에 푸시

```bash
git branch --show-current
git push -u origin main
```

처음 푸시한 이후에는 다음 명령으로 변경 사항을 전송합니다.

```bash
git push
```

원격 저장소의 변경 사항을 가져올 때는 다음 명령어를 사용합니다.

```bash
git pull
```

푸시가 완료되면 GitHub 웹 페이지에서 커밋 ID와 파일 목록이 정상적으로 반영되었는지 확인합니다.

<img width="912" height="497" alt="image" src="https://github.com/user-attachments/assets/37e98f4f-78c1-4c59-89a5-3f05beb844e9" />

---

## 11. `.gitignore`와 보안

가상환경, 캐시 파일, 비밀 정보는 GitHub 저장소에 업로드하면 안 됩니다.

`.gitignore` 파일을 만들면 Git이 추적하지 않을 파일과 폴더를 지정할 수 있습니다.

```text
.venv/
__pycache__/
*.pyc
.env
.vscode/
logs/
*.db
```

### 업로드하면 안 되는 정보

* 비밀번호
* Personal Access Token
* SSH 개인키
* API 키와 클라우드 키
* 실제 `.env` 파일

푸시하기 전에는 `git diff --cached`를 사용해 스테이징된 파일을 확인해야 합니다.

이미 Git이 추적하고 있는 파일은 `.gitignore`에 추가해도 자동으로 제거되지 않으므로 주의해야 합니다.

---

## 12. 실행 환경 재현과 문제 해결

프로젝트는 코드만 저장한다고 해서 다른 환경에서 바로 실행되는 것은 아닙니다.

다른 Raspberry Pi에서도 같은 프로젝트를 실행하려면 운영체제와 Python 버전, 가상환경 생성 방법, 패키지 목록, 실행 명령, 하드웨어 연결 조건을 함께 기록해야 합니다.

이러한 내용은 `README.md`와 GitHub Wiki에 작성합니다.

### 문제 해결 순서

문제가 발생하면 다음 순서로 원인을 확인합니다.

1. 전원과 네트워크 연결 확인
2. Raspberry Pi의 IP 주소 확인
3. `ping`으로 연결 확인
4. SSH 서비스와 인증 확인
5. Remote-SSH 연결 및 프로젝트 폴더 확인
6. 가상환경과 Python 경로 확인
7. Git 상태와 원격 저장소 주소 확인

### 자주 사용하는 진단 명령어

```bash
# 네트워크 연결 확인
ping <IP>

# SSH 서비스 확인
systemctl status ssh
ss -ltnp | grep :22

# SSH 연결 과정 확인
ssh -v student@<IP>

# Python 환경 확인
which python
pip show <package>

# Git 상태 확인
git status
git remote -v
```

`timed out` 오류가 발생하면 네트워크 경로를 먼저 확인합니다.

`connection refused` 오류가 발생하면 SSH 서비스와 포트를 확인합니다.

Python 패키지 오류가 발생하면 가상환경이 활성화되었는지와 선택된 Python 경로를 확인합니다.

<img width="928" height="510" alt="image" src="https://github.com/user-attachments/assets/82ef7deb-90c0-4700-a8ec-16d7c8491869" />

---

## 13. 2주차 실습 정리

이번 주차에는 노트북에서 Raspberry Pi에 SSH로 접속하고, VS Code Remote-SSH를 사용하여 원격으로 프로젝트를 개발하는 방법을 학습했습니다.

또한 Python 가상환경을 이용해 프로젝트별 실행 환경을 분리하고, Git과 GitHub로 코드와 변경 이력을 관리하는 방법을 익혔습니다.

### 확인할 내용

* SSH 접속 후 `hostname`이 Raspberry Pi의 장치 이름으로 표시되는지 확인
* VS Code가 Remote-SSH로 Raspberry Pi에 연결되어 있는지 확인
* 프로젝트 폴더와 Python 실행 위치가 Raspberry Pi인지 확인
* 가상환경과 Python 경로가 올바르게 선택되었는지 확인
* GitHub에 커밋과 파일이 정상적으로 푸시되었는지 확인

원격 개발의 핵심은 노트북의 화면을 사용하는 것이 아니라, Raspberry Pi의 파일과 Python, 하드웨어 실행 환경을 재현 가능한 절차로 관리하는 것입니다.