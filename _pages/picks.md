---
layout: personal
title: Weekly Picks
permalink: /picks/
description: 每周书、电影与音乐的选择。
nav: true
nav_order: 4
---
<article class="content-page picks-archive">
  <header class="page-heading">
    <p class="eyebrow">CULTURE <span aria-hidden="true">/</span> WEEKLY</p>
    <h1>Weekly Picks</h1>
    <p>每周书、电影与音乐的选择。</p>
  </header>
  {% assign issues = site.weekly_picks | sort: "date" | reverse %}
  {% if issues.size > 0 %}
    <ol class="picks-archive-list">
      {% for issue in issues %}
        <li>
          <a href="{{ issue.url | relative_url }}">
            <span class="archive-week">WEEK {{ issue.week }}</span>
            <time datetime="{{ issue.date | date: '%Y-%m-%d' }}">{{ issue.date | date: "%Y.%m.%d" }}</time>
            <span class="archive-title">{{ issue.title | escape }}</span>
            <span class="archive-arrow" aria-hidden="true">↗</span>
          </a>
        </li>
      {% endfor %}
    </ol>
  {% else %}
    <p class="empty-state">新一期推荐整理后会出现在这里。</p>
  {% endif %}
</article>
