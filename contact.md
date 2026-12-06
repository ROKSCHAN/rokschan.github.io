---
layout: page
title: 문의
description: 먼지랩에 궁금한 점이나 제안을 남겨 주세요
permalink: /contact/
---

글에 대한 질문, 잘못된 정보 제보, 함께 해 보고 싶은 실험 제안 모두 반가워요.

## 남기는 방법

- **글에 대한 의견**: 해당 글 아래 댓글로 남겨 주세요. 다른 분들께도 도움이 돼요.
- **이메일**: <span class="mail" data-u="hello.munjilab" data-d="gmail.com">hello.munjilab [골뱅이] gmail.com</span> 으로 보내 주세요. 공개되지 않는 문의, 광고·협찬 문의는 이메일이 편해요.
- **댓글**: 이 페이지 아래 댓글로도 남길 수 있어요. 댓글은 GitHub 계정으로 로그인하면 남길 수 있고, 누구나 볼 수 있으니 연락처 같은 개인정보는 적지 말아 주세요.

확인하는 대로 답할게요. 퇴근 후에 확인하다 보니 답이 하루 이틀 늦을 수 있어요.

<script>
document.querySelectorAll('.mail').forEach(function (el) {
  var a = el.dataset.u + '@' + el.dataset.d;
  el.innerHTML = '<a href="mailto:' + a + '">' + a + '</a>';
});
</script>

## 광고·협찬 문의

먼지랩은 직접 써 보고 확인한 것만 소개해요. 대가를 받은 글은 반드시 광고·협찬이라고 밝히고, 좋은 점만 쓰지 않아요. 이 원칙에 동의하시는 경우에만 연락해 주세요.

<section class="cm">
  <h2>문의 남기기</h2>
  <script src="https://giscus.app/client.js"
    data-repo="{{ site.giscus.repo }}"
    data-repo-id="{{ site.giscus.repo_id }}"
    data-category="{{ site.giscus.category }}"
    data-category-id="{{ site.giscus.category_id }}"
    data-mapping="pathname"
    data-strict="0"
    data-reactions-enabled="0"
    data-emit-metadata="0"
    data-input-position="top"
    data-theme="preferred_color_scheme"
    data-lang="ko"
    data-loading="lazy"
    crossorigin="anonymous"
    async></script>
</section>
