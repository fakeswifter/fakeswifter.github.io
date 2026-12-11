---
layout: personal
title: fakeswifter
permalink: /
description: fakeswifter(jhy)的个人主页、研究工作、项目与技术笔记。
---
{% assign current_issue = site.weekly_picks | sort: "date" | reverse | first %}
<section class="profile-hero" aria-labelledby="profile-title">
  <div class="profile-copy">
    <p class="eyebrow">ARTIFICIAL INTELLIGIENCE <span aria-hidden="true">/</span> MASTER</p>
    <h1 id="profile-title">fakeswifter</h1>
    <p class="profile-bio">2026 - now bjtu cs ai master ; 2022 - 2026 sztu bachelor's degree</p>
    <p class="profile-award">Awards: Apple Swift Student Challenge 2024 Winner.</p>
    <div class="profile-links">
      <a href="{{ '/research/' | relative_url }}">Research <span aria-hidden="true">→</span></a>
      <a href="{{ '/projects/' | relative_url }}">Projects <span aria-hidden="true">→</span></a>
      <a href="https://github.com/fakeswifter" target="_blank" rel="noopener noreferrer">GitHub <span aria-hidden="true">↗</span></a>
    </div>
  </div>
  <figure class="profile-portrait">
    <img src="{{ '/assets/img/avatar.jpg' | relative_url }}" alt="fakeswifter" width="616" height="827">
  </figure>
</section>

<section class="home-section" id="research" aria-labelledby="home-research-title">
  <div class="section-rail">
    <h2 id="home-research-title">Research</h2>
    <span>IN PROGRESS</span>
  </div>
  <div class="section-content">
    <p>研究工作与关注方向正在推进，确定后会在这里更新。</p>
    <a class="text-link" href="{{ '/research/' | relative_url }}">研究页面 <span aria-hidden="true">→</span></a>
  </div>
</section>

<section class="home-section" id="projects" aria-labelledby="home-projects-title">
  <div class="section-rail">
    <h2 id="home-projects-title">Projects</h2>
    <span>SELECTED WORK</span>
  </div>
  <div class="section-content">
    {% include project-list.liquid limit=3 %}
    <a class="text-link section-end-link" href="{{ '/projects/' | relative_url }}">全部项目 <span aria-hidden="true">→</span></a>
  </div>
</section>

<section class="home-section" id="writing" aria-labelledby="home-writing-title">
  <div class="section-rail">
    <h2 id="home-writing-title">Blog</h2>
    <span>NOTES</span>
  </div>
  <div class="section-content">
    <p class="section-description">研究、代码与工具的记录。</p>
    {% include post-list.liquid limit=3 %}
    <a class="text-link section-end-link" href="{{ '/blog/' | relative_url }}">全部文章 <span aria-hidden="true">→</span></a>
  </div>
</section>

<section class="home-section home-picks" id="weekly-picks" aria-labelledby="home-picks-title">
  <div class="section-rail">
    <h2 id="home-picks-title">Weekly Picks</h2>
    {% if current_issue %}<span>WEEK {{ current_issue.week }} · {{ current_issue.date | date: '%Y' }}</span>{% endif %}
  </div>
  <div class="section-content">
    {% if current_issue %}
      {% if current_issue.intro %}<p class="weekly-picks-intro">{{ current_issue.intro | escape }}</p>{% endif %}
      {% include weekly-pick-list.liquid issue=current_issue %}
      <a class="text-link section-end-link" href="{{ '/picks/' | relative_url }}">往期推荐 <span aria-hidden="true">→</span></a>
    {% else %}
      <p class="section-description">新一期推荐整理后会出现在这里。</p>
    {% endif %}
  </div>
</section>
