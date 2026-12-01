---
layout: page
title: blog
description: Notes on large language models, test-time scaling, and research.
permalink: /blog/
nav: true
nav_order: 3
---

{% if site.posts.size > 0 %}

<ul class="post-list">
  {% for post in site.posts %}
    <li>
      <h2><a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      <p class="post-meta">{{ post.date | date: '%B %d, %Y' }}</p>
      {% if post.description %}
        <p>{{ post.description }}</p>
      {% else %}
        {{ post.excerpt }}
      {% endif %}
    </li>
  {% endfor %}
</ul>

<p><a href="{{ '/feed.xml' | relative_url }}">Subscribe via RSS</a></p>
{% else %}

<p>No posts yet. Check back soon for research notes and updates.</p>
{% endif %}
