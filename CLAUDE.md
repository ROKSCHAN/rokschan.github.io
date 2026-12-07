# 먼지랩 블로그 작업 안내 (Claude용)

이 저장소는 '먼지랩' 블로그(Jekyll + GitHub Pages)다. 이 파일은 `_config.yml`의 `exclude`에 들어 있어서 사이트에는 공개되지 않지만, **저장소 자체는 공개**라는 점을 늘 기억한다.

## 배포
- `main` 브랜치가 곧 공개 사이트다.
- 디자인·구조 변경은 `preview/<이름>` 브랜치에 push → `.github/workflows/preview.yml`이 빌드 결과를 `preview-build` 브랜치에 올림 → 그 HTML을 받아 화면 캡처로 확인하고 운영자 승인 후 main에 합친다. `main`에 push하면 1~2분 뒤 https://munjilab.com 에 반영된다. (루트의 `CNAME` 파일이 도메인 연결이므로 지우지 않는다)
- 운영자가 승인하지 않은 글이나 디자인 변경은 `main`에 올리지 않는다. 초안은 `_drafts/`에 두거나 front matter에 `published: false`를 넣는다.

## 구조
- `_posts/` 글. 파일명 `YYYY-MM-DD-slug.md` (slug는 영문 소문자와 하이픈)
- `_layouts/` (default, post, page). 첫 화면은 `index.html`(최신 글 크게 → 실험실 소개 → 카테고리 칩 → 카드 → 연재 띠), 사이드바 없음
- `assets/css/style.css` 디자인, `assets/images/<글-slug>/` 글별 이미지, `assets/images/brand/` 먼지 마스코트·로고·기본 공유 이미지(og-default.jpg). 파비콘은 루트의 favicon.ico, apple-touch-icon.png
- 소개 `about.md`, 문의 `contact.md`, 개인정보처리방침 `privacy.md` (애드센스 등 광고를 붙이면 privacy.md의 쿠키·광고 부분을 먼저 고친다)
- `_config.yml` 사이트 설정, `rss.xml` 네이버용 RSS, `search.json` 검색, `.pages.yml` Pages CMS 편집기 설정
- 주소 형식: `/posts/:title/`

## 글 front matter
```yaml
---
title: "제목"
date: 2026-12-06 21:00:00 +0900
category: 바이브코딩 일지
tags: [Claude Code, 바이브코딩]
description: "검색 결과에 보일 80~120자 요약"
cover: /assets/images/slug/cover.png   # 선택 (4:3 권장, 카드·첫 화면에 쓰임)
image: /assets/images/slug/cover.png   # 선택, 링크 공유 미리보기. 없으면 og-default.jpg
---
```

## 절대 지우거나 바꾸지 말 것
- `google1153ae65d0811c11.html`, `naver2cd05696116a5680ce05dfb7dc4dd960.html`, `naverffabc5e4e2abb74f0aa1e749af0c7f53.html` (검색엔진 소유 확인 파일), `_config.yml`의 `naver_site_verification` 값
- `_config.yml`의 `giscus` 값 (댓글 연결)

## 글쓰기 원칙
- 공개 저장소이므로 운영자를 특정할 수 있는 정보(실명, 직장, 업무 내용)를 글·커밋 메시지·파일 어디에도 넣지 않는다.
- 남의 사진·그림을 쓰지 않는다. 이미지는 직접 만든 것, AI로 생성한 것, 운영자가 찍은 사진만.
- 의료·의약품 글에는 전문의 진료가 필요하다는 안내 문구를 넣는다.
- 대가를 받은 글은 제목이나 첫 부분에 광고·협찬을 표시한다.
- 말투는 친근한 존댓말(~해요). 첫 문단에 결론, 소제목·목록·표로 구조화.

## 작업 후 확인
- front matter 문법, 이미지 경로, 내부 링크를 확인한다.
- push 후 1~2분 뒤 실제 사이트에서 바뀐 페이지를 열어 확인한다.
