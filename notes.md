---
layout: page
title: Notes
permalink: /notes/
---
<ul class="post-list">
{% for p in site.posts %}
  <li><a href="{{ p.url | relative_url }}">{{ p.title }}</a><br>
  <span class="meta">{{ p.date | date: "%-d %B %Y" }}</span></li>
{% endfor %}
</ul>
