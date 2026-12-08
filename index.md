---
layout: default
title: jared is home
---

Welcome to my blog space!

<div class="section-divider">Most recent blog</div>
{% for post in site.posts limit:1 %}
<div class="post-card">
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <div class="post-meta">{{ post.date | date: "%b %d, %Y" }} · <strong>{{ post.tag | default: "RANDOM" }}</strong></div>
  <p>{{ post.excerpt | strip_html | truncatewords: 35 }}</p>
</div>
{% endfor %}

I am also active on a lot of other places!