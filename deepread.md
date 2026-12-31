---
layout: page
title: 技术长文
permalink: /deepread/
sitemap: false
---

{% assign guides = site.posts | where: "deepread", true %}
{% include post-list.html posts=guides date_format="%Y.%m.%d" %}
