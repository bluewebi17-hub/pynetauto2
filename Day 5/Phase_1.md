# Phase 1: 기본 접속 및 세션 제어 (Foundations)

## 1. GNS3 실습 환경 구성 (Lab Topology)

파이썬 스크립트를 실행하는 PC(호스트)와 GNS3 내부의 가상 라우터를 연결하는 것이 핵심입니다.

### 토폴로지 구성

- **Cloud (NAT/Bridge)**: 로컬 PC의 파이썬 인터프리터가 GNS3 내부로 접속할 수 있는 게이트웨이 역할을 합니다. 로컬 PC와 GNS3 가상 네트워크 간의 통신을 가능하게 합니다.
- **Cisco IOSv Router (R1)**: 실습 대상 장비입니다.
- **연결**: Cloud의 적절한 인터페이스(보통 NAT 모드)와 R1의 관리용 인터페이스(예: GigabitEthernet0/0)를 연결합니다. 이 연결을 통해 관리 IP 대역(예: 192.168.122.0/24)이 형성됩니다.

### R1 기본 설정 (SSH 활성화)

라우터에서 파이썬 접속을 허용하기 위해 최소한의 설정을 입력해야 합니다.

```ios
! 기본 호스트네임 및 도메인 설정 (SSH 키 생성을 위해 필요)
conf t
hostname R1
ip domain-name lab.local

! SSH 통신을 위한 RSA 키 생성 (2048 비트 이상 권장)
crypto key generate rsa
(키 사이즈 입력 프롬프트에서 2048 입력)

! 접속 계정 생성 및 권한 부여
username admin privilege 15 secret cisco123

! VTY 라인 설정 (SSH 전용)
line vty 0 4
 login local
 transport input ssh
exit

! 관리 인터페이스 IP 설정 (클라우드 대역에 맞춰 설정)
interface GigabitEthernet0/0
 ip address dhcp   ! 또는 static IP (예: 192.168.122.10 255.255.255.0)
 no shutdown
end

! 설정 저장
write memory
```

## 2. 파이썬 환경 설정

실습의 독립성을 위해 가상환경 사용을 권장합니다.

```bash
# 터미널 또는 명령 프롬프트에서 진행
# 1. 가상환경 생성
python -m venv venv

# 2. 가상환경 활성화
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 3. Netmiko 라이브러리 설치
pip install netmiko
```

## 3. 단계별 실습 예제

이제 파이썬 스크립트를 작성하여 R1에 접속해 보겠습니다. 아래의 Netmiko 연결 워크플로우를 참고하여 각 단계가 어떻게 진행되는지 이해해 보세요.

### 예제 1.1: 장치 연결 및 프롬프트 확인

가장 먼저 장비와 SSH 세션을 맺고 현재 어떤 상태(프롬프트)인지 확인합니다.

```python
from netmiko import ConnectHandler

# 1. 장치 정보 정의 (GNS3 R1 설정 정보)
cisco_router = {
    'device_type': 'cisco_ios',  # 장비 유형
    'host': '192.168.122.10',   # GNS3 R1의 IP 주소 (실제 IP로 변경 필요)
    'username': 'admin',         # 사용자 이름
    'password': 'cisco123',      # 비밀번호
}

# 2. 세션 수립 (with 문을 사용하여 자동 세션 종료 보장)
print("R1에 연결 중...")
with ConnectHandler(**cisco_router) as net_connect:
    # 3. 현재 프롬프트 확인 (예: R1>)
    current_prompt = net_connect.find_prompt()
    print(f"현재 장치 프롬프트: {current_prompt}")

print("연결이 안전하게 종료되었습니다.")
```

### 예제 1.2: Show 명령어 실행 및 데이터 수집

`send_command()` 메서드를 사용하여 장비의 정보를 가져옵니다.

```python
from netmiko import ConnectHandler

# 장치 정보 (위 예제와 동일)
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
}

with ConnectHandler(**cisco_router) as net_connect:
    print("정보를 조회하는 중...")
    # 'show ip interface brief' 명령어 실행
    command = "show ip interface brief"
    output = net_connect.send_command(command)
    
    print("-" * 50)
    print(f"[{command}] 실행 결과:")
    print("-" * 50)
    print(output)  # 실행 결과 출력
    print("-" * 50)
```

### 예제 1.3: Enable 모드 진입 (권한 상승)

일반 유저 모드(`>`)에서 관리자 모드(`#`)로 전환하는 과정을 자동화합니다.

```python
from netmiko import ConnectHandler

# 장치 정보에 'secret' (enable 비밀번호) 추가
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',  # enable 비밀번호 추가
}

with ConnectHandler(**cisco_router) as net_connect:
    # 1. 진입 전 프롬프트 확인
    print(f"Enable 모드 진입 전: {net_connect.find_prompt()}")
    
    # 2. Enable 모드 진입
    net_connect.enable()
    
    # 3. 진입 후 프롬프트 확인
    print(f"Enable 모드 진입 후: {net_connect.find_prompt()}")
    
    # 관리자 권한이 필요한 명령어 실행
    print("hostname 정보 조회 중...")
    running_config = net_connect.send_command("show running-config | include hostname")
    print("-" * 30)
    print(running_config)
    print("-" * 30)
```

## 학습 포인트 

- **Dictionary 활용**: 장치 정보를 딕셔너리로 관리하고 `**` 언패킹을 통해 `ConnectHandler`에 효율적으로 전달하는 파이썬의 관용적 표현을 익힙니다.
- **Context Manager (with 문)**: `with` 문을 사용하여 작업 완료 후, 혹은 예외 발생 시에도 SSH 세션이 안전하게 자동 종료되도록 유도합니다. 이는 네트워크 장비의 리소스 관리에 필수적입니다.
- **메서드 이해**: `find_prompt()`로 세션 상태를 확인하고, `send_command()`로 데이터를 요청하며, `.enable()`로 권한을 상승시키는 기본적인 상호작용 흐름을 이해합니다.