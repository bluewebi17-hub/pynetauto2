# Phase 4: 데이터 파싱 및 정형화 (Data Intelligence)

Phase 4에서는 CLI(Command Line Interface)를 통해 수집한 비정형 텍스트 결과물을 파이썬에서 즉시 활용 가능한 정형 데이터(List, Dictionary)로 변환하는 기술을 학습합니다. 이 과정은 단순한 정보 조회를 넘어, 데이터를 기반으로 한 자동화 판단 로직을 구현하는 데 필수적인 단계입니다.

Netmiko는 원시 텍스트 데이터를 구조화된 데이터로 변환하기 위해 외부 파싱 라이브러리(TextFSM, Genie)와 강력한 통합 기능을 제공합니다.

## 1. 핵심 개념 및 라이브러리 소개

CLI 출력물은 인간이 읽기에는 좋지만, 컴퓨터가 로직을 처리하기에는 부적합합니다. 예를 들어, `show ip interface brief` 결과에서 특정 인터페이스의 IP 주소만 추출하려면 복잡한 문자열 처리(`split`, `strip` 등)가 필요합니다. 파싱 라이브러리는 이를 자동화해 줍니다.

| 라이브러리 | 설명 | Netmiko 옵션 | 주요 대상 |
|---|---|---|---|
| TextFSM | 구글에서 개발한 템플릿 기반의 파싱 엔진입니다. 미리 정의된 템플릿(ntc-templates)을 사용하여 텍스트를 파싱합니다. | `use_textfsm=True` | 다양한 벤더 범용 |
| Genie | 시스코(Cisco)에서 개발한 강력한 테스트 및 자동화 프레임워크의 일부로, 매우 방대하고 정교한 파서(Parser)를 제공합니다. | `use_genie=True` | Cisco 장비 특화 |

**사전 준비: 라이브러리 설치**

실습을 위해 가상환경에서 아래 라이브러리들을 추가로 설치해야 합니다.

```bash
pip install textfsm ntc-templates genie
```

## 2. 단계별 실습 예제

### 예제 4.1: TextFSM을 이용한 인터페이스 정보 구조화 (`use_textfsm=True`)

가장 흔하게 사용되는 `show ip interface brief` 명령어의 결과를 TextFSM을 통해 파이썬 리스트(내부는 딕셔너리) 형태로 변환해 봅니다.

```python
from netmiko import ConnectHandler
import json # 결과를 예쁘게 출력하기 위해 사용

# 장치 정보 (이전 Phase와 동일)
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

with ConnectHandler(**cisco_router) as net_connect:
    net_connect.enable()
    
    command = "show ip interface brief"
    print(f"'{command}' 실행 및 TextFSM 파싱 중...")
    
    # use_textfsm=True 옵션을 추가하여 명령어를 실행
    # 결과는 문자열이 아닌 파이썬 데이터 구조로 반환됨
    parsed_output = net_connect.send_command(command, use_textfsm=True)
    
    print("-" * 50)
    print("파싱된 결과 (Python Data Structure):")
    print("-" * 50)
    # 가독성을 위해 JSON 형식으로 예쁘게 출력
    print(json.dumps(parsed_output, indent=4))
    print("-" * 50)

    # 파이썬 데이터이므로 즉시 로직 처리 가능
    print("\n[실제 활용 예시] 'up' 상태인 인터페이스만 추출:")
    for interface in parsed_output:
        if interface['status'] == 'up' and interface['proto'] == 'up':
            print(f"Interface: {interface['interface']}, IP: {interface['ipaddr']}")

print("\n작업이 완료되었습니다.")
```

**학습 포인트:**
- `use_textfsm=True` 옵션 하나만으로 비정형 텍스트가 의미 있는 데이터 구조(List of Dictionaries)로 변환됩니다.
- 변환된 데이터를 사용하여 `if`문이나 `for`문 같은 파이썬 로직을 직접 적용할 수 있습니다.
- Netmiko는 내부적으로 `ntc-templates` 라이브러리를 검색하여 해당 벤더와 명령어에 맞는 템플릿을 자동으로 매칭합니다.

### 예제 4.2: Genie 파서를 이용한 OSPF 이웃 정보 구조화 (`use_genie=True`)

시스코 장비에 특화된 Genie 파서를 사용하여 좀 더 복잡한 OSPF 이웃 상태 정보를 파싱해 봅니다. (이전 Phase에서 OSPF 설정이 완료되었다고 가정합니다.)

```python
from netmiko import ConnectHandler
import json

# 장치 정보
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

with ConnectHandler(**cisco_router) as net_connect:
    net_connect.enable()
    
    # OSPF 이웃 정보를 확인하는 명령
    command = "show ip ospf neighbor"
    print(f"'{command}' 실행 및 Genie 파싱 중...")
    
    # use_genie=True 옵션을 사용하여 명령어를 실행
    parsed_output = net_connect.send_command(command, use_genie=True)
    
    print("-" * 50)
    print("파싱된 결과 (Genie Data Structure):")
    print("-" * 50)
    # Genie는 보통 중첩된 딕셔너리 구조를 반환합니다.
    print(json.dumps(parsed_output, indent=4))
    print("-" * 50)

    # 특정 OSPF 이웃의 상태를 확인하는 로직
    print("\n[실제 활용 예시] OSPF 이웃 상태 확인:")
    # Genie 결과 구조를 따라 데이터에 접근
    interfaces = parsed_output.get('interfaces', {})
    for intf_name, intf_data in interfaces.items():
        neighbors = intf_data.get('neighbors', {})
        for nbr_id, nbr_data in neighbors.items():
            state = nbr_data.get('state', 'Unknown')
            print(f"Interface: {intf_name}, Neighbor ID: {nbr_id}, State: {state}")
            
            if state != 'FULL/ -': # 정상 상태가 아니라면 경고
                print(f"  WARNING: Neighbor {nbr_id} is NOT in FULL state!")

print("\n작업이 완료되었습니다.")
```

**학습 포인트:**
- Cisco 장비의 경우 `use_genie=True`가 TextFSM보다 더 상세하고 정교한 파싱 결과를 제공하는 경우가 많습니다.
- Genie는 결과를 계층적인 딕셔너리 구조로 반환하는 경향이 있어, 깊은 레벨의 데이터에 접근하는 방법을 익혀야 합니다.

## 3. 핵심 학습 포인트

- **데이터 정형화의 중요성**: 비정형 CLI 텍스트를 파이썬 데이터 구조로 변환하는 것이 왜 자동화 판단 로직 구현에 필수적인지 이해합니다.
- **통합 라이브러리 활용**: Netmiko가 제공하는 `use_textfsm` 및 `use_genie` 옵션을 사용하여 복잡한 파싱 로직을 직접 구현하지 않고도 효율적으로 데이터를 수집하는 방법을 익힙니다.
- **데이터 접근 및 로직 구현**: 변환된 List/Dict 데이터를 사용하여 네트워크 상태 검증, 특정 조건에 따른 장애 알림 등 실질적인 자동화 시나리오를 구상하고 구현하는 능력을 배양합니다.