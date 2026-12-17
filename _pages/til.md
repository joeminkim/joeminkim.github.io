---
layout: page
title: Today I Learned
permalink: /til/
nav: true
nav_order: 2
description: Short notes on what I learn, one topic at a time.
---

{% assign til_posts = site.categories.til %}
{% if til_posts and til_posts.size > 0 %}

<ul class="post-list">
  {% for post in til_posts %}
    <li>
      <h3><a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
      {% if post.description %}<p>{{ post.description }}</p>{% endif %}
      <p class="post-meta">{{ post.date | date: '%B %d, %Y' }}</p>
    </li>
  {% endfor %}
</ul>
{% else %}
<p>No posts yet.</p>
{% endif %}
