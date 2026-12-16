---
# Leave the homepage title empty to use the site title
title:
date: 2026-12-16
type: landing

sections:
  - block: hero
    content:
      title:         
      image:
        path: "image/home/sky-palace.webp"
        alt_i18n: cf_novel
      text: |
        《天之幻想》是一个奇幻类故事，发生在虚构的架空世界——光影世界，通过主角们的视角逐步揭开了这个独特的幻想世界的种种奥秘。该系列分为三部分，第一部分为《天之五绝》。

        {{< i18n_novel_link >}}


  - block: home-video
    content:
      title_i18n: cf_featured_videos
      items:

        - provider: youtube
          id: "b3pAX0hNTqA"
          title: "《天之幻想》“沪上王家篇”宣传片"

        - provider: youtube
          id: "iH41ikZM4A0"
          title: "《天之五绝》概念宣传片PV1"

    design:
      columns: '1'

  - block: collection
    content:
      title: 最新章节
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
