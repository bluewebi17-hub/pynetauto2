# Netmiko 공식 예제 기반 교육 과정 로드맵

## Phase 1: 기본 접속 및 세션 제어 (Foundations)
가장 기본이 되는 장치 연결 및 간단한 정보 조회를 다룹니다.
* 기본 연결: ConnectHandler를 통한 SSH 세션 수립 및 find_prompt() 확인.
* 명령어 실행: send_command()를 이용한 단순 show 명령어 처리.
* Enable 모드 진입: enable() 메서드를 사용한 권한 상승 및 패스워드 처리.

## Phase 2: 설정 관리 (Configuration Management)
장치의 설정을 변경하고 대량의 설정을 적용하는 방법을 학습합니다.
* 일괄 설정 적용: send_config_set()으로 리스트 형태의 명령어 집합 전송.
* 외부 파일 활용: send_config_from_file()을 사용해 텍스트 파일(.txt)에 저장된 설정을 장치에 적용.
* 설정 모드 제어: check_config_mode()와 config_mode()를 통한 상태 확인 및 전환.

## Phase 3: 복잡한 프롬프트 및 타이밍 처리 (Advanced Interactions)
장치가 추가 입력을 요구하거나 시간이 오래 걸리는 작업을 제어합니다.
* Expect 기능: "Are you sure? [confirm]" 같은 질문에 응답하는 expect_string 활용법.
* 타이밍 최적화: delay_factor와 max_loops를 조절하여 느린 장비나 대량 출력물 처리하기.
* Read-Until 방식: 특정 문자열이 나올 때까지 버퍼를 읽는 로직 구현.

## Phase 4: 데이터 파싱 및 정형화 (Data Intelligence)
CLI의 텍스트 결과물을 파이썬에서 활용 가능한 데이터(Dict/List)로 변환합니다.
* TextFSM 통합: use_textfsm=True 옵션을 사용하여 비형식 출력을 구조화된 데이터로 변환.
* Genie 파서 활용: Cisco 장비에 특화된 use_genie=True 옵션 실습.

## Phase 5: 파일 전송 및 시스템 관리 (File Transfer)
장치로 OS 이미지를 업로드하거나 백업 파일을 가져오는 과정을 자동화합니다.
* SCP/FTP 전송: file_transfer() 메서드를 이용한 로컬-장치 간 파일 복사.
* 해시 체크: 전송된 파일의 무결성을 확인하는 MD5/SHA 체크 자동화.

## Phase 6: 병렬 처리 및 성능 최적화 (Scaling)
수백 대의 장비를 빠르게 관리하기 위한 성능 향상 기법을 다룹니다.
* Threading 실습: concurrent.futures 등을 결합하여 여러 장치에 동시 접속하기.
* 예외 처리 로직: 접속 실패 장비로 인해 전체 스크립트가 멈추지 않도록 하는 에러 핸들링 패턴.

## Phase 7: 로깅 및 디버깅 (Troubleshooting)
문제가 발생했을 때 원인을 파악하기 위한 로깅 기법을 학습합니다.
* 세션 로깅: session_log 매개변수를 사용하여 장치와 주고받은 모든 데이터를 텍스트 파일로 기록.
* Python Logging 연동: 표준 로깅 라이브러리와 결합하여 디버깅 레벨(DEBUG) 관리.

---

## 과정 구성 요약표

| 모듈 | 핵심 키워드 | 주요 메서드/옵션 |
| :--- | :--- | :--- |
| 기초 | 연결, 권한 상승 | ConnectHandler, enable() |
| 운영 | Show 명령어, 정보 조회 | send_command(), find_prompt() |
| 설정 | Config 변경, 파일 적용 | send_config_set(), send_config_from_file() |
| 심화 | 대화형 프롬프트, 타이밍 | expect_string, delay_factor |
| 파싱 | 데이터 구조화 | use_textfsm, use_genie |
| 전송 | 파일 업로드/다운로드 | file_transfer |
| 대규모 | 동시성, 병렬 처리 | threads, multiprocessing |