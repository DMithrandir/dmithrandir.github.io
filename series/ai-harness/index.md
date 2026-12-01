---
layout: page
title: "AI Harness"
permalink: /series/ai-harness/
eyebrow: "SERIES · AI HARNESS"
description: "模型之外的那一层：上下文、工具、重试、回放与评测。记录自己搭 harness 的过程与踩过的坑。"
---

{%- assign parts = site.posts | where: "series", "ai-harness" | sort: "series_part" -%}

<p class="post-lead">
Harness 指模型之外的那层代码：组织上下文、提供工具、处理重试与回放，让任务能跑完、能复现。有人叫它 agent 框架，有人叫脚手架，这里统一叫 harness。
</p>

这个系列记录我自己搭过的东西：上下文怎么组织，工具怎么给，评测怎么跑，失败长什么样。

{%- if parts.size > 0 %}

## 目录

<ul class="series-index">
  {%- for p in parts %}
  <li class="series-index-item">
    <a href="{{ p.url | relative_url }}">
      <span class="si-num">{{ p.series_part | prepend: "0" | slice: -2, 2 }}</span>
      <span class="si-title">{{ p.nav_title | default: p.title }}</span>
      <span class="si-arrow" aria-hidden="true">→</span>
    </a>
    <p class="si-desc">{{ p.excerpt | default: p.description | strip_html | strip_newlines | truncate: 140 }}</p>
  </li>
  {%- endfor %}
</ul>

{%- else %}

<p>这个系列还在整理，第一批文章写完后会出现在这里。</p>

{%- endif %}
