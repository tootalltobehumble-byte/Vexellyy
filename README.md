<!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>VEXELLY | NEON LABORATORY</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Epilogue:wght@400;700;800;900&amp;family=Manrope:wght@400;500;700&amp;family=Space_Grotesk:wght@400;700&amp;family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
          darkMode: "class",
          theme: {
            extend: {
              "colors": {
                      "surface-container-low": "#181c22",
                      "tertiary-container": "#00848a",
                      "surface-dim": "#10141a",
                      "secondary-fixed-dim": "#ecb1ff",
                      "inverse-on-surface": "#2d3137",
                      "surface": "#10141a",
                      "secondary": "#ecb1ff",
                      "on-primary-container": "#ffffff",
                      "outline-variant": "#514254",
                      "on-error-container": "#ffdad6",
                      "surface-container": "#1c2026",
                      "on-tertiary-fixed-variant": "#004f53",
                      "on-secondary": "#520070",
                      "surface-container-lowest": "#0a0e14",
                      "on-surface": "#dfe2eb",
                      "surface-container-high": "#262a31",
                      "surface-tint": "#ffb1c4",
                      "on-tertiary-fixed": "#002021",
                      "on-tertiary-container": "#000606",
                      "on-background": "#dfe2eb",
                      "tertiary": "#00dce5",
                      "on-primary-fixed-variant": "#8f0044",
                      "on-surface-variant": "#d5c0d7",
                      "primary-container": "#e70073",
                      "secondary-fixed": "#f9d8ff",
                      "surface-container-highest": "#31353c",
                      "background": "#10141a",
                      "error": "#ffb4ab",
                      "inverse-surface": "#dfe2eb",
                      "on-error": "#690005",
                      "primary": "#ffb1c4",
                      "error-container": "#93000a",
                      "primary-fixed-dim": "#ffb1c4",
                      "on-primary-fixed": "#3f001a",
                      "outline": "#9d8ba0",
                      "on-secondary-fixed": "#320046",
                      "tertiary-fixed": "#63f7ff",
                      "surface-variant": "#31353c",
                      "tertiary-fixed-dim": "#00dce5",
                      "inverse-primary": "#ba005b",
                      "on-tertiary": "#003739",
                      "secondary-container": "#d05bff",
                      "primary-fixed": "#ffd9e1",
                      "surface-bright": "#353940",
                      "on-secondary-fixed-variant": "#75009e",
                      "on-primary": "#65002e",
                      "on-secondary-container": "#480063"
              },
              "borderRadius": {
                      "DEFAULT": "0.125rem",
                      "lg": "0.25rem",
                      "xl": "0.5rem",
                      "full": "0.75rem"
              },
              "fontFamily": {
                      "headline": ["Epilogue"],
                      "body": ["Manrope"],
                      "label": ["Space Grotesk"]
              }
            },
          },
        }
      </script>
<style>
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .thermal-glow-text {
            text-shadow: 0 0 20px rgba(236, 177, 255, 0.3);
        }
        .thermal-pulse-active {
            box-shadow: 0 0 10px #ffb1c4;
        }
        .tonal-shift-no-borders {
            border: none !important;
        }
    </style>
</head>
<body class="bg-surface-container-lowest text-on-surface font-body selection:bg-primary selection:text-on-primary">
<!-- TopNavBar -->
<nav class="fixed top-0 w-full z-50 bg-[#10141a]/60 backdrop-blur-xl shadow-[0_0_48px_0_rgba(236,177,255,0.1)] tonal-shift-no-borders">
<div class="flex justify-between items-center px-8 py-6 max-w-screen-2xl mx-auto">
<div class="text-2xl font-black tracking-tighter text-[#dfe2eb] font-headline uppercase">VEXELLY</div>
<div class="hidden md:flex items-center gap-10 font-headline tracking-tighter">
<a class="text-[#00dce5] border-b-2 border-[#00dce5] pb-1 transition-all duration-300 hover:scale-105" href="#">Services</a>
<a class="text-[#dfe2eb]/70 hover:text-[#00dce5] transition-all duration-300 hover:scale-105" href="#">Work</a>
<a class="text-[#dfe2eb]/70 hover:text-[#00dce5] transition-all duration-300 hover:scale-105" href="#">Agency</a>
<a class="text-[#dfe2eb]/70 hover:text-[#00dce5] transition-all duration-300 hover:scale-105" href="#">Contact</a>
</div>
<button class="bg-gradient-to-br from-primary-container to-on-secondary-container text-on-primary-container px-6 py-2 rounded-sm font-headline font-bold transition-all duration-300 hover:scale-105 active:opacity-80 scale-95 uppercase tracking-tight">
                Start Project
            </button>
</div>
</nav>
<main class="pt-24">
<!-- Hero Section -->
<section class="relative min-h-[921px] flex items-center px-8 max-w-screen-2xl mx-auto overflow-hidden">
<div class="z-10 w-full md:w-3/4">
<div class="mb-6 flex gap-4 items-center">
<span class="font-label text-xs uppercase tracking-widest text-tertiary">Neon Laboratory Vol. 01</span>
<div class="h-[1px] w-12 bg-outline-variant/40"></div>
</div>
<h1 class="font-headline text-6xl md:text-[8rem] font-black leading-[0.9] tracking-tighter mb-8 thermal-glow-text">
                    PRECISION<br/>
<span class="text-transparent bg-clip-text bg-gradient-to-r from-primary to-secondary">KINETICISM.</span>
</h1>
<p class="font-body text-xl md:text-2xl text-on-surface-variant max-w-2xl mb-12 leading-relaxed">
                    We engineer high-frequency digital experiences where raw energy meets mathematical precision. Transforming brands into light-speed market leaders.
                </p>
<div class="flex flex-wrap gap-6 items-center">
<button class="bg-tertiary text-on-tertiary-container px-10 py-5 rounded-sm font-headline font-extrabold text-lg uppercase tracking-tighter hover:scale-105 transition-transform active:scale-95 shadow-[0_0_30px_rgba(0,220,229,0.3)]">
                        Launch Engine
                    </button>
<div class="flex items-center gap-3 group cursor-pointer">
<div class="w-12 h-12 rounded-full border border-outline-variant flex items-center justify-center group-hover:bg-surface-bright transition-colors">
<span class="material-symbols-outlined text-tertiary" data-icon="play_arrow">play_arrow</span>
</div>
<span class="font-label text-sm uppercase tracking-widest">Showreel 2024</span>
</div>
</div>
</div>
<!-- Asymmetric Floating Element -->
<div class="absolute right-0 top-1/2 -translate-y-1/2 w-1/2 h-4/5 hidden md:block">
<div class="relative w-full h-full bg-surface-container-low/60 backdrop-blur-3xl rounded-sm overflow-hidden transform rotate-3 scale-110 translate-x-20 border border-outline-variant/10">
<img alt="Abstract digital rendering" class="w-full h-full object-cover mix-blend-overlay opacity-60" data-alt="abstract flowing 3D crystalline shapes with magenta and cyan light refracting through glass surfaces on a dark background" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCJbuyXded8owCi4kqCEMM5vTI8TsMZPw7S3xUxnBNGClnFrsRWIOoaj4FCE_8Dxy5DXN_KRnOcBr3N0QK_SmO2DmqxZNlAirUJVQTKUuyUHC5UfPjduGwax5chuI6i_MtfV42BTF5_TT7qLeBKQEYXhyDvX9hSFpiA9-vJnPWWhaFkdOJRs9mVSZJ_ef3EXCgX_Z3F7eAeBgYJu6tUQzSzk5u-lxjXKLVVllgilSWgAU8sEXanjEDzDewDmEw7IpWlDw69G2UXNi4"/>
<div class="absolute inset-0 bg-gradient-to-tr from-surface-container-lowest via-transparent to-transparent"></div>
</div>
</div>
</section>
<!-- Thermal Pulse Page Indicator -->
<div class="px-8 max-w-screen-2xl mx-auto flex gap-2 mb-32">
<div class="h-1 w-12 bg-primary thermal-pulse-active"></div>
<div class="h-1 w-8 bg-outline-variant/20"></div>
<div class="h-1 w-4 bg-outline-variant/20"></div>
</div>
<!-- Services Bento Grid -->
<section class="px-8 max-w-screen-2xl mx-auto mb-40">
<div class="flex justify-between items-end mb-16">
<div>
<h2 class="font-headline text-5xl font-bold tracking-tighter mb-4 uppercase">Capabilities</h2>
<p class="font-label text-tertiary tracking-[0.2em] uppercase text-xs">Technical excellence in digital craftsmanship</p>
</div>
<div class="hidden md:block h-[1px] flex-grow mx-12 bg-outline-variant/20"></div>
</div>
<div class="grid grid-cols-1 md:grid-cols-12 gap-1 auto-rows-[250px]">
<!-- Service 1 -->
<div class="md:col-span-8 md:row-span-2 bg-surface-container-low p-10 flex flex-col justify-between hover:bg-surface-container transition-colors group cursor-pointer relative overflow-hidden">
<span class="material-symbols-outlined text-5xl text-tertiary mb-8" data-icon="terminal">terminal</span>
<div>
<h3 class="font-headline text-4xl font-bold mb-4 tracking-tight group-hover:text-tertiary transition-colors">Creative Architecture</h3>
<p class="font-body text-on-surface-variant max-w-lg">Designing the skeletal structure of your brand's digital ecosystem with absolute mathematical clarity.</p>
</div>
<div class="absolute top-0 right-0 p-8">
<span class="font-label text-outline text-2xl">01</span>
</div>
</div>
<!-- Service 2 -->
<div class="md:col-span-4 md:row-span-1 bg-surface-container-high p-8 flex flex-col justify-between hover:bg-surface-bright transition-colors group cursor-pointer">
<div class="flex justify-between items-start">
<span class="material-symbols-outlined text-3xl text-tertiary" data-icon="bolt">bolt</span>
<span class="font-label text-outline text-xl">02</span>
</div>
<h3 class="font-headline text-xl font-bold tracking-tight">Kinetic Motion</h3>
</div>
<!-- Service 3 -->
<div class="md:col-span-4 md:row-span-1 bg-surface-container-low p-8 flex flex-col justify-between hover:bg-surface-container transition-colors group cursor-pointer border-t border-l border-outline-variant/10">
<div class="flex justify-between items-start">
<span class="material-symbols-outlined text-3xl text-tertiary" data-icon="view_in_ar">view_in_ar</span>
<span class="font-label text-outline text-xl">03</span>
</div>
<h3 class="font-headline text-xl font-bold tracking-tight">Immersive 3D</h3>
</div>
<!-- Service 4 -->
<div class="md:col-span-12 md:row-span-1 bg-gradient-to-r from-primary-container/20 to-secondary-container/20 p-10 flex items-center justify-between hover:scale-[1.01] transition-transform cursor-pointer backdrop-blur-sm border border-outline-variant/20">
<div>
<h3 class="font-headline text-3xl font-black tracking-tighter mb-2">THERMAL STRATEGY</h3>
<p class="font-label text-xs uppercase tracking-widest opacity-60">High-performance market penetration</p>
</div>
<span class="material-symbols-outlined text-4xl" data-icon="north_east">north_east</span>
</div>
</div>
</section>
<!-- Featured Projects: High Contrast Exhibition -->
<section class="mb-40 px-8 max-w-screen-2xl mx-auto">
<div class="mb-24 text-center">
<h2 class="font-headline text-7xl font-black tracking-tighter mb-6 italic uppercase">Selected Works</h2>
<p class="font-body text-on-surface-variant max-w-xl mx-auto">A curation of high-fidelity prototypes and deployed realities.</p>
</div>
<div class="space-y-40">
<!-- Project 1 -->
<div class="grid grid-cols-1 md:grid-cols-12 gap-12 items-center group">
<div class="md:col-span-7 relative">
<div class="aspect-video bg-surface-container-low overflow-hidden rounded-sm relative shadow-[0_0_48px_rgba(236,177,255,0.05)]">
<img alt="Project Exhibition" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" data-alt="ultra-modern minimalist watch design displayed in a dark studio setting with sharp pink neon highlights on the metallic edges" src="https://lh3.googleusercontent.com/aida-public/AB6AXuC2wHSMducS9iBrBKSh-of0YX3kiCn0iFe3M83xvMkUJvlGvNybrNxuy5tKBYDgB1dbOx7pG6BLmXPgy0dgtMpoz449L_cBCAIjWmCf-qn_VjXCuTENfNZt5jaE4W7Fce7tymVwofG79KjbRb3sv0l0-e2hygfWndUCZGGiA6uRfLs9nhPKGp5AdUhhcEc01A_0DRHbeJlZlrVdZMPX-g-llnHCTDGXfCK7pX-H0fxNRy6FWNxgesked0sIG3kBQWcS0q8_4e2Jf9c"/>
<div class="absolute inset-0 bg-secondary/10 group-hover:bg-transparent transition-colors"></div>
</div>
<div class="absolute -top-6 -left-6 font-label text-8xl opacity-10 pointer-events-none text-outline-variant">A-01</div>
</div>
<div class="md:col-span-5">
<div class="mb-6 flex gap-4">
<span class="px-3 py-1 bg-tertiary-container/20 text-tertiary font-label text-[10px] uppercase tracking-widest rounded-full">Web3</span>
<span class="px-3 py-1 bg-outline-variant/20 text-on-surface-variant font-label text-[10px] uppercase tracking-widest rounded-full">Branding</span>
</div>
<h3 class="font-headline text-5xl font-extrabold mb-6 tracking-tighter">CYBERPUNK<br/>SYNTHESIS</h3>
<p class="font-body text-on-surface-variant leading-relaxed mb-8">Redefining the decentralized visual language for the next generation of digital assets. We focused on thermal gradients and kinetic typography.</p>
<a class="inline-flex items-center gap-4 font-headline font-bold text-secondary group/link" href="#">
                            VIEW CASE STUDY
                            <div class="w-10 h-[1px] bg-secondary group-hover/link:w-16 transition-all"></div>
</a>
</div>
</div>
<!-- Project 2 -->
<div class="grid grid-cols-1 md:grid-cols-12 gap-12 items-center group">
<div class="md:col-span-5 md:order-1 order-2">
<div class="mb-6 flex gap-4">
<span class="px-3 py-1 bg-primary-container/20 text-primary font-label text-[10px] uppercase tracking-widest rounded-full">E-Commerce</span>
<span class="px-3 py-1 bg-outline-variant/20 text-on-surface-variant font-label text-[10px] uppercase tracking-widest rounded-full">UX/UI</span>
</div>
<h3 class="font-headline text-5xl font-extrabold mb-6 tracking-tighter">NEON<br/>RETAIL LAB</h3>
<p class="font-body text-on-surface-variant leading-relaxed mb-8">A high-conversion engine built on a modular grid system, prioritizing speed and emotional resonance through editorial layout.</p>
<a class="inline-flex items-center gap-4 font-headline font-bold text-secondary group/link" href="#">
                            VIEW CASE STUDY
                            <div class="w-10 h-[1px] bg-secondary group-hover/link:w-16 transition-all"></div>
</a>
</div>
<div class="md:col-span-7 md:order-2 order-1 relative">
<div class="aspect-video bg-surface-container-low overflow-hidden rounded-sm relative shadow-[0_0_48px_rgba(236,177,255,0.05)]">
<img alt="Project Exhibition" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" data-alt="high-tech electronics components arranged artistically with electric purple ambient lighting and misty glass textures" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAYhyclegdBxywSU9Tqv2WodE83-W9W_HA17fyuwGqjAydqZzQM_Z7xO2XLD2TjMEskUmNyYth8_nPgVvJc6FhUi70bhw-nGKTQKgZEX8ok_LW8sXeEHP9aw4k7flUJP2APGMVPQoJHNbNaQTKKQ_FxmWu_xMcBv2O85q2b1-EnE0csLcLyS_IfOo3yxbT8pR_BhpWL9SMOy5An9ghiMaXySlphsR6muevsL3rIiP6vrrAA5jZPNix_o7S3p414qiESLQCDzFAm5e0"/>
<div class="absolute inset-0 bg-primary/10 group-hover:bg-transparent transition-colors"></div>
</div>
<div class="absolute -top-6 -right-6 font-label text-8xl opacity-10 pointer-events-none text-outline-variant">B-02</div>
</div>
</div>
</div>
</section>
<!-- Contact Section -->
<section class="px-8 max-w-screen-2xl mx-auto mb-32">
<div class="bg-surface-container-low rounded-sm p-12 md:p-24 relative overflow-hidden border border-outline-variant/10">
<div class="absolute top-0 right-0 w-96 h-96 bg-secondary/10 blur-[120px] rounded-full -translate-y-1/2 translate-x-1/2"></div>
<div class="absolute bottom-0 left-0 w-96 h-96 bg-primary/10 blur-[120px] rounded-full translate-y-1/2 -translate-x-1/2"></div>
<div class="grid grid-cols-1 lg:grid-cols-2 gap-20 items-center relative z-10">
<div>
<h2 class="font-headline text-6xl font-black tracking-tighter mb-8 uppercase leading-[0.9]">IGNITE THE<br/><span class="text-secondary">LABORATORY.</span></h2>
<p class="font-body text-xl text-on-surface-variant mb-12">Ready to accelerate your brand's digital pulse? Let's build the future together.</p>
<div class="space-y-6">
<div class="flex items-center gap-6">
<div class="w-12 h-12 rounded-sm bg-surface-container-high flex items-center justify-center">
<span class="material-symbols-outlined text-secondary" data-icon="alternate_email">alternate_email</span>
</div>
<span class="font-label uppercase tracking-widest text-sm">hello@vexelly.lab</span>
</div>
<div class="flex items-center gap-6">
<div class="w-12 h-12 rounded-sm bg-surface-container-high flex items-center justify-center">
<span class="material-symbols-outlined text-primary" data-icon="location_on">location_on</span>
</div>
<span class="font-label uppercase tracking-widest text-sm">NEON DISTRICT, SF 94103</span>
</div>
</div>
</div>
<form class="space-y-10">
<div class="group">
<label class="font-label text-xs uppercase tracking-widest text-outline mb-2 block group-focus-within:text-tertiary transition-colors">Identifier / Name</label>
<input class="w-full bg-transparent border-0 border-b border-outline-variant/40 focus:ring-0 focus:border-tertiary py-3 text-on-surface transition-all placeholder:text-outline-variant/30" placeholder="ENTER SUBJECT NAME" type="text"/>
</div>
<div class="group">
<label class="font-label text-xs uppercase tracking-widest text-outline mb-2 block group-focus-within:text-tertiary transition-colors">Sector / Project Type</label>
<input class="w-full bg-transparent border-0 border-b border-outline-variant/40 focus:ring-0 focus:border-tertiary py-3 text-on-surface transition-all placeholder:text-outline-variant/30" placeholder="E.G. BRAND ARCHITECTURE" type="text"/>
</div>
<div class="group">
<label class="font-label text-xs uppercase tracking-widest text-outline mb-2 block group-focus-within:text-tertiary transition-colors">Transmission / Message</label>
<textarea class="w-full bg-transparent border-0 border-b border-outline-variant/40 focus:ring-0 focus:border-tertiary py-3 text-on-surface transition-all placeholder:text-outline-variant/30" placeholder="INITIATE DATA TRANSFER..." rows="3"></textarea>
</div>
<button class="w-full bg-gradient-to-r from-primary-container to-on-secondary-container text-on-primary-container py-5 font-headline font-black text-xl uppercase tracking-tighter hover:scale-[1.02] active:scale-95 transition-all shadow-[0_20px_40px_rgba(231,0,115,0.2)]">
                            SEND TRANSMISSION
                        </button>
</form>
</div>
</div>
</section>
</main>
<!-- Footer -->
<footer class="w-full border-t border-[#dfe2eb]/10 bg-[#0a0e14]">
<div class="flex flex-col md:flex-row justify-between items-center px-8 py-12 gap-6 max-w-screen-2xl mx-auto">
<div class="font-headline font-bold text-[#dfe2eb] text-2xl tracking-tighter">VEXELLY</div>
<div class="flex gap-8 font-label text-xs uppercase tracking-widest">
<a class="text-[#dfe2eb]/40 hover:text-[#ffb1c4] transition-colors" href="#">Privacy</a>
<a class="text-[#dfe2eb]/40 hover:text-[#ffb1c4] transition-colors" href="#">Terms</a>
<a class="text-[#dfe2eb]/40 hover:text-[#ffb1c4] transition-colors" href="#">Twitter</a>
<a class="text-[#dfe2eb]/40 hover:text-[#ffb1c4] transition-colors" href="#">LinkedIn</a>
</div>
<div class="font-label text-xs uppercase tracking-widest text-[#dfe2eb]/40">
                © 2024 VEXELLY. NEON LABORATORY.
            </div>
</div>
</footer>
</body></html>
