---
title: Online Hosted Instructions
permalink: index.html
layout: home
---

# Content Directory

Hyperlinks to each lab exercise are listed below. To prepare for the exam, use the [Learn map]({{ site.github.url }}/LEARN-MAP.html) and the [practice assessment](https://aka.ms/SC100-PA).

## Labs

{% assign labs = site.pages | where_exp:"page", "page.url contains '/Instructions/Labs'" %}
| Lab | Duration |
| --- | --- |
{% for activity in labs %}| [{{ activity.lab.title }}]({{ site.github.url }}{{ activity.url }}) | {{ activity.lab.duration }} |
{% endfor %}
