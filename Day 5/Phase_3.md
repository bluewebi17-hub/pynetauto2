# Phase 3: 복잡한 프롬프트 및 타이밍 처리 (Advanced Interactions)

Phase 3에서는 단순한 명령어가 아닌, 장치가 추가 입력을 요구하거나 실행 시간이 오래 걸리는 작업을 제어하는 방법을 학습합니다. 예를 들어, 파일을 삭제할 때 "Are you sure? [confirm]" 같은 질문에 응답하거나, 대량의 출력을 처리할 때 타임아웃을 방지하는 기술을 다룹니다.

## 1. GNS3 실습 환경 및 사전 준비

이전 Phase의 토폴로지를 그대로 사용합니다. Phase 3의 목표는 R1 라우터에서 복잡한 상호작용이 필요한 명령어를 실행하고 제어하는 것입니다.

- **토폴로지**: [Phase 1의 GNS3 토폴로지 그림] 참고 (Cloud + Cisco IOSv Router)
- **실습 대상**: Phase 1에서 설정한 R1 라우터

## 2. 핵심 메서드 및 옵션 학습

Phase 3에서 다룰 핵심 Netmiko 기능은 다음과 같습니다.

| 기능 | 설명 |
|---|---|
| `expect_string` | `send_command()`에서 사용하며, 특정 문자열이 나올 때까지 기다립니다. 대화형 프롬프트 처리에 필수적입니다. |
| `delay_factor` | 모든 작업의 대기 시간을 조절합니다. 느린 장비나 과부하 상태의 장비를 처리할 때 유용합니다. |
| `max_loops` | 대량의 출력을 읽을 때 최대 반복 횟수를 조절합니다. |
| `read_until_prompt()` | 특정 문자열이 나올 때까지 버퍼를 읽습니다. |

## 3. 단계별 실습 예제

### 예제 3.1: Expect 기능 활용하기 (`expect_string`)

장치가 추가 입력을 요구하는 상황을 처리해 봅니다. 예를 들어, 라우터에서 임시 파일을 삭제할 때 확인 메시지를 처리하는 시나리오입니다. (실습을 위해 임시 파일을 먼저 생성합니다.)

**사전 작업: R1에서 임시 파일 생성**

```ios
R1# copy running-config flash:test_file.txt
Destination filename [test_file.txt]? (엔터)
```

**파이썬 스크립트 작성 및 실행**

```python
from netmiko import ConnectHandler
import time

# 장치 정보 (enable 비밀번호 필수)
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

with ConnectHandler(**cisco_router) as net_connect:
    # 1. Enable 모드 진입
    net_connect.enable()
    print("Enable 모드 진입 완료.")

    # 2. 파일 삭제 명령어 실행 (확인 메시지가 나올 것으로 예상)
    command = "delete flash:test_file.txt"
    print(f"'{command}' 명령어 실행 중...")
    
    # 3. expect_string을 사용하여 'confirm' 문자열을 기다림
    # 'test_file.txt]?' 와 같은 패턴을 기다립니다.
    output = net_connect.send_command(
        command,
        expect_string=r"test_file.txt\]\?"  # 대괄호는 이스케이프 처리
    )
    print(f"장치 응답: {output}")

    # 4. 확인 메시지에 대해 엔터(빈 문자열)를 전송
    # 또는 'y'를 보낼 수도 있습니다. (장치에 따라 다름)
    print("엔터 키 전송 (확인)")
    output += net_connect.send_command("\n", expect_string=r"#")
    
    # 5. 최종 결과 출력
    print("-" * 50)
    print("최종 실행 결과:")
    print("-" * 50)
    print(output)
    print("-" * 50)

print("작업이 완료되었습니다.")
```

**학습 포인트:**
- `expect_string`은 정규 표현식을 지원하므로 특수 문자(예: `[`, `]`)는 이스케이프(`\`) 처리해야 합니다.
- 대화형 프롬프트는 단계별로 진행되며, 각 단계마다 적절한 응답을 보내야 합니다.

### 예제 3.2: 타이밍 및 루프 최적화 (`delay_factor`, `max_loops`)

느린 장비나 대량의 출력이 발생하는 상황을 시뮬레이션해 봅니다. 예를 들어, 아주 긴 설정을 조회할 때 타임아웃이 발생하는 경우를 처리합니다.

```python
from netmiko import ConnectHandler
import time

# 장치 정보 (위 예제와 동일)
cisco_router = {
    'device_type': 'cisco_ios',
    'host': '192.168.122.10',
    'username': 'admin',
    'password': 'cisco123',
    'secret': 'cisco123',
}

with ConnectHandler(**cisco_router) as net_connect:
    # 1. Enable 모드 진입
    net_connect.enable()
    
    # 2. 대량의 출력이 예상되는 명령어 실행
    command = "show running-config"
    print(f"'{command}' 명령어 실행 중 (시간이 걸릴 수 있습니다)...")
    
    start_time = time.time()
    
    # 3. delay_factor와 max_loops를 조절하여 타임아웃 방지
    # delay_factor=2: 기본 대기 시간을 2배로 늘림
    # max_loops=500: 대량 출력을 읽기 위한 루프 횟수를 500회로 늘림
    output = net_connect.send_command(
        command,
        delay_factor=2,
        max_loops=500
    )
    
    end_time = time.time()
    
    # 4. 결과 출력 (앞부분 일부만)
    print("-" * 50)
    print(f"실행 시간: {end_time - start_time:.2f}초")
    print(f"출력 결과 (앞 5줄):")
    print("-" * 50)
    print("\n".join(output.splitlines()[:5]))
    print("-" * 50)

print("작업이 완료되었습니다.")
```

**학습 포인트:**
- `delay_factor`는 모든 내부 대기 시간을 전역적으로 늘려주므로, 전반적으로 느린 장비에 효과적입니다.
- `max_loops`는 대량의 출력을 읽어들일 때 유용하며, 너무 작게 설정하면 출력이 잘릴 수 있습니다.
- 이 옵션들을 과도하게 설정하면 전체 스크립트 실행 시간이 불필요하게 늘어날 수 있으므로 주의해야 합니다.

## 4. 핵심 학습 포인트

- **대화형 프롬프트 처리 이해**: 장치가 추가 입력을 요구하는 상황을 인식하고, `expect_string`을 사용하여 이를 자동화하는 방법을 익힙니다.
- **타이밍 및 리소스 제어**: 느린 장비나 대량 출력 상황에서 타임아웃을 방지하고 안정적으로 데이터를 수집하기 위해 `delay_factor`와 `max_loops`를 활용하는 방법을 배웁니다.
- **안정성 향상**: Phase 3의 기술을 통해 단순한 명령어 실행을 넘어, 복잡하고 시간이 오래 걸리는 작업까지 안정적으로 자동화할 수 있습니다.