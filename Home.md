# 1주차 - 임베디드 시스템의 개념 및 Raspberry Pi 4

## 1. 임베디드 시스템의 개념

임베디드 시스템에서 '임베디드'는 제품 내부에 포함된다는 의미입니다.

세탁기나 자동차와 같은 제품에는 사용자가 일반적인 컴퓨터라고 생각하지 않더라도 내부에 프로세서와 소프트웨어가 포함되어 있습니다. 이러한 시스템은 센서를 통해 정보를 입력받고, 이를 처리한 후 장치를 제어합니다.

임베디드 시스템은 제품의 목적에 따라 입력, 출력, 동작 조건 등이 설계됩니다. 하나의 자동차에도 여러 개의 전용 컴퓨터가 연결되어 각각의 기능을 수행할 수 있습니다.

### 범용 컴퓨터와 전용 컴퓨터

범용 컴퓨터와 전용 컴퓨터는 사용 목적에 차이가 있습니다.

* 범용 컴퓨터: 다양한 프로그램을 실행하고 여러 목적에 사용할 수 있는 컴퓨터
* 전용 컴퓨터: 특정 목적이나 기능을 수행하도록 설계된 컴퓨터

임베디드 시스템은 제품의 특정 기능을 수행하기 때문에 전용 컴퓨터의 특성을 가지고 있습니다.

![범용 컴퓨터와 전용 컴퓨터 비교]
<img width="1231" height="676" alt="image" src="https://github.com/user-attachments/assets/628a9c86-35ec-42db-9861-e0e3f72ec9b0" />

---

## 2. Raspberry Pi와 임베디드 시스템

Raspberry Pi는 Linux와 Python, 파일 시스템, 네트워크 등을 사용할 수 있는 작은 범용 컴퓨터입니다.

또한 GPIO, I2C, SPI, UART 등을 이용하여 센서와 액추에이터를 직접 연결할 수 있습니다.

따라서 개발 과정에서는 일반적인 PC처럼 사용할 수 있고, 완성된 시스템에서는 특정 기능을 수행하는 임베디드 장치로 활용할 수 있습니다.

### Raspberry Pi의 특징

* Linux와 Python을 이용한 개발 환경 제공
* 40핀 GPIO를 이용한 하드웨어 연결
* 센서, LED, 모터, 통신 모듈 연결 가능
* 웹 서버, 데이터베이스, Git, AI 등으로 확장 가능
* 다양한 문서와 커뮤니티를 통한 문제 해결 가능

Arduino MCU와 Raspberry Pi SBC는 역할에 차이가 있으며, Raspberry Pi는 Linux 기반의 운영체제를 사용할 수 있는 것이 특징입니다.

![Arduino MCU와 Raspberry Pi SBC 비교]
<img width="1253" height="696" alt="image" src="https://github.com/user-attachments/assets/2c4bbd14-7c37-4106-863b-7133093a2468" />

---

## 3. 임베디드 시스템의 주요 요구사항

임베디드 시스템은 단순히 기능을 수행하는 것뿐만 아니라 여러 가지 품질과 동작 조건을 고려해야 합니다.

### 실시간성

정해진 마감 시간 안에 결과를 내야 하는 특성입니다.

빠른 시스템과 실시간 시스템은 같은 의미가 아닙니다.

* 빠른 시스템: 가능한 한 빨리 결과를 출력
* 실시간 시스템: 정해진 시간 안에 결과를 출력

예를 들어 자동차의 에어백 판단은 결과가 정확하더라도 너무 늦게 동작하면 실패할 수 있습니다.

#### Hard Real-Time

정해진 마감 시간을 반드시 지켜야 하는 실시간 시스템입니다.

#### Soft Real-Time

일부 지연을 허용할 수 있는 실시간 시스템입니다.

### 신뢰성 및 안전성

장시간 반복해서 동작해야 하며 시스템으로 인해 발생할 수 있는 위험을 최소화해야 합니다.

### 저전력, 저비용, 소형화

제품에서 사용할 수 있는 전력, 비용, 크기 등의 제한된 조건을 만족해야 합니다.

### 보안

장치와 데이터, 원격 제어 경로 등을 보호해야 합니다.

---

## 4. AI 시대의 임베디드 시스템

AI 기술은 임베디드 시스템에서 규칙 기반 제어를 넘어 복잡한 판단을 가능하게 합니다.

기존에는 미리 정해진 규칙에 따라 장치를 제어했다면 AI를 이용하면 영상, 음성, 센서 데이터 등을 바탕으로 인식이나 예측을 수행할 수 있습니다.

### 엣지 AI

엣지 AI는 데이터를 클라우드로 전송하지 않고 장치 가까이에서 직접 처리하고 판단하는 방식입니다.

장점은 다음과 같습니다.

* 네트워크가 없어도 동작 가능
* 응답 지연을 줄일 수 있음
* 영상, 음성, 센서 원본 데이터를 로컬에서 처리하여 개인정보 전송을 줄일 수 있음

하지만 임베디드 장치는 연산 능력, 메모리, 전력 등이 제한되어 있기 때문에 AI 모델을 장치의 환경에 맞게 최적화해야 합니다.

### AIoT

AIoT는 AI와 IoT가 결합된 형태로 감지, 판단, 제어가 순환하는 시스템입니다.

---

## 5. Raspberry Pi 4 소개

Raspberry Pi는 임베디드 시스템 교육과 제작에 적합한 보드입니다.

PC와 비슷한 Linux와 Python 개발 환경을 제공하며, GPIO를 통해 다양한 하드웨어를 연결할 수 있습니다.

또한 웹 서버, 데이터베이스, Git, AI 등 다양한 기능으로 확장할 수 있습니다.

### Raspberry Pi 4를 사용하는 이유

* Linux 기반 개발 환경
* Python 사용 가능
* 40핀 GPIO 제공
* 센서와 LED, 모터 등의 연결 가능
* 웹 서버와 데이터베이스 구축 가능
* Git 및 AI 활용 가능
* 다양한 문서와 커뮤니티 제공

![Raspberry Pi 활용 분야]
<img width="1221" height="693" alt="image" src="https://github.com/user-attachments/assets/1bb5e073-ee39-4fa2-8ab1-67acb5d16097" />


---

## 6. Raspberry Pi 4 하드웨어 구성

Raspberry Pi 4의 주요 부품과 포트는 다음과 같습니다.

* SoC
* RAM
* microSD
* USB
* Ethernet
* HDMI
* 전원
* GPIO
* CSI
* DSI

### SoC

SoC는 CPU, GPU, 메모리 제어기 등의 주요 기능을 하나의 칩에 통합한 것입니다.

### RAM

실행 중인 프로그램과 데이터를 보관하는 공간입니다.

### microSD

운영체제, 프로그램, 로그, 측정 데이터 등을 저장합니다.

특히 microSD에 데이터가 기록되는 중에 전원을 끄면 파일 시스템이나 데이터가 손상될 수 있으므로 주의해야 합니다.

![Raspberry Pi 4 하드웨어 구성]
<img width="1271" height="685" alt="image" src="https://github.com/user-attachments/assets/324df234-bbcb-4ee7-98cf-5aa1071632f5" />


---

## 7. Raspberry Pi OS

Raspberry Pi에서는 사용 목적에 따라 다양한 운영체제를 선택할 수 있습니다.

강의에서는 Raspberry Pi OS의 Desktop 또는 Lite 환경을 사용하며, Raspberry Pi 4에서는 64-bit 사용을 권장합니다.

### Desktop

그래픽 화면을 제공하기 때문에 모니터를 연결하여 초기 학습을 하거나 사용하는 데 편리합니다.

### Lite

명령행 중심의 환경이며 자원 사용량이 적어 원격 서버 환경에 적합합니다.

### 32-bit와 64-bit

Raspberry Pi 4 수업에서는 64-bit를 권장합니다.

특수한 호환성이 필요한 경우에는 32-bit를 검토할 수 있습니다.

---

## 8. Raspberry Pi OS 설치 및 초기 설정

Raspberry Pi Imager를 이용하여 운영체제를 microSD에 설치합니다.

초기 설정에서는 다음 항목을 확인합니다.

* 호스트 이름
* 사용자 이름
* 개별 비밀번호
* Wi-Fi SSID
* 국가: KR
* 시간대: Asia/Seoul
* SSH 활성화

SSH를 활성화하면 다음 주부터 원격 접속을 사용할 수 있습니다.

수업에서는 호스트 이름을 `rpi-team01`과 같은 형식으로 지정합니다.

microSD에 OS를 기록하는 과정에서는 기록 대상이 정확한지 확인하고, 완료되기 전에 microSD를 제거하지 않아야 합니다.

![Raspberry Pi OS 설치 과정]
<img width="1290" height="594" alt="image" src="https://github.com/user-attachments/assets/499ae331-4991-48bb-bb8d-5987d567a829" />


---

## 9. GPIO 및 하드웨어 사용 시 주의사항

Raspberry Pi의 GPIO를 사용할 때는 전압과 회로 연결에 주의해야 합니다.

### GPIO 안전 원칙

1. GPIO 신호 전압은 3.3V입니다.
2. 5V를 GPIO에 직접 입력하지 않습니다.
3. LED에는 220~330Ω 정도의 전류 제한 저항을 사용합니다.
4. 모터나 릴레이처럼 큰 전류가 필요한 장치는 드라이버를 사용합니다.
5. 배선을 변경하기 전에 전원을 끕니다.
6. 연결할 때 핀 번호와 공유 GND를 확인합니다.
7. 보드의 가장자리를 잡고 GPIO 핀이나 커넥터에 힘을 가하지 않습니다.
8. microSD에 기록하는 중에는 전원을 제거하지 않습니다.
9. 시스템을 정상적으로 종료한 후 전원을 분리합니다.

![GPIO 안전 수칙]
<img width="1259" height="709" alt="image" src="https://github.com/user-attachments/assets/0640b842-b24f-4617-9832-415c25f6393b" />


---

## 10. Raspberry Pi 시스템 정보 확인

터미널에서 다음 명령어를 사용하여 Raspberry Pi의 기본적인 시스템 정보를 확인할 수 있습니다.

### 장치 이름과 IP 주소

```bash
hostname
hostname -I
```

`hostname`은 장치 이름을 확인하고, `hostname -I`는 IP 주소를 확인하는 데 사용합니다.

### 운영체제와 커널

```bash
cat /etc/os-release
uname -a
```

운영체제 정보와 커널 정보를 확인할 수 있습니다.

### CPU, 메모리, 저장공간

```bash
lscpu
free -h
df -h
```

CPU 정보와 메모리, 저장공간을 확인할 수 있습니다.

### 날짜와 시간

```bash
timedatectl status
```

현재 날짜와 시간 및 시간대 설정을 확인할 수 있습니다.

### Python 버전

```bash
python3 --version
```

현재 설치된 Python 버전을 확인할 수 있습니다.

### 확인해야 할 내용

* IP 주소가 정상적으로 표시되는지 확인
* 메모리와 저장공간 확인
* 운영체제 버전 확인
* 커널 버전 확인
* Python 버전 확인

---

## 11. 첫 번째 Python 프로그램

Raspberry Pi의 Python 실행 환경을 확인하기 위해 `hello.py` 프로그램을 실행합니다.

```python
from datetime import datetime
import platform
import socket

print("Hello, Raspberry Pi!")
print("Host:", socket.gethostname())
print("Python:", platform.python_version())
print("Time:", datetime.now())
```

프로그램은 다음과 같이 실행합니다.

```bash
python3 hello.py
```

예상 결과는 다음과 같습니다.

```text
Hello, Raspberry Pi!
Host: raspberrypi
Python: 3.x.x
Time: 2026-...
```

### 확인할 내용

* 파일 저장 위치와 실행 위치가 같은지 확인
* 호스트 이름이 올바른지 확인
* Python 버전이 올바른지 확인
* 현재 시간이 올바르게 출력되는지 확인
* 오류가 발생하면 오류 메시지를 삭제하지 않고 원인을 확인

---

## 12. Raspberry Pi 업데이트 및 설정

수업 전에 Raspberry Pi의 패키지와 설정을 준비할 수 있습니다.

### 패키지 목록 갱신 및 업그레이드

```bash
sudo apt update
sudo apt upgrade
```

### Raspberry Pi 설정

```bash
sudo raspi-config
```

### 재부팅

```bash
sudo reboot
```

업데이트를 진행하는 동안에는 전원과 네트워크를 유지해야 합니다.

또한 I2C, SPI, SSH 등 필요한 인터페이스만 활성화합니다.

---

## 13. Raspberry Pi 안전한 종료

Raspberry Pi의 전원 케이블을 바로 뽑으면 파일 시스템이나 데이터가 손상될 수 있습니다.

따라서 반드시 종료 명령을 사용한 후 전원을 분리해야 합니다.

```bash
sudo shutdown -h now
```

또는

```bash
sudo poweroff
```

시스템이 종료되고 활동 LED가 멈춘 것을 확인한 후 전원을 분리합니다.

---

## 14. 1주차 학습 정리

이번 주에는 임베디드 시스템의 개념과 Raspberry Pi 4의 기본적인 사용 방법을 학습했습니다.

임베디드 시스템은 제품 내부에서 특정 기능을 수행하는 컴퓨터 시스템이며, 입력, 처리, 출력 과정과 함께 실시간성, 신뢰성, 안전성 등의 요구사항을 고려해야 합니다.

Raspberry Pi는 Linux와 Python을 사용할 수 있고 GPIO를 통해 다양한 하드웨어를 연결할 수 있기 때문에 임베디드 시스템을 학습하는 데 적합합니다.

또한 Raspberry Pi의 하드웨어 구성과 Raspberry Pi OS 설치 방법, 초기 설정, GPIO 안전 수칙, 시스템 정보 확인 방법, Python 실행 방법 및 안전한 종료 방법을 확인했습니다.

### 1주차 실습 성공 기준

* Raspberry Pi가 정상적으로 부팅되고 사용자 계정으로 로그인된다.
* 네트워크, 시간, 메모리, 저장공간, OS 버전을 확인한다.
* Python 프로그램이 정상적으로 실행된다.
* `shutdown` 명령을 사용하여 안전하게 전원을 종료한다.

---

## 15. 다음 주 학습 내용

다음 주에는 Raspberry Pi의 실행 환경과 PC의 개발 환경을 연결하는 방법을 학습합니다.

### 준비 사항

* Raspberry Pi OS 설치
* IP 주소 확인
* 계정 확인
* Wi-Fi 설정
* SSH 활성화

### 2주차 학습 내용

* Linux
* SSH
* VNC
* VS Code Remote-SSH
* GitHub

이를 통해 Raspberry Pi를 원격으로 접속하고 개발하는 환경을 구성할 예정입니다.
