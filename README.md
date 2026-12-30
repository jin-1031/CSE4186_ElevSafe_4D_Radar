# CSE4186 Capstone Design — ElevSafe

4D 레이더로 엘리베이터 승객의 위치와 움직임을 추적하고, 낙상 위치에 따라 관제 경보와 문 제어를 달리하는 시스템이다. 출입구에 승객이 쓰러지면 문 모형을 열어 두고, 캐빈 안에서 넘어지면 해당 승객의 상태를 관제 화면에 표시한다.

2026년 2학기 서강대학교 캡스톤디자인에서 에코 팀 4명이 개발했다. [팀 저장소](https://github.com/Whfflekdy/ElevSafe)의 개인 포크로, 김진이 담당한 **레이더 수신, 백엔드 통합, ESP32 문 모형 제어, 평가 도구**를 중심으로 정리했다.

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

백엔드는 RETINA-4SN 또는 Radar Emulator에서 TCP로 받은 데이터를 프레임 단위로 신호처리와 추적 모듈에 전달한다. 처리 결과는 WebSocket과 Bridge, Relay를 거쳐 관제 화면으로 보낸다. 문 제어 요청은 백엔드에서 조정한 뒤 UART로 ESP32에 전달한다.

| 폴더 | 담당 | 역할 |
|---|---|---|
| [`backend/`](backend/) | A (김진) | 센서 수신·파싱, 프레임 버퍼, 메인 파이프라인, WebSocket |
| [`signal_processing/`](signal_processing/) | B (김수연) | 좌표 변환, ROI, 정적 배경 제거, DBSCAN 클러스터링 |
| [`tracking/`](tracking/) | C (김현진) | 칼만 필터 추적, ID 관리, 상태 머신·낙상 판단 |
| [`frontend/`](frontend/) | D (서채민) | React 관제 대시보드 |

## 담당 구현

### 레이더 수신과 프레임 처리

TCP 수신 한 번에 패킷 일부만 들어오거나 여러 패킷이 함께 들어올 수 있다. `RetinaStreamParser`는 수신 바이트를 누적하고 헤더, 패킷 길이, 포인트 수를 검사한 뒤 완성된 패킷만 `RadarFrame`으로 변환한다. 손상된 구간에서는 다음 패킷의 시작 표식을 다시 찾는다.

`FrameBuffer`가 가득 차면 가장 오래된 프레임을 제거한다. 실시간 수신에서는 첫 정상 프레임부터의 경과 시간을 마이크로초 단위로 기록해 추적 모듈에 전달했다.

[수신 및 파싱 #1](https://github.com/Whfflekdy/ElevSafe/pull/1) · [프레임 버퍼 #4](https://github.com/Whfflekdy/ElevSafe/pull/4) · [처리시간 측정 #12](https://github.com/Whfflekdy/ElevSafe/pull/12)

### 관제 화면 연동

B의 신호처리 결과를 C의 추적 모듈에 전달하고, 승객별 ID와 좌표, 위험 상태를 WebSocket으로 전송했다. 승객을 잠시 놓친 경우에는 C가 제공한 예측 좌표와 표시용 상태를 함께 보냈다. 낙상 후 정지한 승객의 표시 위치가 흔들리는 문제는 관제에 전달하는 좌표만 보정해 해결했다. 추적과 안전 판단에는 기존 좌표를 유지했다.

[모듈 통합 #35](https://github.com/Whfflekdy/ElevSafe/pull/35) · [원격 제어 #62](https://github.com/Whfflekdy/ElevSafe/pull/62) · [일시 미검출 처리 #76](https://github.com/Whfflekdy/ElevSafe/pull/76) · [표시 좌표 안정화 #84](https://github.com/Whfflekdy/ElevSafe/pull/84)

### ESP32 문 모형과 제어 명령 처리

실제 엘리베이터에서 녹화한 장면에서는 출입구에 승객이 쓰러진 뒤에도 문이 닫혔다. 이때 레이더가 관측한 상태와 시스템이 내린 제어 결정을 비교할 수 있도록 관제 데이터를 분리했다.

| 필드 | 출입구 낙상 시연 예시 | 의미 |
| --- | --- | --- |
| `measured_door_state` | `CLOSED` | 레이더가 추정한 녹화 당시 문 상태 |
| `door_state` | `OPEN` | 백엔드가 관리하는 문 모형 상태 |
| `door_command` | `HOLD` | 문을 열어 두라는 제어 명령 |

[백엔드](backend/src/hardware_bridge.cpp)와 [ESP32 펌웨어](firmware/common/door_controller.cpp)가 UART로 명령과 응답을 주고받는다. 요청 ID와 장치 세션을 대조해 명령 수락, PWM 출력 적용, 목표 도달 추정을 구분했다. 실제 구동 대상은 탁상용 문 모형이며, 위치 센서가 없어 이동 완료 시점은 구동 시간으로 추정한다.

[실물 연동 #88](https://github.com/Whfflekdy/ElevSafe/pull/88) · [측정 상태 분리 #97](https://github.com/Whfflekdy/ElevSafe/pull/97) · [문 상태 추종 #99](https://github.com/Whfflekdy/ElevSafe/pull/99)

### 녹화 데이터 활용과 자동 평가

별도 저장소인 [Radar Tools](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools)에서 기존 Studio와 Emulator를 개선했다. 연결이 끊기면 녹화를 중단하고 기존 세션을 보존했다. 화면을 최소화한 상태에서도 녹화가 이어지도록 렌더링과 기록 경로를 분리했다.

- **데이터 변환** — PCR에 기록된 프레임 간 시간차를 누적해 CSV로 변환하고 원본과 포인트별 값을 대조했다.
- **데이터 증강** — 포인트 손실, 좌표 잡음, 시간 배율 등을 바꾼 PCR을 생성했다. 원본 해시와 난수 시드를 기록해 같은 조건을 재현할 수 있게 했다.
- **자동 평가** — 실제 A/B/C 모듈의 판정과 장면별 정답을 비교해 정밀도, 재현율, F1, 감지 지연을 집계했다. 원본과 파생 데이터는 같은 평가 그룹에 두고, 실측 결과와 증강 결과를 구분했다.

[녹화 안정화](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/4) · [PCR 증강](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/6) · [성능평가 #77](https://github.com/Whfflekdy/ElevSafe/pull/77)

## 주요 문제와 검증 결과

### 출력 차단 명령 직후 ESP32 재부팅

구동 준비 후 처음으로 `INHIBIT`를 보내면 ESP32가 응답 도중 재부팅됐다. 이미 차단된 상태에서는 같은 명령이 정상 처리됐다. 서보 전원을 분리하고 백엔드 없이 USB로 명령을 보내도 재현돼 펌웨어의 두 실행 경로를 비교했다.

UART 패닉 로그에서 main 태스크의 스택 오버플로를 확인했다. 최초 차단 시에만 발생하는 FAULT 응답 직렬화 경로를 ELF로 분석한 결과, 확인한 함수들의 스택 프레임 합계가 3,968바이트로 할당량 3,584바이트를 초과했다. 시연용 설정만 6,144바이트로 늘린 뒤 USB 차단 시험 6회에서 재부팅 없이 응답을 받았다. 최소 잔여 스택은 2,496바이트였다. [수정 및 검증 #101](https://github.com/Whfflekdy/ElevSafe/pull/101)

### 시나리오 전환과 문 제어 충돌

시나리오를 선택할 때마다 정상적인 TCP 종료가 장애 재시도 횟수에 누적됐다. Emulator가 명시적인 선택을 알리도록 변경하고 백엔드에서 해당 전환으로 발생한 첫 연결 종료만 장애 재시도 횟수에서 제외했다. 새 장면에서는 이전 승객 목록을 비우고, 문 모형의 초기 위치를 정렬한 뒤 재생을 승인하도록 했다.

두 명이 탑승하는 장면에서는 안전 HOLD가 열림까지 막고, 자동 닫힘 이후에는 이전 열림 관측이 모형을 다시 여는 문제가 있었다. HOLD 중에는 유효한 열림 추종을 허용하고 닫힘 추종을 차단했다. 자동 닫힘 완료 후에는 닫힘이 연속 3회 관측된 뒤 새로운 열림을 받아들이도록 했다. [Emulator 변경 #9](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/9) · [통합 검증 #103](https://github.com/Whfflekdy/ElevSafe/pull/103)

| 검증 대상 | 조건 | 결과 |
| --- | --- | --- |
| 패킷 파서 | 실측 159프레임, 워밍업 5프레임 제외 | 평균 0.019ms, p95 0.051ms, 최대 0.072ms |
| PCR → CSV | 426프레임의 원본과 변환값 비교 | 397,558개 포인트 일치 |
| 승객 표시 끊김 | 동일 PCR의 WebSocket 출력 비교 | S3-7은 27회 → 16회, S4-4는 4회 → 1회 |
| 시연 통합 | 실제 PCR 4개와 가상 문 모형 | 네 장면 모두 첫 프레임부터 연속 재생 |
| 장치 통신 | 승인 만료, 응답 유실 등을 포함한 Serial 모의 시험 | 6/6 통과 |

각 수치는 해당 기능을 개발한 시점의 시험 결과다. 파서 시간은 패킷 해석 구간만 측정했다.

## 팀 평가 결과

실제 엘리베이터에서 녹화한 144장면 중 123장면을 조정에 사용하고 21장면을 독립 평가용으로 남겼다. 전체 144장면에서 낙상 37건 중 35건을 감지했고, 비낙상 107건에서 오경보가 1건 발생했다. 낙상 F1은 95.9%, 문 상태 인식 F1은 95.7%였다. 출입구 낙상 6장면에서는 승객이 쓰러져 있는 동안 시스템이 문 열림을 유지하도록 판단했다.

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

