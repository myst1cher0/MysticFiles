---
layout: default
title: "Devices - MysticFiles"
permalink: /devices/
---

<div class="max-w-5xl mx-auto py-12 px-4">
  <header class="text-center mb-12">
    <p class="text-sm uppercase tracking-[0.25em] text-pbrp-red mb-4">Projects &amp; support</p>
    <h1 class="text-4xl md:text-5xl font-display font-bold text-white mb-5">Device projects</h1>
    <p class="text-gray-400 text-lg max-w-2xl mx-auto">
      Browse device-specific pages, project details, downloads, and recovery information. Availability and instructions vary by device.
    </p>
  </header>

  <div class="relative max-w-xl mx-auto mb-10">
    <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-gray-500"></i>
    <input type="search" id="device-search" oninput="filterDevices()"
      class="w-full bg-zinc-900 text-white pl-12 pr-4 py-4 rounded-xl border border-white/10 focus:outline-none focus:border-pbrp-red transition-colors"
      placeholder="Search by device name, codename, or manufacturer...">
  </div>

  <div class="space-y-3" id="device-list">
    {% assign oem_groups = site.oem | group_by: "oem" %}
    {% for group in oem_groups %}
    <section class="oem-section border border-white/10 rounded-xl bg-zinc-900 overflow-hidden">
      <button type="button" class="w-full px-6 py-4 flex items-center justify-between hover:bg-white/5 transition-colors oem-toggle" onclick="toggleOem(this)" aria-expanded="false">
        <span class="font-bold text-lg text-white capitalize flex items-center gap-3">
          {{ group.name }}
          <span class="text-xs bg-white/10 px-2 py-0.5 rounded text-gray-400 font-normal">{{ group.items.size }}</span>
        </span>
        <i class="fas fa-chevron-down text-gray-500 transition-transform duration-300"></i>
      </button>
      <div class="device-list hidden bg-black/50 p-2 border-t border-white/10 grid grid-cols-1 md:grid-cols-2 gap-2">
        {% for device in group.items %}
        <a href="{{ device.url | relative_url }}" class="device-item flex items-center justify-between p-3 rounded hover:bg-white/10 transition-colors"
          data-title="{{ device.title | downcase }}" data-codename="{{ device.codename | downcase }}" data-oem="{{ device.oem | downcase }}">
          <span>
            <span class="block text-white font-medium">{{ device.title }}</span>
            <span class="block text-xs text-gray-500 font-mono">{{ device.codename }}</span>
          </span>
          <i class="fas fa-chevron-right text-gray-600 text-sm"></i>
        </a>
        {% endfor %}
      </div>
    </section>
    {% endfor %}
  </div>

  <p id="no-results" class="hidden text-center py-10 text-gray-500">No matching devices found.</p>
</div>

<script>
  function toggleOem(button) {
    const list = button.nextElementSibling;
    const expanded = button.getAttribute('aria-expanded') === 'true';
    button.setAttribute('aria-expanded', String(!expanded));
    list.classList.toggle('hidden', expanded);
    list.classList.toggle('grid', !expanded);
    button.querySelector('.fa-chevron-down').style.transform = expanded ? 'rotate(0deg)' : 'rotate(180deg)';
  }

  function filterDevices() {
    const query = document.getElementById('device-search').value.trim().toLowerCase();
    let visibleCount = 0;

    document.querySelectorAll('.oem-section').forEach(section => {
      const items = [...section.querySelectorAll('.device-item')];
      const sectionName = items[0]?.dataset.oem || '';
      const manufacturerMatches = sectionName.includes(query);
      let sectionHasMatch = false;

      items.forEach(item => {
        const matches = !query || manufacturerMatches || item.dataset.title.includes(query) || item.dataset.codename.includes(query);
        item.classList.toggle('hidden', !matches);
        item.classList.toggle('flex', matches);
        if (matches) {
          sectionHasMatch = true;
          visibleCount++;
        }
      });

      section.classList.toggle('hidden', !sectionHasMatch);
      if (query && sectionHasMatch) {
        const button = section.querySelector('.oem-toggle');
        const list = button.nextElementSibling;
        button.setAttribute('aria-expanded', 'true');
        list.classList.remove('hidden');
        list.classList.add('grid');
        button.querySelector('.fa-chevron-down').style.transform = 'rotate(180deg)';
      }
    });

    document.getElementById('no-results').classList.toggle('hidden', visibleCount > 0);
  }
</script>
