---
layout: default
title: "MysticFiles - My Projects"
---

<section class="relative overflow-hidden border-b border-white/5 px-4 py-20 md:py-28 text-center">
  <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] bg-pbrp-purple/10 rounded-full blur-[100px] -z-10"></div>
  <p class="text-sm uppercase tracking-[0.3em] text-gray-400 mb-5">Projects · Ideas · Updates</p>
  <h1 class="text-4xl md:text-6xl lg:text-7xl font-display font-black text-white mb-6 leading-tight">
    Welcome to <span class="text-gradient">MysticFiles</span>
  </h1>
  <p class="text-lg md:text-xl text-gray-400 max-w-2xl mx-auto mb-10 font-light">
    A home for the projects I build, the ideas I explore, and the updates I want to share.
  </p>
  <a href="{{ '/news/' | relative_url }}" class="inline-flex items-center gap-2 px-7 py-3 rounded-full bg-gradient-primary text-white font-bold shadow-lg hover:scale-105 transition-transform">
    <i class="far fa-newspaper"></i> Read the latest
  </a>
</section>

<section class="py-16 md:py-20 px-4 max-w-6xl mx-auto">
  <div class="text-center mb-10">
    <h2 class="text-3xl font-display font-bold text-white mb-3">Explore MysticFiles</h2>
    <p class="text-gray-400">Browse the different parts of the site.</p>
  </div>

  <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-5">
    <a href="{{ '/about/' | relative_url }}" class="group rounded-2xl bg-zinc-900 border border-white/10 p-6 hover:border-pbrp-red/50 transition-colors">
      <i class="fas fa-user text-2xl text-pbrp-red mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2 group-hover:text-pbrp-red transition-colors">About</h3>
      <p class="text-gray-400 text-sm leading-relaxed">Learn what MysticFiles is about and the kind of work I share here.</p>
      <span class="inline-block mt-5 text-sm text-gray-300">Get to know the site <span aria-hidden="true">&rarr;</span></span>
    </a>

    <a href="{{ '/devices/' | relative_url }}" class="group rounded-2xl bg-zinc-900 border border-white/10 p-6 hover:border-pbrp-purple/50 transition-colors">
      <i class="fas fa-mobile-alt text-2xl text-pbrp-purple mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2 group-hover:text-pbrp-purple transition-colors">Devices</h3>
      <p class="text-gray-400 text-sm leading-relaxed">Find device-specific project pages and recovery information.</p>
      <span class="inline-block mt-5 text-sm text-gray-300">Browse devices <span aria-hidden="true">&rarr;</span></span>
    </a>

    <a href="{{ '/apps/' | relative_url }}" class="group rounded-2xl bg-zinc-900 border border-white/10 p-6 hover:border-pink-500/50 transition-colors">
      <i class="fas fa-th-large text-2xl text-pink-400 mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2 group-hover:text-pink-400 transition-colors">Apps</h3>
      <p class="text-gray-400 text-sm leading-relaxed">A showcase of the apps I’ve made, with release information as it becomes available.</p>
      <span class="inline-block mt-5 text-sm text-gray-300">Explore apps <span aria-hidden="true">&rarr;</span></span>
    </a>

    <a href="{{ '/guides/' | relative_url }}" class="group rounded-2xl bg-zinc-900 border border-white/10 p-6 hover:border-blue-500/50 transition-colors">
      <i class="fas fa-book-open text-2xl text-blue-400 mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2 group-hover:text-blue-400 transition-colors">Guides</h3>
      {% assign latest_guide = site.guides | where_exp: "guide", "guide.published != false" | sort: "date" | reverse | first %}
      {% if latest_guide %}
        <p class="text-gray-400 text-sm leading-relaxed">Latest: {{ latest_guide.title }}{% if latest_guide.summary %} — {{ latest_guide.summary }}{% endif %}</p>
        <span class="inline-block mt-5 text-sm text-gray-300">Explore guides <span aria-hidden="true">&rarr;</span></span>
      {% else %}
        <p class="text-gray-400 text-sm leading-relaxed">Practical guides and technical notes for the projects will appear here.</p>
        <span class="inline-block mt-5 text-sm text-gray-300">Browse guides <span aria-hidden="true">&rarr;</span></span>
      {% endif %}
    </a>

    <a href="{{ '/news/' | relative_url }}" class="group rounded-2xl bg-zinc-900 border border-white/10 p-6 hover:border-green-500/50 transition-colors">
      <i class="far fa-newspaper text-2xl text-green-400 mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2 group-hover:text-green-400 transition-colors">News</h3>
      {% assign latest_news = site.news | where_exp: "post", "post.published != false" | sort: "date" | reverse | first %}
      {% if latest_news %}
        <p class="text-gray-400 text-sm leading-relaxed">Latest: {{ latest_news.title }}{% if latest_news.summary %} — {{ latest_news.summary }}{% endif %}</p>
        <span class="inline-block mt-5 text-sm text-gray-300">Read updates <span aria-hidden="true">&rarr;</span></span>
      {% else %}
        <p class="text-gray-400 text-sm leading-relaxed">Project updates and announcements will appear here.</p>
        <span class="inline-block mt-5 text-sm text-gray-300">Visit the news page <span aria-hidden="true">&rarr;</span></span>
      {% endif %}
    </a>
  </div>
</section>
