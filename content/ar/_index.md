---
title: "خيال السماء"
date: 2026-12-16
type: landing

cascade:
  - _target:
      path: /404
    seo:
      title: "الصفحة غير موجودة | {brand}"

sections:
  - block: hero
    content:
      title: "خيال السماء"
      image:
        path: "image/home/sky-palace-five-supremes.webp"
        alt_i18n: cf_novel

      text_i18n: cf_novel_intro
      show_novel_link: true

  - block: home-video
    content:
      title_i18n: cf_featured_videos

    design:
      columns: '1'

  - block: collection
    content:
      title_i18n: cf_latest_chapters
      subtitle:
      text:
      count: 5
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: post
    design:
      view: card
      columns: '1'
---
