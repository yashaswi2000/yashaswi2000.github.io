---
layout: home
title: Posts
permalink: /posts/
---

<div id="experience-log" hidden></div>
{% if site.categories.experiences.size > 0 %}
<details>
  <summary>Personal experiences ({{ site.categories.experiences.size }})</summary>
  <ul>
    {% for entry in site.categories.experiences %}
    <li><time datetime="{{ entry.date | date_to_xmlschema }}">{{ entry.date | date: "%b %-d, %Y" }}</time> · <a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></li>
    {% endfor %}
  </ul>
</details>
{% endif %}
