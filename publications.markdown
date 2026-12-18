---
layout: default
title: Publications
permalink: /publications/
---
<link rel="stylesheet" href="{{ "/assets/css/style.css" | relative_url }}">

<h1 class="page-title">Publications</h1>

{% assign pubs = site.publications | sort: "year" | reverse %}
<div class="pub-grid">
  {% for pub in pubs %}
  <article class="pub-card">
    <h2 class="pub-title">
      {% if pub.link %}<a href="{{ pub.link }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}
    </h2>
    <p class="pub-authors">{{ pub.authors }}</p>
    <p class="pub-venue">
      <em>{{ pub.journal }}</em>{% if pub.volume %} {{ pub.volume }}{% endif %}{% if pub.status %} · {{ pub.status }}{% elsif pub.year %} · {{ pub.year }}{% endif %}
    </p>
    {% assign abstract = pub.content | strip %}
    {% if abstract != "" %}
    <div class="pub-abstract">{{ abstract }}</div>
    {% endif %}
    {% if pub.link or pub.pdf %}
    <div class="pub-actions">
      {% if pub.link %}<a class="pub-button" href="{{ pub.link }}" target="_blank" rel="noopener">View paper</a>{% endif %}
      {% if pub.pdf %}{% if pub.pdf contains "://" %}{% assign pdf_url = pub.pdf %}{% else %}{% assign pdf_url = pub.pdf | relative_url %}{% endif %}<a class="pub-button pub-button-secondary" href="{{ pdf_url }}" download>Download PDF</a>{% endif %}
    </div>
    {% endif %}
  </article>
  {% else %}
  <p>No publications yet.</p>
  {% endfor %}
</div>
