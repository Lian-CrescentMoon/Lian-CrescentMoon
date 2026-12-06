# 박지원 · Jiwon Park

**국립금오공과대학교 전자공학부 전자시스템전공 · 학부연구생**  
AI 에이전트 보안, 자율 사이버 방어, 임베디드·시스템 보안

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

---

## 연구 관심 분야

- **AI Agent Security**: 외부 문서나 도구 응답에 숨은 지시(indirect prompt injection)를 차단하기 위한 실행 권한 제어
- **Autonomous Cyber Defense**: 모의 네트워크 방어 환경에서 관측 기억과 에이전트 간 정보 공유가 다중 에이전트 강화학습 수렴에 미치는 영향
- **Embedded & Systems Security**: TPM 2.0 하드웨어 보안 모듈 기반 데이터 봉인, 해시 체인 무결성 검증, 프로세스 격리

---

## 주요 프로젝트

| 프로젝트 | 분야 | 핵심 내용 | 저장소 |
| --- | --- | --- | --- |
| PoE UPS 내장형 CCTV 영상 버퍼 보드 | 임베디드 · 하드웨어 보안 | Raspberry Pi + TPM 2.0(SLB9672) 기반 4초 조각 HPKE+AES-256-GCM 암호화, 누적 해시 체인 및 NV 단조 카운터 서명 검증 (953개 레코드·64개 앵커 연속 구동) | [dongpyeong-buffer-board-report](https://github.com/Lian-CrescentMoon/dongpyeong-buffer-board-report) |
| 웹게임 보안 운영 자동화 | 시스템 보안 · 이상 탐지 | 실행 ID(`run_id`) 세션 분리, SQLite `outbox` 기반 ACK 유실 재전송·멱등 수신, 38열 152바이트 특징 벡터 학습-탐지 정합성 검증 | [gonggam-game-security](https://github.com/Lian-CrescentMoon/gonggam-game-security) |
| 멀티 에이전트 네트워크 방어 실험 | 자율 사이버 방어 · MARL | CybORG CAGE Challenge 4 환경에서 블루 에이전트 5개의 관측 기억·8비트 메시지 유무에 따른 3시드 PPO 학습 비교 | [defense-agent-experiments](https://github.com/Lian-CrescentMoon/defense-agent-experiments) |
| 인공지능을 이용한 예측 정보 제공 시스템 | UX · 등록특허 (`10-2584202`) | 이동 경로·일정 기반 홈 화면 선제 카드 배치 및 연령·화면 크기·터치 반응 속도 기반 UI 스케일링 (`[수학식 1]`) | [predictive-home-screen-patent](https://github.com/Lian-CrescentMoon/predictive-home-screen-patent) |

### 1. PoE UPS 내장형 CCTV 영상 버퍼 보드 (동평기술 산학 과제)
> [Lian-CrescentMoon/dongpyeong-buffer-board-report](https://github.com/Lian-CrescentMoon/dongpyeong-buffer-board-report)

- 관제망 단절 시 카메라 RTSP 스트림을 보드 내부에서 4초 단위로 분할해 조각별 X25519 HPKE + AES-256-GCM 암호화로 저장하고, 서버 공개키만 배포해 보드 탈취 시 자체 복호화를 차단했습니다.
- TPM 2.0(`SLB9672`) ECDSA 서명과 NV 단조 카운터 앵커를 결합해 암호문 변조, 공개키 위조 체인 재구성, 중간 구간 삭제, 과거 앵커 재전송(롤백) 4종 공격 탐지를 확인했습니다.

### 2. 웹게임 보안 운영 자동화 (공감오래콘텐츠 산학 과제)
> [Lian-CrescentMoon/gonggam-game-security](https://github.com/Lian-CrescentMoon/gonggam-game-security)

- 프로세스 재기동 시 이전 실행 ID의 지연 요청을 차단하고, ACK 유실 상황에서도 워터마크와 기본키 충돌 무시(`ON CONFLICT DO NOTHING`)로 로그 누락·중복 적재를 방지하는 파이프라인을 검증했습니다.
- 오프라인 학습 CSV와 실시간 탐지 버퍼 간 38개 특징(152바이트 `<38f`) 바이트 일치, 기준 통계 해시 검증, Python 표준 라이브러리 기반 재전송 재현 예제를 포함합니다.

### 3. 멀티 에이전트 네트워크 방어 실험
> [Lian-CrescentMoon/defense-agent-experiments](https://github.com/Lian-CrescentMoon/defense-agent-experiments)

- CAGE Challenge 4 기업망 시뮬레이션에서 `obs_memory`와 `use_messages` 적용에 따른 초반 탐색 지연(`0~299`회)과 중후반 우위(`600~899`회) 양상을 3개 시드·6,000 에피소드 데이터로 분석했습니다.
- 마지막 100회·300회·400회 평가 창별 민감도 분석과 재현용 Python 스크립트(`scripts/analyze_rewards.py`), 학습 곡선 그래프를 함께 정리했습니다.

### 4. 인공지능을 이용한 예측 정보 제공 시스템 (대한민국 등록특허 제10-2584202호)
> [Lian-CrescentMoon/predictive-home-screen-patent](https://github.com/Lian-CrescentMoon/predictive-home-screen-patent) · [Google Patents 공보](https://patents.google.com/patent/KR102584202B1/ko)

- 스마트폰 사용 전 홈 화면 단계에서 출근 우회 경로, 일정 연동 교통편·출발 알림, 점심 이메일·IoT 제어·식당 추천 카드를 선제적으로 띄우는 UX를 Figma로 설계하고 단독 출원해 등록했습니다(출원 2021.11, 등록 2023.09).
- 사용자 연령(`AG`), 디스플레이 크기(`DPS`), 타이핑·터치 반응 속도(`RS`)에 따라 아이콘·문자 배율(`SP`)을 계산하고 `1.3배` 이상 확대 시 문구 길이를 자동 축약하는 예제를 포함합니다.

---

## 학술 · 지식재산 기록

- **제1저자 논문 (심사 중)**: *Trust-Adaptive Zero-Trust Enforcement for Information-Leakage-Resistant Artificial Intelligence Agents* — *Engineering Applications of Artificial Intelligence* 투고 및 심사 중
- **등록특허**: 「인공지능을 이용한 예측 정보 제공 시스템」 (대한민국 등록특허 제10-2584202호, 단독 발명·출원, 2023.09.25 등록)

---

## 기술 환경

- **Security & Systems**: `TPM 2.0 (tpm2-tools)`, `X25519 HPKE`, `AES-256-GCM`, `ECDSA P-256`, `Linux (Debian / systemd / nftables)`, `Raspberry Pi`
- **AI & Data**: `Python`, `PyTorch`, `Multi-Agent RL (PPO / CybORG)`, `SQLite`
- **Cloud & Design**: `AWS (API Gateway, Lambda, EC2, S3)`, `Firebase`, `Figma`, `FlutterFlow`
