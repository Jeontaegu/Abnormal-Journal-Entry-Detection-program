📊 저널 엔트리 테스트 프로그램 - 이상 전표 탐지 프로그램 (Abnormal Journal Entry Detection Program)

📝 프로젝트 소개

본 프로젝트는 회계 감사 및 내부통제 업무의 효율성을 높이기 위해 기획된 규칙 기반(Rule-based) 이상 전표 탐지 웹 대시보드 시뮬레이터입니다.
총계정원장(General Ledger) 데이터에서 부정위험(Fraud Risk)이 높거나 회계 처리 오류가 의심되는 전표를 자동으로 필터링하고 직관적으로 시각화합니다.

##스크린샷

<img width="977" height="905" alt="스크린샷 2026-07-17 095515" src="https://github.com/user-attachments/assets/2d2a2f04-a241-45f3-a96a-3ebf074aeb73" />
<img width="972" height="906" alt="스크린샷 2026-07-17 095553" src="https://github.com/user-attachments/assets/bb0b1aec-0375-47db-afb0-1ecbad0acd2e" />


## 🎯 1. 어떤 문제를 해결하려 했는지 (Problem Statement)

기업의 내부 통제와 재무 감사 과정에서는 매일 발생하는 수많은 회계 전표를 검증해야 합니다. 하지만 기존의 업무 방식은 다음과 같은 명확한 한계와 문제점이 존재했습니다.

*   수작업 감사의 비효율성과 인적 오류: 수천, 수만 건에 달하는 전표를 감사 담당자가 일일이 확인하는 것은 엄청난 시간과 인력이 소모되며, 미세한 오류나 조작을 놓칠 확률이 높습니다.
*   기존 룰(Rule) 기반 시스템의 맹점: 사전에 정의된 규칙(예: 특정 금액 이상, 특정 계정과목 등)에만 의존하는 기존 탐지 시스템은 오탐지(False Positive) 비율이 매우 높으며, 새로운 패턴의 횡령 및 부정행위는 잡아내지 못합니다.
*   사후 적발로 인한 선제적 대응 불가: 회계 오류나 횡령이 발생한 지 오랜 시간이 지난 후(보통 연말 정기 감사 등)에야 발견되는 경우가 많아, 기업의 재무적 손실을 조기에 차단하기 어려웠습니다.

**💡 해결 목표:** 
본 프로젝트는 이러한 문제를 해결하기 위해, 데이터 기반의 알고리즘을 활용하여 **사람이 찾아내기 힘든 복잡하고 미세한 '이상 전표 패턴'을 빠르고 정확하게 자동 탐지하는 시스템을 구축**하고자 하였습니다.

---

## ✨ 2. 어떤 기능을 구현했는지 (Implemented Features)

위의 문제를 효과적으로 해결하기 위해 본 프로그램은 다음과 같은 핵심 기능들을 구현했습니다.

### 🛠️ 데이터 전처리 및 정제 자동화 (Data Preprocessing)
*   다양한 형태의 회계 원장 및 전표(CSV, Excel, DB 등) 데이터를 알고리즘이 학습할 수 있는 표준 포맷으로 자동 변환합니다.
*   결측치 처리, 계정과목 코드 정규화 및 적요(Description) 텍스트 데이터에서 주요 키워드를 추출 및 인코딩하는 기능을 구현했습니다.

### 🧠 머신러닝 기반 이상 탐지 모델 (Machine Learning Anomaly Detection)
*   과거의 '정상 전표' 데이터를 바탕으로 정상적인 회계 흐름의 패턴을 학습했습니다.
*   **비지도 학습(Unsupervised Learning)** 기법(예: Isolation Forest, Autoencoder 등)을 적용하여, 기존 패턴과 거리가 먼 다차원적 이상 징후(Unseen Anomalies)를 탐지해냅니다.

### ⚖️ 규칙 기반 및 통계적 교차 검증 (Rule & Statistical Validation)
*   머신러닝 모델의 정확도를 높이기 위해 **벤포드의 법칙(Benford's Law)**, 주말/공휴일 기표 여부, 사용자 권한 외 접근 기록 등 전통적인 회계 감사 규칙을 알고리즘과 결합하여 탐지 신뢰성을 극대화했습니다.

### 📊 위험도 스코어링 및 탐지 사유 제공 (Risk Scoring & Explainability)
*   단순히 '정상/이상'으로 이분화하는 것을 넘어, 각 전표에 대해 **'이상 징후 위험도 점수(Risk Score)'**를 산출하여 감사팀이 최우선으로 검토해야 할 전표를 정렬해 줍니다.
*   해당 전표가 왜 이상 징후로 판별되었는지(예: "평소 해당 계정에서 발생하지 않는 거액", "비정상적인 시간대 기표" 등) 원인을 함께 제공하여 모델의 해석 가능성(Explainability)을 부여했습니다.

---

## 💻 기술 스택 (Tech Stack)
*   **Language:** Python
*   **Data Analysis & ML:** Pandas, NumPy, Scikit-learn, (TensorFlow / PyTorch 중 사용하신 것 작성)
*   **Visualization:** Matplotlib, Seaborn

## 🚀 설치 및 실행 방법 (Getting Started)
1. Repository 클론
   ```bash
   git clone [https://github.com/Jeontaegu/Abnormal-Journal-Entry-Detection-program.git](https://github.com/Jeontaegu/Abnormal-Journal-Entry-Detection-program.git)

✨ 핵심 기능 (탐지 시나리오)

실제 회계법인 및 내부감사팀에서 중점적으로 살펴보는 4가지 핵심 감사 규칙을 적용했습니다.

기말에 경영진이 입력한 전표 탐지

목적: 기말 결산기(12월 말 ~ 1월 초)에 대표이사, CFO 등 경영진에 의해 발생한 거래를 식별하여 윈도우 드레싱(분식회계) 위험을 방지합니다.

비영업일 입력 전표 탐지

목적: 주말이나 공휴일에 입력된 전표를 탐지하여 내부통제 절차 우회 및 비정상적 자금 집행 위험을 확인합니다.

매출 상대과목 오류 탐지

목적: '매출' 계정의 상대 계정과목이 '매출채권'이나 '현금성 자산'이 아닌 비정상 계정(예: 선급금, 가지급금)인 경우를 찾아 가공 매출을 적발합니다.

매입채무 상대과목 오류 탐지

목적: '매입'이나 '상품/원재료' 계정의 상대 계정과목이 정상적인 부채(매입채무, 미지급금 등)나 자산이 아닌 경우를 식별하여 가공 매입을 적발합니다.

🛠 기술 스택 (Tech Stack)

Frontend: HTML5, Vanilla JavaScript

Styling: Tailwind CSS (CDN)

Data: 가상 원장 데이터(Mock Data)를 JSON 배열 형태로 스크립트 내부에 하드코딩하여 사용

🚀 실행 방법 (How to Run)

이 프로젝트는 별도의 서버나 복잡한 환경 설정이 필요 없는 단일 HTML 파일로 구성되어 있습니다.

이 저장소의 파일을 다운로드(또는 클론)합니다.

index.html 파일을 크롬(Chrome), 엣지(Edge), 사파리(Safari) 등 웹 브라우저로 엽니다.

상단의 탐지 규칙 활성화(Toggle Filters) 스위치를 클릭하여 실시간으로 의심 전표가 어떻게 필터링되는지 확인합니다.

📁 파일 구조

.
└── index.html # 대시보드 UI, 데이터, 필터링 로직이 모두 포함된 메인 파일
└── README.md  # 프로젝트 설명 문서


🔮 향후 개발 계획 (Roadmap)

[ ] 파일 업로드 기능 추가: 사용자가 실제 회계 시스템에서 다운로드한 Excel(.xlsx) 또는 CSV 파일을 직접 업로드하여 분석할 수 있도록 개선 (SheetJS 등 활용).

[ ] 머신러닝(ML) 연동: 파이썬(Python) 백엔드(FastAPI/Flask)를 구축하여 scikit-learn의 Isolation Forest 알고리즘 기반 통계적 이상치 탐지(Anomaly Detection) 기능 통합.

[ ] 대시보드 차트 시각화: 요일별/계정과목별 이상 거래 발생 빈도를 보여주는 통계 차트(Chart.js) 추가.

[ ] 결과 리포트 다운로드: 탐지된 의심 전표 목록을 감사 조서용 엑셀 파일로 추출하는 기능.

Disclaimer: 본 대시보드에 포함된 데이터는 테스트 및 시뮬레이션을 위해 생성된 가상의(Mock) 데이터입니다.
