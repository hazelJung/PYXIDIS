# 🏥 PYXIDIS: AI-Driven Digital Twin for Clinical Trials

**AI 기반 약물성(PK) 예측 및 가상 임상시험 최적화 플랫폼**

PYXIDIS(Pyxidis)는 신약 개발 초기 단계에서 약물의 **독성(Toxicity)**과 **약동학(PK, Pharmacokinetics)** 특성을 AI로 예측하고, **가상 코호트(Virtual Cohort)** 시뮬레이션을 통해 임상시험 성공 확률을 높이는 디지털 트윈 플랫폼입니다.

---

## 🏗️ System Architecture (시스템 아키텍처)

이 프로젝트는 크게 **Web Application (사용자 인터페이스)**과 **AI Core (예측 및 시뮬레이션 엔진)**로 구성되어 있습니다.

### 📊 System Flow Diagram

```mermaid
graph TD
    User((User)) -->|Browser| Frontend["Web Dashboard (HTML/JS)"]
    Frontend -->|HTTP Request| Backend["FastAPI Backend (app/)"]
    
    subgraph "Web Application (app/)"
        Backend -->|Router| ProjectRouter["routers/projects.py"]
        Backend -->|Concept| OptEngine["Optimization (Recommendation)"]
        Backend -->|Router| CohortRouter["routers/cohorts.py"]
        Backend -->|Router| INDRouter["routers/ind_agent.py"]
        
        CohortRouter ~~~ OptEngine
    
    end
    
    subgraph "AI Core (pyxidis/)"
        ProjectRouter -->|Import| PyxidisModels["pyxidis/models.py<br/>(PKSmartPipeline)"]
        CohortRouter -->|Import| MPBPK["pyxidis/mpbpk_engine.py<br/>(mPBPK Engine)"]
        OptEngine -->|Script| RecEngine["pyxidis/recommendation_engine.py"]
        
        PyxidisModels -->|Load| JoblibModels["models/*.joblib"]
        MPBPK -->|Load| CYP2D6["pyxidis/parse_cyp2d6.py"]
        
        MPBPK ~~~ RecEngine
    end
    
    subgraph "Inference & Training Scripts"
        CLI["inference/pk_predict.py"] -->|Import| PyxidisModels
        Train["training/pk_train.py"] -->|Train| JoblibModels
    end
    
    INDRouter -->|API Call| LLM["Google Gemini API"]
    Backend ~~~ PyxidisModels
```

---

## 📂 Project Structure (프로젝트 구조)

주요 디렉토리와 파일의 역할은 다음과 같습니다.

```
PKSmart/
├── app/                            # 🌐 Web Application (FastAPI)
│   ├── main.py                     # 서버 진입점 (App Main Entry)
│   ├── database.py                 # SQLite DB 연결 및 세션 관리
│   ├── models.py                   # ORM 모델 (Projects, Cohorts 등 DB 스키마)
│   ├── routers/                    # API 엔드포인트 정의
│   │   ├── projects.py             # 약물 입력 및 AI 예측 실행
│   │   ├── cohorts.py              # 가상 코호트 생성 및 시뮬레이션
│   │   └── ind_agent.py            # IND 보고서 생성 (LLM 연동)
│   └── templates/                  # Frontend UI (Jinja2 HTML)
│       ├── project_results.html    # PK/Tox 예측 결과 시각화
│       ├── cohort_detail.html      # 가상 임상 시뮬레이션 대시보드
│       └── ind_generator.html      # IND 문서 생성 UI
│
├── pyxidis/                        # 🧠 AI Core Engine (핵심 로직)
│   ├── features.py                 # 분자 구조(SMILES) → 수치 데이터 변환 (RDKit/Mordred)
│   ├── models.py                   # 학습된 모델 로드 및 추론 파이프라인 (PKSmartPipeline)
│   ├── mpbpk_engine.py             # mPBPK 미분방정식 솔버 & 가상 환자 생성
│   ├── recommendation_engine.py    # 임상 성공 확률(PoS) 계산 및 최적화 추천
│   └── cyp2d6/                     # 유전체 데이터 처리 (PharmVar)
│
├── inference/                      # 🏃‍♂️ 실행 스크립트 (CLI/배치용)
│   ├── pk_predict.py               # 단일 약물 예측 스크립트
│   └── run_pbpk_study.py           # 가상 임상 전체 파이프라인 실행
│
├── training/                       # 🏋️‍♂️ 모델 학습 스크립트
│   ├── pk_train.py                 # PK 파라미터 예측 모델 학습
│   ├── train_ld50.py               # 급성 독성(LD50) 모델 학습
│   └── train_tox.py                # Tox21 12종 독성 모델 학습
│
├── models/                         # 💾 학습된 모델 파일 (.joblib)
├── data/                           # 📂 학습 및 결과 데이터
└── Dockerfile                      # 배포용 Docker 설정
```

---

## 🧠 AI Modeling & Simulation (A-Z)

이 플랫폼의 핵심인 AI 모델링과 시뮬레이션 과정에 대한 상세 설명입니다.

### 1. Data Collection & Preprocessing (데이터 수집)
- **PK 데이터**: Lombardo et al. (2018) 등의 공개 데이터셋에서 수집된 in vivo PK 파라미터(VDss, CL, f_u, t1/2). (Rat, Dog, Monkey, Human 데이터)
- **독성 데이터**: NIH Tox21 Challenge 데이터셋 (12개 생물학적 경로 독성) 및 LD50 급성 독성 데이터.
- **유전체 데이터**: PharmVar 데이터베이스의 CYP2D6 대사 유전형 데이터.

### 2. Feature Engineering (피처 엔지니어링)
- **입력**: 약물의 SMILES 코드 (예: 아스피린 `CC(=O)Oc1ccccc1C(=O)O`)
- **변환**: `pyxidis/features.py`에서 **RDKit**과 **Mordred** 라이브러리를 사용해 분자의 물리화학적 특성(분자량, LogP, TPSA 등)을 1,600개 이상의 수치형 벡터로 변환합니다.

### 3. Predictive Modeling (예측 모델링)
- **PK 예측 (`training/pk_train.py`)**: 
  - LightGBM, XGBoost, SVR의 앙상블 모델을 사용.
  - 동물 데이터를 활용해 인간의 PK 파라미터(Clearance, Volume of Distribution)를 예측하는 **종간 외삽(Interspecies Scaling)** 기법 적용.
- **독성 예측 (`training/train_tox.py`)**:
  - 12가지 독성 경로(간 독성, 심장 독성 등)에 대해 각각 Random Forest/XGBoost 분류 모델 학습.
  - 급성 독성(LD50)은 회귀 모델로 예측.

### 4. mPBPK Simulation (가상 임상 시뮬레이션)
- **엔진**: `pyxidis/mpbpk_engine.py` (minimal Physiologically Based PK)
- **원리**: 인체를 간, 혈액, 기타 조직의 구획(Compartment)으로 나누고 약물의 이동을 미분방정식으로 계산합니다.
- **가상 코호트 (Virtual Cohort)**:
  - NHANES(미국 국민건강영양조사) 데이터를 기반으로 인종, 성별, 연령에 따른 생리학적 특성(키, 몸무게, 장기 크기 등)을 가상 생성.
  - 상관관계(Covariance)를 유지하여 현실적인 가상 환자 1,000명 이상을 생성.
  - 유전형(Genotype)에 따른 약물 대사 속도 차이를 수식에 반영.

### 5. Clinical Optimization (임상 최적화)
- **Go/No-Go 결정**: 예측된 독성 확률과 유효 농도(Therapeutic Window)를 비교.
- **최적 용량 추천**: 시뮬레이션 결과에서 치료 효과는 극대화하고 부작용(독성 농도 도달)은 최소화하는 용량을 탐색.

---

## � How to Run (실행 방법)

### 1. 로컬 환경에서 실행
```bash
# 가상환경 생성 및 패키지 설치
python -m venv .venv
source .venv/bin/activate  # Windows: .\.venv\Scripts\activate
pip install -r requirements.txt

# 웹 서버 실행
uvicorn app.main:app --reload
```
브라우저 접속: `http://localhost:8000`

### 2. 모델 학습 (재학습 필요 시)
```bash
# 독성 모델 학습
python training/train_tox.py

# PK 모델 학습
python training/pk_train.py
```

### 3. Docker 실행
```bash
docker build -t pksmart .
docker run -p 8000:8000 pksmart
```

---

## 📝 License
This project is created for the Big Project (AIVLE School).
All rights reserved by the development team.
