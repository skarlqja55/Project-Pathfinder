# Pathfinder — NPU 기반 보행 경로 안내 시스템

**상부 카메라(BEV-CAM) 영상에서 사람과 바닥 장애물을 분리 검출하고, 통과 가능한 경로를 계산해 영상에 표시하는 온디바이스 AI 팀 프로젝트입니다.**

Raspberry Pi 5(Pi160)가 같은 JPEG 프레임을 TOPST AI-G와 D3-G에 전달합니다. AI-G는 YOLOv8s 기반 사람 검출 결과를, D3-G는 OpenCV 기반 바닥 장애물 영역을 반환합니다. Pi160은 두 응답을 확인한 뒤 A* 경로를 계산하고, 사람이 보이거나 입력이 유효하지 않을 때 경로 표시를 숨깁니다.

| 구분 | 구성 |
|---|---|
| 프로젝트 기간 | 2026년 12월 |
| 참여 인원 | 4명 (교육과정 팀 프로젝트) |
| 입력 | BEV-CAM, JPEG/MJPEG, FFmpeg |
| 중앙 처리 | Raspberry Pi 5 (Pi160), Embedded Linux, Python |
| 사람 검출 | TOPST AI-G, NPU, YOLOv8s, C |
| 장애물 검출 | TOPST D3-G, Python, OpenCV |
| 경로 탐색 | 격자 기반 A*, 상태 머신, 응답 유효성 검사 |
| 기록·뷰어 | Mac mini, NATS JetStream, Protobuf, TimescaleDB, Bun/TypeScript |
| 주요 통신 | TCP/IP, SSH/SCP, HTTP |

[팀 원본 저장소](https://github.com/Ljunh23/Project-Athena/tree/main/topst-rebuild) · [팀 설계 문서](topst-rebuild/docs) · [빌드 계획](topst-rebuild/BUILD_PLAN.md)

> 이 저장소는 [팀 원본 Project-Athena](https://github.com/Ljunh23/Project-Athena)를 정식 Fork하여 정리한 남기범의 개인 포트폴리오입니다. 원본 main 브랜치의 팀 소스와 커밋 이력을 보존했으며, 아래 시스템 설명은 팀 결과물 기준입니다. 개인 수행 범위는 2절에서 별도로 표시합니다.

## 1. 개발 배경과 목표

카메라 영상에서 장애물과 보행자를 확인하여 정해진 START–GOAL 사이의 경로를 시각적으로 안내하는 것이 목표입니다. 여러 보드에서 감지 결과를 받는 구조에서는 서로 다른 프레임의 응답을 혼합하거나 지연된 데이터를 사용하는 문제를 고려해야 합니다.

- **분산 영상 처리:** 동일 카메라 프레임을 두 보드로 전달하고 검출 역할을 분리
- **경로 계산:** 바닥 장애물 영역으로 이동 불가 격자를 구성하고 A* 탐색
- **경로 표시 제어:** 사람 검출, 응답 오류, 시간 초과 시 경로 숨김
- **재현 가능한 검증:** 모의 카메라·보드 응답으로 Replay 및 상태 전이 확인

## 2. 담당 역할

프로젝트 문서 v4(2026.12.21) 기준 공식 분담은 Pi160 Core입니다. 팀 구현과 개인 수행 경험을 구분해 기록합니다.

### 남기범 — 본인 수행 경험

| 작업 | 수행 내용 |
|---|---|
| BEV-CAM 구성 | 상부 카메라 설치, 영상 촬영 및 테스트 프레임 수집 |
| 임베디드 네트워크 | Raspberry Pi 5와 TOPST AI-G 연결, SSH 접속 및 SCP 이미지 전송 확인 |
| 온디바이스 AI | TOPST AI-G에서 YOLOv8s NPU 사람 검출 스모크 테스트 및 결과 이미지 확인 |
| 테스트 데이터 | 검출 환경 확인에 사용할 이미지 수집·공유 |

### 공식 담당 범위 — Pi160 Core

| 요구사항 | 팀 설계 기준 담당 범위 |
|---|---|
| FR-01 | 동일 BEV-CAM JPEG를 두 보드에 전달 |
| FR-04 | D3-G 장애물 영역을 반영한 A* 경로 탐색 |
| FR-05 | 사람·오류·지연 시 경로 표시 차단 및 새 정상 응답 쌍 3회 이후 재개 |
| FR-08 | Restart 시 새 세션과 프레임 번호 초기화 |
| FR-12 | 순수 Core의 Replay 재현성 검증 |

Core 상세 구현과 통합 테스트는 팀 결과물입니다. 위 역할 분담이 모든 모듈을 개인이 독립 구현했다는 뜻은 아닙니다.

## 3. 시스템 구성과 데이터 흐름

![BEV-CAM, Pi 5, TOPST AI-G·D3-G 분산 검출, 중앙 경로 판단 및 기록 시스템 구성도](docs/images/system-architecture.png)

팀 전체 결과물의 논리 구성도이며, 개인 수행 범위는 2절을 참고하세요.

<details>
<summary>상세 데이터 흐름도 (팀 시스템)</summary>

```mermaid
flowchart TD
    CAM["BEV-CAM: 상부 영상"] --> PI["Raspberry Pi 5: 프레임 관리"]
    PI -->|"동일 JPEG"| AI["TOPST AI-G: YOLOv8s / NPU"]
    PI -->|"동일 JPEG"| D3["TOPST D3-G: OpenCV 바닥 검출"]
    AI -->|"사람 검출 결과"| CORE["Pi160 Core: 응답 검사 / 상태 전이"]
    D3 -->|"장애물 영역"| CORE
    CORE --> PLAN["A* 경로 계산 / 표시 게이트"]
    PLAN --> VIEW["Mac mini: 브라우저 뷰어"]
    CORE -->|"GridState / Protobuf"| NATS["NATS JetStream"]
    NATS --> DB[("TimescaleDB: 팀 기록 시스템")]
```

</details>

1. BEV-CAM 원본 JPEG를 두 보드에 전송합니다.
2. 응답의 프레임 번호(seq), JPEG CRC-32, 데이터 형식을 확인합니다.
3. D3-G 장애물 영역을 격자에 반영하고 A*로 START–GOAL 경로를 찾습니다.
4. 정상 응답 쌍의 연속 수를 확인하여 경로를 표시하거나 숨깁니다.
5. 운영 화면에서 영상과 상태를 확인하고, 기록 경로는 NATS를 통해 분리합니다.

## 4. 주요 기능

| 기능 | 구현 방식 (팀 시스템 기준) |
|---|---|
| 사람 검출 | AI-G의 YOLOv8s 워커가 사람 박스만 응답 |
| 장애물 검출 | D3-G가 현재 프레임 및 빈 바닥 기준 이미지 대비 장애물 영역을 반환 |
| 경로 탐색 | D3-G 영역으로 격자를 만들고 A* 실행; 이전 배치를 대체 입력으로 사용하지 않음 |
| 응답 무결성 | seq 및 CRC-32 비교, 응답 스키마 검사 |
| 경로 표시 제한 | 사람·잘못된 응답·신선도 초과·빈 검출 응답 발생 시 경로 숨김 |
| 재개 조건 | 새롭고 정상인 사람 없는 응답 쌍 3회 연속 수신 |
| 재시작 | Restart 시 worker 재시작, 새 세션과 프레임 번호 적용 |
| 상태 관리 | `NavState`와 순수 함수 `step()` 중심으로 I/O와 판단 분리 |

관련 코드: [Core](topst-rebuild/src/topst_nav/core) · [AI-G](topst-rebuild/boards/aig) · [D3-G](topst-rebuild/boards/d3g) · [보드 통신 설계](topst-rebuild/docs/boards.md)

## 5. 경로 표시 시연

**격자 기반 경로 안내 (팀 MOCK 시연)**

<img src="https://raw.githubusercontent.com/skarlqja55/skarlqja55/main/assets/pathfinder-demo.jpg" alt="팀 시연 영상의 START에서 GOAL까지 장애물을 우회하는 모의 경로 화면" width="560">

팀 시연 영상 42초 장면입니다. 카메라 영상에 격자와 우회 경로를 표시합니다. 실제 로버의 주행 제어를 시연한 장면은 아닙니다.

**사람 검출 및 경로 표시 차단**

<img src="https://raw.githubusercontent.com/skarlqja55/skarlqja55/main/assets/pathfinder-route-gate.jpg" alt="팀 발표자료의 사람 검출 조건에 따른 경로 표시 차단 및 재계획 비교" width="560">

팀 발표자료 8쪽에서 발췌한 차단·재계획 예시입니다.

## 6. 검증 방법

본인이 수행한 초기 하드웨어 검증은 Pi–AI-G 네트워크 접속, 이미지 전송, NPU 사람 검출 스모크 테스트입니다.

| 개인 검증 항목 | 확인 내용 |
|---|---|
| 네트워크 | Raspberry Pi 5와 AI-G 연결 후 SSH 접속 확인 |
| 테스트 입력 | SCP 이미지 전송 및 BEV-CAM 테스트 이미지 수집 |
| AI-G 추론 | YOLOv8s NPU 사람 검출 스모크 테스트 결과 이미지 확인 |

개인 검증의 반복 횟수, 추론 FPS 및 지연 시간에 대한 정량 로그는 확보된 자료에서 확인되지 않습니다. 아래 가상 환경 검증과 Replay는 팀 재구성 코드에 포함된 절차이며 개인 검증과 구분합니다.

| 항목 | 확인 대상 |
|---|---|
| `clear` | 정상 응답 쌍 3회 이후 경로 표시 |
| `person` | 사람 검출 시 경로 숨김 |
| `crc_bad` | 프레임과 응답 CRC 불일치 거부 |
| `board_timeout` | 보드 응답 지연 시 경로 숨김 및 게이트 초기화 |
| `wall` | 경로 없음 처리 |
| `empty` / `no_reference` | 장애물 입력 부족 또는 기준 이미지 없음 처리 |

이 Fork의 `topst-rebuild`에서 팀 원본 README에 따라 의존성을 준비한 뒤 실행합니다.

```bash
cd topst-rebuild
make verify
make replay SCENARIO=clear
```

[설치·실행 방법](topst-rebuild/README.md#빠른-시작) · [팀 검증 설계](topst-rebuild/docs/verification.md)

위 명령은 팀 코드의 검증 방법 안내이며, 포트폴리오 Fork에서 별도 실행한 결과를 의미하지 않습니다. 최종 재구성 코드의 실물 통합 및 성능 수치는 여기서 주장하지 않습니다.

## 7. 저장소 구성

| 경로 | 내용 |
|---|---|
| [`signal-node/`](signal-node) | 별도 신호등 인식 노드 (팀 원본 보존, 개인 담당 범위 아님) |
| [`topst-rebuild/`](topst-rebuild) | Pathfinder 내비게이션 시스템 전체 및 팀 README |
| [`src/topst_nav/core/`](topst-rebuild/src/topst_nav/core) | 순수 상태 관리, 응답 검사, 경로 계산 |
| [`src/topst_nav/io/`](topst-rebuild/src/topst_nav/io) | 카메라·보드·HTTP·NATS 연결 |
| [`boards/aig/`](topst-rebuild/boards/aig) | C 기반 사람 검출 워커 |
| [`boards/d3g/`](topst-rebuild/boards/d3g) | Python/OpenCV 바닥 검출 워커 |
| [`nats/`](topst-rebuild/nats) | C 기반 메시지 발행·구독 |
| [`recorder/`](topst-rebuild/recorder) · [`ui/`](topst-rebuild/ui) | 기록 서버·뷰어 |
| [`tests/`](topst-rebuild/tests) | 상태 전이 및 통합 검증 |

## 8. 한계 및 향후 개선

- 현재 결과물은 경로 **안내·표시** 시스템으로, 실제 로버의 이동 명령이나 자율주행 제어는 포함하지 않습니다.
- 주변 조명, 카메라 위치, 바닥 기준 이미지가 바뀌면 검출 성능과 보정 상태를 다시 확인해야 합니다.
- 모의 환경 검증과 실제 보드 통합 검증을 구분하며, 사람 검출·지연·통신 장애 조건을 실물에서 재측정하는 것이 후속 과제입니다.
- 개인적으로는 보드 간 연결, 입력 전송, NPU 추론을 단계별로 확인하는 경험을 얻었습니다. 다음에는 동일한 이미지 조건에서 송수신 시간과 NPU 추론 시간을 분리해 기록하고 재현 가능한 검증 자료로 남기겠습니다.

---
**원본 프로젝트 및 팀 기여:** [Ljunh23/Project-Athena — topst-rebuild](https://github.com/Ljunh23/Project-Athena/tree/main/topst-rebuild) · [팀 원본 루트 README](https://github.com/Ljunh23/Project-Athena/blob/main/README.md)
