# 📰 Daily Beauty MD Report (뷰티 MD 인사이트 데일리 리포트 자동화)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Googlenews](https://img.shields.io/badge/Google%20News%20RSS-4285F4?style=for-the-badge&logo=googlenews&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20API-886FBF?style=for-the-badge&logo=googlegemini&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail%20IMAP-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

매일 아침 K-뷰티 주요 브랜드·상품 뉴스를 자동 수집해 **"MD 관점의 요약 + 소싱·프로모션 인사이트"** 카드로
정리하고, Gmail 임시보관함에 HTML 리포트 초안까지 적재하는 Python 자동화 파이프라인입니다.

## 💡 Background & Objective

* **문제 인식:** 매일 아침 뷰티 브랜드·유통 뉴스를 검색해 정리하고, 카테고리 MD 관점의 시사점을 다시 쓰는 반복 업무에 시간이 소요됨.
* **해결 목표:** 뉴스 수집 → 뷰티/비뷰티 이중 필터링 → AI 요약·인사이트 생성 → HTML 카드 렌더링 → 메일 초안 적재까지
  전 과정을 GitHub Actions 스케줄로 무인 자동화.

## 🚀 Key Features

1. **Google News RSS 수집 + 이중 필터링**
   - 필수 뷰티 키워드(화장품, 스킨케어, 브랜드명 등) 통과 + 비뷰티 제외 키워드(게임, 증시, 부동산 등) 차단.
   - 제목 중복 제거, 기사 페이지 `og:description`에서 1~2줄 요약문 추출.
   - RSS 일시 오류(HTTP 503 등) 시 3회 재시도 + 단순 쿼리 폴백.
2. **MD 인사이트 생성 (2단계 엔진)**
   - **1순위:** Gemini API + MD 페르소나 프롬프트 (JSON 응답 강제) → 기사별 2줄 요약 + 소싱/단독 구성/프로모션/크로스셀링 전략.
   - **폴백:** Gemini 키가 없거나 호출 실패 시 룰 기반 키워드 매칭 엔진으로 자동 전환 (무중단).
3. **HTML 이메일 템플릿 렌더링**
   - 11번가 레드 헤더·화이트 배경의 카드형 HTML을 동적으로 생성하고 텍스트를 이스케이프 처리.
4. **Gmail 임시보관함 자동 적재 (IMAP)**
   - `imaplib`으로 Gmail에 접속해 `[Gmail]/Drafts`(임시보관함)에 바로 넣어 두어, 발송 전 검수 후 보낼 수 있음.
5. **GitHub Actions 스케줄 실행**
   - 평일(월~금) 오전 7:30(KST) 자동 실행 + 수동 실행(`workflow_dispatch`).

## ⚙️ How it Works

```mermaid
flowchart LR
    A[Google News RSS<br/>뷰티 검색 쿼리] -->|3회 재시도·폴백| B(이중 키워드 필터<br/>+ 중복 제거)
    B --> C[기사 페이지<br/>og:description 추출]
    C --> D{Gemini API<br/>MD 인사이트 생성}
    D -->|성공| E[HTML 카드 렌더링]
    D -->|키 없음·실패| F[룰 기반 폴백 엔진] --> E
    E --> G[(Gmail 임시보관함<br/>IMAP 적재)]
```

## 🛠 Requirements & Setup

* `Python 3.11+` (외부 패키지 없음 · 표준 라이브러리만 사용)
* GitHub Actions Repository secrets:

| Secret | 용도 | 비고 |
| :--- | :--- | :--- |
| `GMAIL_APP_PASSWORD` | Gmail IMAP 로그인용 앱 비밀번호 | 필수 |
| `GEMINI_API_KEY` | 요약·인사이트 생성용 Gemini API 키 | 선택 (없으면 룰 기반 엔진으로 동작) |
| `GMAIL_USER` | 보내는 Gmail 계정 | 선택 (미설정 시 코드 기본값) |
| `TO_EMAIL` | 리포트 수신(초안 To) 주소 | 선택 (미설정 시 코드 기본값) |

### 로컬 실행

```bash
export GMAIL_USER="your-account@gmail.com"
export GMAIL_APP_PASSWORD="xxxx xxxx xxxx xxxx"
export TO_EMAIL="recipient@example.com"
export GEMINI_API_KEY="..."   # 선택

python create_draft.py
```

### 파일 구조

```text
.
├── .github/workflows/daily.yml   # 평일 오전 7:30(KST) 스케줄 워크플로
├── create_draft.py               # 수집·필터·요약·인사이트·HTML·IMAP 초안 적재
├── requirements.txt
└── README.md
```

## 📌 Notes & Disclaimer

* Google News RSS 링크는 구글 뉴스 리다이렉트 URL이며, 원문 요약은 각 기사 페이지의 메타 설명을 기반으로 합니다.
* Gemini 무료/유료 쿼터나 API 키 만료로 호출이 실패하면 자동으로 룰 기반 엔진으로 전환됩니다.
* 사내 업무용 자동화로 설계된 예시이며, 실제 운영 시 수신 주소·계정·시트 ID 등은 환경변수/시크릿으로 관리하세요.
