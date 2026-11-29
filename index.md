---
title: USACO Writeups
---

# USACO Writeups

My solutions and explanations for USACO contest problems and practice problems from the [USACO Guide](https://usaco.guide/), all in Java.

{% assign writeups = site.pages | where_exp: "p", "p.path contains '/src/'" | sort: "path" %}
{% if writeups.size == 0 %}
*No writeups yet. Check back soon.*
{% else %}
{% assign groups = writeups | group_by_exp: "p", "p.dir" %}
{% for g in groups %}
## {{ g.name | remove: "/src" | remove_first: "/" | split: "/" | join: " › " }}
{% for p in g.items %}
- [{{ p.title | default: p.name }}]({{ p.url | relative_url }})
{% endfor %}
{% endfor %}
{% endif %}
