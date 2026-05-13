# 카카오뱅크 시니어 AI 금융 도우미

시니어 고객을 위한 **음성 온보딩 + AI 금융 브리핑** 프로토타입입니다.

---

## 주요 기능

### 1. 음성 온보딩 (`onboarding.py`)
- TTS(Edge TTS)로 안내 → STT(Clova Speech)로 사용자 음성 수집
- 수집 항목: 이름, 생년월일, 전화번호, 인터넷뱅킹 이용 여부
- 인식 실패 시 자동 재시도 → 키보드 입력 → 상담원 연결 순 폴백

### 2. AI 금융 브리핑 (`briefing.py`)
- 거래 내역 CSV 로드 → 카테고리 자동 분류
- Gemini LLM으로 어제·오늘 거래 자연어 요약 생성
- 페르소나 선택: **손자** (친근한 말투) / **은행원** (정중한 말투)
- 요약 결과를 TTS로 음성 재생

---

## 파일 구조

```
kakaobank-senior-ai/
├── briefing.py            # 메인 파이프라인 (온보딩 이후 브리핑 실행)
├── financial_advisor.py   # 거래 CSV 로드 + 카테고리 분류
├── llm_summary.py         # Gemini LLM 자연어 요약 + 페르소나 처리
├── onboarding.py          # TTS / STT / 슬롯 수집 / 폴백 처리
├── transaction_dict.py    # 5단계 카테고리 분류 사전
└── 시니어_거래데이터_샘플.csv  # 테스트용 샘플 거래 데이터
```

---

## 사용 기술 / 외부 API

| 항목 | 내용 |
|------|------|
| LLM | Google Gemini 2.5 Flash |
| TTS | Microsoft Edge TTS (`ko-KR-SunHiNeural`) |
| STT | Naver Clova Speech |
| 언어 | Python 3.11+ |

---

## 설치 및 실행

```bash
pip install google-genai edge-tts sounddevice soundfile requests
```

### 온보딩 실행
```bash
python onboarding.py
```

### 브리핑 실행
```bash
python briefing.py
```

---

## FE / BE 연동 가이드

> 현재 구현은 Python 로직(백엔드 핵심 기능) 위주입니다.
> 실제 앱 연동 시 아래 API 엔드포인트 형태로 래핑이 필요합니다.

### 필요한 API 엔드포인트 (BE 구현 필요)

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/onboarding/stt` | 오디오 업로드 → STT 텍스트 반환 |
| POST | `/onboarding/slot` | STT 텍스트 → 슬롯 추출 (이름/생년월일) |
| POST | `/briefing/run` | 거래 데이터 + 페르소나 → LLM 요약 텍스트 반환 |
| POST | `/briefing/tts` | 텍스트 → TTS 오디오 반환 |

### FE 구현 필요 화면

- 온보딩 플로우: 이름 → 생년월일 → 전화번호 → 인터넷뱅킹 여부
- O/X 선택 버튼 UI
- 브리핑 화면: 손자 / 은행원 페르소나 선택 → 요약 텍스트 + 음성 재생

### API 키 (BE 환경변수로 관리 필요)

```
GEMINI_API_KEY=AIzaSyBuiidaccWmWIy4IYGh9nwKlPFgTiNvgAs
CLOVA_CLIENT_ID=ehvh6p7xya
CLOVA_CLIENT_SECRET=q9V87J3by6dn1emJ5Y2Yn3PiDA5BfMuanyzDK2lS
```

---

## 전체 흐름

```
[앱 진입]
    ↓
[음성 온보딩] ─── 이름 / 생년월일 / 전화번호 / 인터넷뱅킹 여부 수집
    ↓
[브리핑 진입 여부 확인] ─── "어제·오늘 거래 내역 알려드릴까요?"
    ↓ (Yes)
[페르소나 선택] ─── 손자 / 은행원
    ↓
[LLM 브리핑 생성] ─── 거래 분류 → Gemini 요약
    ↓
[TTS 재생] ─── 음성으로 브리핑 안내
```
