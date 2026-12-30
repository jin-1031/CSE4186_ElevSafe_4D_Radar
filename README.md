# CSE4186 Capstone Design — ElevSafe

ElevSafe는 4D 레이더로 엘리베이터 승객을 추적하고 낙상과 부동 상태를 감지하는 시스템이다. 승객이 출입구에서 넘어지면 관제 화면에 경보를 표시하고 모형 문을 열어 둔다. 캐빈 안쪽에서 넘어지면 해당 승객에게 경보를 표시하고 문은 평소와 같이 제어한다.

2026년 2학기 서강대학교 캡스톤디자인에서 에코 팀 4명이 개발하였다. 이 저장소는 [팀 저장소](https://github.com/Whfflekdy/ElevSafe)에서 분기한 김진의 개인 포크다.

**김진 담당 업무**

레이더 수신 및 백엔드 통합, 관제 통신, ESP32 문 모형의 펌웨어와 제어 명령 처리, 녹화 데이터 변환 및 증강, 낙상·부동 자동 평가 도구 개발

[ElevSafe 기여 내역](https://github.com/Whfflekdy/ElevSafe/pulls?q=is%3Apr+author%3Ajin-1031+is%3Amerged) · [Radar Tools 기여 내역](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pulls?q=is%3Apr+author%3Ajin-1031+is%3Amerged) · [시연 실행 가이드](deploy/exhibit/RUNBOOK.md)

## 사용 방법

| 목적 | 시작 방법 |
| --- | --- |
| 센서 없이 관제 데이터 확인 | [빌드 및 실행](#빌드-및-실행) 후 아래 명령으로 예시 데이터를 전송한다. |
| 녹화된 장면으로 승객 추적 시험 | [Radar Emulator](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools#센서-없이-재생하기)에서 PCR을 재생하고 [백엔드](backend/README.md)에 녹화 회차에 맞는 설정 파일을 지정한다. |
| 문 제어와 관제 화면을 함께 확인 | [시연 가이드](deploy/exhibit/RUNBOOK.md)에 따라 가상 문 또는 ESP32 문 모형을 선택한다. |

Windows에서 백엔드를 빌드한 뒤 저장소 루트에서 다음 명령을 실행하면 60초 동안 예시 데이터를 제공한다.

```powershell
.\build-integrated\backend\Release\elevsafe_backend.exe --ws-mock --ws-port 8080 --ws-duration 60
```

WebSocket 클라이언트로 `ws://127.0.0.1:8080/radar`에 연결해 메시지를 확인한다. 이 모드는 센서 수신, 낙상 판단과 모형 구동을 실행하지 않는다. [관제 화면](frontend/README.md)은 별도로 실행한다.

## 시스템 구성

백엔드는 RETINA-4SN 또는 Radar Emulator에서 TCP로 받은 데이터를 프레임 단위로 신호처리 모듈에 전달한다. 추적 모듈이 승객의 위치와 위험 상태를 판단하면 백엔드는 관제 화면에 결과를 전송하고, 문 제어 요청을 ESP32에 전달한다.

| 구현 영역 | 담당 | 주요 업무 |
|---|---|---|
| [백엔드](backend/) | A (김진) | TCP 수신과 패킷 파싱, 프레임 관리, 신호처리·추적 모듈 통합, WebSocket 통신 |
| [문 모형](firmware/) 및 [시연 제어](deploy/exhibit/) | A (김진) | ESP32 펌웨어, 서보모터 및 버튼 제어, 자동·수동 명령 조정, 장면별 재생 동기화 |
| [녹화 데이터 처리](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools) 및 [성능 평가](https://github.com/Whfflekdy/ElevSafe/pull/77) | A (김진) | PCR 녹화 및 재생 개선, CSV 변환, 데이터 증강, 낙상·부동 평가 자동화 |
| [`signal_processing/`](signal_processing/) | B (김수연) | 좌표 변환, ROI, 정적 배경 제거, DBSCAN 클러스터링 |
| [`tracking/`](tracking/) | C (김현진) | 칼만 필터 추적, ID 관리, 상태 머신·낙상 판단 |
| [`frontend/`](frontend/) | D (서채민) | React 관제 대시보드 |

## 세부 구현 내용

### 레이더 수신과 프레임 처리

TCP에서는 한 패킷이 여러 번에 나뉘어 수신되거나 여러 패킷이 한꺼번에 수신될 수 있다. `RetinaStreamParser`에 수신 바이트를 누적한 뒤 헤더, 패킷 길이, 포인트 수를 검사하도록 구현하였다. 완성된 패킷은 `RadarFrame`으로 변환하고 손상된 구간에서는 다음 패킷의 시작 표식을 탐색한다.

`FrameBuffer`의 용량을 제한하고 버퍼가 가득 차면 가장 오래된 프레임부터 제거하도록 하였다. 추적 모듈에서 프레임 간 시간차를 계산할 수 있도록 첫 정상 프레임 수신 이후의 경과 시간을 마이크로초 단위로 기록하였다.

[수신 및 파싱 #1](https://github.com/Whfflekdy/ElevSafe/pull/1) · [프레임 버퍼 #4](https://github.com/Whfflekdy/ElevSafe/pull/4) · [처리시간 측정 #12](https://github.com/Whfflekdy/ElevSafe/pull/12)

### 관제 화면 연동

신호처리 결과를 추적 모듈에 전달하고, 승객별 ID와 좌표, 위험 상태를 WebSocket으로 전송하였다. 일시적으로 검출되지 않은 승객은 추적 모듈의 예측 좌표와 미검출 상태를 함께 전송하였다.

낙상 후 움직임이 없는 승객의 위치가 화면에서 흔들리는 현상이 발생하였다. 관제 화면에 전송하는 좌표만 보정하고, 추적과 안전 판단에는 원래 좌표를 사용하였다.

[모듈 통합 #35](https://github.com/Whfflekdy/ElevSafe/pull/35) · [원격 제어 #62](https://github.com/Whfflekdy/ElevSafe/pull/62) · [일시 미검출 처리 #76](https://github.com/Whfflekdy/ElevSafe/pull/76) · [표시 좌표 안정화 #84](https://github.com/Whfflekdy/ElevSafe/pull/84)

### ESP32 문 모형과 제어 명령 처리

[ESP32 펌웨어](firmware/common/door_controller.cpp)에서 서보모터의 PWM 출력과 물리 버튼 입력을 처리하고, [백엔드](backend/src/hardware_bridge.cpp)와 UART로 제어 명령과 응답을 주고받도록 구현하였다.

- **측정 추종 모드**에서는 레이더가 추정한 문 상태에 따라 모형을 열고 닫는다.
- 관제 화면이나 물리 버튼으로 **수동 명령**을 내리면 자동 추종을 일시 중단한다. 열림 또는 닫힘 동작이 끝나고 제어권이 해제되면 새로 수신한 레이더 관측값을 반영한다.
- **출입구 위험 상황**에서는 안전 판단 모듈의 `HOLD` 요청에 따라 닫힘을 차단한다. 이때 유효한 열림 요청은 허용한다.

출입구 낙상 장면에서는 녹화 당시 엘리베이터 문이 닫혔지만 모형은 열린 상태를 유지하였다. 두 상태를 관제 화면에서 비교할 수 있도록 WebSocket 메시지에 각각의 값을 포함하였다.

| 필드 | 출입구 낙상 시연 예시 | 의미 |
| --- | --- | --- |
| `measured_door_state` | `CLOSED` | 레이더가 추정한 녹화 당시 문 상태 |
| `door_state` | `OPEN` | 백엔드가 관리하는 문 모형 상태 |
| `door_command` | `HOLD` | 문을 열어 두라는 제어 명령 |

장치 세션과 요청 ID를 기준으로 명령 수락(`ACK`), 출력 적용(`APPLIED`), 목표 도달 추정(`TARGET_ESTIMATED`)을 구분하였다. 모형에는 위치 센서가 없어 목표 도달 시점은 모터 구동 시간으로 추정한다.

[실물 연동 #88](https://github.com/Whfflekdy/ElevSafe/pull/88) · [측정 상태 분리 #97](https://github.com/Whfflekdy/ElevSafe/pull/97) · [문 상태 추종 #99](https://github.com/Whfflekdy/ElevSafe/pull/99)

### 녹화 데이터 활용과 자동 평가

[Radar Tools](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools)에서 녹화 파일을 분석용 CSV로 변환하고, 포인트 손실률과 좌표 잡음, 재생 시간 배율을 달리한 PCR을 생성하였다. 원본 파일의 해시와 난수 시드를 기록해 같은 조건에서 시험을 반복할 수 있도록 하였다.

ElevSafe의 자동 평가 도구는 수신·신호처리·추적 모듈을 실행한 뒤 프레임별 낙상 및 부동 판정을 장면별 정답과 비교한다. 정밀도, 재현율, F1 점수와 감지 지연을 계산하여 HTML, CSV, JSON 형식으로 출력한다.

원본과 해당 원본에서 생성한 증강 데이터가 조정용과 평가용으로 나뉘지 않도록 같은 그룹으로 관리하였다. 실측과 증강 결과는 별도로 집계하고, 정답이 없는 장면은 평가에서 제외하였다.

[녹화 안정화](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/4) · [PCR 증강](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/6) · [성능평가 #77](https://github.com/Whfflekdy/ElevSafe/pull/77)

## 주요 문제와 조치 결과

### 출력 차단 명령 직후 ESP32 재부팅

구동 준비 후 첫 `INHIBIT` 명령을 보내면 ESP32가 응답 도중 재부팅되었다. 이미 출력이 차단된 상태에서는 같은 명령에 정상적으로 응답하였다. 서보 전원을 분리하고 USB로 명령을 직접 전송해도 같은 현상이 발생하여 두 경우의 펌웨어 실행 경로를 비교하였다.

UART 패닉 로그에서 `main` 태스크의 스택 오버플로를 확인하였다. 최초 차단 시 `FAULT` 응답을 직렬화하는 경로를 ELF로 분석한 결과, 확인한 함수의 스택 프레임 합계만 3,968바이트로 할당량인 3,584바이트를 초과하였다.

시연용 펌웨어의 스택을 6,144바이트로 늘린 뒤 USB 단독 시험 6회에서 모두 재부팅 없이 차단 응답을 받았다. 시험 중 최소 잔여 스택은 2,496바이트였다. [수정 및 검증 #101](https://github.com/Whfflekdy/ElevSafe/pull/101)

### 시나리오 전환과 문 제어 충돌

시나리오를 바꿀 때 발생하는 정상적인 TCP 연결 종료가 장애 재시도 횟수에 누적되어 백엔드가 종료되었다. Emulator가 마지막 장면 선택 번호를 전달하도록 수정하고, 백엔드는 해당 전환에 따른 첫 연결 종료만 재시도 횟수에서 제외하도록 하였다. 새 장면을 준비할 때는 이전 승객 목록을 지우고 모형 문을 촬영 시작 위치로 이동한 후 재생을 승인하도록 하였다.

두 명이 탑승하는 장면에서는 `HOLD`가 문 열림까지 차단하였다. 반대로 자동 닫힘 직후에는 녹화 영상의 문이 여전히 열려 있어 모형 문이 다시 열렸다. 두 경우를 구분하여 `HOLD` 중에는 열림 추정을 연속 3회 확인하면 문을 열고, 자동 닫힘 후에는 닫힘을 연속 3회 확인한 뒤에만 새로운 열림 추정을 반영하도록 수정하였다. [Emulator 변경 #9](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/9) · [통합 검증 #103](https://github.com/Whfflekdy/ElevSafe/pull/103)

## 기능별 검증 결과

| 검증 대상 | 조건 | 결과 |
| --- | --- | --- |
| 패킷 파서 | 실측 159프레임, 워밍업 5프레임 제외 | 평균 0.019ms, p95 0.051ms, 최대 0.072ms |
| PCR → CSV | 426프레임의 원본과 변환값 비교 | 397,558개 포인트 일치 |
| 승객 표시 끊김 | 동일 PCR의 WebSocket 출력 비교 | S3-7은 27회 → 16회, S4-4는 4회 → 1회 |
| 시연 통합 | 실제 PCR 4개와 가상 문 모형 | 네 장면 모두 첫 프레임부터 연속 재생 |
| 장치 통신 | 승인 만료, 응답 유실 등을 포함한 Serial 모의 시험 | 6/6 통과 |

파서 처리 시간은 패킷 해석 구간에서 측정한 값으로, 네트워크 전송과 후속 모듈의 처리 시간은 포함하지 않는다.

## 팀 평가 결과

팀에서 직접 녹화한 144개 장면 중 123개를 알고리즘 조정에 사용하고 21개를 독립 평가용으로 분리하였다. 전체 144개 장면을 기준으로 낙상 37건 중 35건을 감지하였으며 비낙상 107건에서 오경보가 1건 발생하였다. 낙상 감지 F1 점수는 95.9%, 문 상태 인식 F1 점수는 95.7%였다. 출입구 낙상 6개 장면에서는 승객이 쓰러져 있는 동안 문 열림을 유지하도록 판단하였다.

## 빌드 및 실행

Windows에서는 Visual Studio 2022 C++ 개발 도구와 CMake, Eigen3를 준비한 뒤 저장소 루트에서 실행한다.

```powershell
cmake -S . -B build-integrated -G "Visual Studio 17 2022" -A x64
cmake --build build-integrated --config Release
ctest --test-dir build-integrated -C Release -N
ctest --test-dir build-integrated -C Release --output-on-failure
```

실행 파일은 `build-integrated/backend/Release/`에 생성된다. 설정 파일과 데이터의 상대 경로를 유지하려면 저장소 루트에서 실행한다.

- [백엔드 빌드와 테스트](backend/README.md)
- [관제 화면 실행](frontend/README.md)
- [ESP32 펌웨어 빌드 및 Flash](firmware/boards/esp32_devkitc/README.md)
- [가상 문 및 실물 모형 시연](deploy/exhibit/RUNBOOK.md)

녹화 PCR과 배경 맵, 학교 서버 인증 설정은 별도로 준비해야 한다.

## 공통 좌표계

- 원점: 문턱 띠(캐빈 문턱 + 승강장 문턱, 24cm)의 가운데 바닥 (= 문이 닫히는 선)
- x: 승강장에서 캐빈을 바라볼 때 오른쪽 +
- y: 캐빈 안쪽 +, 승강장 쪽 −
- z: 바닥 0, 위쪽 +
- 단위: m (오른손 좌표계)

