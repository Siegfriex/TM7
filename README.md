<div align="center">
  <h1>TM7 | AI 시대, 기업은 어떤 신입을 요구하는가?</h1>
  <p><strong>Recruitment Text Mining · Data Construction &amp; Exploratory Analysis</strong></p>
  <p>홍익대학교 산업·데이터공학부 · 2026학년도 2학기 텍스트마이닝 7조</p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.12.3-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Tested Python 3.12.3">
    <img src="https://img.shields.io/badge/pandas-3.0.3-150458?style=flat-square&amp;logo=pandas&amp;logoColor=white" alt="Tested pandas 3.0.3">
    <img src="https://img.shields.io/badge/NumPy-2.4.6-4DABCF?style=flat-square&amp;logo=numpy&amp;logoColor=white" alt="Tested NumPy 2.4.6">
    <img src="https://img.shields.io/badge/PyArrow-24.0.0-536A87?style=flat-square" alt="Tested PyArrow 24.0.0">
    <img src="https://img.shields.io/badge/Matplotlib-3.11.0-375C79?style=flat-square" alt="Tested Matplotlib 3.11.0">
    <img src="https://img.shields.io/badge/JupyterLab-4.6.0-F37626?style=flat-square&amp;logo=jupyter&amp;logoColor=white" alt="Tested JupyterLab 4.6.0">
  </p>
  <p>
    <img src="https://img.shields.io/badge/Period-2020.01%E2%80%932026.07-526D82?style=flat-square" alt="Observation period 2020.01–2026.07">
    <img src="https://img.shields.io/badge/Period_A-2020%E2%80%932023-71889C?style=flat-square" alt="Period A 2020–2023">
    <img src="https://img.shields.io/badge/Period_B-2024%E2%80%932026.07-185F7A?style=flat-square" alt="Period B 2024–2026.07">
    <img src="https://img.shields.io/badge/Data-69%2C354_postings-387B82?style=flat-square" alt="69,354 postings in the internal dataset">
    <img src="https://img.shields.io/badge/Primary-44%2C419_postings-387B82?style=flat-square" alt="44,419 primary analysis postings">
    <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?style=flat-square&amp;logo=jupyter&amp;logoColor=white" alt="Jupyter Notebook">
  </p>
  <p>
    <img src="https://img.shields.io/badge/Status-Research_in_progress-64748B?style=flat-square" alt="Research in progress">
    <img src="https://img.shields.io/badge/Corpus-Restricted_access-9A6338?style=flat-square" alt="Corpus restricted access">
    <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Code license MIT"></a>
  </p>
</div>

> **개요** 2026-12-03 기준 데이터 구축 및 전처리 관련 연구용 코드베이스. 본 연구의 의미 분석을 위한 문서 코퍼스를 구축함. 

## 01. Overview

생성형 AI가 확산되는 시기, 기업의 신입·인턴 채용공고에는 어떤 변화가 나타나는가? 본 연구는 링커리어(Linkareer)의 전체 직무 채용공고에서 플랫폼 직접 관측정보와 HTML 및 OCR 평문을 결합하고, 양 기간에 관측된 공통기업명 그룹을 중심으로 모집구조·요구 표현·업무 내용의 차이를 분석한다.

- **RQ1.** 신입·인턴 모집구조와 기업·직무별 공고 분포는 어떻게 달라지는가?
- **RQ2.** 기술, 경험, 학력 및 자격 관련 표현은 어떻게 달라지는가?
- **RQ3.** 담당업무와 기술 표현의 공동출현 및 잠재 의미 구조는 어떻게 달라지는가?

2024년 1월은 조작적 정의에 의한 비교시점이다. 현재 산출물은 연구용 코퍼스와 탐색적 분석 인터페이스이다.

## 02. Dataset

| Metric | Value |
|---|---:|
| 원본 수집 공고 | 133,714 |
| 연구용 보유 공고 | 69,354 |
| 보유 기업명 그룹 | 3,503 |
| 주 분석 공고 | 44,419 |
| 주 분석 공통기업명 그룹 | 2,996 |
| 관측기간 | 79개월 |
| 통합 전문 | 155,363,389 Unicode 문자 |
| 자료 구조 | 4 CSV / 결합 17열 |
| 내부 CSV 규모 | 757,415,237 bytes |

| 비교기간 | 범위(KST 마감월) | 개월 | 보유 공고 | 주 분석 공고 |
|---|---|---:|---:|---:|
| A | 2020.01–2023.12 | 48 | 36,971 | 22,187 |
| B | 2024.01–2026.07 | 31 | 32,383 | 22,232 |

- 주 분석 집단은 플랫폼 `job_types`에 `NEW` 또는 `INTERN`을 포함하고 `EXPERIENCED`가 없으며, 월내 중복 차수가 0이고 HTML/OCR 양쪽 평문이 존재하는 공고 중 양 기간 공통기업명 그룹에 해당하는 집합이다.
- 경력 혼합 모집과 한쪽 채널 자료도 보조분석을 위해 내부 자료에 보존한다.

> - 자료는 조건부 관측 집합이며 국내 전체 채용시장에 대한 확률표본이 아니다. 
<!-- FIG F02 삽입 위치. 실제 파일 생성·검수·공개 승인 후 아래 주석을 제거한다.
<p align="center"><img src="assets/figures/fig_f02.svg" width="850" alt="Cohort selection from observed postings to the primary analysis"></p>
<p align="center"><sub>Figure F02. 연구용 보유 집단 및 주 분석 집단 선정 과정.</sub></p>
-->

## 03. Data Construction

```mermaid
flowchart TD
    A[Linkareer calendar index and detail pages] --> I[Original posting ID and selected source version]
    I --> M[Activity metadata]
    I --> H[HTML body extraction]
    I --> O[Existing OCR records]
    H --> N[Unicode NFC and whitespace normalization]
    O --> N
    N --> B[HTML / OCR / combined body]
    M --> S[Period and recruitment scope / common firms]
    B --> S
    S --> D[Nonempty body and within-month duplicate order]
    D --> C[(Four research CSV files)]
    C --> E[Metadata and corpus EDA]
    E --> P[Primary and auxiliary cohorts]
    P -. Future research .-> R[Lexical / semantic analysis and LSA]
```

- 원본 상세 페이지의 `Activity` 객체에서 직접 관측변수를 추출하고, `detailText`가 참조하는 HTML 본문과 기존 OCR을 공고 ID 기준으로 결합한다. 
- Unicode NFC, 줄바꿈, 공백만 기초 정규화하며 문서 안의 반복 표현도 보존한다.
-  OCR의 인식 순서만 사용하여 본문 텍스트를 추출 및 배치하였으며, 이미지 내부 x, y 공간 배치를 복원하거나 이를 위한 별도의 작업은 수행하지 않았다.

형태소 분석, 불용어 제거, 자동 섹션 분류, 의미 라벨링 및 TF-IDF/LSA는 현 데이터 구축에 포함하지 않았다.

## 04. Data Model

| Internal file | Rows | Columns | Description |
|---|---:|---:|---|
| `postings.csv` | 69,354 | 14 | 공고 메타데이터, PK |
| `text_html_ocr.csv` | 59,208 | 4 | HTML + OCR 평문 |
| `text_html_only.csv` | 9,319 | 4 | HTML 평문만 확보 |
| `text_ocr_only.csv` | 827 | 4 | OCR 평문만 확보 |

```mermaid
erDiagram
    POSTINGS ||--o| TEXT_HTML_OCR : posting_id
    POSTINGS ||--o| TEXT_HTML_ONLY : posting_id
    POSTINGS ||--o| TEXT_OCR_ONLY : posting_id
    POSTINGS {
        string posting_id PK
        string company_name
        string analysis_month
        json job_types
        int duplicate_no
        string text_route
    }
    TEXT_HTML_OCR {
        string posting_id PK,FK
        string html_text
        string ocr_text
        string body_text
    }
    TEXT_HTML_ONLY {
        string posting_id PK,FK
        string html_text
        string ocr_text
        string body_text
    }
    TEXT_OCR_ONLY {
        string posting_id PK,FK
        string html_text
        string ocr_text
        string body_text
    }
```

ERD의 기본표 속성은 표시 편의를 위해 일부만 열거했다. 세 본문표는 서로 배타적이고 합집합이 기본표 PK와 정확히 일치한다. 결합하면 공고 1건이 1행이며 고유 컬럼은 17개다.

| 기본 변수 | feature |
|---|---|
| 식별·기업·시간 | `posting_id`, `title`, `company_name`, `analysis_month` |
| 모집·데이터 구성 | `job_types`, `duplicate_no`, `text_route`, `platform_recruit_type` |
| 기업형태·직무·지역 | `organization_type`, `categories`, `root_categories`, `regions` |
| 추가 관측 | `recruit_scale`, `education_level` |
| 본문 | `html_text`, `ocr_text`, `body_text` |

모집유형, 직무, 지역은 복수값을 가질 수 있는 배열이다. 상세한 인코딩 또는 변수 정의는 내부 .md에 명시해 두었다.

## 05. Exploratory Data Analysis

기초 EDA는 자료의 기술통계기반, 시간 및 기업별 관측 구조 - 모집유형과 직무의 다중 라벨 분포 - 필드 확보율, 채널별 본문 길이와 문자 비중을 대상으로 한다.

| Text Source | Documents | Share |
|---|---:|---:|
| HTML + OCR(H+O) | 59,208 | 85.37% |
| HTML only(H) | 9,319 | 13.44% |
| OCR only(O) | 827 | 1.19% |

통합 본문의 중앙값은 1,534자, 최대 길이는 47,692자이다. OCR은 HTML/OCR 문자 합계의 약 83.19%를 차지한다.

<!-- F14, F15: 승인된 집계 이미지가 실제 존재하는 경우에만 활성화.
<p align="center"><img src="assets/figures/fig_f14.svg" width="850" alt="Text availability and character contribution"></p>
<p align="center"><img src="assets/figures/fig_f15.svg" width="850" alt="Document length distributions by channel and period"></p>
-->

## 06. Notebooks & Reproducibility

| Notebook | Purpose |
|---|---|
| `MAIN_READ.ipynb` | 연구 범위, 데이터 사전, PK/FK, 공고 단위 분석자료 |
| `01_METADATA_EDA.ipynb` | 시계열, 기업 집중도, 모집유형, 기업형태, 직무·지역 분포 |
| `02_CORPUS_EDA.ipynb` | 텍스트 길이, 확보 경로, 문자 비중 및 문맥 탐색 |
| `03_RESEARCH_STARTER.ipynb` | 주·보조 집단 선택, 지정 문자열 DF 및 기간 비교 |


**Tested environment (통합 시험 보고 기준)**

| Component | Version |
|---|---|
| OS | WSL2 / Ubuntu 24.04 |
| Python | 3.12.3 |
| pandas | 3.0.3 |
| NumPy | 2.4.6 |
| PyArrow | 24.0.0 |
| Matplotlib | 3.11.0 |
| JupyterLab | 4.6.0 |
| ipykernel | 7.3.0 |
| nbconvert | 7.17.1 |

 위 뱃지는 최신 내부 통합 시험 환경을 나타낸다. 최종 공개 코드와 `requirements.txt`의 일치 여부는 커밋 전에 확인한다.

## 07. Repository Layout & Quick Start

다음은 코드·문서 공개 시 적용할 목표 구조다.

```text
TM7/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── DATA_DICTIONARY.md
├── MAIN_READ.ipynb
├── 01_METADATA_EDA.ipynb
├── 02_CORPUS_EDA.ipynb
├── 03_RESEARCH_STARTER.ipynb
├── src/                       # approved data loading and cohort code
├── reference/                 # approved schema and aggregate reference only
├── docs/                      # approved specification and figure register
├── scripts/                   # reproducible figure generation, after review
└── assets/figures/             # approved aggregate figures only
```

코드·의존성 파일이 공개된 후, 적법한 접근권을 가진 내부 연구자만 실제 데이터로 실행할 수 있다.

```bash
git clone https://github.com/Siegfriex/TM7.git
cd TM7
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export TM7_MODE=full_dataset
export TM7_DATA_DIR=/path/to/authorized/local/csv_folder
jupyter lab
```

`TM7_DATA_DIR`은 로컬 CSV 4개가 있는 디렉터리다. 데이터를 저장소에 복사할 필요가 없다. MAIN_READ부터 실행하고, 한 번에 한 Notebook 커널만 유지하는 것을 권장한다.

## 08. Limitations & Data Access

- 단일 플랫폼 및 조건부 공통기업명 그룹에 대한 관측 연구다. 기업명 그룹은 법인 고유 ID가 아니다.
- 공고의 명목 모집유형은 '링커리어'에서 수집한 분류값에 대응되며, 의미론적 실제 무경력 지원 가능 여부나 고용형태의 동치는 아니다. `platform_recruit_type`은 모집 마감 방식이다.
- 직무 태그는 복수 부착되며 배타적 직무나 채용인원에 대응하지 않는다.
- 학력정보 확보율과 모집규모 원값 형식은 기간별로 다르다. 이를 학력 요구 또는 실제 인원 변화로 직접 해석하지 않는다.
- OCR 대상과 수집 조건이 연도별로 다르며 인식 정확도(CER/WER)는 본 데이터 구축에서 측정하지 않았다.
- 단순 표현 출현율은 실제 필수요건·우대조건 여부나 AI 도입 효과를 의미하지 않는다. -> 향후 연구 계획대상.

## 09. License & Attribution

저장소의 자체 작성 코드 및 문서에 대해서는 기존 [MIT License](LICENSE)를 따른다. 

Data source: [Linkareer](https://linkareer.com). 본 프로젝트는 독립적인 학술 연구이며 플랫폼의 공식 데이터 제품이 아니다.
