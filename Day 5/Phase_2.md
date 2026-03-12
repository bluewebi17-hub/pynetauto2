# Phase 2: 설정 관리 (Configuration Management)

Phase 2에서는 단순히 정보를 조회하는 것을 넘어, 장치의 설정을 변경하는 방법을 학습합니다. 한 번에 여러 명령어를 일괄 적용하거나, 외부 텍스트 파일에 저장된 설정을 장치에 밀어넣는 등 실무에서 가장 많이 사용되는 핵심 기술을 다룹니다.

## 1. GNS3 실습 환경 및 사전 준비

Phase 1에서 구성한 토폴로지를 그대로 사용합니다. Phase 2의 목표는 우리가 작성한 파이썬 스크립트를 통해 R1 라우터의 인터페이스 및 라우팅 설정을 변경하는 것입니다.

- **토폴로지**: [Phase 1의 GNS3 토폴로지 그림] 참고 (Cloud + Cisco IOSv Router)
- **실습 대상**: Phase 1에서 설정한 R1 라우터

## 2. 핵심 메서드 학습

Phase 2에서 다룰 핵심 Netmiko 메서드는 다음과 같습니다.

| 메서드 | 설명 |
|---|---|
| `send_config_set()` | 리스트(List) 형태의 복수 명령어를 한 번에 장치에 적용합니다. 내부적으로 설정 모드로 진입 및 종료를 자동 처리합니다. |
| `send_config_from_file()` | 외부 텍스트 파일(`*.txt`)에 저장된 명령어를 읽어와 장치에 적용합니다. |
| `check_config_mode()` | 현재 장치가 설정 모드(config)에 있는지 확인합니다. |
| `config_mode()` / `exit_config_mode()` | 수동으로 설정 모드로 진입하거나 종료합니다. |

## 3. 단계별 실습 예제

### 예제 2.1: 복수 명령어로 인터페이스 설정하기 (`send_config_set`)

`send_config_set()`은 파이썬 리스트에 저장된 명령어 시퀀스를 순서대로 실행합니다. 주로 인터페이스 설명(Description), IP 설정 등 여러 줄의 변경이 필요할 때 사용합니다.

```python
from netmiko import ConnectHandler

# 장치 정보 (Phase 1과 동일, enable 비밀번호 필수)
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

# 적용할 설정 명령어 리스트 정의
# Gig0/1 인터페이스를 활성화하고 설명을 추가하는 설정
config_commands = [
    'interface GigabitEthernet0/1',
    'description Configured by Netmiko Script',
    'ip address 10.1.1.1 255.255.255.0',
    'no shutdown',
]

with ConnectHandler(**cisco_router) as net_connect:
    # 1. Enable 모드 진입 (설정 변경을 위해 필수)
    net_connect.enable()
    
    print("설정을 적용하는 중...")
    # 2. send_config_set()을 통한 일괄 설정 적용
    output = net_connect.send_config_set(config_commands)
    
    # 3. 결과 출력 및 확인
    print("-" * 50)
    print("설정 적용 결과:")
    print("-" * 50)
    print(output)
    print("-" * 50)
    
    # 설정이 제대로 적용되었는지 'show' 명령어로 확인
    verification = net_connect.send_command("show run int Gi0/1")
    print("\n설정 확인:")
    print("-" * 30)
    print(verification)
    print("-" * 30)

print("작업이 완료되었습니다.")
```

**학습 포인트:**
- `send_config_set()`은 자동으로 `configure terminal` 명령어를 실행하여 설정 모드로 진입하고, 모든 명령어가 실행된 후 `end`를 실행하여 일반 모드로 돌아옵니다.
- 반드시 `.enable()`을 먼저 호출하여 권한을 상승시켜야 설정 모드 진입이 가능합니다.

### 예제 2.2: 외부 설정 파일 활용하기 (`send_config_from_file`)

실무에서는 복잡한 설정을 미리 텍스트 파일로 만들어두고, 이를 장치에 적용하는 경우가 많습니다. `send_config_from_file()`은 이 과정을 자동화해 줍니다.

**단계 1: 설정 파일 생성**

실습 스크립트와 같은 폴더에 `ospf_config.txt`라는 이름의 파일을 만들고 다음 내용을 입력합니다. (라우터 ID는 학습자 환경에 맞게 조정하세요.)

```ios
! OSPF Routing Config
router ospf 1
 router-id 1.1.1.1
 network 10.1.1.0 0.0.0.255 area 0
 network 192.168.122.0 0.0.0.255 area 0
```

**단계 2: 파이썬 스크립트 작성 및 실행**

```python
from netmiko import ConnectHandler

# 장치 정보 (위 예제와 동일)
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

# 설정 파일 경로 정의
config_file = 'ospf_config.txt'

with ConnectHandler(**cisco_router) as net_connect:
    # 1. Enable 모드 진입
    net_connect.enable()
    
    print(f"'{config_file}' 파일로부터 설정을 적용하는 중...")
    # 2. send_config_from_file()을 통한 설정 파일 적용
    # 내부적으로 파일을 열어 읽은 후 설정을 진행합니다.
    output = net_connect.send_config_from_file(config_file)
    
    # 3. 결과 출력
    print("-" * 50)
    print("설정 적용 결과:")
    print("-" * 50)
    print(output)
    print("-" * 50)

print("작업이 완료되었습니다.")
```

**학습 포인트:**
- 스크립트 코드 내에 긴 설정을 포함할 필요 없이 외부 파일로 분리하여 관리할 수 있어 코드가 깔끔해지고 재사용성이 높아집니다.
- 파일 경로가 정확해야 하며, 파일 내부의 명령어는 장치 CLI에서 실행 가능한 형태여야 합니다.

## 4. 핵심 학습 

- **자동 모드 전환 이해**: `send_config_set()`과 `send_config_from_file()`이 내부적으로 설정 모드로 진입 및 종료를 자동 처리하여 사용자의 수고를 덜어준다는 것을 이해합니다.
- **복수 명령어 처리 (List)**: 파이썬 리스트를 활용하여 명령어 집합을 효율적으로 관리하고 적용하는 방법을 익힙니다.
- **외부 파일 연동**: 설정 내용을 파일로 분리하여 관리하는 실무적인 접근 방식을 경험합니다.