# 루나 — 상세페이지 9장 세트 미니 랜딩페이지 (#980002 맞춤 · 2026-12-25 개편)

> 0원 제작 · GitHub Pages 무료 배포 · 라이브: https://fieldaiindex.github.io/detaillab-kr/
> 목적: 크몽 `#980002`(상품사진만 주세요 귀여운 상세페이지 9장 세트)로 이어지는 `[무료 자가진단 → 9장 구성 미리보기 → 패키지 안내 → 크몽 의뢰]` 전환 페이지

## 2026-12-25 개편 요약 (#980002 실상품과 정합)

- 브랜드: `루나 LUNA` (크몽 전문가 소개 이름과 일치), 셀러 `창창한달걀6365`
- 패키지: STANDARD **10,000원** 메인 배너 1장(1일·수정 1회·시안 1개) / DELUXE **49,000원** 상세페이지 4장 세트(2일·수정 2회·시안 4개) / PREMIUM **89,000원** 상세페이지 9장 세트(3일·수정 3회·시안 9개)
- 자가진단 매핑(뒤집음): 0–2개 → 9장 세트 89,000원 / 3개 → 4장 세트 49,000원 / 4–5개 → 메인 배너 1장 10,000원
- 추가: **9장 구성 미리보기**(①~⑨), **지킬 수 있는 약속**, 결제 수수료 4.5%(VAT 포함) 안내
- SEO: `<title>`·`description`·절대 `og:image`(1200×630)·`og:url`·`canonical`·`twitter:card`·`Service`+`FAQPage` JSON-LD·`robots.txt`·`sitemap.xml`
- 이전 `#980584`(29/49/99만) 기준 버전은 `backup-980584/` 에 보관 (`RESTORE.md` 참고)

## 파일 구성

| 경로 | 설명 |
|---|---|
| `index.html` | 페이지 전체 (CSS·JS 내장, 외부 라이브러리·CDN 없음) |
| `assets/` | hero-before/after, compare-before-after, guide-process, guide-packages, kmong-thumb-652x488, og-image-1200x630 |
| `fonts/` | Pretendard woff2 4종(400·600·700·800) + OFL 라이선스 |
| `robots.txt` · `sitemap.xml` | 검색 색인용 (배포 루트에 함께 업로드) |
| `backup-980584/` | 이전 #980584 정합 버전 (index.html + 이미지 5장 + RESTORE.md) — **배포 안 함** |
| `preview/` | 미리보기 스크린샷 |
| `traffic-kit-2026-12-25/` | 전환 감사 등 로컬 문서 |

## 크몽 링크 바꾸는 곳 (한 줄)

`index.html`의 `<body>` 시작 직후 `<script>` 안:

```js
const KMONG_SERVICE_URL = "https://kmong.com/gig/980002";
```

- 모든 `data-kmong` 버튼 8개가 이 값으로 `href`를 덮어씁니다.
- `#980584` 승인 시: `backup-980584/index.html` 로 되돌리고 `KMONG_SERVICE_URL` 을 `https://kmong.com/gig/980584` 로 변경해 재업로드.

## 검증 (배포 후 라이브)

- 라이브 URL·robots.txt·sitemap.xml HTTP 200
- title·meta·canonical·og:image·JSON-LD 확인
- 자가진단 0/3/4/5개 매핑 확인
- Before→After 슬라이더·크몽 링크 8개 확인
- 라이브 스크린샷: `preview/live-980002-2026-12-25.png`
