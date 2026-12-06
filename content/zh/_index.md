---
# Leave the homepage title empty to use the site title
title:
date: 2026-12-06
type: landing

sections:
  - block: hero
    content:
      title:         
      image:
        path: "image/home/sky-palace.webp"
        alt: "天之五绝"
      text: 《天之幻想》是一个奇幻类故事，发生在虚构的架空世界——光影世界，通过主角们的视角逐步揭开了这个独特的幻想世界的种种奥秘。该系列分为三部分，第一部分为《天之五绝》。
      cta:
        label: "《天之五绝》"
        url: "/post/"
        icon: book-open
  
  - block: markdown
    content:
      title: '宣传片PV1'
      text: |
        <div style="width: 100%; max-width: 960px; margin: 0 auto; aspect-ratio: 16/9;">
          <iframe
            style="width: 100%; height: 100%; display: block; border: 0;"
            src="https://youtu.be/iH41ikZM4A0?si=Ejm7epvAtkbuN-dt"
            title="《天之幻想》概念宣传片PV1"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            allowfullscreen>
          </iframe>
        </div>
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
