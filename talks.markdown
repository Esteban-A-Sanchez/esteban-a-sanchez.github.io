---
layout: default
title: Talks
description: "Talks by Esteban Sanchez, PhD student in Linguistics at the University of Oxford."
permalink: /talks/
---
<h1 class="page-title">Talks</h1>

{% assign groups = "invited|Invited Talks,conference|Conference Presentations,workshop|Workshops,colloquium|Colloquia,poster|Posters" | split: "," %}
{% assign all_talks = site.talks | sort: "date" | reverse %}

<div class="talk-list">
{% for group in groups %}
  {% assign parts = group | split: "|" %}
  {% assign talks = all_talks | where: "type", parts[0] %}
  {% if talks.size > 0 %}
  <h2 class="talk-group-title">{{ parts[1] }}</h2>
  {% for talk in talks %}
  <article class="pub-card talk-card">
    <div class="talk-header">
      <h3 class="talk-title">{{ talk.title }}</h3>
      <span class="talk-date">{{ talk.date | date: "%B %Y" }}</span>
    </div>
    <p class="talk-event"><em>{{ talk.event }}</em>{% if talk.venue %}, {{ talk.venue }}{% endif %}{% if talk.location %} · {{ talk.location }}{% endif %}</p>
    {% if talk.with %}<p class="talk-with">{{ talk.with }}</p>{% endif %}
    {% if talk.slides or talk.handout or talk.abstract %}
    <div class="pub-actions">
      {% assign kinds = "slides,handout,abstract" | split: "," %}
      {% for kind in kinds %}
        {% assign url = talk[kind] %}
        {% if url %}
          {% unless url contains "://" %}{% assign url = url | relative_url %}{% endunless %}
          <a class="pub-button pub-button-secondary" href="{{ url }}" target="_blank" rel="noopener">{{ kind | capitalize }}</a>
        {% endif %}
      {% endfor %}
    </div>
    {% endif %}
  </article>
  {% endfor %}
  {% endif %}
{% endfor %}
{% if site.talks.size == 0 %}<p>No talks yet.</p>{% endif %}
</div>
