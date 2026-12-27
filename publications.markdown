---
layout: default
title: Publications
description: "Publications by Esteban Sanchez, PhD student in Linguistics at the University of Oxford."
permalink: /publications/
---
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
    {% assign abstract_text = abstract | strip_html | strip %}
    {% assign word_limit = site.abstract_words | default: 50 %}
    {% assign abstract_length = abstract_text | number_of_words %}
    {% if abstract != "" and pub.summary or abstract_length > word_limit %}
    <div class="pub-abstract-block">
      <p class="pub-summary">{% if pub.summary %}{{ pub.summary }}{% else %}{{ abstract_text | truncatewords: word_limit }}{% endif %}</p>
      <div class="pub-abstract pub-abstract-full" hidden>{{ abstract }}</div>
      <button type="button" class="pub-more-toggle" aria-expanded="false">Read full abstract</button>
    </div>
    {% elsif pub.summary %}
    <p class="pub-summary">{{ pub.summary }}</p>
    {% elsif abstract != "" %}
    <div class="pub-abstract">{{ abstract }}</div>
    {% endif %}
    {% if pub.link or pub.pdf or pub.bibtex %}
    <div class="pub-actions">
      {% if pub.link %}<a class="pub-button" href="{{ pub.link }}" target="_blank" rel="noopener">View paper</a>{% endif %}
      {% if pub.pdf %}{% if pub.pdf contains "://" %}{% assign pdf_url = pub.pdf %}{% else %}{% assign pdf_url = pub.pdf | relative_url %}{% endif %}<a class="pub-button pub-button-secondary" href="{{ pdf_url }}" download>Download PDF</a>{% endif %}
      {% if pub.bibtex %}
      <details class="pub-cite">
        <summary class="pub-button pub-button-secondary"><span class="pub-cite-closed">Cite</span><span class="pub-cite-open">Close &#x2715;</span></summary>
        <div class="pub-cite-panel">
          <pre class="pub-bibtex">{{ pub.bibtex | strip | escape }}</pre>
          <button type="button" class="pub-button pub-copy">Copy BibTeX</button>
        </div>
      </details>
      {% endif %}
    </div>
    {% endif %}
  </article>
  {% else %}
  <p>No publications yet.</p>
  {% endfor %}
</div>

<script>
  document.querySelectorAll('.pub-more-toggle').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var block = btn.closest('.pub-abstract-block');
      var expanded = btn.getAttribute('aria-expanded') === 'true';
      block.querySelector('.pub-summary').hidden = !expanded;
      block.querySelector('.pub-abstract-full').hidden = expanded;
      btn.setAttribute('aria-expanded', String(!expanded));
      btn.textContent = expanded ? 'Read full abstract' : 'Hide full abstract';
    });
  });

  document.querySelectorAll('.pub-copy').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var text = btn.parentElement.querySelector('.pub-bibtex').textContent;
      if (!navigator.clipboard) return;
      navigator.clipboard.writeText(text).then(function () {
        var label = btn.textContent;
        btn.textContent = 'Copied!';
        setTimeout(function () { btn.textContent = label; }, 2000);
      });
    });
  });
</script>
