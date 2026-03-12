# Phase 6: 병렬 처리 및 성능 최적화 (Scaling)

이제 수백 대의 장비를 관리할 때 Netmiko를 어떻게 확장하여 성능을 극대화할 수 있는지 배울 시간입니다. 이전 Phase들에서는 한 번에 한 장비만 다루는 스크립트를 작성했지만, 실제 운영 환경에서는 병렬 처리 기술을 활용하여 전체 실행 시간을 획기적으로 단축시켜야 합니다. 이 Phase에서는 파이썬의 `threading` 라이브러리를 사용하여 여러 장비에 동시 접속하는 방법을 마스터합니다.

## 1. GNS3 실습 환경 구성 (Multiple Devices Topology)

대규모 자동화를 시뮬레이션하기 위해, 이전 토폴로지에 라우터를 추가하여 R1, R2, R3 세 대의 라우터가 모두 관리 네트워크에 연결되도록 구성합니다.

**토폴로지 구성:**

- **Management PC (Host)**: 파이썬 스크립트 실행.
- **GNS3 Cloud**: PC와 GNS3 가상 네트워크를 연결하는 게이트웨이.
- **Routers (R1, R2, R3)**: 실습 대상 장비들. 각 라우터는 Cloud와 연결되는 고유한 관리 IP를 갖습니다 (예: 192.168.122.10, 192.168.122.20, 192.168.122.30).

**사전 설정**: 모든 라우터는 Phase 1에서 다룬 SSH, username/password, enable secret 설정을 완료해야 합니다.

## 2. 핵심 개념: Threading을 이용한 병렬 처리

파이썬의 `threading` 모듈은 단일 프로세스 내에서 여러 개의 스레드를 생성하여 코드를 병렬로 실행할 수 있게 합니다. Netmiko는 SSH 연결 및 명령어 전송과 같은 I/O 바운드(I/O-bound) 작업이 주를 이루기 때문에, 각 장비에 대한 연결을 별도의 스레드에서 처리함으로써 전체 작업 속도를 크게 높일 수 있습니다.

## 3. 단계별 실습 예제

### 예제 6.1: ThreadPoolExecutor를 이용한 동시 접속

`concurrent.futures.ThreadPoolExecutor`는 스레드 풀을 관리하는 가장 현대적이고 세련된 방법입니다. 이 예제에서는 스레드 풀을 생성하여 세 대의 라우터에 동시에 접속하고, 각 장비의 `show version` 결과에서 호스트네임을 추출해 봅니다.

```python
import time
from concurrent.futures import ThreadPoolExecutor
from netmiko import ConnectHandler

# 1. 장치 정보 리스트 정의
# (R1, R2, R3 세 대의 장치 정보를 딕셔너리 형태로 리스트에 담습니다)
devices = [
    {
        'device_type': 'cisco_ios',
        'host': '192.168.122.10',
        'username': 'admin',
        'password': 'cisco123',
        'secret': 'cisco123',
    },
    {
        'device_type': 'cisco_ios',
        'host': '192.168.122.20',
        'username': 'admin',
        'password': 'cisco123',
        'secret': 'cisco123',
    },
    {
        'device_type': 'cisco_ios',
        'host': '192.168.122.30',
        'username': 'admin',
        'password': 'cisco123',
        'secret': 'cisco123',
    }
]

# 2. 개별 장비에 대해 실행할 작업 함수 정의
# (ThreadPoolExecutor는 이 함수를 각 장치에 대해 병렬로 호출합니다)
def manage_device(device_dict):
    """
    단일 장치에 접속하여 hostname을 조회하는 함수
    """
    start_time_device = time.time()
    ip = device_dict['host']
    print(f"Connecting to {ip}...")
    
    with ConnectHandler(**device_dict) as net_connect:
        net_connect.enable()
        # show version에서 hostname만 추출
        output = net_connect.send_command("show version | include uptime")
        hostname = net_connect.find_prompt()[:-1] # 마지막 '>' 제외
    
    end_time_device = time.time()
    execution_time_device = end_time_device - start_time_device
    print(f"[{ip}] Found hostname: {hostname} (in {execution_time_device:.2f}s)")
    return (ip, hostname, execution_time_device)

# 3. 메인 실행 로직
print("Starting concurrent automation on multiple devices...")
start_time_all = time.time()

# 4. ThreadPoolExecutor 생성 (max_workers는 동시 스레드 수)
# max_workers=3으로 설정하여 3대의 라우터에 동시 접속
with ThreadPoolExecutor(max_workers=3) as executor:
    # 5. executor.map()을 사용하여 devices 리스트의 각 항목에 manage_device 함수를 적용
    # 이 과정에서 각 장치당 하나의 스레드가 생성되어 동시 실행됨
    results = executor.map(manage_device, devices)

end_time_all = time.time()
total_execution_time = end_time_all - start_time_all

print("-" * 50)
print(f"Total execution time for all devices: {total_execution_time:.2f}s")
print("-" * 50)
print("Results summary:")
# map은 results를 제너레이터 형태로 반환하므로 반복하여 결과 출력
for ip, hostname, exec_time in results:
    print(f"[{ip}] Hostname: {hostname}, Execution Time: {exec_time:.2f}s")
print("-" * 50)
```

**학습 포인트:**

- **병렬성의 시각화**: 각 장비에 대한 `Connecting to...` 메시지가 거의 동시에 출력되고, 전체 실행 시간이 단일 장비 실행 시간과 유사하게 단축됨을 확인합니다.
- **ThreadPoolExecutor**: 스레드 풀을 생성하고 각 스레드에 작업을 할당하는 복잡한 과정을 `executor.map()`을 통해 단 몇 줄의 코드로 구현할 수 있습니다.
- **I/O 바운드 작업에 최적화**: Netmiko와 같은 네트워크 자동화는 SSH 연결을 기다리는 시간이 많기 때문에, 스레딩을 통해 CPU 자원을 낭비하지 않고 여러 연결을 동시에 처리할 수 있습니다.

### 예제 6.2: 대규모 접속을 위한 예외 처리 및 로깅 패턴

성능을 높이는 것만큼 중요한 것은 대규모 접속 시 발생할 수 있는 오류를 견고하게 처리하는 것입니다. 수백 대의 장비 중 한 대라도 접속에 실패하면 전체 스크립트가 중단되지 않도록 각 스레드 내에서 예외 처리를 구현하고, 실패한 장비는 로깅하여 사후 조치를 취할 수 있게 해야 합니다.

```python
import time
import logging
from concurrent.futures import ThreadPoolExecutor
from netmiko import ConnectHandler, NetmikoTimeoutException, AuthenticationException

# 1. 로깅 설정 (failed_devices.log 파일에 실패한 장비 IP 기록)
logging.basicConfig(filename='failed_devices.log', level=logging.ERROR, 
                    format='%(asctime)s - %(levelname)s - %(message)s')

# 2. 장치 정보 리스트 (오류를 테스트하기 위해 잘못된 IP 포함)
devices = [
    # 정상 장치
    {
        'device_type': 'cisco_ios',
        'host': '192.168.122.10',
        'username': 'admin',
        'password': 'cisco123',
    },
    # 연결 타임아웃 오류 유도
    {
        'device_type': 'cisco_ios',
        'host': '192.168.122.99', # 존재하지 않는 IP
        'username': 'admin',
        'password': 'cisco123',
    },
    # 인증 오류 유도
    {
        'device_type': 'cisco_ios',
        'host': '192.168.122.20',
        'username': 'admin',
        'password': 'wrong_password', # 잘못된 비밀번호
    }
]

# 3. 개별 장비 관리 함수에 예외 처리 추가
def manage_device_robust(device_dict):
    """
    단일 장치 관리 및 예외 처리
    """
    ip = device_dict['host']
    print(f"Connecting to {ip}...")
    
    try:
        # Netmiko 연결 및 작업 수행
        with ConnectHandler(**device_dict) as net_connect:
            net_connect.enable()
            output = net_connect.send_command("show run | include hostname")
            return (ip, output.strip(), None) # 성공 시 결과 반환
            
    # 4. 특정 Netmiko 예외 처리
    except NetmikoTimeoutException:
        error_msg = f"Connection Timeout"
        logging.error(f"[{ip}] {error_msg}")
        return (ip, None, error_msg) # 실패 시 오류 메시지 반환
    except AuthenticationException:
        error_msg = f"Authentication Failed"
        logging.error(f"[{ip}] {error_msg}")
        return (ip, None, error_msg) # 실패 시 오류 메시지 반환
    except Exception as e:
        error_msg = f"Unknown Error: {str(e)}"
        logging.error(f"[{ip}] {error_msg}")
        return (ip, None, error_msg) # 알 수 없는 오류도 처리

# 5. 메인 실행 로직
print("Starting robust concurrent automation on multiple devices...")
start_time_all = time.time()

with ThreadPoolExecutor(max_workers=3) as executor:
    results = executor.map(manage_device_robust, devices)

end_time_all = time.time()
total_execution_time = end_time_all - start_time_all

print("-" * 50)
print(f"Total execution time for all devices: {total_execution_time:.2f}s")
print("-" * 50)
print("Results summary:")
for ip, hostname_info, error in results:
    if error:
        print(f"[{ip}] Failed: {error}")
    else:
        print(f"[{ip}] Success: {hostname_info}")
print("-" * 50)
print(f"Check 'failed_devices.log' for details on failed connections.")
```

**학습 포인트:**

- **견고성 향상**: 개별 스레드 내에서 `try...except` 블록을 사용하여 특정 예외를 포착함으로써 단 하나의 실패가 전체 자동화 스크립트를 중단시키는 것을 방지합니다.
- **로깅의 중요성**: `logging` 모듈을 사용하여 실패한 장비의 IP와 오류 이유를 파일에 기록하여, 사후에 실패 원인을 분석하고 필요한 조치를 취할 수 있게 합니다.
- **Netmiko 예외**: `NetmikoTimeoutException`, `AuthenticationException` 등 Netmiko가 제공하는 특정 예외를 이해하고 활용합니다.