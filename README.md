# AI 채용 공고 추천 챗봇 (Job Agent)

사람인 채용 공고를 모아 두고, "다음 주에 마감되는 RAG 신입 공고 찾아줘"처럼 말로 물으면 **관련 공고를 찾아 표와 추천 이유로 답하는 RAG(Retrieval-Augmented Generation) 챗봇**이다.
수집부터 화면까지 Google Cloud 위에 올렸고, 작업 기간은 2025-09-03 ~ 2025-09-17이다 (커밋 기준).

## 1. 프로젝트 개요

본문이 이미지로만 된 채용 공고는 글자만 모아서는 내용을 알 수 없다. 이 프로젝트는 이미지까지 글자로 바꿔 저장하고, 조건을 하나씩 고르는 대신 말로 물어 찾게 한다.

- **공고 자동 수집**: 사람인 검색 결과를 비동기로 모으고 상세 본문까지 저장한다
- **이미지 공고 OCR**: 본문이 이미지로 된 공고는 Google Vision API로 글자를 읽는다
- **질문 분석**: Gemini가 질문을 핵심 단어와 조건(지역 · 경력 · 마감일)으로 나눈다
- **검색 · 재정렬 · 답변**: Vertex AI RAG Engine이 찾은 공고를 Semantic Ranker로 다시 줄 세우고, Gemini가 표로 정리한다

<br>

## 2. 시스템 아키텍처 및 파이프라인

공고를 모아 색인하는 **수집 쪽**과, 질문에 답하는 **응답 쪽**이 따로 돈다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart TD
    A["Cloud Scheduler<br/>매일 오전 7시 실행"]
    B["크롤러 (Cloud Run Job)<br/>사람인 목록 · 상세 수집"]
    C["Vision API<br/>이미지 공고 글자 추출"]
    D["Cloud Storage<br/>JSONL 500건 단위 저장"]
    E["Vertex AI RAG Engine<br/>임베딩 · 색인"]
    F["Streamlit 채팅 화면"]
    G["FastAPI 서버<br/>POST /ask"]
    H["Gemini 1차 호출<br/>질문을 단어와 조건으로 분리"]
    I["검색 10건 + Semantic Ranker 재정렬"]
    J["Gemini 2차 호출<br/>표와 추천 이유 작성"]
    A --> B
    B -- "본문 100자 미만 + 이미지 있음" --> C --> D
    B --> D --> E
    F -- "질문" --> G --> H --> I --> J
    E -- "공고 문서" --> I
    J -- "답변" --> F
```

아래 그림은 Cloud SQL을 거치던 첫 구성이다. 지금 크롤러는 DB 없이 Cloud Storage로 바로 올린다.

<img width="1841" height="303" alt="프로젝트 흐름도" src="https://github.com/user-attachments/assets/154c7710-5087-4773-a165-c993770b8720" />

| 구성 요소 | 파일 | 역할 | 실행 위치 |
|---|---|---|---|
| 크롤러 | `crawler/main.py`, `crawler/scrapers/saramin.py`, `crawler/ocr.py` | 수집, OCR, 저장, RAG Engine으로 가져오기 | Cloud Run Job `job-crawler-saramin` |
| API 서버 | `rag/app.py`, `rag/rag_service/rag.py` | 질문 분석, 검색 · 재정렬, 답변 생성 | Cloud Run |
| 화면 | `streamlit/streamlit_app.py` | 채팅 UI, API 서버 호출 | Cloud Run |
| 자동 배포 | `.github/workflows/deploy.yaml` | `main`에 푸시하면 크롤러를 빌드해 배포 | GitHub Actions |

스케줄 설정과 API 서버 · 화면의 배포 설정은 저장소에 없다.

```
job-agent/
├─ crawler/
│  ├─ main.py                     # 수집 -> Cloud Storage 저장 -> RAG Engine 가져오기
│  ├─ ocr.py                      # Vision API로 이미지 속 글자 추출
│  └─ scrapers/
│     └─ saramin.py               # 사람인 목록 · 상세 페이지 수집
├─ rag/
│  ├─ app.py                      # FastAPI 서버 (GET /, POST /ask)
│  ├─ rag_service/
│  │  └─ rag.py                   # 질문 분석, 검색 · 재정렬, 답변 생성
│  ├─ extract_load.py             # MySQL 공고를 JSONL로 나눠 저장 (첫 구성의 적재)
│  ├─ load_to_ragengine.py        # 저장한 파일을 RAG Engine으로 가져오기 (첫 구성의 적재)
│  ├─ rag_main.py                 # 나누기 전 단일 파일 버전 (배포에 쓰지 않음)
│  ├─ Dockerfile                  # API 서버 이미지
│  └─ requirements.txt
├─ streamlit/
│  ├─ streamlit_app.py            # 채팅 화면
│  ├─ .streamlit/config.toml      # 서버 설정 (포트 8080)
│  ├─ Dockerfile                  # 화면 이미지
│  └─ requirements.txt
├─ .github/workflows/deploy.yaml  # 크롤러 자동 배포
├─ Dockerfile                     # 크롤러 이미지
└─ requirements.txt               # 크롤러 의존성
```

<br>

## 3. 기술 스택

**AI & Data**
- **LLM**: Gemini 2.0 Flash (`gemini-2.0-flash-001`). 질문 분석과 답변 생성에 모두 쓴다
- **검색**: Vertex AI RAG Engine, Semantic Ranker (`semantic-ranker-default@latest`), 임베딩 `text-embedding-004` (첫 구성의 적재 기준)
- **OCR**: Google Cloud Vision API
- **수집**: httpx 0.25.0, BeautifulSoup 4.12.2, asyncio

**App & Infra**
- **서버 · 화면**: Python 3.10, FastAPI, Uvicorn, Streamlit
- **저장**: Google Cloud Storage, Google Cloud SQL (MySQL, 첫 구성)
- **실행 · 배포**: Cloud Run, Cloud Scheduler, Docker, GitHub Actions
- **형상 관리**: `.env`, 가상환경, 캐시는 추적하지 않는다

<br>

## 4. 데이터 전처리 및 모델링

### 4.1 데이터 소스

| 데이터 | 내용 | 지금 코드의 설정 |
|---|---|---|
| 사람인 채용 공고 | 제목, 회사, 지역, 경력, 고용 형태, 마감일, 본문 | 검색어 `청소`, 1쪽(최대 100건), 전날 이후 등록 공고 |

첫 버전은 검색어 5개(`LLM`, `데이터 분석`, `AI`, `rag`, `agent`)로 최근 3주치를 최대 100쪽까지 모았다. 지금 값은 동작 확인용으로 줄인 상태다. 수집 건수는 기록이 없다.

<br>

### 4.2 전처리

| 처리 | 내용 |
|---|---|
| 본문 정리 | 빈 줄을 줄이고 줄 앞의 `■` `▶` `*` 기호를 뗀다 |
| 이미지 거르기 | 로고, 아이콘, `data:` 이미지, 구글 드라이브 이미지는 OCR에서 뺀다 |
| 마감일 정리 | `~10/09`처럼 월 · 일만 있으면 연도를 붙인다. 상시채용 · 채용시는 그대로 둔다 |
| 중복 제거 | 같은 검색어 안에서 공고 번호(`rec_idx`)가 같으면 한 번만 담는다 |
| 저장 형식 | 공고 1건을 JSON 한 줄로 바꿔 500건마다 파일 하나로 올린다 |

RAG Engine에 들어간 실제 공고 1건의 모양이다 (2025-09-15 실험 기록, 첫 구성의 열 이름).

```json
{
  "id": "51783985",                               // 사람인 공고 번호
  "structData": {                                 // 조건으로 쓰려던 항목
    "title": "[국내 TOP7 로펌 - 법무법인YK] AI 개발자 채용",
    "company": "법무법인와이케이",
    "location": "서울 강남구",
    "experience": "신입·경력",
    "employment_type": "정규직",
    "posted_date": "2025-09-09",
    "deadline_date": "~ 10/09(목)"                // 날짜 형식이 아니라 화면 글자 그대로다 (7장 참고)
  },
  "content": "제목 + 본문 (OCR로 읽은 글 포함)"    // 임베딩과 검색 대상
}
```

<br>

### 4.3 작동 근거

| 장치 | 동작 | 이유 |
|---|---|---|
| OCR 조건 | 본문이 100자 미만이고 이미지가 있을 때만 OCR | 이미지로만 된 공고를 놓치지 않으면서, 글이 충분한 공고는 건너뛴다 |
| 동시 요청 10개, 쪽마다 0.5초 쉼 | 상세 페이지를 나눠 요청 | 요청이 한꺼번에 몰리지 않게 한다 |
| LLM 호출을 두 번으로 분리 | 1차는 질문을 단어와 조건으로 바꾸고, 2차가 답을 쓴다 | "이번 주", "다음 주" 같은 말을 오늘 날짜 기준으로 풀어야 검색할 수 있다 |
| 검색 10건 후 재정렬 | 벡터 검색 결과를 Semantic Ranker로 다시 줄 세운다 | 벡터 유사도만으로 정한 순서를 질문과의 관련도로 보정한다 |
| 출력 형식 고정 | 시스템 프롬프트로 표(회사명, 제목, 경력, 마감일, 링크)와 추천 이유를 요구 | 답변마다 형식이 달라지지 않게 한다 |

<br>

## 5. 성능 평가

정량 평가는 하지 않았다. 확인한 것은 실제 질문 1건의 응답이다.

<br>

### 5.1 지표와 측정 상태

| 지표 | 의미 | 상태 |
|---|---|---|
| 검색 적중률 | 질문에 맞는 공고가 검색 10건 안에 드는 비율 | 미측정 |
| 조건 일치율 | 답한 공고가 지역 · 경력 · 마감일 조건을 지키는 비율 | 미측정 |
| 응답 시간 | 질문부터 답변까지 걸린 시간 | 미측정 |
| OCR 정확도 | 이미지 속 글자를 바르게 읽은 비율 | 미측정 |

<br>

### 5.2 실제 응답 예시

질문 `LLM 공고 보여줘`에 대한 답이다 (2025-09-15 실험 기록, 링크 열은 생략).

| 회사명 | 채용 제목 | 경력 조건 | 마감일 |
|---|---|---|---|
| (주)이스트소프트 | LLM 기반 영상 번역 서비스 개발 | 경력 3~20년 | ~ 10/08(수) |
| (주)리앤파트너 | [국내 LegalTech기업] AI LLM 백엔드 개발자 대리급 | 경력 3~5년 | 2025/09/20 |
| 법무법인와이케이 | [국내 TOP7 로펌 - 법무법인YK] AI 개발자 채용 | 신입·경력 | ~ 10/09(목) |
| 특허법인 차원(Chawon IP Law Firm) | [특허조사분석] (신입/경력) 특허조사분석/기술사업화 채용 | 경력무관 | ~ 10/08(수) |

- 앞의 3건은 LLM · AI 개발 공고로 질문과 맞는다
- 마지막 1건은 개발 공고가 아니다. 추천 이유에 LLM 활용 능숙자를 우대한다고 나온다

<br>

## 6. 설치 및 실행 방법

**준비**
- Python 3.10, `gcloud` CLI, Google Cloud 프로젝트 (Vertex AI · Vision · Cloud Storage API 사용 설정)
- API 서버의 서비스 계정에는 검색 엔진 관리자 권한이 필요하다 (`rag/rag_service/rag.py` 주석)
- 프로젝트 ID, 지역, 버킷 이름, 말뭉치(corpus) 번호는 코드 위쪽에 직접 적혀 있으므로 본인 값으로 고친다

```bash
# 1. 받기와 로그인
git clone https://github.com/ev1025/job-agent.git
cd job-agent
gcloud auth application-default login

# 2. 공고 수집 -> 저장 -> 색인 (저장소 맨 위 폴더에서 실행)
pip install -r requirements.txt
python -m crawler.main
```

```bash
# 3. API 서버 (터미널 1, 포트 8080)
cd rag
pip install -r requirements.txt
python app.py
```

```bash
# 4. 화면 (터미널 2). 먼저 streamlit_app.py 의 API_URL 을 http://localhost:8080/ask 로 바꾼다
cd streamlit
pip install -r requirements.txt
streamlit run streamlit_app.py --server.port 8501   # 설정 파일의 포트가 8080이라 겹치지 않게 지정
```

```bash
# API만 확인할 때
curl -X POST http://localhost:8080/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "LLM 공고 보여줘"}'
# 응답: {"answer": "**추천 채용 공고**\n\n| 회사명 | 채용 제목 | ..."}
```

첫 구성(MySQL 경유)으로 적재하려면 `.env`에 `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `PROJECT_ID`를 넣고, `sqlalchemy`를 따로 설치한 뒤 `python rag/extract_load.py`와 `python rag/load_to_ragengine.py`를 차례로 실행한다.

위 명령은 코드에 맞춰 적은 것으로, 유료 클라우드가 필요해 이 문서를 쓰면서 다시 실행하지는 않았다.

<br>

## 7. 한계점 및 추후 개선 과제

**한계점**
- **매일 수집한 공고가 답변에 바로 쓰이지 않는다**: 크롤러는 날짜별 말뭉치(`job_corpus_날짜`)를 새로 만드는데, API 서버는 코드에 적힌 말뭉치 번호 하나만 검색한다
- **조건이 필터로 걸리지 않는다**: 1차 호출이 만든 조건(`location = "서울"` 등)을 검색어 뒤에 글자로 붙일 뿐이다. 지역 · 마감일이 어긋난 공고가 나올 수 있다
- **항목 이름과 날짜 형식이 어긋난다**: 1차 호출은 `deadline_date` 같은 영문 이름과 `YYYY-MM-DD`를 가정하지만, 지금 크롤러는 `마감일` 같은 한글 이름과 `2025/09/20` 형식으로 저장한다. `~ 10/09(목)`처럼 빈칸이 끼면 그마저도 바뀌지 않고 그대로 남는다
- **수집 범위가 확인용 값이다**: 검색어 1개, 1쪽으로 줄어 있다
- **정량 평가가 없다**: 5.1의 지표를 하나도 재지 않았다
- **설정값이 코드에 박혀 있다**: 프로젝트 ID, 말뭉치 번호, API 주소를 바꾸려면 코드를 고쳐야 한다
- **배포했던 서버는 내려가 있다**: 2026-12-24에 `streamlit_app.py`에 적힌 API 주소를 열어 보니 404였다
- **그대로 다시 띄우면 오류가 날 수 있다**: 쓰던 `vertexai.generative_models`는 2026-06-24 제거 예정이라는 경고가 있었고, `rag/requirements.txt`는 버전을 고정하지 않았다

**추후 개선 과제**
- API 서버가 가장 최근 말뭉치를 이름으로 찾아 쓰게 하거나, 말뭉치 하나를 계속 갱신한다
- 저장할 때 항목 이름과 날짜 형식을 통일하고, 1차 호출의 조건을 검색 단계의 메타데이터 필터로 넘긴다
- 검색어 목록과 쪽수를 설정 파일로 빼고 원래 범위로 되돌린다
- 질문과 정답 공고를 짝지은 평가셋을 만들어 검색 적중률과 조건 일치율을 잰다
- `google-genai` SDK로 옮기고 의존성 버전을 고정한다

<br>
