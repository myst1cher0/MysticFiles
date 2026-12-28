---
layout: default
title: "News - MysticFiles"
permalink: /news/
---

<div class="max-w-4xl mx-auto py-12 px-4">
  <header class="text-center mb-12">
    <h1 class="text-4xl md:text-5xl font-display font-bold text-white mb-4 text-gradient">News</h1>
    <p class="text-gray-400 text-lg">Updates and announcements about my projects.</p>
  </header>

  {% assign news_posts = site.news | where_exp: "post", "post.published != false" | sort: "date" | reverse %}
  {% if news_posts.size > 0 %}
    <div class="space-y-5">
      {% for post in news_posts %}
        <article class="bg-zinc-900 border border-white/10 rounded-xl p-6 hover:border-white/20 transition-colors">
          <p class="text-sm text-gray-500 font-mono mb-2">{{ post.date | date: "%B %-d, %Y" }}</p>
          <h2 class="text-2xl font-display font-bold text-white mb-3">
            <a href="{{ post.url | relative_url }}" class="hover:text-pbrp-red transition-colors">{{ post.title }}</a>
          </h2>
          {% if post.summary %}
            <p class="text-gray-400 mb-4">{{ post.summary }}</p>
          {% endif %}
          <a href="{{ post.url | relative_url }}" class="text-sm text-gray-300 hover:text-white transition-colors">Read update <span aria-hidden="true">&rarr;</span></a>
        </article>
      {% endfor %}
    </div>
  {% else %}
    <div class="text-center py-16 bg-zinc-900/50 border border-white/10 rounded-2xl">
      <i class="far fa-newspaper text-4xl text-gray-500 mb-4"></i>
      <p class="text-gray-300 text-lg">No news yet.</p>
      <p class="text-gray-500 mt-2">Check back for project updates.</p>
    </div>
  {% endif %}
</div>
