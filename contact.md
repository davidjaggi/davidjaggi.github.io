---
layout: page
title: Contact
permalink: /contact/
---
<ul>
{% for l in site.data.links %}
  <li><a href="{{ l.url }}" rel="me">{{ l.name }}</a></li>
{% endfor %}
</ul>
