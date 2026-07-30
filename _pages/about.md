---
permalink: /
title: "Welcome to my personal website"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
mainfont: Times New Roman  
---

Hi, I’m Yueyang Feng (冯跃洋), a PhD student in Computer Science at the National University of Singapore, advised by Prof. Ilya Sergey. I received my Bachelor’s degree from the ACM Honors Class, Shanghai Jiao Tong University (SJTU), where I had the privilege of working with Prof. Qinxiang Cao. I also spent six months as a research intern at Yale University, supervised by Prof. Zhong Shao.

My research interests lie in Program Verification, Programming Languages, and Software Engineering. I recognize that program verification is currently costly and difficult to adopt in industry, and through my research I aim to make it more accessible, scalable, and practical for real-world applications.

You can find my publications <a href="publications"> here </a>.

## News

<div class="news-list">
    {% for item in site.data.news %}
      <article class="news-item">
        <div class="news-item__date">{{ item.date }}</div>
        <div class="news-item__content">{{ item.text | markdownify }}</div>
      </article>
    {% endfor %}
</div>
