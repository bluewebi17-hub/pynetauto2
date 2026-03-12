# Phase 7: 로깅 및 디버깅 (Troubleshooting)

Netmiko 교육 과정의 마지막 단계인 Phase 7에 오신 것을 환영합니다! 이제 수백 대의 장비를 병렬로 제어할 수 있는 성능을 갖추었지만, 대규모 자동화에서는 반드시 예기치 않은 문제가 발생합니다. 특정 장비의 프롬프트가 다르거나, 명령어가 중간에 잘리거나, 예기치 않은 경고 메시지가 나타나는 등 수많은 변수가 있습니다. Phase 7에서는 이러한 문제를 빠르고 정확하게 진단하고 해결하기 위한 로깅 및 디버깅 기법을 마스터합니다.

## 1. GNS3 실습 환경 구성 (Debugging Scenario)

문제를 디버깅하는 시나리오를 만들기 위해, Phase 6에서 사용한 multi-device 토폴로지를 그대로 활용합니다.

- **토폴로지**: [Phase 6의 GNS3 토폴로지 그림] 참고 (Cloud + R1, R2, R3)
- **실습 대상**: Phase 6에서 설정한 R1, R2, R3 라우터
- **시나리오**: R1 라우터에 `test_script.txt`라는 긴 설정 파일을 전송하는 과정에서 알 수 없는 이유로 전송이 실패하는 상황을 가정합니다. 우리는 이 문제를 디버깅을 통해 해결해 볼 것입니다.

## 2. 핵심 개념 및 메서드 학습

Phase 7에서 다룰 핵심 Netmiko 디버깅 기능은 다음과 같습니다.

| 기능 | 설명 | 주요 사용처 |
|---|---|---|
| `session_log` | `ConnectHandler` 생성 시 사용하는 매개변수입니다. 장치와 주고받은 모든 원시(raw) CLI 데이터를 텍스트 파일로 기록합니다. | 가장 강력한 디버깅 도구. 프롬프트 매칭 실패, 명령어 잘림 등 CLI 수준의 문제를 진단할 때 사용합니다. |
| Python Logging | 파이썬의 표준 `logging` 모듈을 활용합니다. Netmiko의 내부 동작 상태(연결 수립, 명령어 전송 등)를 단계별로 기록합니다. | 스크립트의 전반적인 실행 흐름 파악, 예외 발생 지점 확인, 운영 레벨의 로그 관리에 유용합니다. |
| `fast_cli` | (Phase 3 내용 재강조) 대량 출력 처리 시 성능을 위해 사용하지만, 디버깅 시에는 문제를 가릴 수 있으므로 주의해야 합니다. | 디버깅 시에는 잠시 비활성화하는 것이 좋습니다. |

## 3. 단계별 실습 예제

### 예제 7.1: 세션 로깅을 이용한 프롬프트 매칭 오류 진단 (`session_log`)

Netmiko가 특정 장비의 프롬프트에 매칭하지 못해 타임아웃이 발생하는 경우를 디버깅해 봅니다. (R1 라우터의 호스트네임을 수동으로 `R1(config)#`로 변경하여 오류 상황을 만듭니다.)

**사전 작업: R1에서 호스트네임 수동 변경**

```ios
R1# configure terminal
R1(config)# hostname R1_DEBUG
R1_DEBUG(config)# end
R1_DEBUG#
```

**파이썬 디버깅 스크립트 작성 및 실행**

```python
from netmiko import ConnectHandler
import time

# 장치 정보
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

# 디버깅을 위한 세션 로그 파일 정의
session_log_file = 'r1_session.log'

try:
    print(f"Connecting to R1 and enabling session logging to '{session_log_file}'...")
    # session_log 매개변수에 파일 이름을 전달
    with ConnectHandler(**cisco_router, session_log=session_log_file) as net_connect:
        net_connect.enable()
        print("Enable mode entered.")
        
        # 'show ip int brief' 실행 (여기서 오류가 발생할 것으로 예상)
        command = "show ip interface brief"
        print(f"Executing command: '{command}'...")
        output = net_connect.send_command(command)
        print("Command output:")
        print(output)

except Exception as e:
    print("-" * 50)
    print(f"An error occurred: {str(e)}")
    print("-" * 50)
    print(f"Debugging finished. Please check the session log file '{session_log_file}' for details.")
```

**학습 포인트:**
- `ConnectHandler` 생성 시 `session_log` 매개변수를 추가하는 것만으로 모든 CLI 상호작용이 파일로 기록됩니다.
- 오류 발생 후 생성된 `r1_session.log` 파일을 열어보면, Netmiko가 명령어를 전송한 후 어떤 프롬프트를 기다렸는지, 그리고 실제 장치로부터 어떤 프롬프트를 받았는지 확인할 수 있습니다.
- **문제 해결**: 세션 로그를 통해 Netmiko가 기본 라우터 프롬프트(예: `R1#`)를 기다렸지만, 실제로는 `R1_DEBUG#`를 받았음을 확인할 수 있습니다. 이를 해결하기 위해 `send_command()` 호출 시 `expect_string=r"R1_DEBUG#"`를 사용하여 해결할 수 있습니다.

### 예제 7.2: Python Logging을 이용한 스크립트 흐름 및 내부 동작 확인

파이썬의 표준 `logging` 모듈을 사용하여 Netmiko의 내부 동작을 더 깊이 있게 들여다봅니다. 여기서는 Netmiko의 로그 레벨을 `DEBUG`로 설정하여 모든 세부 사항을 포착합니다.

```python
import logging
from netmiko import ConnectHandler
from datetime import datetime

# 1. Python Logging 설정
# 로그 형식을 시간, 레벨, 메시지로 정의
log_format = '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
# 디버그 로그 파일 이름을 타임스탬프와 함께 정의
debug_log_file = f"netmiko_debug_{datetime.now().strftime('%Y%m%d_%H%M%S')}.log"

# root logger 설정
logging.basicConfig(filename=debug_log_file, level=logging.DEBUG, format=log_format)

# 2. 장치 정보 (이전과 동일)
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
}

try:
    # 3. Netmiko 실행 (이전 예제와 동일)
    print(f"Connecting to R1 and enabling Python logging to '{debug_log_file}'...")
    with ConnectHandler(**cisco_router) as net_connect:
        # 이 단계에서 Netmiko는 SSH 연결 수립, 배너 수집 등의 로그를 남깁니다.
        net_connect.enable()
        # 이 단계에서 Enable 모드 진입 로그를 남깁니다.
        output = net_connect.send_command("show ip route")
        print("Command output (first 5 lines):")
        print("\n".join(output.splitlines()[:5]))

except Exception as e:
    print(f"An error occurred: {str(e)}")
finally:
    print("-" * 50)
    print(f"Netmiko debugging finished. Check '{debug_log_file}' for internal details.")
```

**학습 포인트:**
- `logging.basicConfig(level=logging.DEBUG)` 설정을 통해 Netmiko가 생성하는 모든 디버그 메시지를 포착할 수 있습니다.
- 생성된 `netmiko_debug_*.log` 파일을 확인하면, SSH 연결 수립 과정(KEX, Authentication), 프롬프트 검색, 명령어 전송 및 결과 수신 등 Netmiko가 내부적으로 어떤 작업을 수행하는지 타임스탬프와 함께 상세히 확인할 수 있습니다.
- 이는 `session_log`가 제공하는 CLI 수준의 정보보다 더 상위 레벨의 실행 흐름을 파악하는 데 유용합니다.

## 4. 핵심 학습 포인트 

- **디버깅 마인드셋**: 대규모 자동화에서 문제는 반드시 발생하므로, 로깅은 마지막 수단이 아니라 첫 번째 도구여야 합니다.
- **세션 로그 vs. 파이썬 로그**: CLI 수준의 프롬프트 매칭이나 명령어 전송 문제를 진단할 때는 `session_log`를 사용하고, 스크립트의 실행 흐름이나 예외 발생 지점을 파악할 때는 파이썬 `logging`을 사용합니다.
- **실무 활용**: 실제 운영 환경에서는 평소에는 `INFO` 레벨로 로그를 남기다가, 문제가 발생하면 `DEBUG` 레벨로 전환하여 상세 정보를 포착하는 패턴을 익힙니다.