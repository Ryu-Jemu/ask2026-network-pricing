# ask2026-network-pricing

> ASK 2026 은상 · SLA 제약 강화학습 기반 5G 네트워크 슬라이싱 동적 과금 최적화

- **수행 시기 / 형태**: `2026.01 – 2026.07` · 제1저자 연구 코드
- **핵심 스택**: `PyTorch` · `Stable-Baselines3` · `Gymnasium`

## 연계 논문 및 학술 성과
- **학술대회 게재 · 은상 수상 (ASK 2026, 제1저자)**
  - **논문명**: 「강화학습 기반 5G 네트워크 슬라이싱의 Three-Part Tariff 동적 가격 최적화」 (`KIPS_C2026A0229`, [원문](https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0229F))
  - **핵심 내용**: URLLC·eMBB 슬라이스의 가입자 유입·이탈과 외생 QoS를 반영한 연속 가격 결정 MDP 정식화 및 이탈 민감도(`m`) 조건별 `PPO`·`SAC`·`TD3`·고정 정책 비교(`m=3`에서 `PPO`가 최고가 고정 정책 대비 순보상 `+105.8%`, `p < 0.001` / `m=1` 비유의 경계 함께 보고)
- **학술지 확장 연구 (KTCCS 투고 진행)**
  - **핵심 내용**: `가격 → 가입자 → 트래픽 부하 → QoS` 피드백 루프를 내생화하고 누적 SLA 위반을 제약 MDP(CMDP)로 확장, `PPO-Lagrangian`과 정적 오라클(`GP-UCB`·`Oracle MPC`)의 조건별 SLA 만족률(`m=1: 0.99`, `m=3: 0.93`, `m=5: 0.54`) 한계 규명

## 핵심 기능
- **5G 슬라이싱 동적 과금 MDP·CMDP 환경**: 두 슬라이스 가입자 수와 직전 QoS를 상태로, 기본료·초과 요금을 연속 행동으로 정의한 Gymnasium 시뮬레이터
- **페어드 다중 시드 통계 평가**: 학습 시드(7개)와 평가 시드(20개)를 분리한 대응 표본 비교 및 근시안 대조군(`γ=0`) 대비 장기 의사결정 기여 분리 검증

## 핵심 트러블슈팅 및 검증
- **비대화형 CI 환경의 선택 의존성(`tqdm`·`rich`) 누락으로 인한 학습 스모크 테스트 실패**
  - **원인**: GitHub Actions 헤드리스 러너(Ubuntu·macOS·Windows × Python 3.10·3.12)에서 진행바 패키지 미설치 시 `PPO-Lagrangian` 스모크 훈련이 예외로 중단되는 문제 발생
  - **해결**: `src/train/progress.py`에서 `sys.stdout.isatty()`와 `importlib.util.find_spec`을 함께 검사해 패키지·TTY가 모두 있을 때만 진행바를 활성화하고, `1,440` 스텝 라그랑주 승수 갱신 회귀 테스트 및 발표 논문 환경 비트단위 일치 테스트 구성

## 빠른 실행
```bash
pip install -r requirements.txt
python -m pytest tests/ -q
python -m src.scripts.run_feasibility_probe
python -m src.train.run_multi_seed
```

## 디렉터리 구조
```text
├── src/env/       # 외생·내생 QoS 및 SLA 제약(CMDP) 5G 슬라이싱 Gymnasium 환경
├── src/train/     # PPO/SAC/TD3 · PPO-Lagrangian · GP-UCB · MPC · 통계 검정
├── src/scripts/   # 실험 오케스트레이터·이탈 민감도 스윕·논문 그림 재현
└── tests/         # 환경 회귀·내생 QoS·CMDP 비용·베이스라인 단위 테스트
```
