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
        《Caelum Fantasy》 is a fantasy story set in a fictional, invented realm known as the "Lidow World". Through the perspectives of the protagonists, the various mysteries of this unique fantasy world are gradually unveiled. The series is divided into three parts, the first of which is 《Caelum Five Supremes》.

        {{< i18n_novel_link >}}


  - block: home-video
    content:
      title_i18n: cf_featured_videos
      text: ""
      items:

        - provider: youtube
          id: "b3pAX0hNTqA"
          title: "《Caelum Fantasy》“Wang Clan of Shanghai”PV"

        - provider: youtube
          id: "iH41ikZM4A0"
          title: "《Caelum Fantasy》Concept PV1"

    design:
      columns: '1'

  - block: collection
    content:
      title: Latest Post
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
