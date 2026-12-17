---
layout: about
title: about
permalink: /
subtitle: <a href='https://www.ntu.edu.sg'>Nanyang Technological University</a> Singapore

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Wenyan Chen (陈文艳)</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # show contact links and visitor map

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<!-- Write your biography here. Tell the world about yourself. Link to your favorite [subreddit](http://reddit.com). You can put a picture in, too. The code is already in, just name your picture `prof_pic.jpg` and put it in the `img/` folder.

Put your address / P.O. box / other info right below your picture. You can also disable any of these elements by editing `profile` property of the YAML header of your `_pages/about.md`. Edit `_bibliography/papers.bib` and Jekyll will render your [publications page](/al-folio/publications/) automatically.

Link to your social media connections, too. This theme is set up to use [Font Awesome icons](https://fontawesome.com/) and [Academicons](https://jpswalsh.github.io/academicons/), like the ones below. Add your Facebook, Twitter, LinkedIn, Google Scholar, or just disable all of them. -->

Greetings! I am a postdoctoral researcher in the Hyperscale Systems and Cloud Architecture Lab ([HyScale](https://hyscale-lab.github.io/)) at Nanyang Technological University (NTU) in Singapore, where I work with [Prof. Dmitrii Ustiugov](https://ustiugov.github.io/). From August 2021 to August 2025, I was a PhD student in the Cloud and Distributed Systems ([CDS](https://cds-macau.github.io/)) Lab at the University of Macau. My PhD supervisors were [Prof. Huanle Xu (徐欢乐)](https://fic.um.edu.mo/people/huanlexu/), [Prof. Kejiang Ye (叶可江)](https://people.ucas.edu.cn/~kejiang?language=en), and [Prof. Chengzhong Xu (须成忠)](https://personal.fic.um.edu.mo/czxu/).

{% if page.social %}

<div class="home-contact">
  <span>{{ site.data.socials.email | replace: '@', ' at ' }}</span>
  <div class="contact-icons">{% include social.liquid %}</div>
</div>
{% if site.contact_note %}{{ site.contact_note }}{% endif %}
{% endif %}

<section class="home-research">
  <h2 id="research-interests">Research Interests</h2>
  <p>My research focuses on building efficient and scalable infrastructure for AI applications, particularly large language models (LLMs) and multimodal models. The overarching goal is to improve system efficiency while preserving application-level accuracy.</p>
  <div class="research-topics">
    <div>
      <h3>Multimodal Inference</h3>
      <p>Reducing computational redundancy and inference latency while preserving model accuracy in multimodal AI applications.</p>
    </div>
    <div>
      <h3>Cloud and GPU Systems</h3>
      <p>Improving resource utilization while ensuring performance isolation and meeting service-level objectives.</p>
    </div>
    <div>
      <h3>Distributed ML Systems</h3>
      <p>Enhancing the efficiency and scalability of distributed training and inference in dynamic and heterogeneous environments.</p>
    </div>
  </div>
</section>
