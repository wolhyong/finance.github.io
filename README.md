# 핀노트 (FinNote)

절세·연금, 정책금융, 예적금·카드, 대출·신용을 공식 자료로 확인해 정리하는 금융 정보 블로그입니다.
Jekyll 4.3 기반의 자체 제작 스킨이며, Cloudflare Pages(`https://fin-note.pages.dev/`)로 서빙합니다.

## 구조

```
_config.yml              사이트 설정 (GA4 · Search Console · AdSense 값)
_data/categories.yml     카테고리 정의 (내비게이션·홈·카테고리 페이지가 함께 읽음)
_layouts/                default · page · post · category
_includes/               head · header · footer · icon · post-card · disclaimer-box 등
_posts/                  글 (YYYY-MM-DD-slug.md)
category/<slug>/         카테고리 목록 페이지
assets/css/main.css      스킨 (딥 네이비 + 골드, 반응형)
assets/js/main.js        모바일 메뉴 · 카테고리 필터 · 자동 목차 · 표 스크롤 · 맨 위로
about/privacy/disclaimer/contact   애드센스 승인용 필수 페이지
```

## 로컬 빌드

```bash
bundle install
bundle exec jekyll serve
```

## 설정해야 하는 값 (`_config.yml`)

| 키 | 설명 |
| --- | --- |
| `ga_measurement_id` | GA4 측정 ID (`G-XXXXXXXXXX`). 비우면 스크립트를 넣지 않습니다. |
| `google_site_verification` | Search Console HTML 메타태그의 content 값 |
| `adsense_client` | AdSense 게시자 ID. 비우면 광고 영역이 렌더링되지 않습니다. |
| `adsense_slots.*` | 본문 상단·하단·홈 광고 단위 ID |

## 새 글 쓰기

`_posts/YYYY-MM-DD-slug.md` 파일을 만들고 front matter에 `title`, `description`, `date`,
`categories`(한글 카테고리명), `tags`를 넣습니다. 본문은 kramdown(GFM) 마크다운이며,
표는 `.table-wrap`으로 자동 감싸져 모바일에서 가로 스크롤됩니다.
