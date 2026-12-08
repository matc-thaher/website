---
layout: default
title: Talks
permalink: /talks/
header_phrase: "Every great and deep difficulty bears in itself its own solution. — Niels Bohr"
show_header_phrase: false
render_with_liquid: true
---

# Talks & Presentations

Invited talks, conference presentations, seminars, and posters. Items are grouped by year. Manual entries are the source of truth; automated imports (when enabled) will only add missing items.

{% assign all_talks = site.data.talks.items %}
{% if all_talks and all_talks.size > 0 %}
{% for yr in (2015..2035) reversed %}
{% assign ys = yr | append: "" %}
{% assign group = all_talks | where_exp: "t", "t.date contains ys" | sort: "date" | reverse %}
{% if group.size > 0 %}

  ## {{ ys }}
  {: .talk-year }

  {% for t in group %}
  **{{ t.title }}**<br>
  {% if t.type %}_{{ t.type }}_{% endif %}{% if t.event %} · {{ t.event }}{% endif %}{% if t.location %} · {{ t.location }}{% endif %} · {{ ys }}<br>
  {% if t.coauthors %}_With {{ t.coauthors }}_<br>{% endif %}
  {% if t.url %}[Event]({{ t.url }}){% endif %}{% if t.slides %} · [Slides]({{ t.slides }}){% endif %}{% if t.poster %} · [Poster]({{ t.poster }}){% endif %}{% if t.video %} · [Video]({{ t.video }}){% endif %}

---
{% endfor %}
{% endif %}
{% endfor %}
{% else %}
No talks listed yet.
{% endif %}

  {%- if t.url or t.slides or t.poster or t.video -%}
  [Event]({{ t.url }}){%- if t.slides %} · [Slides]({{ t.slides }}){%- endif -%}{%- if t.poster %} · [Poster]({{ t.poster }}){%- endif -%}{%- if t.video %} · [Video]({{ t.video }}){%-    endif -%}
  {%- endif %}


> _{{ page.header_phrase }}_
