# ask2026-network-pricing

- **한 줄 요약**: ASK 2026 은상 및 확장 연구 · 강화학습(MDP·SLA 제약 CMDP) 기반 5G 네트워크 슬라이싱 동적 과금 최적화
- **수행 시기 / 형태**: `2026.01 – 2026.07` · 학부생 학술대회 제1저자 연구 및 학술지 확장 공동 연구
- **본인 담당**: [ASK 2026 단독 제1저자] 외생 MDP 환경 정식화·PPO/SAC/TD3 실험·논문 집필 / [KTCCS 확장 공동 초안] 내생 QoS·PPO-Lagrangian CMDP 모델링, GP-UCB 정적 오라클 대조 실험 및 다중 OS CI 분기 구현
- **핵심 스택**: `PyTorch` · `Stable-Baselines3` · `Gymnasium`

## 연계 논문 및 학술 성과
- **ASK 2026 학부생논문경진대회 은상 수상작** (`2026.05`, 한국정보처리학회 · **제1저자 구두발표** · [논문 원문 `KIPS_C2026A0229`](https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0229F))
  - **논문명**: 「강화학습 기반 5G 네트워크 슬라이싱의 Three-Part Tariff 동적 가격 최적화」
  - **연구 범위 및 결과**: 외생 QoS 비제약 연속 가격 MDP 정식화, 이탈 배수 `m=3`에서 `PPO`가 초기 최고가 고정 정책 대비 순보상 `+105.8%`(`p < 0.001`) 기록 및 `m=1` 비유의 경계 동시 보고
- **학술지 확장 후속 연구 (KTCCS 투고 공동 작업 초안)**
  - **내생 QoS · CMDP 모델링**: `가격 → 가입자 → 트래픽 부하 → QoS` 피드백 루프 내생화 및 누적 SLA 위반 제약(`PPO-Lagrangian`) 정식화
  - **검증 및 설계 경계**: 보정된 정적 오라클(`GP-UCB` BO) 대조를 통해 정상 수요 구간의 정적 균형 가격 수렴 조건(`m=3` 기준 비제약 `PPO` 대비 `+3.1%`)과 고이탈 구간 SLA 만족률 하락(`m=1: 0.99 → m=3: 0.93 → m=5: 0.54`) 제어를 위한 CMDP 제약 최적화 필요 경계 규명(코드 내 `feasibility probe` 및 `1,440` 스텝 `λ` 갱신 회귀 테스트 기준)

## 핵심 기능
- **외생·내생 QoS 5G 슬라이싱 Gymnasium 환경(`src/env/`)**: URLLC·eMBB 슬라이스 가입자·부하·직전 QoS 상태와 기본료·초과요금 연속 행동을 지원하는 MDP/CMDP 시뮬레이터
- **페어드 다중 시드 통계 평가(`src/train/`)**: 학습 시드(7개)·평가 시드(20개) 분리 대응 표본 검정 및 근시안 대조군(`γ=0`)·`GP-UCB`·`Oracle MPC` 비교 오케스트레이터

## 핵심 트러블슈팅 및 검증
- **CMDP 보상-비용 스케일 보정 및 학술대회 환경 비트단위 회귀 검증**
  - **원인**: 내생 부하 도입 시 보상 스케일과 SLA 위반 비용 불균형으로 라그랑주 승수(`λ`)가 발산하거나 기존 발표 논문 외생 환경 재현성이 훼손될 위험 확인
  - **해결**: `run_feasibility_probe` 실행 가능성 보정 프로브, `1,440` 스텝 `λ` 갱신 회귀 테스트 및 ASK 2026 발표 논문 환경 비트단위 출력 일치 테스트 구축
- **비대화형 헤드리스 CI 러너의 선택 의존성(`tqdm`·`rich`) 이식성 결함 해결**
  - **원인**: 비대화형 CI 환경에서 미선언 선택 의존성(`tqdm`·`rich`) 임포트 시 스모크 학습이 즉시 중단되는 결함 확인
  - **해결**: `src/train/progress.py` 내 `sys.stdout.isatty()`·`importlib.util.find_spec` 동시 분기 및 3 OS × Python 3.10/3.12 CI 매트릭스 워크플로 구성(선택 의존성 방어 분기 코드 검증 기준)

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
- 공개 스냅샷은 재현 코드·회귀 테스트 중심이며 대용량 원시 결과 JSON·체크포인트는 제외
