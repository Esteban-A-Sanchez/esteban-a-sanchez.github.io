---
layout: default
title: "Research & Teaching"
description: "Research and teaching by Esteban Sanchez, PhD student in Linguistics at the University of Oxford."
permalink: /teaching/
---
<h1 class="page-title">{{ page.title | escape }}</h1>

<div class="talk-list teach-page">
{% include research.html %}

<h2 class="{% if site.research.size > 0 %}talk-group-title{% else %}visually-hidden{% endif %}">Teaching</h2>
{% assign classes = site.teaching | sort: "year" | reverse %}
<div class="teach-grid">
  {% for class in classes %}
  {% if class.link %}{% assign url = class.link %}{% unless url contains "://" %}{% assign url = url | relative_url %}{% endunless %}{% endif %}
  <article class="pub-card teach-card{% if class.link %} teach-card-linked{% endif %}">
    <h3 class="teach-title">{% if class.link %}<a href="{{ url }}" target="_blank" rel="noopener">{{ class.title }}</a>{% else %}{{ class.title }}{% endif %}</h3>
    <p class="teach-meta">{% if class.role %}{{ class.role }}<br>{% endif %}{{ class.institution }}<br>{{ class.dates }}</p>
  </article>
  {% endfor %}
</div>
{% if site.teaching.size == 0 %}<p>No classes yet.</p>{% endif %}
</div>
