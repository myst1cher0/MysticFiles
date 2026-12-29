---
layout: default
title: "Apps - MysticFiles"
permalink: /apps/
---

<div class="max-w-6xl mx-auto py-12 px-4">
  <header class="max-w-3xl mx-auto text-center mb-14">
    <p class="text-sm uppercase tracking-[0.25em] text-pink-400 mb-4">Made by EsaiJJ</p>
    <h1 class="text-4xl md:text-5xl font-display font-bold text-white mb-5">Apps &amp; utilities</h1>
    <p class="text-gray-400 text-lg leading-relaxed">
      A look at the Android apps I’m building. They’re not available to download yet; I’ll add release details here when they’re ready.
    </p>
  </header>

  {% assign app_projects = site.apps | where_exp: "app", "app.published != false" | sort: "title" %}
  {% if app_projects.size > 0 %}
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 items-stretch">
      {% for app in app_projects %}
        {% assign app_status = app.status | default: "Coming soon" | strip | downcase %}
        {% if app_status == "released" %}
          {% assign status_classes = "bg-green-500/10 border-green-500/20 text-green-300" %}
        {% elsif app_status == "unavailable" %}
          {% assign status_classes = "bg-red-500/10 border-red-500/20 text-red-300" %}
        {% else %}
          {% assign status_classes = "bg-amber-400/10 border-amber-300/20 text-amber-200" %}
        {% endif %}
        <article class="relative overflow-hidden flex flex-col rounded-2xl bg-zinc-900 border border-white/10 p-6 sm:p-8">
          <div class="absolute -top-20 -right-20 w-56 h-56 rounded-full bg-pink-500/10 blur-3xl pointer-events-none"></div>
          <div class="relative flex items-start justify-between gap-4 mb-7">
            <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-pink-500/20 to-purple-500/20 border border-pink-400/20 flex items-center justify-center text-pink-300 shadow-lg shadow-pink-950/30">
              <i class="{{ app.icon | default: 'fas fa-mobile-alt' }} text-2xl" aria-hidden="true"></i>
            </div>
            <span class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full text-xs font-semibold {{ status_classes }}">
              <span class="w-1.5 h-1.5 rounded-full {% if app_status == 'released' %}bg-green-300{% elsif app_status == 'unavailable' %}bg-red-300{% else %}bg-amber-300{% endif %}"></span> {{ app.status | default: "Coming soon" }}
            </span>
          </div>

          <div class="relative flex-grow">
            {% if app.category %}
              <p class="text-xs uppercase tracking-[0.2em] text-pink-300/80 mb-2">{{ app.category }}</p>
            {% endif %}
            <h2 class="text-3xl font-display font-bold text-white mb-3">
              <a href="{{ app.url | relative_url }}" class="hover:text-pink-300 transition-colors">{{ app.title }}</a>
            </h2>
            {% if app.summary %}
              <p class="text-gray-300 leading-relaxed">{{ app.summary }}</p>
            {% endif %}
          </div>

          <div class="relative mt-7 pt-5 border-t border-white/10 flex items-center justify-between gap-4">
            <a href="{{ app.url | relative_url }}" class="text-sm text-gray-400 hover:text-white transition-colors">App details <span aria-hidden="true">&rarr;</span></a>
            {% if app.download_url and app_status == "released" %}
              <a href="{{ app.download_url }}" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-pink-600 hover:bg-pink-500 text-white text-sm font-semibold transition-colors">
                <i class="fas fa-download" aria-hidden="true"></i> Download
              </a>
            {% else %}
              <button type="button" disabled aria-label="{{ app.title }} download unavailable" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-white/5 border border-white/10 text-gray-500 text-sm font-semibold cursor-not-allowed">
                <i class="fas fa-download" aria-hidden="true"></i>
                {% if app_status == "unavailable" %}Unavailable{% elsif app_status == "released" %}Download unavailable{% else %}Download{% endif %}
              </button>
            {% endif %}
          </div>
        </article>
      {% endfor %}
    </div>
  {% else %}
    <div class="text-center py-16 bg-zinc-900/50 border border-white/10 rounded-2xl">
      <i class="fas fa-mobile-alt text-4xl text-gray-500 mb-4"></i>
      <p class="text-gray-300 text-lg">No apps listed yet.</p>
      <p class="text-gray-500 mt-2">Apps will appear here as they’re added.</p>
    </div>
  {% endif %}
</div>
