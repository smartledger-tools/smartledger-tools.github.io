# SmartLedger Tools (`smartledger-tools.github.io`)

생활 금융 계산기를 모아 두는 정적 웹툴 허브입니다. 빌드 도구·서버·외부 스크립트 없이 HTML/CSS/JS 파일만으로 동작합니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 허브 메인 (계산기 카드 목록) |
| `compound-calc/index.html` | 투자·배당 복리 계산기 (DRIP·배당 재투자·세금 비교·물가 반영, 단일 페이지 웹앱) |
| `yearend-tax-2026/index.html` | 2026년 귀속 연말정산 환급·공제 1분 계산기 (단일 페이지 웹앱) |
| `privacy.html` | 개인정보처리방침 |
| `robots.txt` | 검색엔진 크롤링 허용 + 사이트맵 주소 |
| `sitemap.xml` | 사이트맵 (`https://smartledger-tools.github.io/` 기준) |
| `assets/og-image.png` | OpenGraph/Twitter 공유 이미지 (1200×630) |

## 로컬에서 보기

```bash
cd smartledger-tools-site
python3 -m http.server 8000
# 브라우저에서 http://127.0.0.1:8000/ 열기
```

## GitHub Pages 배포

1. GitHub에 `smartledger-tools` 계정(또는 조직)을 만들고 `smartledger-tools.github.io` 저장소를 공개(public)로 생성
2. 이 폴더의 파일을 저장소 루트에 그대로 커밋·푸시 (기본 브랜치 `main`)
3. 저장소 Settings → Pages → Build and deployment: Source `Deploy from a branch`, Branch `main` / `/ (root)` 저장
4. 1~2분 뒤 `https://smartledger-tools.github.io/` 접속 확인
5. Google Search Console·네이버 서치어드바이저에 사이트 등록 후 `sitemap.xml` 제출

## 계산 로직 메모

- 계산 코어는 각 계산기 HTML 안의 `CALC_CORE_START` ~ `CALC_CORE_END` 사이 순수 함수 묶음입니다.
- 연말정산 검증 스크립트: `../verify_smartledger_tools.py` (문법·계산 대조·SEO·금지 정보), `../verify_dom_smoke.py` (가짜 DOM 배선 스모크 테스트)
- 복리 계산기 검증 스크립트: `../verify_compound_calc.py` (문법·복리/세금/적립 수식 대조·SEO·금지 정보), `../verify_compound_smoke.py` (가짜 DOM 배선 스모크 테스트)
- 복리 계산기 기준: 일반과세 15.4%(소득세 14% + 지방소득세 1.4%), 월 복리/연 복리, DRIP On/Off, 물가상승률 실질가치 (1+물가)^N으로 나눔
- 연말정산 기준: 2026년 귀속 소득세법·2026년 4대보험 요율(건강보험 7.19%, 장기요양 0.9448%, 국민연금 9.5%→근로자 4.75%, 고용보험 실업급여 1.8%→근로자 0.9%)
- 문의 창구: `https://smart-ledger.tistory.com`
