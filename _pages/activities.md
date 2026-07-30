---
layout: single
title: "Activities"
permalink: /activities/
author_profile: true
---

<div class="activity-list">
  {% for item in site.data.activities %}
    <article class="activity-entry">
      <div class="activity-entry__year">{{ item.year }}</div>
      <div>
        <h2 class="activity-entry__title">{{ item.title }}</h2>
        <p class="activity-entry__role">{{ item.role }}</p>
      </div>
    </article>
  {% endfor %}
</div>
