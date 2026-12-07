# TelegramNewsAgent

증권사 리서치 텔레그램 방 약 60개의 글을 모아, 장 시작 전과 점심에 **새 뉴스만 요약해 Slack 으로 보내는** 에이전트입니다.

## 하는 일

1. **수집**: 매시 :00, :30 에 본인 계정이 속한 방의 새 메시지를 가져와 SQLite 에 쌓습니다. 글 안의 링크와 PDF 는 본문 앞부분을 함께 받아 둡니다.
2. **요약**: Claude 가 새 글을 매크로, 섹터, 종목, 일정으로 나눠 요약합니다.
3. **중복 제거**: 여러 방에 같은 소식이 올라오면 하나로 묶고, 최근 3일 안에 이미 보낸 뉴스는 다시 보내지 않습니다.
4. **발송**: 하루 두 번(06:55, 12:55) Slack 카드로 보냅니다. 카드의 제목마다 원문 링크가 붙습니다.

> Bot API 로는 개인 계정이 속한 방의 지난 메시지를 읽을 수 없어서, **Telethon(MTProto user client)** 을 씁니다.

## 구성

| 파일 | 역할 |
|---|---|
| `src/collect.py` | 상주 스케줄러: 30분 수집, 하루 2회 요약과 발송 |
| `src/client.py`, `src/channels.py` | 텔레그램 로그인과 방 목록 |
| `src/enrich.py` | 링크와 PDF 본문 보강 |
| `src/processed.py`, `src/daily_report.py` | 새 글 청킹과 Claude 요약 |
| `src/news_dedup.py` | 방 간 중복과 최근 3일 발송분 제거 |
| `src/slack_cards.py` | Slack 카드 블록 생성과 길이 검사 |
| `src/us_open.py`, `src/us_close.py` | 미국장 개장과 마감 카드 |
| `src/db.py` | SQLite 스키마 (`docs/db-schema.md`) |
| `AGENT.md` | 에이전트 역할 계약과 운영 이력 |

## 실행

```bash
pip install -r requirements.txt
cp .env.example .env            # Telegram API_ID, API_HASH, 전화번호, Slack 웹훅
python -m src.client             # 최초 1회 로그인 코드 입력
python -m src.collect --watch --interval 30
```

## 저장소에 넣지 않은 것

키, 로그인 세션, 수집 데이터(`.env`, `session/`, `data/`)는 올리지 않았습니다. 필요한 키 이름은 `.env.example` 에 있습니다.
