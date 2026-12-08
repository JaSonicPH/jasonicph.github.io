---
layout: default
title: Home
---

Welcome to my corner of the internet where I ramble about whatever is currently stuck in my head.

{% for post in site.posts %}
<div class="post-card">
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <div class="post-meta">{{ post.date | date: "%b %d, %Y" }} · <strong>{{ post.tag | default: "RANDOM" }}</strong></div>
  <p>{{ post.excerpt | strip_html | truncatewords: 35 }}</p>
</div>
{% endfor %}
