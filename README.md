# ask2026-network-pricing

> ASK 2026 은상 · SLA 제약 강화학습 기반 5G 네트워크 슬라이싱 동적 과금 최적화

- **수행 시기 / 형태**: `2026.01 – 2026.07` · ASK 2026 제1저자 및 학술지 확장 공동 연구 저장소
- **핵심 스택**: `PyTorch` · `Stable-Baselines3` · `Gymnasium`

## 연계 논문 및 학술 성과
- **ASK 2026 학부생논문경진대회 은상** (`2026.05`, 한국정보처리학회 · **제1저자 구두발표** · [논문 원문 `KIPS_C2026A0229`](https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0229F))
  - **논문명**: 「강화학습 기반 5G 네트워크 슬라이싱의 Three-Part Tariff 동적 가격 최적화」
  - **문제 및 실험**: URLLC·eMBB 슬라이스 연속 요금 결정 MDP 정식화, 이탈 배수 `m=3`에서 `PPO`가 초기 최고가 고정 정책 대비 순보상 `+105.8%`(`p < 0.001`) 달성 및 `m=1` 비유의 경계 함께 보고
- **학술지 확장 후속 연구 (KTCCS 투고 공동 작업 초안)**
  - **내생 QoS · CMDP 확장**: `가격 → 가입자 → 트래픽 부하 → QoS` 루프 내생화 및 누적 SLA 위반 제약(`PPO-Lagrangian`) 정식화, 고이탈 구간 SLA 만족률 하락 경계(`m=1: 0.99`, `m=3: 0.93`, `m=5: 0.54`) 규명
  - **강력 정적 오라클 대조 경계**: 보정된 베이지안 최적화 상수 가격 오라클(`GP-UCB`) 대조 시 `m=3`에서 비제약 `PPO`보다 `+3.1%` 높은 보상(`m=5, 10` 유사)을 확인해 초기 단순 고정가 대비 개선(`+105.8%`)을 일반적 동적 가격 우위로 과장 해석하지 않도록 경계 정립

## 핵심 기능
- **외생·내생 QoS 5G 슬라이싱 Gymnasium 환경(`src/env/`)**: 슬라이스별 가입자·부하·직전 QoS 상태와 기본료·초과요금 연속 행동을 지원하는 MDP/CMDP 시뮬레이터
- **다중 시드 대응 표본 평가(`src/train/`)**: 학습 시드(7개)·평가 시드(20개) 분리 페어드 검정, 근시안 대조군(`γ=0`)·`GP-UCB`·`Oracle MPC` 비교 오케스트레이터

## 핵심 트러블슈팅 및 검증
- **CMDP 보상-제약 비용 스케일 불균형 보정 및 학술대회 환경 비트단위 회귀 검증**
  - **원인**: 내생 부하 도입 시 보상 스케일과 SLA 위반 비용 간 불균형으로 라그랑주 승수(`λ`)가 발산하거나 기존 학술대회 외생 환경 재현성이 깨질 위험 확인
  - **해결**: `run_feasibility_probe` 사전 실행 가능성 보정 증명서와 `1,440` 스텝 `λ` 갱신 회귀 테스트를 구축하고, 기존 ASK 2026 발표 논문 환경과의 비트단위 출력 일치 테스트로 하위 재현성 보장
- **비대화형 다중 OS CI 러너의 선택 의존성(`tqdm`·`rich`) 충돌 해결**
  - **해결**: `src/train/progress.py`에서 `sys.stdout.isatty()`와 `importlib.util.find_spec`을 동시 검사해 Ubuntu·macOS·Windows 헤드리스 CI 스모크 학습 중단 해소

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
├── src/train/     # PPO/SAC/TD3 · PPO-Lagrangian · GP-UCB · Oracle MPC · 통계 검정
├── src/scripts/   # 실험 오케스트레이터 · 보정 프로브 · 이탈 민감도 스윕 · 논문 그림 재현
└── tests/         # 논문 환경 비트단위 일치 · 내생 QoS · CMDP 승수 갱신 단위 테스트
```
