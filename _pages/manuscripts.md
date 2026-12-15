---
layout: page
permalink: /manuscripts/
title: manuscripts
description: Author manuscripts of work under review or in preparation. These are my own versions, posted so that the work can be read before it appears in a journal.
nav: false # reachable by link; add to the navbar by setting this to true
---

{% if site.data.manuscripts and site.data.manuscripts.size > 0 %}
  <ul class="manuscripts-list">
    {% for item in site.data.manuscripts %}
      <li>
        <div class="manuscript-title">
          <a href="{{ item.file | prepend: '/assets/pdf/manuscripts/' | relative_url }}" target="_blank" rel="noopener noreferrer">{{ item.title }}</a>
        </div>
        <div class="manuscript-status text-muted">{{ item.status }}</div>
        {% if item.note %}<div class="manuscript-note text-muted">{{ item.note }}</div>{% endif %}
      </li>
    {% endfor %}
  </ul>
{% else %}
  <p class="text-muted">Nothing posted here yet.</p>
{% endif %}
