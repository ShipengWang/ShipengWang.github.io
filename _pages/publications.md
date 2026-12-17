---
layout: page
permalink: /publications/
title: publications
years: [2027, 2026, 2024, 2023, 2021, 2019]
nav: true
nav_order: 2
---
<!-- _pages/publications.md -->

<div class="publications">
  {% include publication_legend.html %}

{%- for y in page.years %}

<h2 class="year">{{y}}</h2>
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}

</div>
