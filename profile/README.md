# ShadowFit

**스마트폰 카메라로 운동 자세를 분석해 기준 동작과 비교하고, 운동하는 동안 바로 알려 주는 홈트레이닝 앱입니다.**

앱이 MediaPipe로 관절 좌표를 찾아 AI 서버로 보냅니다. AI 서버는 운동 횟수를 세고, DTW로 기준 동작과 비교해 **싱크로율**을 계산합니다.
Spring Boot 백엔드는 세션과 자세 데이터를 저장하고, 운동이 끝나면 리포트를 만듭니다.

3명이 함께 만들고 있으며 스토어 출시를 준비하고 있습니다. 실제 사용자는 아직 없습니다.

| 저장소 | 내용 |
| :--- | :--- |
| [**init**](https://github.com/Shadowfit/init) | 전체 코드와 문서. 이슈와 PR도 `init`에서 관리합니다 |
| [backend](https://github.com/Shadowfit/backend) · [ai-server](https://github.com/Shadowfit/ai-server) · [frontend](https://github.com/Shadowfit/frontend) | `init`의 각 폴더를 자동으로 복사한 저장소 |

실행 방법과 성능 측정 결과, 현재 한계는 [`init` README](https://github.com/Shadowfit/init#readme)에 있습니다.

---

## 앱 사용 흐름

```mermaid
flowchart LR
    A["가입 · 온보딩"] --> B["홈<br/>주간 요약 · 달력"]
    B --> C["운동 선택"]
    C --> D["실시간 분석<br/>횟수 · 싱크로율"]
    D --> E["리포트"]
    E --> F["메모 · 기분 기록"]
    F --> B
```

1. **가입과 온보딩**: 약관에 동의하고 신체 정보와 트레이너 유형을 선택합니다. 트레이너 유형은 헬린이, FM 교관, 다이어터, 재활 전문 중에서 고릅니다.
2. **홈**: 이번 주 운동 시간과 칼로리, 운동한 날짜를 확인합니다.
3. **운동**: 카메라 앞에서 운동하면 횟수를 음성으로 알려 줍니다. 깊이가 부족해 세지 않은 스쿼트는 이유를 안내합니다.
4. **리포트**: 싱크로율이 가장 낮았던 회차와 이전 운동과의 차이를 확인합니다.
5. **기록**: 그날의 메모와 기분을 남깁니다.

---

## 주요 기능

| 기능 | 설명 |
| :--- | :--- |
| **실시간 자세 분석** | 스쿼트는 횟수와 싱크로율을, 런지는 횟수를 보여 줍니다. 플랭크는 아직 분석하지 않습니다 |
| **기준 동작 등록** | 관리자가 mp4 영상을 올리면 AI 서버가 관절 좌표를 추출합니다. 3D 기준 자세를 직접 등록할 수도 있습니다 |
| **운동 이어하기** | 앱이나 AI 서버가 중간에 멈춰도 진행 중이던 세션을 다시 연결합니다 |
| **리포트** | 세션별 분석, 달력, 주간 요약을 보여 줍니다. 주간 총평은 Gemini로 작성합니다 |
| **개인정보 보호** | 운동 중 촬영한 영상은 서버로 보내지 않고 관절 좌표만 보냅니다 |
| **관리자 웹** | 운동 종목, 기준 영상, 판정 기준, 회원, 세션을 관리합니다 |

---

## 아키텍처

```mermaid
flowchart LR
    App["📱 앱<br/>React Native · MediaPipe"]
    Admin["🖥 관리자 웹"]
    BE["Spring Boot<br/>인증 · 세션 · 리포트"]
    NG["nginx"]
    AI["FastAPI AI 서버<br/>횟수 · DTW"]
    DB[("MySQL")]

    App -->|"REST"| BE
    Admin -->|"REST"| BE
    App -->|"관절 좌표 묶음 (HTTP)"| NG
    NG -->|"세션별 워커 고정"| AI
    BE -->|"gRPC · 시작 / 중단"| AI
    AI -->|"gRPC · 좌표 / 결과"| BE
    BE --> DB
```

- 앱은 관절 좌표를 5장씩, 늦어도 약 0.33초마다 묶어 AI 서버로 보냅니다.
- AI 서버는 1회 동작이 끝날 때마다 좌표를 묶어 백엔드로 보내고, 백엔드는 한 번에 저장합니다.
- 처음에는 사진을 서버로 보냈습니다. 실기기에서 사진 간격이 1.3~2초까지 벌어져 횟수를 놓쳤고, 2026년 12월에 관절 추출을 앱으로 옮겼습니다([결정 기록](https://github.com/Shadowfit/init/blob/main/docs/adr/0014-detect-pose-on-device-keep-analysis-on-server.md)).

### 운동 시작부터 종료까지

```mermaid
sequenceDiagram
    participant App as 📱 앱
    participant BE as Spring Boot
    participant DB as MySQL
    participant AI as AI 서버

    App->>BE: 운동 시작
    BE->>DB: 세션 생성
    BE-->>App: 202 Accepted
    BE->>AI: gRPC StartAnalysis

    loop 운동하는 동안
        App->>AI: 관절 좌표 묶음
        AI-->>App: 횟수 · 싱크로율 · 안내
        opt 1회 동작 완료
            AI->>BE: gRPC SavePoseDataBatch
            BE->>DB: 자세 데이터 저장
        end
    end

    App->>BE: 운동 종료
    BE->>DB: 종료 시각과 알림을 한 트랜잭션에 저장
    BE-->>App: 200 OK
    BE->>AI: gRPC StopAnalysis (실패하면 재시도)
    AI->>BE: gRPC CompleteAnalysis
    BE->>DB: 결과 저장
```

- **종료 알림 유실 방지**: 종료 시각과 AI 서버에 보낼 알림을 한 트랜잭션에 저장합니다(Transactional Outbox). 서버가 재시작돼도 알림을 다시 보냅니다.
- **멈춘 세션 정리**: 앱이 꺼지거나 결과가 오지 않은 세션은 스케줄러가 정리합니다. AI 서버의 결과와 동시에 처리되면 낙관적 락으로 충돌을 막습니다.

---

## 기술 스택

| 영역 | 사용 기술 |
| :--- | :--- |
| **앱** | React Native 0.86 · Expo SDK 57 · TypeScript · Zustand · TanStack Query · Axios · MediaPipe |
| **백엔드** | Java 21 · Spring Boot 3.5 · Spring Security · JPA · QueryDSL · Flyway · Resilience4j · Caffeine |
| **AI 서버** | Python · FastAPI · DTW · MediaPipe · OpenCV |
| **관리자 웹** | React · Vite · TypeScript |
| **데이터베이스** | MySQL 8.4 |
| **통신** | REST · gRPC |
| **인프라** | AWS EC2 · Terraform · Docker Compose · nginx · Caddy · GitHub Actions |
| **모니터링** | Prometheus · Grafana · CloudWatch |

`main`에 병합하면 GitHub Actions가 테스트와 이미지 빌드를 거쳐 EC2에 배포합니다. 2026년 12월 23일 현재 서버는 꺼 둔 상태입니다.
