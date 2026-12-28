---
layout: default
title: "MysticFiles - My Projects"
---

<!-- Hero Section -->
<section id="home" class="relative min-h-[70vh] flex flex-col items-center justify-center text-center px-4 overflow-hidden border-b border-white/5">
  <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] bg-pbrp-purple/10 rounded-full blur-[100px] -z-10"></div>
  
  <h1 class="text-4xl md:text-6xl lg:text-7xl font-display font-black text-white mb-6 leading-tight">
    <span class="text-gradient">MysticFiles</span> - My Projects
  </h1>
  
  <p class="text-lg md:text-xl text-gray-400 max-w-2xl mb-10 font-light">
    This is where I share my projects and the things I make. Android ROMs and recoveries are one part of MysticFiles, not the whole site.
  </p>

  <div class="flex flex-col sm:flex-row gap-4">
    <a href="#devices" class="px-8 py-3 rounded-full bg-gradient-primary text-white font-bold shadow-lg hover:scale-105 transition-transform">
      <i class="fas fa-folder-open mr-2"></i>Explore Projects
    </a>
    <a href="#about" class="px-8 py-3 rounded-full bg-white/5 border border-white/10 text-white font-bold hover:bg-white/10 transition-colors">
      <i class="fas fa-user mr-2"></i>About MysticFiles
    </a>
  </div>
</section>

<!-- About Section -->
<section id="about" class="py-20 px-4 max-w-7xl mx-auto">
  <div class="text-center mb-16">
    <h2 class="text-3xl font-display font-bold text-white mb-4 text-gradient">About MysticFiles</h2>
    <p class="text-gray-400 max-w-2xl mx-auto">
      MysticFiles is my website for sharing my own projects and work. I make more than recoveries, and this site is where I present the things I create.
    </p>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    <!-- Feature Cards -->
    <div class="p-6 rounded-xl bg-zinc-900 border border-white/5 hover:border-pbrp-red/50 transition-colors">
      <i class="fas fa-lightbulb text-3xl text-pbrp-red mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2">Personal Projects</h3>
      <p class="text-gray-400 text-sm">A home for the projects and ideas I choose to share.</p>
    </div>
    <div class="p-6 rounded-xl bg-zinc-900 border border-white/5 hover:border-pbrp-purple/50 transition-colors">
      <i class="fas fa-mobile-alt text-3xl text-pbrp-purple mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2">Android Projects</h3>
      <p class="text-gray-400 text-sm">ROMs, recoveries, and device-related work are one part of what I make.</p>
    </div>
    <div class="p-6 rounded-xl bg-zinc-900 border border-white/5 hover:border-blue-500/50 transition-colors">
      <i class="fas fa-paint-brush text-3xl text-blue-500 mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2">Other Work</h3>
      <p class="text-gray-400 text-sm">I share more than recovery projects here; this site features my own work.</p>
    </div>
    <div class="p-6 rounded-xl bg-zinc-900 border border-white/5 hover:border-green-500/50 transition-colors">
      <i class="fas fa-layer-group text-3xl text-green-500 mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2">Guides &amp; Notes</h3>
      <p class="text-gray-400 text-sm">Find information and notes related to the projects featured here.</p>
    </div>
    <div class="p-6 rounded-xl bg-zinc-900 border border-white/5 hover:border-yellow-500/50 transition-colors">
      <i class="fas fa-sync text-3xl text-yellow-500 mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2">What's New</h3>
      <p class="text-gray-400 text-sm">New projects and updates are presented here as I share them.</p>
    </div>
    <div class="p-6 rounded-xl bg-zinc-900 border border-white/5 hover:border-pink-500/50 transition-colors">
      <i class="fas fa-language text-3xl text-pink-500 mb-4"></i>
      <h3 class="text-xl font-bold text-white mb-2">Shared on MysticFiles</h3>
      <p class="text-gray-400 text-sm">This website is where I publish and present my own work.</p>
    </div>
  </div>
</section>

<!-- Requirements Section -->
<section id="requirements" class="py-20 bg-zinc-900/50 border-y border-white/5">
  <div class="max-w-4xl mx-auto px-4">
    <h2 class="text-3xl text-center font-display font-bold text-white mb-10 text-gradient">Recovery Installation Requirements</h2>
    
    <div class="bg-black border border-white/10 rounded-xl p-8">
      <ul class="space-y-4">
        <li class="flex items-center gap-4 text-gray-300">
          <i class="fas fa-unlock-alt text-pbrp-red text-xl w-6 text-center"></i>
          <span>Unlocked bootloader (device-specific process)</span>
        </li>
        <li class="flex items-center gap-4 text-gray-300">
          <i class="fas fa-bug text-pbrp-red text-xl w-6 text-center"></i>
          <span>USB debugging enabled</span>
        </li>
        <li class="flex items-center gap-4 text-gray-300">
          <i class="fas fa-terminal text-pbrp-red text-xl w-6 text-center"></i>
          <span>ADB and Fastboot tools installed on your computer</span>
        </li>
        <li class="flex items-center gap-4 text-gray-300">
          <i class="fas fa-usb text-pbrp-red text-xl w-6 text-center"></i>
          <span>Proper USB drivers for your device</span>
        </li>
        <li class="flex items-center gap-4 text-gray-300">
          <i class="fas fa-save text-pbrp-red text-xl w-6 text-center"></i>
          <span>A complete backup of your important data</span>
        </li>
      </ul>
      
      <div class="mt-8 bg-orange-900/20 border-l-4 border-orange-500 p-4 rounded-r-lg">
        <p class="text-orange-200 text-sm">
          <strong>Warning:</strong> Installing a custom recovery may void your warranty. Always follow device-specific guides.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- Devices Section -->
<section id="devices" class="py-20 px-4 max-w-5xl mx-auto">
  <div class="text-center mb-12">
    <h2 class="text-3xl font-display font-bold text-white mb-4 text-gradient">Supported Recovery Devices</h2>
    
    <!-- Search -->
    <div class="relative max-w-xl mx-auto mt-8">
      <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-gray-500"></i>
      <input type="text" id="device-search" onkeyup="filterDevices()" 
        class="w-full bg-zinc-900 text-white pl-12 pr-4 py-4 rounded-xl border border-white/10 focus:outline-none focus:border-pbrp-red transition-colors" 
        placeholder="Search devices (e.g. 'alioth' or 'OnePlus')...">
    </div>
  </div>

  <!-- Device List -->
  <div class="space-y-3" id="device-list">
    {% assign oem_groups = site.oem | group_by:"oem" %}
    {% for group in oem_groups %}
    <div class="oem-section border border-white/10 rounded-xl bg-zinc-900 overflow-hidden">
      <button class="w-full px-6 py-4 flex items-center justify-between hover:bg-white/5 transition-colors oem-toggle" 
              onclick="toggleOem(this)">
        <span class="font-bold text-lg text-white capitalize flex items-center gap-3">
          {{ group.name }}
          <span class="text-xs bg-white/10 px-2 py-0.5 rounded text-gray-400 font-normal">{{ group.items.size }}</span>
        </span>
        <i class="fas fa-chevron-down text-gray-500 transition-transform duration-300"></i>
      </button>
      
      <div class="device-list hidden bg-black/50 p-2 border-t border-white/10 grid grid-cols-1 md:grid-cols-2 gap-2">
        {% for device in group.items %}
        <a href="{{ device.url | relative_url }}" 
           class="device-item flex items-center justify-between p-3 rounded hover:bg-white/10 transition-colors"
           data-title="{{ device.title | downcase }}" 
           data-codename="{{ device.codename | downcase }}">
           <div>
             <div class="text-white font-medium">{{ device.title }}</div>
             <div class="text-xs text-gray-500 font-mono">{{ device.codename }}</div>
           </div>
           <i class="fas fa-chevron-right text-gray-600 text-sm"></i>
        </a>
        {% endfor %}
      </div>
    </div>
    {% endfor %}
  </div>
  
  <div id="no-results" class="hidden text-center py-8 text-gray-500">No devices found.</div>
</section>

<!-- Scripts -->
<script>
  // Device Toggle Logic
  function toggleOem(btn) {
    const list = btn.nextElementSibling;
    const icon = btn.querySelector('.fa-chevron-down');
    
    if (list.classList.contains('hidden')) {
      list.classList.remove('hidden');
      list.classList.add('grid');
      icon.style.transform = 'rotate(180deg)';
    } else {
      list.classList.add('hidden');
      list.classList.remove('grid');
      icon.style.transform = 'rotate(0deg)';
    }
  }

  // Device Filter Logic
  function filterDevices() {
    const query = document.getElementById('device-search').value.toLowerCase();
    const sections = document.querySelectorAll('.oem-section');
    let totalVisible = 0;

    sections.forEach(section => {
      const items = section.querySelectorAll('.device-item');
      let hasMatch = false;
      let sectionTitle = section.querySelector('.oem-toggle span').innerText.toLowerCase();

      // Check if section title matches (e.g. searching "Xiaomi")
      const titleMatch = sectionTitle.includes(query);

      items.forEach(item => {
        const title = item.dataset.title;
        const code = item.dataset.codename;
        
        if (title.includes(query) || code.includes(query) || titleMatch) {
          item.classList.remove('hidden');
          item.classList.add('flex');
          hasMatch = true;
          totalVisible++;
        } else {
          item.classList.add('hidden');
          item.classList.remove('flex');
        }
      });

      if (hasMatch) {
        section.classList.remove('hidden');
        // Auto expand if searching
        if (query.length > 0) {
          const list = section.querySelector('.device-list');
          const icon = section.querySelector('.fa-chevron-down');
          list.classList.remove('hidden');
          list.classList.add('grid');
          icon.style.transform = 'rotate(180deg)';
        }
      } else {
        section.classList.add('hidden');
      }
    });

    const noRes = document.getElementById('no-results');
    if (totalVisible === 0) noRes.classList.remove('hidden');
    else noRes.classList.add('hidden');
  }
</script>
