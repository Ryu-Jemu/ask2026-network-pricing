# ask2026-network-pricing

- **한 줄 요약**: ASK 2026 은상 및 확장 연구 · 강화학습(MDP·SLA 제약 CMDP) 기반 5G 네트워크 슬라이싱 동적 과금 최적화
- **수행 시기 / 형태**: `2026.01 – 2026.07` · 학부생 학술대회 제1저자 연구 및 학술지 확장 공동 연구
- **핵심 스택**: `PyTorch` · `Stable-Baselines3` · `Gymnasium`

## 연구 아키텍처 및 실험 결과 화면

| 내생 QoS · SLA 제약 동적 과금 피드백 구조 | 정책별 순보상 다중 시드 비교 (`m=1, 3, 5, 10`) | `m=3` 보상-SLA 파레토 및 라그랑주 승수(`λ`) 궤적 |
| :---: | :---: | :---: |
| <img src="docs/images/system-loop.png" width="265" alt="5G 네트워크 슬라이싱 내생 QoS 및 CMDP 구조" /> | <img src="docs/images/reward-comparison.png" width="265" alt="정책별 7시드 페어드 순보상 비교" /> | <img src="docs/images/pareto-sla-m3.png" width="265" alt="m=3 보상-SLA 파레토 트레이드오프" /> |

## 내 역할 및 수행 작업
- **역할**: ASK 2026 학술대회 단독 제1저자(문제 정의·환경 구현·실험·논문·구두발표) 및 KTCCS 학술지 확장 공동 연구 핵심 모델링·베이스라인 검증 담당
- **수행 작업**
  - **5G 슬라이싱 연속 과금 MDP · 내생 CMDP 시뮬레이터(`src/env/`)**: URLLC·eMBB 가입자 이탈과 트래픽 부하 기반 내생 QoS·누적 SLA 위반 비용을 반영한 Gymnasium 환경 설계·구현
  - **강화학습 및 강력 정적 오라클 대조 파이프라인(`src/train/`)**: `PPO`·`SAC`·`TD3`·`PPO-Lagrangian` 학습기와 `GP-UCB` 베이지안 최적화 오라클·`Oracle MPC`·근시안(`γ=0`) 대조군 및 7시드×20평가시드 대응 표본 통계 검정 구현
  - **보정 프로브 및 비트단위 회귀 CI(`src/scripts/`, `tests/`)**: `run_feasibility_probe` 제약 보정 검증기, `1,440` 스텝 `λ` 갱신 테스트 및 다중 OS 헤드리스 CI 워크플로 구축

## 연계 논문 및 학술 성과
- **ASK 2026 학부생논문경진대회 은상 수상** (`2026.05`, 한국정보처리학회 · **제1저자 구두발표** · [논문 원문 `KIPS_C2026A0229`](https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0229F))
  - **논문명**: 「강화학습 기반 5G 네트워크 슬라이싱의 Three-Part Tariff 동적 가격 최적화」
  - **핵심 성과**: 외생 QoS 연속 가격 MDP 정식화 및 이탈 배수 `m=3`에서 `PPO`가 초기 최고가 고정 정책 대비 순보상 **`+105.8%`(`p < 0.001`)** 달성(`m=1` 비유의 경계 동시 보고)
- **학술지 확장 후속 연구 (KTCCS 투고 공동 작업 초안)**
  - **핵심 내용**: `가격 → 가입자 → 부하 → QoS` 루프 내생화 및 SLA 제약 CMDP(`PPO-Lagrangian`) 확장, 정적 오라클(`GP-UCB`) 대조를 통한 알고리즘별 우위·한계 경계 정밀 규명

## 핵심 기능
- **Three-Part Tariff 연속 행동 공간 제어**: 슬라이스별 기본료·초과요금을 연속 행동으로 제어하며 가입자 이탈 민감도(`m`) 스윕 실험 지원
- **단일 오케스트레이터 재현 체계**: 중단 후 재실행 시 완료 스테이지를 건너뛰는 단계별 실험 스크립트(`run_journal_experiments.py`) 제공

## 문제 해결 과정 및 성과
- **초기 고정가 비교의 해석 편향 점검 및 CMDP 제약 최적화 경계 규명**
  - **문제 및 원인**: 학술대회 초기 고정가 기준선 대비 높은 개선율(`+105.8%`)만으로는 최적 정적 가격 대비 동적 정책의 실질 우위와 내생 부하 환경의 SLA 붕괴 위험을 분리할 수 없는 한계 확인
  - **해결 과정**: 내생 QoS 피드백과 `PPO-Lagrangian`을 도입하고, 보정된 `GP-UCB` 정적 오라클과 페어드 시드 조건에서 정밀 대조 수행
  - **검증 및 성과**: 정상 수요 구간의 정적 균형 수렴(`m=3`에서 보정 `GP-UCB`가 비제약 `PPO` 대비 `+3.1%`)과 고이탈 구간 SLA 만족률 하락(`m=1: 0.99 → m=3: 0.93 → m=5: 0.54`) 제어를 위한 CMDP 제약 최적화 필요 경계를 정량 규명(`run_feasibility_probe` 및 발표 논문 비트단위 일치 회귀 테스트 통과)
- **비대화형 다중 OS CI 러너의 선택 의존성(`tqdm`·`rich`) 중단 해결**
  - **문제 및 원인**: 헤드리스 CI 환경에서 미선언 진행바 패키지 임포트 시 스모크 학습이 예외로 중단되는 이식성 결함 발생
  - **해결 과정 및 성과**: `sys.stdout.isatty()`와 `importlib.util.find_spec` 동시 분기를 구현해 선택 의존성 없이도 학습·테스트가 완주되도록 개선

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
└── tests/ · docs/ # 논문 환경 비트단위 일치 · CMDP 회귀 테스트 및 실험 결과 플롯
```
- 공개 스냅샷은 재현 코드·회귀 테스트 중심이며 대용량 원시 결과 JSON·체크포인트는 제외
