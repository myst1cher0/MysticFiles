---
layout: default
title: "Guides - MysticFiles"
permalink: /guides/
redirect_from:
  - /docs/
  - /docs/build-flags/
  - /official/
---

<div class="max-w-4xl mx-auto py-12 px-4">
  <header class="text-center mb-12">
    <p class="text-sm uppercase tracking-[0.25em] text-pbrp-purple mb-4">Learn &amp; build</p>
    <h1 class="text-4xl md:text-5xl font-display font-bold text-white mb-5">Guides &amp; Notes</h1>
    <p class="text-gray-400 text-lg max-w-2xl mx-auto">
      Practical instructions and technical notes for projects I share on MysticFiles.
    </p>
  </header>

  {% assign guide_posts = site.guides | where_exp: "guide", "guide.published != false" | sort: "date" | reverse %}
  {% if guide_posts.size > 0 %}
    <div class="space-y-5">
      {% for guide in guide_posts %}
        <article class="bg-zinc-900 border border-white/10 rounded-xl p-6 hover:border-white/20 transition-colors">
          {% if guide.date %}
            <p class="text-sm text-gray-500 font-mono mb-2">{{ guide.date | date: "%B %-d, %Y" }}</p>
          {% endif %}
          <h2 class="text-2xl font-display font-bold text-white mb-3">
            <a href="{{ guide.url | relative_url }}" class="hover:text-pbrp-purple transition-colors">{{ guide.title }}</a>
          </h2>
          {% if guide.summary %}
            <p class="text-gray-400 mb-4">{{ guide.summary }}</p>
          {% endif %}
          <a href="{{ guide.url | relative_url }}" class="text-sm text-gray-300 hover:text-white transition-colors">Read guide <span aria-hidden="true">&rarr;</span></a>
        </article>
      {% endfor %}
    </div>
  {% else %}
    <div class="text-center py-16 bg-zinc-900/50 border border-white/10 rounded-2xl">
      <i class="fas fa-book-open text-4xl text-gray-500 mb-4"></i>
      <p class="text-gray-300 text-lg">No guides yet.</p>
      <p class="text-gray-500 mt-2">New guides and notes will appear here.</p>
    </div>
  {% endif %}
</div>
