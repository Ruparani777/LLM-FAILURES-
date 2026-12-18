# LLM-FAILURES-
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ruparani777 / README.md — AI Engineer, Author &amp; Computational Mathematical Physics</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Space Grotesk, Inter, JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['"Space Grotesk"', 'Inter', 'sans-serif'],
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
          colors: {
            obsidian: '#05070d',
            abyss: '#090e1a',
            cherenkov: '#38bdf8',
            qviolet: '#a78bfa',
            amberacc: '#fbbf24',
            plasma: '#34d399',
            cosmicpink: '#FF6B9D',
            softrose: '#FFB6C1',
          },
        },
      },
    };
  </script>

  <style>
    :root {
      color-scheme: dark;
      --bg-primary: #05070d;
      --bg-secondary: #090e1a;
      --glass-bg: rgba(12, 18, 32, 0.72);
      --glass-border: rgba(125, 211, 252, 0.14);
      --glass-hover: rgba(255, 107, 157, 0.38);
    }

    body {
      background-color: var(--bg-primary);
      background-image:
        radial-gradient(circle at 12% 18%, rgba(56, 189, 248, 0.08), transparent 36%),
        radial-gradient(circle at 86% 12%, rgba(255, 107, 157, 0.09), transparent 34%),
        radial-gradient(circle at 75% 78%, rgba(52, 211, 153, 0.05), transparent 38%),
        radial-gradient(circle at 20% 85%, rgba(167, 139, 250, 0.06), transparent 32%);
      background-attachment: fixed;
      color: #e2e8f0;
      font-family: 'Inter', system-ui, sans-serif;
      overflow-x: hidden;
    }

    /* Subtle dot grid texture */
    .bg-lab-grid {
      background-image: radial-gradient(rgba(148, 163, 184, 0.12) 1px, transparent 1px);
      background-size: 28px 28px;
    }

    /* Frosted glass card */
    .glass-card {
      background: var(--glass-bg);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid var(--glass-border);
      transition: border-color 0.28s ease, box-shadow 0.28s ease, transform 0.28s ease;
    }

    .glass-card:hover {
      border-color: var(--glass-hover);
      box-shadow: 0 10px 36px -12px rgba(56, 189, 248, 0.18);
    }

    .project-card:hover {
      transform: translateY(-2px);
    }

    /* Scroll reveal animations */
    .reveal {
      opacity: 0;
      transform: translateY(18px);
      transition: opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1), transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .reveal.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (prefers-reduced-motion: reduce) {
      .reveal {
        opacity: 1 !important;
        transform: none !important;
        transition: none !important;
      }
      html {
        scroll-behavior: auto !important;
      }
    }

    /* Custom subtle scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #05070d;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.25);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(56, 189, 248, 0.45);
    }

    /* Drawer transition */
    #detail-drawer {
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    #drawer-backdrop {
      transition: opacity 0.28s ease;
    }

    /* Toast */
    #toast {
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    /* Animated Typing Cursor */
    .typing-cursor {
      display: inline-block;
      width: 2px;
      height: 1.05em;
      background-color: #FF6B9D;
      margin-left: 3px;
      vertical-align: -0.15em;
      animation: blinkCursor 0.9s step-end infinite;
    }
    @keyframes blinkCursor {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    /* Animated Coffee Steam */
    @keyframes steamRise {
      0% { transform: translateY(0) scaleX(1); opacity: 0; }
      25% { opacity: 0.7; }
      65% { transform: translateY(-14px) scaleX(1.18); opacity: 0.35; }
      100% { transform: translateY(-24px) scaleX(0.9); opacity: 0; }
    }
    .steam-path {
      animation: steamRise 2.8s ease-in-out infinite;
      transform-origin: center bottom;
    }
    .steam-path.s2 { animation-delay: 0.9s; }
    .steam-path.s3 { animation-delay: 1.8s; }

    /* Rotating Glowing Ring around Portrait */
    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .portrait-ring {
      animation: spinSlow 14s linear infinite;
    }

    /* Gentle Float for Portrait Card */
    @keyframes gentleFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }
    .float-slow {
      animation: gentleFloat 6s ease-in-out infinite;
    }
  </style>
</head>
<body class="antialiased selection:bg-sky-500/30 selection:text-sky-100">

  <!-- Reading Progress Bar -->
  <div class="fixed top-0 left-0 right-0 z-50 h-[2px] bg-slate-900/80">
    <div id="reading-progress" class="h-full w-0 bg-gradient-to-r from-[#FF6B9D] via-sky-400 to-emerald-400 transition-[width] duration-75"></div>
  </div>

  <!-- Sticky GitHub-Style Repo Chrome Header -->
  <header class="sticky top-0 z-40 border-b border-sky-200/15 bg-[#05070d]/85 backdrop-blur-xl">
    <div class="mx-auto flex max-w-7xl flex-wrap items-center justify-between gap-3 px-4 py-3 sm:px-6 lg:px-8">
      <!-- Repo Path -->
      <a href="#top" class="flex items-center gap-2.5 font-mono text-sm text-slate-200 hover:text-white transition">
        <span class="flex h-7 w-7 items-center justify-center rounded-lg border border-[#FF6B9D]/40 bg-[#FF6B9D]/10 text-[#FF6B9D]">
          <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"></path>
            <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"></path>
          </svg>
        </span>
        <span class="text-slate-400">Ruparani777</span>
        <span class="text-slate-600">/</span>
        <span class="font-semibold text-[#FFB6C1]">README.md</span>
        <span class="hidden rounded-full border border-emerald-400/25 bg-emerald-500/10 px-2 py-0.5 text-[10px] font-medium uppercase tracking-wider text-emerald-300 sm:inline-block">
          living doc
        </span>
      </a>

      <!-- Anchor Navigation (Interactive mode only) -->
      <nav id="header-nav" class="hidden items-center gap-4 text-xs font-medium text-slate-400 xl:flex">
        <a href="#manifesto" class="hover:text-[#FFB6C1] transition">Manifesto</a>
        <a href="#knowledge-graph" class="hover:text-[#FF6B9D] transition">Knowledge Graph</a>
        <a href="#workflow" class="hover:text-sky-300 transition">Workflow</a>
        <a href="#projects" class="hover:text-sky-300 transition">Projects (10)</a>
        <a href="#insights" class="hover:text-amber-300 transition">Insights &amp; Ledger</a>
        <a href="#books" class="hover:text-[#FFB6C1] transition">Books</a>
        <a href="#toolkit" class="hover:text-emerald-300 transition">Arsenal</a>
        <a href="#lab" class="hover:text-violet-300 transition">Lab</a>
        <a href="#literature" class="hover:text-slate-200 transition">Literature</a>
      </nav>

      <!-- Mode Toggle: Interactive vs Raw README.md -->
      <div class="flex items-center gap-2">
        <div class="inline-flex rounded-xl border border-sky-200/15 bg-slate-900/90 p-1 font-mono text-xs" role="tablist" aria-label="README view mode">
          <button id="btn-mode-interactive" onclick="setViewMode('interactive')" class="rounded-lg bg-sky-500/20 px-3 py-1.5 font-medium text-sky-200 transition">
            Interactive
          </button>
          <button id="btn-mode-raw" onclick="setViewMode('raw')" class="rounded-lg px-3 py-1.5 font-medium text-slate-400 hover:text-slate-200 transition">
            Raw README.md
          </button>
        </div>
        <button onclick="downloadReadme()" title="Download README.md" class="hidden items-center gap-1.5 rounded-xl border border-sky-200/15 bg-slate-900/80 px-3 py-2 font-mono text-xs text-slate-300 hover:border-sky-400/40 hover:text-sky-200 transition sm:inline-flex">
          <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
            <polyline points="7 10 12 15 17 10"></polyline>
            <line x1="12" y1="15" x2="12" y2="3"></line>
          </svg>
          .md
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== INTERACTIVE README VIEW ==================== -->
  <main id="interactive-view">
    <!-- Hero Section with Live Hybrid Physics HTML5 Canvas -->
    <section id="top" class="relative overflow-hidden border-b border-sky-200/10">
      <div class="relative min-h-[600px] w-full sm:min-h-[650px] lg:min-h-[700px] flex items-center">
        <!-- Live Canvas -->
        <canvas id="physics-canvas" class="absolute inset-0 h-full w-full block"></canvas>

        <!-- Radial vignette to ensure high text contrast -->
        <div class="pointer-events-none absolute inset-0 bg-gradient-to-t from-[#05070d] via-[#05070d]/35 to-[#05070d]/60"></div>
        <div class="pointer-events-none absolute inset-0 bg-gradient-to-r from-[#05070d]/90 via-[#05070d]/55 to-transparent"></div>

        <!-- Layer Switcher Pills (Top-Right of Hero) -->
        <div class="absolute right-4 top-4 z-20 flex flex-wrap items-center justify-end gap-1.5 sm:right-6 sm:top-6 lg:right-8">
          <div class="flex flex-wrap items-center gap-1 rounded-2xl border border-sky-200/15 bg-[#090e1a]/80 p-1 backdrop-blur-md font-mono text-[11px]">
            <button data-layer="all" class="layer-pill rounded-xl bg-sky-500/25 px-2.5 py-1.5 font-medium text-sky-200 transition">All Layers</button>
            <button data-layer="quantum" class="layer-pill rounded-xl px-2.5 py-1.5 font-medium text-slate-400 hover:text-violet-200 transition">Quantum</button>
            <button data-layer="relativity" class="layer-pill rounded-xl px-2.5 py-1.5 font-medium text-slate-400 hover:text-amber-200 transition">Relativity</button>
            <button data-layer="plasma" class="layer-pill rounded-xl px-2.5 py-1.5 font-medium text-slate-400 hover:text-emerald-200 transition">Plasma &amp; GW</button>
            <button id="btn-toggle-anim" class="ml-0.5 rounded-xl border border-sky-200/15 bg-slate-800/70 px-2.5 py-1.5 font-medium text-slate-200 hover:border-sky-400/40 transition" title="Pause or Resume Canvas">
              Pause
            </button>
          </div>
        </div>

        <!-- Hero Content Overlay -->
        <div class="relative z-10 mx-auto w-full max-w-7xl px-4 py-20 sm:px-6 lg:px-8">
          <div class="grid items-center gap-10 lg:grid-cols-12">
            <div class="max-w-3xl lg:col-span-7">
            <div class="mb-4 inline-flex items-center gap-2 rounded-full border border-[#FF6B9D]/35 bg-[#FF6B9D]/10 px-3.5 py-1.5 font-mono text-[11px] font-medium tracking-wider text-[#FFB6C1] backdrop-blur-md">
              <span class="h-1.5 w-1.5 rounded-full bg-[#FF6B9D] animate-pulse"></span>
              AI/ML ENGINEER • AUTHOR • COMPUTATIONAL MATHEMATICAL PHYSICS
            </div>

            <h1 class="font-display text-4xl font-bold tracking-tight text-white sm:text-5xl lg:text-6xl leading-[1.08]">
              Ruparani Thupakula
              <span class="mt-2 block text-xl font-medium sm:text-2xl lg:text-3xl font-mono text-[#FF6B9D]">
                <span id="typing-text">Coffee + Code + Consciousness</span><span class="typing-cursor"></span>
              </span>
            </h1>

            <p class="mt-5 max-w-2xl text-base leading-relaxed text-slate-300 sm:text-lg">
              Where <span class="text-[#FFB6C1] font-medium">logic meets literature</span> and physical equations become <span class="text-sky-300 font-medium">verifiable scientific benchmarks</span>. Exploring quantum random-circuit moments, Kerr–Newman black-hole dynamics, QNMs, plasma statistics, generative AI, and conscious computing.
            </p>

            <!-- Constellation Tagline -->
            <p class="mt-3 font-mono text-xs tracking-wide text-slate-300">
              <span class="text-sky-300">Technical Soul</span>
              <span class="mx-2 text-[#FF6B9D]">•</span>
              <span class="text-[#FFB6C1]">Literary Heart</span>
              <span class="mx-2 text-[#FF6B9D]">•</span>
              <span class="text-violet-300">Cosmic Mind</span>
              <span class="mx-2 text-[#FF6B9D]">•</span>
              <span class="text-amber-300">Caffeinated Spirit</span>
            </p>

            <!-- Social Links & Badges -->
            <div class="mt-6 flex flex-wrap gap-2">
              <a href="https://www.linkedin.com/in/thupakularuparani/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-full border border-[#FF6B9D]/35 bg-[#FF6B9D]/15 px-3 py-1.5 font-mono text-[11px] font-medium text-[#FFB6C1] hover:bg-[#FF6B9D]/25 transition backdrop-blur-sm">
                LinkedIn ↗
              </a>
              <a href="https://amazon.com/author/ruparani" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-full border border-amber-300/30 bg-amber-500/10 px-3 py-1.5 font-mono text-[11px] font-medium text-amber-200 hover:bg-amber-500/20 transition backdrop-blur-sm">
                Amazon Author ↗
              </a>
              <a href="mailto:thupakularuparani17@gmail.com" class="inline-flex items-center gap-1.5 rounded-full border border-sky-300/30 bg-sky-500/10 px-3 py-1.5 font-mono text-[11px] font-medium text-sky-200 hover:bg-sky-500/20 transition backdrop-blur-sm">
                Email ↗
              </a>
              <a href="https://buymeacoffee.com/ruparani" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-full border border-emerald-300/30 bg-emerald-500/10 px-3 py-1.5 font-mono text-[11px] font-medium text-emerald-200 hover:bg-emerald-500/20 transition backdrop-blur-sm">
                Buy Me A Coffee ↗
              </a>
              <a href="https://ko-fi.com/ruparani" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-full border border-violet-300/30 bg-violet-500/10 px-3 py-1.5 font-mono text-[11px] font-medium text-violet-200 hover:bg-violet-500/20 transition backdrop-blur-sm">
                Ko-fi ↗
              </a>
            </div>

            <!-- Primary CTAs -->
            <div class="mt-8 flex flex-wrap items-center gap-3">
              <a href="#knowledge-graph" class="inline-flex items-center gap-2 rounded-xl bg-gradient-to-r from-[#FF6B9D] to-sky-400 px-5 py-3 text-sm font-semibold text-slate-950 shadow-lg shadow-[#FF6B9D]/20 hover:opacity-95 transition">
                Launch Knowledge Graph
                <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                  <circle cx="18" cy="5" r="3"></circle>
                  <circle cx="6" cy="12" r="3"></circle>
                  <circle cx="18" cy="19" r="3"></circle>
                  <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"></line>
                  <line x1="15.41" y1="6.51" x2="8.59" y2="10.49"></line>
                </svg>
              </a>
              <a href="#projects" class="inline-flex items-center gap-2 rounded-xl border border-sky-200/20 bg-slate-900/80 px-5 py-3 text-sm font-medium text-slate-100 backdrop-blur-md hover:border-sky-400/50 hover:text-sky-200 transition">
                Explore Portfolio
              </a>
              <button onclick="copyReadme()" class="inline-flex items-center gap-2 rounded-xl border border-sky-200/20 bg-slate-900/80 px-5 py-3 font-mono text-sm font-medium text-slate-100 backdrop-blur-md hover:border-[#FF6B9D]/50 hover:text-[#FFB6C1] transition">
                <svg class="h-4 w-4 text-[#FF6B9D]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
                  <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
                </svg>
                Copy README.md
              </button>
            </div>
            </div>

            <!-- Stylish NYC × Cosmic Portrait + Animated Coffee & Code Card -->
            <div class="lg:col-span-5 flex justify-center lg:justify-end">
              <div class="float-slow relative w-full max-w-[340px]">
                <!-- Subtle Ambient Glow Behind Card -->
                <div class="pointer-events-none absolute -inset-4 rounded-3xl bg-gradient-to-br from-[#FF6B9D]/20 via-sky-400/15 to-amber-400/15 blur-2xl"></div>

                <div class="glass-card relative overflow-hidden rounded-3xl border border-[#FF6B9D]/25 p-5 shadow-2xl">
                  <!-- Top Mini Status Bar -->
                  <div class="mb-4 flex items-center justify-between font-mono text-[10px] text-slate-400">
                    <span class="inline-flex items-center gap-1.5 text-[#FFB6C1]">
                      <span class="h-1.5 w-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                      @Ruparani777
                    </span>
                    <span class="rounded-full border border-sky-400/25 bg-sky-500/10 px-2 py-0.5 text-sky-300">
                      NYC Vibe • Cosmic Lab
                    </span>
                  </div>

                  <!-- Stylish Portrait Frame with Rotating Ring -->
                  <div class="relative mx-auto mb-4 h-44 w-44">
                    <div class="portrait-ring absolute -inset-1.5 rounded-full bg-[conic-gradient(from_0deg,#FF6B9D,#38bdf8,#fbbf24,#a78bfa,#FF6B9D)] p-[2.5px] opacity-85">
                      <div class="h-full w-full rounded-full bg-[#05070d]"></div>
                    </div>
                    <img
                      src="headshot.jpeg"
                      alt="Ruparani Thupakula"
                      onerror="this.onerror=null;this.src='https://placehold.co/320x320/090e1a/FFB6C1?text=RT';"
                      class="relative z-10 h-full w-full rounded-full object-cover object-top ring-2 ring-[#05070d] shadow-xl"
                    />
                    <!-- Floating Animated Coffee Badge -->
                    <div class="absolute -bottom-1 -right-1 z-20 flex h-12 w-12 items-center justify-center rounded-2xl border border-amber-400/35 bg-[#090e1a]/95 shadow-lg backdrop-blur-md" title="Coffee + Code">
                      <svg class="h-7 w-7" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <!-- Rising Steam -->
                        <path class="steam-path s1" d="M11 10C11 8 12.5 7 12.5 5" stroke="#FFB6C1" stroke-width="1.4" stroke-linecap="round"/>
                        <path class="steam-path s2" d="M15.5 9.5C15.5 7.5 17 6.5 17 4.5" stroke="#38bdf8" stroke-width="1.4" stroke-linecap="round"/>
                        <path class="steam-path s3" d="M20 10C20 8 21.5 7 21.5 5" stroke="#fbbf24" stroke-width="1.4" stroke-linecap="round"/>
                        <!-- Cup Body -->
                        <path d="M8 14H22V20C22 23.3137 19.3137 26 16 26H14C10.6863 26 8 23.3137 8 20V14Z" fill="#1e293b" stroke="#fbbf24" stroke-width="1.5"/>
                        <path d="M22 15.5H24C25.6569 15.5 27 16.8431 27 18.5C27 20.1569 25.6569 21.5 24 21.5H22" stroke="#fbbf24" stroke-width="1.5" stroke-linecap="round"/>
                        <line x1="7" y1="27.5" x2="23" y2="27.5" stroke="#FF6B9D" stroke-width="1.4" stroke-linecap="round"/>
                      </svg>
                    </div>
                  </div>

                  <!-- Animated Mini Coffee & Code Terminal -->
                  <div class="overflow-hidden rounded-xl border border-slate-700/70 bg-[#05070d]/95">
                    <div class="flex items-center justify-between border-b border-slate-800 bg-slate-900/80 px-3 py-1.5 font-mono text-[9px] text-slate-400">
                      <span class="flex items-center gap-1.5">
                        <span class="h-1.5 w-1.5 rounded-full bg-rose-400"></span>
                        <span class="h-1.5 w-1.5 rounded-full bg-amber-400"></span>
                        <span class="h-1.5 w-1.5 rounded-full bg-emerald-400"></span>
                        <span class="ml-1 text-slate-300">coffee_ritual.py</span>
                      </span>
                      <span class="text-emerald-400">● live</span>
                    </div>
                    <div class="p-3 font-mono text-[11px] leading-relaxed text-slate-200 min-h-[58px]">
                      <span class="text-[#FF6B9D]">while</span> <span class="text-sky-300">coffee</span>.<span class="text-amber-300">isHot</span>():<br/>
                      <span class="pl-3 text-emerald-300" id="coffee-code-line">self.train_neural_networks()</span><span class="typing-cursor"></span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Main Content Container -->
    <div class="mx-auto max-w-7xl space-y-24 px-4 py-16 sm:px-6 sm:py-20 lg:px-8">

      <!-- SECTION 0: Interactive Python Manifesto Card (class RuparaniThupakula) -->
      <section id="manifesto" class="reveal">
        <div class="mb-6 flex flex-wrap items-end justify-between gap-4">
          <div>
            <p class="font-mono text-xs uppercase tracking-widest text-[#FF6B9D]">00 // Identity &amp; Philosophy</p>
            <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">The AIML Engineer &amp; Author</h2>
            <p class="mt-2 max-w-2xl text-sm italic text-[#FFB6C1]/90">
              “In the space between algorithms and awareness, I build universes.”
            </p>
          </div>
          <span class="rounded-full border border-[#FF6B9D]/30 bg-[#FF6B9D]/10 px-3 py-1 font-mono text-[11px] text-[#FFB6C1]">
            ruparani_manifesto.py
          </span>
        </div>

        <div class="grid gap-6 lg:grid-cols-12">
          <!-- Syntax-highlighted Python card -->
          <div class="glass-card overflow-hidden rounded-2xl lg:col-span-8">
            <div class="flex items-center justify-between border-b border-sky-200/15 bg-slate-900/85 px-4 py-2.5 font-mono text-[11px] text-slate-400">
              <div class="flex items-center gap-2">
                <span class="h-2.5 w-2.5 rounded-full bg-rose-400/80"></span>
                <span class="h-2.5 w-2.5 rounded-full bg-amber-400/80"></span>
                <span class="h-2.5 w-2.5 rounded-full bg-emerald-400/80"></span>
                <span class="ml-2 text-slate-300">class RuparaniThupakula</span>
              </div>
              <button onclick="copyManifesto()" class="rounded-md border border-slate-700 bg-slate-800/80 px-2.5 py-1 text-[10px] text-slate-300 hover:border-[#FF6B9D]/50 hover:text-[#FFB6C1] transition">
                Copy Python
              </button>
            </div>
            <pre class="overflow-x-auto bg-[#05070d]/95 p-5 font-mono text-xs leading-relaxed text-slate-200"><span class="text-[#FF6B9D]">class</span> <span class="text-sky-300 font-semibold">RuparaniThupakula</span>:
    <span class="text-[#FF6B9D]">def</span> <span class="text-amber-300">__init__</span>(<span class="text-violet-300">self</span>):
        <span class="text-violet-300">self</span>.identity = {
            <span class="text-emerald-300">"role"</span>: <span class="text-emerald-300">"AI/ML Engineer &amp; Scientific Benchmark Researcher"</span>,
            <span class="text-emerald-300">"soul"</span>: <span class="text-emerald-300">"Author &amp; Philosopher"</span>,
            <span class="text-emerald-300">"location"</span>: <span class="text-emerald-300">"India"</span>,
            <span class="text-emerald-300">"status"</span>: <span class="text-emerald-300">"Forever Learning ∞"</span>
        }
        <span class="text-violet-300">self</span>.fuel = [<span class="text-emerald-300">"Espresso"</span>, <span class="text-emerald-300">"Books"</span>, <span class="text-emerald-300">"Stargazing"</span>, <span class="text-emerald-300">"Creativity"</span>]
        <span class="text-violet-300">self</span>.tech_universe = {
            <span class="text-emerald-300">"languages"</span>: [<span class="text-emerald-300">"Python"</span>, <span class="text-emerald-300">"C"</span>, <span class="text-emerald-300">"C++"</span>, <span class="text-emerald-300">"JavaScript"</span>, <span class="text-emerald-300">"SQL"</span>],
            <span class="text-emerald-300">"ml_frameworks"</span>: [<span class="text-emerald-300">"PyTorch"</span>, <span class="text-emerald-300">"TensorFlow"</span>, <span class="text-emerald-300">"Keras"</span>, <span class="text-emerald-300">"Hugging Face"</span>],
            <span class="text-emerald-300">"specializations"</span>: [<span class="text-emerald-300">"GANs"</span>, <span class="text-emerald-300">"CycleGAN"</span>, <span class="text-emerald-300">"NLP"</span>, <span class="text-emerald-300">"Math Physics"</span>],
            <span class="text-emerald-300">"philosophy"</span>: <span class="text-emerald-300">"Build with intention, code with consciousness"</span>
        }

    <span class="text-[#FF6B9D]">def</span> <span class="text-amber-300">manifesto</span>(<span class="text-violet-300">self</span>):
        <span class="text-[#FF6B9D]">return</span> <span class="text-emerald-300">"""
        I believe in AI that doesn't just compute, but contemplates.
        Code that doesn't just execute, but expresses.
        Models that don't just predict, but understand.
        """</span></pre>
          </div>

          <!-- Side Bio + Philosophy Card -->
          <div class="flex flex-col gap-4 lg:col-span-4">
            <div class="glass-card rounded-2xl p-5 flex-1">
              <p class="font-mono text-[11px] uppercase tracking-wider text-[#FFB6C1]">About Me</p>
              <p class="mt-2.5 text-sm leading-relaxed text-slate-300">
                I’m <span class="font-semibold text-white">Ruparani Thupakula</span> — an AI/ML Engineer who writes code during the day and poetry at night. I build intelligent systems at the crossroads of machine learning, deep learning, generative AI, and computational mathematical physics.
              </p>
              <div class="mt-4 rounded-xl border border-[#FF6B9D]/20 bg-[#FF6B9D]/5 p-3.5 text-xs italic leading-relaxed text-[#FFB6C1]">
                “Code teaches machines to think. Writing teaches humans to feel. Together, they weave the fabric of consciousness.”
              </div>
            </div>
            <div class="glass-card rounded-2xl p-4 font-mono text-[11px] leading-relaxed text-slate-300">
              <span class="text-[#FF6B9D]">philosophy</span> = {<br/>
              &nbsp;&nbsp;<span class="text-sky-300">"quality"</span>: <span class="text-emerald-300">"always_over_quantity"</span>,<br/>
              &nbsp;&nbsp;<span class="text-sky-300">"depth"</span>: <span class="text-emerald-300">"always_over_breadth"</span>,<br/>
              &nbsp;&nbsp;<span class="text-sky-300">"learning"</span>: <span class="text-amber-300">float</span>(<span class="text-emerald-300">'infinity'</span>),<br/>
              &nbsp;&nbsp;<span class="text-sky-300">"human_first"</span>: <span class="text-violet-300">True</span><br/>
              }
            </div>
          </div>
        </div>
      </section>

      <!-- SECTION 0B: INTERACTIVE MOVABLE FORCE-DIRECTED RESEARCH & PAPER ARCHITECTURE GRAPH -->
      <section id="knowledge-graph" class="reveal">
        <div class="mb-6 flex flex-col gap-4 lg:flex-row lg:items-end lg:justify-between">
          <div>
            <p class="font-mono text-xs uppercase tracking-widest text-[#FF6B9D]">00B // Live Knowledge Graph</p>
            <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Movable Research &amp; Paper Architecture Graph</h2>
            <p class="mt-2 max-w-2xl text-sm text-slate-400">
              Drag any node to rearrange the architecture. Hover to illuminate upstream/downstream links. Click any project, paper, or core method node to inspect equations, provenance, and status in the drawer.
            </p>
          </div>

          <!-- Legend -->
          <div class="flex flex-wrap items-center gap-3 rounded-xl border border-sky-200/15 bg-slate-950/70 px-3.5 py-2 font-mono text-[11px]">
            <span class="inline-flex items-center gap-1.5 text-slate-300"><span class="h-2.5 w-2.5 rounded-full bg-sky-400"></span>Projects (10)</span>
            <span class="inline-flex items-center gap-1.5 text-slate-300"><span class="h-2.5 w-2.5 rounded-sm bg-[#FF6B9D]"></span>Papers (8)</span>
            <span class="inline-flex items-center gap-1.5 text-slate-300"><span class="h-2.5 w-2.5 rotate-45 bg-amber-400"></span>Core Methods (6)</span>
          </div>
        </div>

        <!-- Graph Container -->
        <div class="glass-card overflow-hidden rounded-2xl border-[#FF6B9D]/20">
          <!-- Controls Toolbar -->
          <div class="flex flex-wrap items-center justify-between gap-3 border-b border-sky-200/15 bg-slate-950/85 px-4 py-3">
            <!-- Category Filter Pills -->
            <div id="kg-filter-bar" class="flex flex-wrap gap-1.5">
              <button data-kg-filter="all" class="kg-filter-pill rounded-full border border-[#FF6B9D]/50 bg-[#FF6B9D]/20 px-3 py-1 font-mono text-[11px] font-medium text-[#FFB6C1] transition">All</button>
              <button data-kg-filter="quantum" class="kg-filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3 py-1 font-mono text-[11px] font-medium text-slate-400 hover:border-violet-400/40 hover:text-violet-200 transition">Quantum &amp; Circuits</button>
              <button data-kg-filter="relativity" class="kg-filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3 py-1 font-mono text-[11px] font-medium text-slate-400 hover:border-amber-400/40 hover:text-amber-200 transition">Relativity &amp; Black Holes</button>
              <button data-kg-filter="plasma" class="kg-filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3 py-1 font-mono text-[11px] font-medium text-slate-400 hover:border-emerald-400/40 hover:text-emerald-200 transition">Plasma &amp; GW</button>
              <button data-kg-filter="engineering" class="kg-filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3 py-1 font-mono text-[11px] font-medium text-slate-400 hover:border-sky-400/40 hover:text-sky-200 transition">Engineering &amp; EE</button>
              <button data-kg-filter="ai" class="kg-filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3 py-1 font-mono text-[11px] font-medium text-slate-400 hover:border-cyan-400/40 hover:text-cyan-200 transition">AI Benchmarks</button>
            </div>

            <!-- Action Buttons -->
            <div class="flex flex-wrap items-center gap-1.5 font-mono text-[11px]">
              <button id="kg-btn-reset" onclick="resetKgLayout()" class="rounded-lg border border-slate-700 bg-slate-900 px-2.5 py-1.5 text-slate-300 hover:border-sky-400/40 hover:text-sky-200 transition">
                Reset Layout
              </button>
              <button id="kg-btn-motion" onclick="toggleKgMotion()" class="rounded-lg border border-slate-700 bg-slate-900 px-2.5 py-1.5 text-slate-300 hover:border-[#FF6B9D]/40 hover:text-[#FFB6C1] transition">
                Pause Motion
              </button>
              <button id="kg-btn-labels" onclick="toggleKgLabels()" class="rounded-lg border border-slate-700 bg-slate-900 px-2.5 py-1.5 text-slate-300 hover:border-amber-400/40 hover:text-amber-200 transition">
                Edge Labels: On
              </button>
              <button onclick="zoomKg(-0.15)" class="rounded-lg border border-slate-700 bg-slate-900 px-2 py-1.5 text-slate-300 hover:border-sky-400/40 transition" title="Zoom Out">−</button>
              <button onclick="fitKgView()" class="rounded-lg border border-slate-700 bg-slate-900 px-2.5 py-1.5 text-slate-300 hover:border-sky-400/40 transition" title="Fit to View">Fit</button>
              <button onclick="zoomKg(0.15)" class="rounded-lg border border-slate-700 bg-slate-900 px-2 py-1.5 text-slate-300 hover:border-sky-400/40 transition" title="Zoom In">+</button>
            </div>
          </div>

          <!-- Canvas Wrapper -->
          <div class="relative h-[520px] sm:h-[580px] w-full bg-[#04060c] bg-lab-grid overflow-hidden">
            <canvas id="kg-canvas" class="h-full w-full block cursor-grab active:cursor-grabbing"></canvas>
            <div id="kg-tooltip" class="pointer-events-none absolute hidden rounded-lg border border-sky-200/20 bg-[#090e1a]/95 px-2.5 py-1.5 font-mono text-[10px] text-slate-200 shadow-lg backdrop-blur-md"></div>
            <div class="pointer-events-none absolute bottom-3 left-3 rounded-lg border border-slate-800 bg-[#090e1a]/80 px-2.5 py-1 font-mono text-[10px] text-slate-400 backdrop-blur-sm">
              Tip: Drag nodes • Hover to highlight • Click to inspect
            </div>
          </div>
        </div>
      </section>

      <!-- SECTION 1: Four-Level Progression & 8-Stage Benchmark Pipeline -->
      <section id="workflow" class="reveal">
        <div class="mb-8 flex flex-wrap items-end justify-between gap-4">
          <div>
            <p class="font-mono text-xs uppercase tracking-widest text-sky-400">01 // Methodology</p>
            <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Four-Level Scientific Progression</h2>
            <p class="mt-2 max-w-2xl text-sm text-slate-400">
              Across these projects, work repeatedly progresses beyond obtaining a numerical answer toward stress-testing validity, uniqueness, and independent reproducibility.
            </p>
          </div>
          <button id="toggle-pipeline-btn" onclick="togglePipeline()" class="inline-flex items-center gap-2 rounded-xl border border-sky-400/25 bg-sky-500/10 px-4 py-2 font-mono text-xs font-medium text-sky-300 hover:bg-sky-500/20 transition">
            <span>Show 8-Stage Paper-to-Benchmark Pipeline</span>
            <svg id="pipeline-chevron" class="h-4 w-4 transition-transform duration-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="6 9 12 15 18 9"></polyline>
            </svg>
          </button>
        </div>

        <!-- 4-Level Horizontal Cards -->
        <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center justify-between">
              <span class="font-mono text-xs font-semibold text-sky-400">LEVEL 01</span>
              <span class="h-2 w-2 rounded-full bg-sky-400"></span>
            </div>
            <h3 class="font-display text-base font-semibold text-white">Physical Theory &amp; Assumptions</h3>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">
              Dissect the governing physics, boundary conditions, symmetries, and hidden ensemble assumptions before writing code.
            </p>
          </div>
          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center justify-between">
              <span class="font-mono text-xs font-semibold text-violet-400">LEVEL 02</span>
              <span class="h-2 w-2 rounded-full bg-violet-400"></span>
            </div>
            <h3 class="font-display text-base font-semibold text-white">Mathematical Formulation</h3>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">
              Reconstruct analytical expressions, recurrence relations, Hamiltonian dynamics, and optimal-transport cost structures.
            </p>
          </div>
          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center justify-between">
              <span class="font-mono text-xs font-semibold text-amber-400">LEVEL 03</span>
              <span class="h-2 w-2 rounded-full bg-amber-400"></span>
            </div>
            <h3 class="font-display text-base font-semibold text-white">Numerical &amp; Symbolic Methods</h3>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">
              Implement solvers using SymPy, continued fractions, RK4 integration, Sinkhorn scaling, spectral eigenvalues, and vector fitting.
            </p>
          </div>
          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center justify-between">
              <span class="font-mono text-xs font-semibold text-emerald-400">LEVEL 04</span>
              <span class="h-2 w-2 rounded-full bg-emerald-400"></span>
            </div>
            <h3 class="font-display text-base font-semibold text-white">Verification &amp; Failure Analysis</h3>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">
              Audit passivity constraints, identifiability, oracle-vs-verifier agreement, and why weaker LLMs still succeed via shortcuts.
            </p>
          </div>
        </div>

        <!-- Expandable 8-Stage Paper-to-Benchmark Pipeline -->
        <div id="pipeline-panel" class="mt-4 hidden">
          <div class="glass-card rounded-2xl p-6 bg-lab-grid">
            <p class="mb-4 font-mono text-xs text-slate-400">
              8-Stage Paper-to-Benchmark Construction Pipeline
            </p>
            <div class="grid gap-3 sm:grid-cols-2 lg:grid-cols-4">
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-sky-400">01 // SCREEN</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Paper Screening</h4>
                <p class="mt-1 text-xs text-slate-400">Identify mathematical and physical structure in research papers.</p>
              </div>
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-sky-400">02 // ANALYZE</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Scientific Analysis</h4>
                <p class="mt-1 text-xs text-slate-400">Extract hidden assumptions, derivations, and nontrivial results.</p>
              </div>
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-violet-400">03 // BUILD</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Problem Construction</h4>
                <p class="mt-1 text-xs text-slate-400">Convert research into a self-contained, unambiguous prompt.</p>
              </div>
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-violet-400">04 // VALIDATE</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Mathematical Validation</h4>
                <p class="mt-1 text-xs text-slate-400">Check equations, boundary conditions, and parameter regimes.</p>
              </div>
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-amber-400">05 // ORACLE</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Oracle Development</h4>
                <p class="mt-1 text-xs text-slate-400">Build an independent reference solution in scientific Python.</p>
              </div>
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-amber-400">06 // VERIFY</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Verifier Development</h4>
                <p class="mt-1 text-xs text-slate-400">Convert expected results into deterministic checks &amp; invariants.</p>
              </div>
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-emerald-400">07 // EVAL</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Model Evaluation</h4>
                <p class="mt-1 text-xs text-slate-400">Test models and inspect reasoning traces and solution strategies.</p>
              </div>
              <div class="rounded-xl border border-slate-700/60 bg-slate-950/70 p-3.5">
                <span class="font-mono text-[10px] text-emerald-400">08 // REFINE</span>
                <h4 class="mt-1 text-sm font-semibold text-slate-100">Difficulty Improvement</h4>
                <p class="mt-1 text-xs text-slate-400">Modify the core reasoning challenge, not just numeric tolerances.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SECTION 2: Filterable Deep Project Catalogue (10 Projects) -->
      <section id="projects" class="reveal">
        <div class="mb-8 flex flex-col gap-4 lg:flex-row lg:items-end lg:justify-between">
          <div>
            <p class="font-mono text-xs uppercase tracking-widest text-violet-400">02 // Project Catalogue</p>
            <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Research &amp; Benchmark Portfolio</h2>
            <p class="mt-2 max-w-2xl text-sm text-slate-400">
              Click any project card to open its slide-over technical drawer with deep analysis, methods, failure modes, open questions, and related literature.
            </p>
          </div>
        </div>

        <!-- Filter Pills -->
        <div id="filter-bar" class="mb-7 flex flex-wrap gap-2">
          <button data-filter="all" class="filter-pill rounded-full border border-sky-400/50 bg-sky-500/20 px-3.5 py-1.5 font-mono text-xs font-medium text-sky-200 transition">All (10)</button>
          <button data-filter="quantum" class="filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3.5 py-1.5 font-mono text-xs font-medium text-slate-400 hover:border-violet-400/40 hover:text-violet-200 transition">Quantum</button>
          <button data-filter="relativity" class="filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3.5 py-1.5 font-mono text-xs font-medium text-slate-400 hover:border-amber-400/40 hover:text-amber-200 transition">Relativity &amp; QNMs</button>
          <button data-filter="plasma" class="filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3.5 py-1.5 font-mono text-xs font-medium text-slate-400 hover:border-emerald-400/40 hover:text-emerald-200 transition">Plasma &amp; GW</button>
          <button data-filter="engineering" class="filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3.5 py-1.5 font-mono text-xs font-medium text-slate-400 hover:border-sky-400/40 hover:text-sky-200 transition">Electrical Eng.</button>
          <button data-filter="ai" class="filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3.5 py-1.5 font-mono text-xs font-medium text-slate-400 hover:border-cyan-400/40 hover:text-cyan-200 transition">AI Benchmarks</button>
        </div>

        <!-- Projects Grid -->
        <div id="projects-grid" class="grid gap-5 md:grid-cols-2">
          <!-- Populated dynamically by JS -->
        </div>
      </section>

      <!-- SECTION 3: Deep Insights, Research Maturity & Honest Ledger -->
      <section id="insights" class="reveal space-y-12">
        <div>
          <p class="font-mono text-xs uppercase tracking-widest text-amber-400">03 // Synthesis &amp; Honest Ledger</p>
          <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Deep Insights, Priorities &amp; Research Maturity</h2>
          <p class="mt-2 max-w-3xl text-sm text-slate-400">
            A candid distinction between active research-inspired benchmark development and completed, peer-reviewed academic discoveries.
          </p>
        </div>

        <!-- Top 3 Portfolio Priorities -->
        <div>
          <div class="mb-4 flex items-center justify-between">
            <h3 class="font-display text-lg font-semibold text-white">Top 3 Portfolio Priorities</h3>
            <span class="font-mono text-[11px] text-slate-400">Priorities — not completed discoveries</span>
          </div>
          <div class="grid gap-4 md:grid-cols-3">
            <div class="glass-card rounded-2xl border-violet-400/25 p-5">
              <span class="inline-flex items-center gap-1.5 rounded-full border border-violet-400/30 bg-violet-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-violet-200">HIGH POTENTIAL</span>
              <h4 class="mt-3 font-display text-base font-semibold text-white">1. Quantum Mathematical Structures</h4>
              <p class="mt-2 text-xs leading-relaxed text-slate-400">
                Heisenberg random-circuit third moments, provided the ensemble assumptions, exchange symmetry, and universality claims are rigorously established.
              </p>
            </div>
            <div class="glass-card rounded-2xl border-amber-400/25 p-5">
              <span class="inline-flex items-center gap-1.5 rounded-full border border-amber-400/30 bg-amber-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-amber-200">HIGH POTENTIAL</span>
              <h4 class="mt-3 font-display text-base font-semibold text-white">2. Black-Hole Mathematical Physics</h4>
              <p class="mt-2 text-xs leading-relaxed text-slate-400">
                Kerr–Newman scalar coupling, variable-mass dynamics, and multiple image trajectories. Requires a fully specified and independently verified solution.
              </p>
            </div>
            <div class="glass-card rounded-2xl border-emerald-400/25 p-5">
              <span class="inline-flex items-center gap-1.5 rounded-full border border-emerald-400/30 bg-emerald-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-emerald-200">STRONG PROVENANCE</span>
              <h4 class="mt-3 font-display text-base font-semibold text-white">3. Research-Based Plasma Statistics</h4>
              <p class="mt-2 text-xs leading-relaxed text-slate-400">
                Finite-resolution statistical temperature, density inversion, and Sinkhorn scaling — contingent on confirming the exact source-paper citation.
              </p>
            </div>
          </div>
        </div>

        <!-- Key Realization Callout + Coupled Scientific Reasoning Table -->
        <div class="glass-card rounded-2xl p-6">
          <div class="mb-6 rounded-xl border border-sky-400/25 bg-sky-500/10 p-4 sm:p-5">
            <p class="font-mono text-[11px] uppercase tracking-wider text-sky-300">Core Benchmark Insight</p>
            <p class="mt-1.5 font-display text-lg font-semibold text-white sm:text-xl">
              “A problem requiring advanced mathematics is not automatically a difficult LLM benchmark.”
            </p>
            <p class="mt-1.5 text-xs leading-relaxed text-slate-300">
              In the tidal-charge QNM task, a weaker model derived the recurrence, implemented the continued fraction, and solved for modes in ~13 turns. Genuine benchmark difficulty must force the intended coupled scientific reasoning rather than tightening numerical tolerances.
            </p>
          </div>

          <h3 class="mb-3 font-display text-base font-semibold text-white">Coupled Scientific Reasoning Map</h3>
          <div class="overflow-x-auto">
            <table class="w-full min-w-[560px] text-left text-xs">
              <thead>
                <tr class="border-b border-slate-700/70 font-mono text-[11px] uppercase tracking-wider text-slate-400">
                  <th class="py-2.5 pr-4">Research Direction</th>
                  <th class="py-2.5">Coupled Mathematical Challenge</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-800/70 text-slate-300">
                <tr>
                  <td class="py-2.5 pr-4 font-medium text-violet-200">Haar-random quantum moments</td>
                  <td class="py-2.5 text-slate-400">Probability distributions, Hilbert-space structure &amp; ensemble averaging</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-4 font-medium text-violet-200">Heisenberg random circuits</td>
                  <td class="py-2.5 text-slate-400">Operator evolution, exchange symmetry &amp; higher-order moments</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-4 font-medium text-amber-200">Kerr–Newman scalar coupling</td>
                  <td class="py-2.5 text-slate-400">Relativistic geometry, field equations &amp; variable-mass Hamiltonian dynamics</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-4 font-medium text-amber-200">Tidal-charge black holes</td>
                  <td class="py-2.5 text-slate-400">Spectral theory, continued-fraction recurrences &amp; numerical root-finding</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-4 font-medium text-emerald-200">Stratified plasma statistics</td>
                  <td class="py-2.5 text-slate-400">Inverse problems, optimal transport (Sinkhorn) &amp; energy constraints</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-4 font-medium text-emerald-200">ppE gravitational-wave inference</td>
                  <td class="py-2.5 text-slate-400">Waveform modelling, parameter correlations &amp; statistical inference</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-4 font-medium text-sky-200">Generator inverse identification</td>
                  <td class="py-2.5 text-slate-400">Inverse modelling, identifiability limits &amp; physical passivity</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Two-column Qualitative Maturity Matrix + Achieved vs Remains -->
        <div class="grid gap-6 lg:grid-cols-2">
          <!-- Qualitative Research Maturity -->
          <div class="glass-card rounded-2xl p-6">
            <h3 class="font-display text-lg font-semibold text-white">Qualitative Research Maturity</h3>
            <p class="mt-1 mb-4 text-xs text-slate-400">No artificial numeric scores — qualitative tiers evidenced across work.</p>
            <div class="space-y-2.5 text-xs">
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Cross-disciplinary problem formulation</span>
                <span class="shrink-0 rounded-full border border-emerald-400/30 bg-emerald-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-emerald-300">Strong</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Scientific benchmark engineering</span>
                <span class="shrink-0 rounded-full border border-emerald-400/30 bg-emerald-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-emerald-300">Strong</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Failure analysis</span>
                <span class="shrink-0 rounded-full border border-emerald-400/30 bg-emerald-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-emerald-300">Strong</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Mathematical &amp; physical modelling</span>
                <span class="shrink-0 rounded-full border border-sky-400/30 bg-sky-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-sky-300">Substantial</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Numerical methods</span>
                <span class="shrink-0 rounded-full border border-sky-400/30 bg-sky-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-sky-300">Substantial</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Publication-ready derivations</span>
                <span class="shrink-0 rounded-full border border-amber-400/30 bg-amber-500/15 px-2.5 py-0.5 font-mono text-[10px] font-medium text-amber-300">Needs Assessment</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Independent theoretical novelty</span>
                <span class="shrink-0 rounded-full border border-slate-600/60 bg-slate-800/70 px-2.5 py-0.5 font-mono text-[10px] font-medium text-slate-300">Not Yet Established</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Experimental / observational validation</span>
                <span class="shrink-0 rounded-full border border-slate-600/60 bg-slate-800/70 px-2.5 py-0.5 font-mono text-[10px] font-medium text-slate-300">Not Established</span>
              </div>
            </div>
          </div>

          <!-- Achieved vs What Remains -->
          <div class="glass-card rounded-2xl p-6">
            <h3 class="font-display text-lg font-semibold text-white">Achieved vs. What Remains</h3>
            <p class="mt-1 mb-4 text-xs text-slate-400">Honest status ledger distinguishing development from peer-reviewed research.</p>
            <div class="space-y-2.5 text-xs">
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Analyzed research papers &amp; extracted problems</span>
                <span class="shrink-0 font-mono text-[11px] font-semibold text-emerald-400">Yes</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Developed original benchmark formulations</span>
                <span class="shrink-0 font-mono text-[11px] font-semibold text-emerald-400">Yes</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Derived &amp; implemented numerical methods</span>
                <span class="shrink-0 font-mono text-[11px] font-semibold text-emerald-400">Yes</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Tested scientific problems against LLMs</span>
                <span class="shrink-0 font-mono text-[11px] font-semibold text-emerald-400">Yes</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Identified mathematical &amp; numerical failure modes</span>
                <span class="shrink-0 font-mono text-[11px] font-semibold text-emerald-400">Yes</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Independently verified scientific discoveries</span>
                <span class="shrink-0 font-mono text-[11px] text-slate-400">Not established</span>
              </div>
              <div class="flex items-center justify-between gap-3 rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5">
                <span class="text-slate-200">Published peer-reviewed research papers</span>
                <span class="shrink-0 font-mono text-[11px] text-slate-400">Not established</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SECTION 3B: Published Universe (Author & Storyteller) -->
      <section id="books" class="reveal">
        <div class="mb-8 flex flex-wrap items-end justify-between gap-4">
          <div>
            <p class="font-mono text-xs uppercase tracking-widest text-[#FF6B9D]">03B // Published Universe</p>
            <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Words That Live Beyond Code</h2>
            <p class="mt-2 max-w-2xl text-sm text-slate-400">
              Published works exploring mindfulness, slow living, unconditional love, and the bridge between AI and ancient wisdom.
            </p>
          </div>
          <a href="https://amazon.com/author/ruparani" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 rounded-xl border border-[#FF6B9D]/35 bg-[#FF6B9D]/10 px-4 py-2 font-mono text-xs font-medium text-[#FFB6C1] hover:bg-[#FF6B9D]/20 transition">
            Amazon Author Page ↗
          </a>
        </div>

        <div class="grid gap-5 md:grid-cols-3">
          <div class="glass-card rounded-2xl border-[#FFB6C1]/25 p-6 flex flex-col justify-between">
            <div>
              <span class="rounded-full border border-[#FFB6C1]/30 bg-[#FFB6C1]/10 px-2.5 py-0.5 font-mono text-[10px] text-[#FFB6C1]">PUBLISHED</span>
              <h3 class="mt-3 font-display text-lg font-semibold text-white">The Epitome of Slow Living</h3>
              <p class="mt-1.5 text-xs italic text-[#FFB6C1]/90">“In a world racing forward, I chose to stand still and truly see.”</p>
              <p class="mt-3 text-xs leading-relaxed text-slate-400">
                A meditative journey through the art of mindfulness and authenticity — an invitation to pause, breathe, and discover beauty in life’s simplest moments.
              </p>
            </div>
            <a href="https://amazon.com/author/ruparani" target="_blank" rel="noopener noreferrer" class="mt-5 inline-flex items-center gap-1 font-mono text-xs text-[#FF6B9D] hover:text-[#FFB6C1] transition">
              Read on Amazon →
            </a>
          </div>

          <div class="glass-card rounded-2xl border-[#FF6B9D]/25 p-6 flex flex-col justify-between">
            <div>
              <span class="rounded-full border border-[#FF6B9D]/30 bg-[#FF6B9D]/10 px-2.5 py-0.5 font-mono text-[10px] text-[#FFB6C1]">PUBLISHED</span>
              <h3 class="mt-3 font-display text-lg font-semibold text-white">Echoes of Her Intact Heart</h3>
              <p class="mt-1.5 text-xs italic text-[#FFB6C1]/90">“A daughter’s love letter to her mother’s unbreakable spirit.”</p>
              <p class="mt-3 text-xs leading-relaxed text-slate-400">
                A deeply personal tribute celebrating unconditional love, boundless strength, and the timeless bonds between mother and daughter.
              </p>
            </div>
            <a href="https://amazon.com/author/ruparani" target="_blank" rel="noopener noreferrer" class="mt-5 inline-flex items-center gap-1 font-mono text-xs text-[#FF6B9D] hover:text-[#FFB6C1] transition">
              Read on Amazon →
            </a>
          </div>

          <div class="glass-card rounded-2xl border-violet-400/25 p-6 flex flex-col justify-between">
            <div>
              <span class="rounded-full border border-violet-400/30 bg-violet-500/15 px-2.5 py-0.5 font-mono text-[10px] text-violet-200">UPCOMING</span>
              <h3 class="mt-3 font-display text-lg font-semibold text-white">The Algorithm of Awareness</h3>
              <p class="mt-1.5 text-xs italic text-violet-200/90">Where AI Meets Ancient Wisdom</p>
              <p class="mt-3 text-xs leading-relaxed text-slate-400">
                My third book exploring consciousness, computation, mindfulness, and what it means to build intelligent systems with intention.
              </p>
            </div>
            <span class="mt-5 font-mono text-xs text-violet-300">Coming Soon</span>
          </div>
        </div>
      </section>

      <!-- SECTION 4: Technical Stack & Evaluation Toolkit -->
      <section id="toolkit" class="reveal">
        <div class="mb-8">
          <p class="font-mono text-xs uppercase tracking-widest text-emerald-400">04 // Technical Arsenal &amp; Four Pillars</p>
          <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Tools of Creation &amp; Evaluation</h2>
        </div>

        <div class="grid gap-5 md:grid-cols-2 lg:grid-cols-4">
          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center gap-2">
              <span class="h-2.5 w-2.5 rounded-full bg-[#FF6B9D]"></span>
              <h3 class="font-display text-sm font-semibold text-white">Languages</h3>
            </div>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="rounded-lg border border-[#FF6B9D]/25 bg-[#FF6B9D]/10 px-2.5 py-1 text-[#FFB6C1]">Python</span>
              <span class="rounded-lg border border-[#FF6B9D]/25 bg-[#FF6B9D]/10 px-2.5 py-1 text-[#FFB6C1]">C</span>
              <span class="rounded-lg border border-[#FF6B9D]/25 bg-[#FF6B9D]/10 px-2.5 py-1 text-[#FFB6C1]">C++</span>
              <span class="rounded-lg border border-[#FF6B9D]/25 bg-[#FF6B9D]/10 px-2.5 py-1 text-[#FFB6C1]">JavaScript</span>
              <span class="rounded-lg border border-[#FF6B9D]/25 bg-[#FF6B9D]/10 px-2.5 py-1 text-[#FFB6C1]">SQL</span>
            </div>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center gap-2">
              <span class="h-2.5 w-2.5 rounded-full bg-violet-400"></span>
              <h3 class="font-display text-sm font-semibold text-white">AI / ML Frameworks</h3>
            </div>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="rounded-lg border border-violet-400/25 bg-violet-500/10 px-2.5 py-1 text-violet-200">PyTorch</span>
              <span class="rounded-lg border border-violet-400/25 bg-violet-500/10 px-2.5 py-1 text-violet-200">TensorFlow</span>
              <span class="rounded-lg border border-violet-400/25 bg-violet-500/10 px-2.5 py-1 text-violet-200">Keras</span>
              <span class="rounded-lg border border-violet-400/25 bg-violet-500/10 px-2.5 py-1 text-violet-200">Hugging Face</span>
              <span class="rounded-lg border border-violet-400/25 bg-violet-500/10 px-2.5 py-1 text-violet-200">scikit-learn</span>
              <span class="rounded-lg border border-violet-400/25 bg-violet-500/10 px-2.5 py-1 text-violet-200">OpenCV</span>
            </div>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center gap-2">
              <span class="h-2.5 w-2.5 rounded-full bg-sky-400"></span>
              <h3 class="font-display text-sm font-semibold text-white">Scientific Stack</h3>
            </div>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">NumPy</span>
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">SciPy</span>
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">SymPy</span>
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">mpmath</span>
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">scikit-rf 0.83.1</span>
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">Pandas</span>
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">Matplotlib</span>
              <span class="rounded-lg border border-sky-400/25 bg-sky-500/10 px-2.5 py-1 text-sky-200">Jupyter</span>
            </div>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <div class="mb-3 flex items-center gap-2">
              <span class="h-2.5 w-2.5 rounded-full bg-emerald-400"></span>
              <h3 class="font-display text-sm font-semibold text-white">Dev Ecosystem</h3>
            </div>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="rounded-lg border border-emerald-400/25 bg-emerald-500/10 px-2.5 py-1 text-emerald-200">Git</span>
              <span class="rounded-lg border border-emerald-400/25 bg-emerald-500/10 px-2.5 py-1 text-emerald-200">GitHub</span>
              <span class="rounded-lg border border-emerald-400/25 bg-emerald-500/10 px-2.5 py-1 text-emerald-200">VS Code</span>
              <span class="rounded-lg border border-emerald-400/25 bg-emerald-500/10 px-2.5 py-1 text-emerald-200">Linux</span>
              <span class="rounded-lg border border-emerald-400/25 bg-emerald-500/10 px-2.5 py-1 text-emerald-200">Docker</span>
              <span class="rounded-lg border border-emerald-400/25 bg-emerald-500/10 px-2.5 py-1 text-emerald-200">Colab</span>
            </div>
          </div>
        </div>

        <!-- Four Pillars -->
        <div class="mt-6 grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
          <div class="glass-card rounded-2xl p-5">
            <h4 class="font-display text-sm font-semibold text-[#FFB6C1]">Conscious Computing</h4>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">Every neural network trained with intention. Every parameter tuned with purpose. AI that serves consciousness, not just computation.</p>
          </div>
          <div class="glass-card rounded-2xl p-5">
            <h4 class="font-display text-sm font-semibold text-sky-300">Narrative-Driven Development</h4>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">Code that reads like literature. Documentation that tells stories. Programming as creative expression.</p>
          </div>
          <div class="glass-card rounded-2xl p-5">
            <h4 class="font-display text-sm font-semibold text-emerald-300">Ethical Innovation</h4>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">Technology that respects humanity. AI that enhances rather than replaces, rooted in compassion and understanding.</p>
          </div>
          <div class="glass-card rounded-2xl p-5">
            <h4 class="font-display text-sm font-semibold text-violet-300">Cosmic Perspective</h4>
            <p class="mt-2 text-xs leading-relaxed text-slate-400">Bringing universal wisdom into technical decisions. Understanding that every line of code ripples through reality.</p>
          </div>
        </div>
      </section>

      <!-- SECTION 4B: Currently Brewing in My Lab & Questions I Ask -->
      <section id="lab" class="reveal">
        <div class="mb-8">
          <p class="font-mono text-xs uppercase tracking-widest text-violet-400">04B // Active Lab &amp; Contemplations</p>
          <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Currently Brewing &amp; Questions While Training Models</h2>
        </div>

        <div class="grid gap-6 lg:grid-cols-12">
          <!-- Currently Brewing -->
          <div class="glass-card rounded-2xl p-6 lg:col-span-6">
            <h3 class="mb-4 font-display text-base font-semibold text-white">Currently Brewing in My Lab</h3>
            <ul class="space-y-3 text-xs text-slate-300">
              <li class="rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5"><span class="font-semibold text-[#FFB6C1]">Generative Art with GANs</span> — Creating visual poetry through adversarial networks.</li>
              <li class="rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5"><span class="font-semibold text-violet-300">CycleGAN Experiments</span> — Unpaired image translation for creative applications.</li>
              <li class="rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5"><span class="font-semibold text-sky-300">NLP for Creative Writing</span> — Fine-tuning language models to write like philosophers.</li>
              <li class="rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5"><span class="font-semibold text-amber-300">Custom Neural Architectures</span> — Designing networks that think differently.</li>
              <li class="rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5"><span class="font-semibold text-emerald-300">Open Source Contributions</span> — Building tools that empower the community.</li>
              <li class="rounded-xl border border-slate-800 bg-slate-950/60 px-3.5 py-2.5"><span class="font-semibold text-[#FFB6C1]">Third Book &amp; AI × Philosophy Blog</span> — <em>The Algorithm of Awareness</em> and weekly essays on consciousness and computation.</li>
            </ul>
          </div>

          <!-- Questions I Ask -->
          <div class="glass-card rounded-2xl p-6 lg:col-span-6">
            <h3 class="mb-4 font-display text-base font-semibold text-white">Questions I Ask While Training Models</h3>
            <div class="grid gap-2.5 text-xs text-slate-300 sm:grid-cols-2">
              <div class="rounded-xl border border-slate-800 bg-slate-950/60 p-3">
                <p class="font-medium text-white">Can machines truly create?</p>
                <p class="mt-1 text-slate-400">Or do they merely recombine what we feed them?</p>
              </div>
              <div class="rounded-xl border border-slate-800 bg-slate-950/60 p-3">
                <p class="font-medium text-white">What is consciousness?</p>
                <p class="mt-1 text-slate-400">Can awareness be measured in activation patterns?</p>
              </div>
              <div class="rounded-xl border border-slate-800 bg-slate-950/60 p-3">
                <p class="font-medium text-white">How do we teach empathy?</p>
                <p class="mt-1 text-slate-400">Can a neural network learn to care — and should it?</p>
              </div>
              <div class="rounded-xl border border-slate-800 bg-slate-950/60 p-3">
                <p class="font-medium text-white">Where does math become art?</p>
                <p class="mt-1 text-slate-400">At what point does gradient descent become a masterpiece?</p>
              </div>
              <div class="rounded-xl border border-slate-800 bg-slate-950/60 p-3">
                <p class="font-medium text-white">Mindful machine learning?</p>
                <p class="mt-1 text-slate-400">What if we trained models slowly, with intention, like meditation?</p>
              </div>
              <div class="rounded-xl border border-slate-800 bg-slate-950/60 p-3">
                <p class="font-medium text-white">What is “slow AI”?</p>
                <p class="mt-1 text-slate-400">Technology prioritizing depth over speed and understanding over efficiency.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SECTION 5: Related Literature (No Fabricated URLs) -->
      <section id="literature" class="reveal">
        <div class="mb-6">
          <p class="font-mono text-xs uppercase tracking-widest text-slate-400">05 // Related Literature</p>
          <h2 class="mt-2 font-display text-2xl font-bold text-white sm:text-3xl">Reference Literature &amp; Provenance Notes</h2>
          <p class="mt-2 max-w-3xl text-xs leading-relaxed text-slate-400">
            These titles are <span class="text-slate-200 font-medium">related literature and research references</span> — not claims of authorship, collaboration, or exact source-paper attribution for every benchmark formulation. No unverified URLs or DOIs are included.
          </p>
        </div>

        <div class="grid gap-4 md:grid-cols-2">
          <div class="glass-card rounded-2xl p-5">
            <h3 class="font-mono text-xs font-semibold uppercase tracking-wider text-violet-300">Quantum Circuits &amp; Randomness</h3>
            <ul class="mt-3 space-y-2 text-xs text-slate-300">
              <li class="leading-relaxed">• <span class="font-medium text-white">Fast Pseudorandom Quantum State Generators via Inflationary Quantum Gates</span> <span class="font-mono text-slate-400">(2024)</span></li>
              <li class="leading-relaxed">• <span class="font-medium text-white">Estimating the Randomness of Quantum Circuit Ensembles up to 50 Qubits</span> <span class="font-mono text-slate-400">(2022)</span></li>
            </ul>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <h3 class="font-mono text-xs font-semibold uppercase tracking-wider text-amber-300">Kerr–Newman Spacetime &amp; Scalar Fields</h3>
            <ul class="mt-3 space-y-2 text-xs text-slate-300">
              <li class="leading-relaxed">• <span class="font-medium text-white">Kerr–Newman Scalar Clouds</span> <span class="font-mono text-slate-400">(2014)</span></li>
              <li class="leading-relaxed">• <span class="font-medium text-white">Exact Solutions of the Klein–Gordon Equation in the Kerr–Newman Background and Hawking Radiation</span> <span class="font-mono text-slate-400">(2014)</span></li>
              <li class="leading-relaxed">• <span class="font-medium text-white">Analytic Study of Superradiant Stability of Kerr–Newman Black Holes</span> <span class="font-mono text-slate-400">(2021)</span></li>
            </ul>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <h3 class="font-mono text-xs font-semibold uppercase tracking-wider text-sky-300">Tidal-Charge Quasinormal Modes</h3>
            <ul class="mt-3 space-y-2 text-xs text-slate-300">
              <li class="leading-relaxed">• <span class="font-medium text-white">Constraining Extra Dimensions Using Observations of Black-Hole Quasinormal Modes</span> <span class="font-mono text-slate-400">(2022)</span></li>
              <li class="leading-relaxed">• <span class="font-medium text-white">Quasinormal Frequencies of Black Hole in the Braneworld</span> <span class="font-mono text-slate-400">(2016)</span></li>
              <li class="leading-relaxed">• <span class="font-medium text-white">Bounds on Tidal Charges from Gravitational-Wave Ringdown Observations</span> <span class="font-mono text-slate-400">(2024)</span></li>
            </ul>
          </div>

          <div class="glass-card rounded-2xl p-5">
            <h3 class="font-mono text-xs font-semibold uppercase tracking-wider text-emerald-300">Gravitational Waves &amp; Plasma Provenance Note</h3>
            <ul class="mt-3 space-y-2 text-xs text-slate-300">
              <li class="leading-relaxed">• <span class="font-medium text-white">Testing General Relativity Using Low-Frequency, Space-Based Gravitational-Wave Detectors</span></li>
            </ul>
            <div class="mt-3 rounded-xl border border-amber-400/25 bg-amber-500/10 p-3 text-[11px] leading-relaxed text-amber-200">
              <span class="font-mono font-semibold">Plasma Correction Note:</span> Hosking, Wasserman &amp; Cowley (2025) in <em>Journal of Plasma Physics</em> is actually <em>“Metastability of Stratified Magnetohydrostatic Equilibria and Their Relaxation”</em> — distinct from the density-inversion/Sinkhorn problem; exact source citation pending confirmation.
            </div>
          </div>
        </div>
      </section>
    </div>
  </main>

  <!-- ==================== RAW README.MD VIEW ==================== -->
  <section id="raw-view" class="hidden mx-auto max-w-6xl px-4 py-10 sm:px-6 lg:px-8">
    <div class="glass-card overflow-hidden rounded-2xl">
      <div class="flex flex-wrap items-center justify-between gap-3 border-b border-sky-200/15 bg-slate-900/90 px-4 py-3 font-mono text-xs">
        <div class="flex items-center gap-2 text-slate-300">
          <svg class="h-4 w-4 text-sky-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
            <polyline points="14 2 14 8 20 8"></polyline>
          </svg>
          <span>README.md</span>
          <span class="text-slate-500">• Raw Markdown</span>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="copyReadme()" class="inline-flex items-center gap-1.5 rounded-lg border border-sky-400/30 bg-sky-500/15 px-3 py-1.5 text-sky-200 hover:bg-sky-500/25 transition">
            Copy to Clipboard
          </button>
          <button onclick="downloadReadme()" class="inline-flex items-center gap-1.5 rounded-lg border border-emerald-400/30 bg-emerald-500/15 px-3 py-1.5 text-emerald-200 hover:bg-emerald-500/25 transition">
            Download README.md
          </button>
        </div>
      </div>
      <pre id="raw-markdown-content" class="overflow-x-auto bg-[#05070d] p-5 font-mono text-xs leading-relaxed text-slate-300 sm:p-6"></pre>
    </div>
  </section>

  <!-- ==================== SLIDE-OVER PROJECT DETAIL DRAWER ==================== -->
  <div id="drawer-backdrop" onclick="closeDrawer()" class="fixed inset-0 z-50 hidden bg-black/70 backdrop-blur-sm opacity-0"></div>
  <aside id="detail-drawer" class="fixed right-0 top-0 bottom-0 z-50 w-full max-w-xl translate-x-full overflow-y-auto border-l border-sky-200/15 bg-[#090e1a]/95 p-6 backdrop-blur-2xl shadow-2xl">
    <div id="drawer-content"></div>
  </aside>

  <!-- Toast Notification -->
  <div id="toast" class="pointer-events-none fixed bottom-6 right-6 z-50 translate-y-4 opacity-0 rounded-xl border border-emerald-400/30 bg-slate-900/95 px-4 py-2.5 font-mono text-xs text-emerald-300 shadow-xl backdrop-blur-md">
    Copied README.md to clipboard
  </div>

  <!-- Footer -->
  <footer class="border-t border-sky-200/10 bg-[#05070d]/90">
    <div class="mx-auto max-w-7xl px-4 py-10 sm:px-6 lg:px-8">
      <div class="flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
        <div>
          <p class="font-mono text-xs text-[#FFB6C1]">Ruparani777 / README.md</p>
          <p class="mt-1 text-xs text-slate-400">
            AI/ML Engineer, Author &amp; Computational Mathematical Physics Researcher — “Between the zeros and ones, I found infinity.”
          </p>
        </div>
        <p class="max-w-md text-[11px] leading-relaxed text-slate-500">
          Note: Related literature titles are provided strictly as references, not claims of authorship or exact source attribution. Benchmark development is explicitly distinguished from peer-reviewed publications.
        </p>
      </div>
    </div>
  </footer>

  <!-- ==================== JAVASCRIPT ==================== -->
  <script>
    // ---------- 1. PROJECT DATA (Exact 10 Projects) ----------
    const PROJECTS = [
      {
        id: 'haar-moments',
        title: 'Haar-Random Quantum Measurement Moments',
        domain: 'Quantum Info',
        categories: ['quantum', 'ai'],
        color: '#a78bfa',
        dotClass: 'bg-violet-400',
        status: 'Developed',
        statusClass: 'border-emerald-400/30 bg-emerald-500/10 text-emerald-300',
        priority: null,
        summary: 'Statistical moments of measurement probabilities in Haar-random quantum states across finite-dimensional Hilbert spaces, including a coding benchmark answer(n: int) -> float for n = 3, 4, 5.',
        tags: ['Haar Ensemble', 'n = 3, 4, 5', 'Higher-Order Moments', 'Random Matrix Theory'],
        overview: 'Studied Haar-random ensemble moments and derived mathematical expressions for second- and higher-order measurement-probability moments in finite-dimensional Hilbert spaces. Translated analytical derivations into a deterministic coding problem: answer(n: int) -> float evaluated at n = 3, 4, 5.',
        methods: ['Analytical moment derivations', 'Finite-dimensional Hilbert-space averaging', 'Python numerical verification'],
        findings: 'Connects random matrix theory, quantum information theory, and statistical properties of quantum measurements with clean computational verifiability.',
        openQuestions: 'Extending moment formulations cleanly to constrained or non-Haar ensembles with clear numerical conditioning.',
        literature: [
          'Fast Pseudorandom Quantum State Generators via Inflationary Quantum Gates (2024)',
          'Estimating the Randomness of Quantum Circuit Ensembles up to 50 Qubits (2022)'
        ]
      },
      {
        id: 'heisenberg-third-moment',
        title: 'Heisenberg-Gate Random Circuit Third Moments',
        domain: 'Quantum Circuits',
        categories: ['quantum', 'ai'],
        color: '#a78bfa',
        dotClass: 'bg-violet-400',
        status: 'Under Development',
        statusClass: 'border-sky-400/30 bg-sky-500/10 text-sky-300',
        priority: 'High Potential',
        summary: 'Third central moment ⟨p³⟩ of measured-subset probabilities in a deep random Heisenberg-gate circuit, testing whether LLMs discover hidden exchange-symmetry structure.',
        tags: ['Heisenberg Gates', 'Third Central Moment ⟨p³⟩', 'Exchange Symmetry', 'Ensemble Limits'],
        overview: 'Developed an advanced problem involving the third central moment of measured-subset probabilities in a deep random circuit built from Heisenberg-gate structures. Aims to test whether an LLM can identify hidden mathematical structure rather than apply standard quantum formulas.',
        methods: ['Random-circuit moment calculations', 'Exchange-symmetry analysis', 'Independent computational cross-checks'],
        findings: 'High potential as a discriminating scientific-reasoning benchmark because standard Haar shortcuts fail when ensemble symmetries differ.',
        openQuestions: 'Unresolved: rigorously establishing the correct exchange-symmetry limiting ensemble and universality assumptions.',
        literature: [
          'Fast Pseudorandom Quantum State Generators via Inflationary Quantum Gates (2024)',
          'Estimating the Randomness of Quantum Circuit Ensembles up to 50 Qubits (2022)'
        ]
      },
      {
        id: 'kerr-newman-scalar',
        title: 'Kerr–Newman Scalar-Coupled Particle Dynamics',
        domain: 'General Relativity',
        categories: ['relativity', 'ai'],
        color: '#fbbf24',
        dotClass: 'bg-amber-400',
        status: 'Research-Inspired Draft',
        statusClass: 'border-amber-400/30 bg-amber-500/10 text-amber-300',
        priority: 'High Potential',
        summary: 'Massive particles with position-dependent mass orbiting a charged, rotating Kerr–Newman black hole with a charge-sourced scalar field, lensing, and arrival-time observables.',
        tags: ['Kerr–Newman', 'Scalar Field', 'Variable-Mass Hamiltonian', 'Lensing & Timing'],
        overview: 'Coupled research-inspired problem combining Kerr–Newman spacetime, a charge-sourced scalar field, variable-mass particle Hamiltonian dynamics, gravitational lensing, multiple image branches, winding trajectories, arrival-time differences, and energy/clock observables.',
        methods: ['Variable-mass Hamiltonian dynamics', 'Multipole scalar angular structure', 'Global image branch tracing & timing derivatives'],
        findings: 'Substantially richer than textbook Kerr problems by coupling geometry, field sourcing, and observable timing signatures.',
        openQuestions: 'Boundary-condition specification, uniqueness of the scalar solution, numerical feasibility, multipole convergence, and independent numerical verification.',
        literature: [
          'Kerr–Newman Scalar Clouds (2014)',
          'Exact Solutions of the Klein–Gordon Equation in the Kerr–Newman Background and Hawking Radiation (2014)',
          'Analytic Study of Superradiant Stability of Kerr–Newman Black Holes (2021)'
        ]
      },
      {
        id: 'tidal-charge-qnm',
        title: 'Tidal-Charge Black-Hole Quasinormal Modes',
        domain: 'BH Perturbation Theory',
        categories: ['relativity', 'ai'],
        color: '#fbbf24',
        dotClass: 'bg-amber-400',
        status: 'Difficulty Experiments',
        statusClass: 'border-violet-400/30 bg-violet-500/10 text-violet-300',
        priority: null,
        summary: 'QNM spectra and greybody factors over M ∈ [10⁻⁶, 10⁶], Υ ∈ [-3, 0.95] using Leaver continued fractions, four-term recurrences, SymPy, and RK4 integration.',
        tags: ['M ∈ [10⁻⁶, 10⁶]', 'Υ ∈ [-3, 0.95]', 'Leaver CF', 'SymPy + RK4'],
        overview: 'Black-hole perturbation benchmark covering quasinormal-mode root-finding via Leaver’s continued-fraction method with four-term recurrence relations, symbolic derivations in SymPy, and greybody transmission via RK4 wave integration.',
        methods: ['Leaver continued-fraction method', 'Four-term recurrence relations', 'SymPy symbolic derivations', 'Numerical root-finding & RK4'],
        findings: 'Key finding: a weaker model solved the problem in approximately 13 turns by deriving the recurrence and implementing the numerics. Motivated structural difficulty redesign instead of merely tightening tolerances.',
        openQuestions: 'Higher overtones and coupled physical modifications required to prevent straightforward algorithmic solutions.',
        literature: [
          'Constraining Extra Dimensions Using Observations of Black-Hole Quasinormal Modes (2022)',
          'Quasinormal Frequencies of Black Hole in the Braneworld (2016)',
          'Bounds on Tidal Charges from Gravitational-Wave Ringdown Observations (2024)'
        ]
      },
      {
        id: 'plasma-sinkhorn',
        title: 'Finite-Resolution Statistical Temperature in Stratified Magnetised Plasma',
        domain: 'Plasma Physics',
        categories: ['plasma', 'ai'],
        color: '#34d399',
        dotClass: 'bg-emerald-400',
        status: 'Benchmark Development',
        statusClass: 'border-emerald-400/30 bg-emerald-500/10 text-emerald-300',
        priority: 'Strong Provenance',
        provenanceAlert: 'Provenance Alert: Hosking, Wasserman & Cowley (2025) in Journal of Plasma Physics is actually "Metastability of Stratified Magnetohydrostatic Equilibria and Their Relaxation" — not the density-inversion/Sinkhorn formulation. Exact source citation remains to be confirmed.',
        summary: 'Density inversion, cost-matrix construction, Sinkhorn scaling, energy matching, and statistical-temperature estimation under physical energy constraints.',
        tags: ['Density Inversion', 'Cost Matrix', 'Sinkhorn Scaling', 'Energy Matching'],
        overview: 'Research-inspired formulation connecting mathematical density inversion and optimal-transport-style Sinkhorn scaling to physical energy-matching constraints for statistical-temperature estimation in stratified magnetised plasma.',
        methods: ['Density inversion', 'Optimal-transport cost matrix', 'Sinkhorn scaling', 'Energy-matching constraints'],
        findings: 'Strong direction because it couples optimal-transport mathematics directly to physical energy constraints.',
        openQuestions: 'Confirming the exact source-paper citation (separate from Hosking, Wasserman & Cowley 2025) and finalizing deterministic verification tolerances.',
        literature: [
          'Hosking, Wasserman & Cowley (2025) — Metastability of Stratified Magnetohydrostatic Equilibria and Their Relaxation (distinct paper; source citation pending confirmation)'
        ]
      },
      {
        id: 'ppe-fisher',
        title: 'Detector-Network ppE Fisher Inference',
        domain: 'Gravitational Waves',
        categories: ['plasma', 'relativity'],
        color: '#34d399',
        dotClass: 'bg-emerald-400',
        status: 'Experimental',
        statusClass: 'border-slate-500/40 bg-slate-800/70 text-slate-300',
        priority: null,
        summary: 'Parametrized post-Einsteinian beyond-GR waveform modifications with Fisher information matrices, parameter correlations, and detector-network sensitivity.',
        tags: ['ppE Framework', 'Fisher Matrix', 'Parameter Correlations', 'Deprioritized'],
        overview: 'Explored beyond-GR gravitational-wave parameter estimation using parametrized post-Einsteinian (ppE) waveform modifications and Fisher information matrix sensitivity analysis across detector networks.',
        methods: ['ppE waveform modifications', 'Fisher information matrices', 'Correlation & sensitivity analysis'],
        findings: 'Earlier portfolio assessment suggested deprioritizing this direction relative to the stronger quantum and black-hole problems.',
        openQuestions: 'Confirming whether network-level Fisher inference adds distinct reasoning difficulty over standard analytical sensitivity templates.',
        literature: [
          'Testing General Relativity Using Low-Frequency, Space-Based Gravitational-Wave Detectors'
        ]
      },
      {
        id: 'dfig-ssr',
        title: 'DFIG Subsynchronous Resonance Eigenvalue Analysis',
        domain: 'Electrical Engineering',
        categories: ['engineering', 'ai'],
        color: '#38bdf8',
        dotClass: 'bg-sky-400',
        status: 'Successful Benchmark',
        statusClass: 'border-emerald-400/30 bg-emerald-500/10 text-emerald-300',
        priority: null,
        summary: 'Doubly-fed induction generator (DFIG) subsynchronous resonance eigenvalue analysis and stability assessment. Achieved Pass@1 after 94 attempts.',
        tags: ['DFIG-SSR', 'Eigenvalues', 'Stability', 'Pass@1 (94 attempts)'],
        overview: 'Technically demanding power-systems stability task evaluating doubly-fed induction generator subsynchronous resonance via eigenvalue analysis.',
        methods: ['Linearized state-space modelling', 'Eigenvalue & damping analysis', 'Iterative benchmark QA'],
        findings: 'Pass@1 achieved after 94 attempts, demonstrating rigorous difficulty calibration and stable verifier behavior.',
        openQuestions: 'Documenting generalized eigenvalue-sensitivity patterns for future engineering benchmarks.',
        literature: []
      },
      {
        id: 'multi-corner-sta',
        title: 'Multi-Corner Static Timing Analysis',
        domain: 'Electrical Engineering',
        categories: ['engineering', 'ai'],
        color: '#38bdf8',
        dotClass: 'bg-sky-400',
        status: 'Model-Dependent Eval',
        statusClass: 'border-sky-400/30 bg-sky-500/10 text-sky-300',
        priority: null,
        summary: 'Static timing analysis across process corners, evaluating constraint satisfaction and numerical correctness across competing LLM implementations.',
        tags: ['Process Corners', 'Timing Constraints', 'Model Comparison'],
        overview: 'Evaluated timing behavior across multiple process corners with strict constraint checking and numerical correctness validation.',
        methods: ['Multi-corner delay evaluation', 'Constraint validation', 'Cross-model comparison'],
        findings: 'Showed model-dependent evaluation sensitivity across corner-case timing constraints.',
        openQuestions: 'Standardizing failure taxonomy between parsing errors and true timing-analysis mistakes.',
        literature: []
      },
      {
        id: 'vector-fitting-s4p',
        title: 'S-Parameter Vector Fitting — channel_112g.s4p',
        domain: 'Signal Processing',
        categories: ['engineering'],
        color: '#38bdf8',
        dotClass: 'bg-sky-400',
        status: 'Developed',
        statusClass: 'border-emerald-400/30 bg-emerald-500/10 text-emerald-300',
        priority: null,
        summary: 'High-speed channel modelling and rational S-parameter vector fitting on Touchstone .s4p data using scikit-rf 0.83.1.',
        tags: ['scikit-rf 0.83.1', 'channel_112g.s4p', 'Rational Fitting', 'Touchstone'],
        overview: 'High-frequency electromagnetics and signal-integrity task focusing on rational approximation and vector fitting of Touchstone S-parameter data (channel_112g.s4p).',
        methods: ['scikit-rf 0.83.1', 'Rational vector fitting', 'S-parameter error checks'],
        findings: 'Established a practical computational electromagnetics workflow anchored on real Touchstone channel data.',
        openQuestions: 'Enforcing strict passivity and causality checks across high-frequency extrapolation bands.',
        literature: []
      },
      {
        id: 'generator-inverse-id',
        title: 'Synchronous-Generator Inverse Identification',
        domain: 'Power Systems',
        categories: ['engineering', 'ai'],
        color: '#38bdf8',
        dotClass: 'bg-sky-400',
        status: 'Verification Challenges',
        statusClass: 'border-rose-400/30 bg-rose-500/10 text-rose-300',
        priority: null,
        passivityGauge: { measured: 2.003, maxAllowed: 1.000001 },
        summary: 'Inverse estimation of transient reactance and time constants. Failure analysis caught passivity violation ≈ 2.003 vs max allowed 1.000001.',
        tags: ['Inverse Problem', 'Passivity ≈ 2.003', 'Max 1.000001', 'Identifiability'],
        overview: 'Estimating synchronous-generator parameters including transient reactance and time constants under strict physical-consistency checks.',
        methods: ['Inverse parameter estimation', 'Passivity invariant checking', 'Feature-frequency & peak-response checks'],
        findings: 'Verification uncovered severe physical violations: passivity ≈ 2.003 against a maximum allowed 1.000001, alongside feature-frequency errors, peak-response threshold failures, and identifiability limits.',
        openQuestions: 'Resolving identifiability and enforcing physical passivity constraints reliably during optimization.',
        literature: []
      }
    ];

    // ---------- 2. RENDER PROJECTS GRID ----------
    function renderProjects(filter = 'all') {
      const grid = document.getElementById('projects-grid');
      const filtered = filter === 'all' ? PROJECTS : PROJECTS.filter(p => p.categories.includes(filter));

      grid.innerHTML = filtered.map(p => {
        const priorityBadge = p.priority
          ? `<span class="rounded-full border border-amber-400/30 bg-amber-500/15 px-2 py-0.5 font-mono text-[10px] font-medium text-amber-200">${p.priority}</span>`
          : '';

        const alertBlock = p.provenanceAlert
          ? `<div class="mt-3 rounded-xl border border-amber-400/25 bg-amber-500/10 px-3 py-2 text-[11px] leading-snug text-amber-200/95">
               <span class="font-mono font-semibold">⚠ Provenance Note:</span> Exact source citation pending confirmation (distinct from Hosking, Wasserman &amp; Cowley 2025).
             </div>`
          : '';

        // Inline Passivity Violation Gauge for Synchronous-Generator project
        const gaugeBlock = p.passivityGauge
          ? `<div class="mt-3 rounded-xl border border-rose-400/25 bg-slate-950/80 p-3">
               <div class="mb-1.5 flex items-center justify-between font-mono text-[10px]">
                 <span class="text-rose-300 font-semibold">PASSIVITY VIOLATION GAUGE</span>
                 <span class="text-slate-300">${p.passivityGauge.measured} <span class="text-slate-500">vs max</span> ${p.passivityGauge.maxAllowed}</span>
               </div>
               <div class="relative h-2.5 w-full overflow-hidden rounded-full bg-slate-800">
                 <div class="absolute inset-y-0 left-0 rounded-full bg-gradient-to-r from-emerald-400 via-amber-400 to-rose-500" style="width: 91%"></div>
                 <div class="absolute inset-y-0 w-0.5 bg-white shadow-[0_0_6px_#fff]" style="left: 45.5%" title="Max Allowed: 1.000001"></div>
               </div>
               <div class="mt-1 flex justify-between font-mono text-[9px] text-slate-500">
                 <span>0</span>
                 <span class="text-white">limit: 1.000001</span>
                 <span class="text-rose-400">≈ 2.003</span>
               </div>
             </div>`
          : '';

        return `
          <article onclick="openDrawer('${p.id}')" class="glass-card project-card cursor-pointer rounded-2xl p-5 flex flex-col justify-between group">
            <div>
              <div class="mb-3 flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <span class="h-2.5 w-2.5 rounded-full ${p.dotClass}"></span>
                  <span class="font-mono text-[11px] font-medium text-slate-400">${p.domain}</span>
                </div>
                <div class="flex flex-wrap items-center gap-1.5">
                  ${priorityBadge}
                  <span class="rounded-full border px-2 py-0.5 font-mono text-[10px] font-medium ${p.statusClass}">${p.status}</span>
                </div>
              </div>

              <h3 class="font-display text-lg font-semibold text-white group-hover:text-sky-200 transition leading-snug">
                ${p.title}
              </h3>

              <p class="mt-2 text-xs leading-relaxed text-slate-400">
                ${p.summary}
              </p>

              ${alertBlock}
              ${gaugeBlock}
            </div>

            <div class="mt-4 pt-3 border-t border-slate-800/70 flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap gap-1.5">
                ${p.tags.slice(0, 3).map(t => `<span class="rounded-md border border-slate-700/70 bg-slate-900/70 px-2 py-0.5 font-mono text-[10px] text-slate-300">${t}</span>`).join('')}
              </div>
              <span class="font-mono text-[11px] text-sky-400 group-hover:translate-x-0.5 transition">Inspect →</span>
            </div>
          </article>
        `;
      }).join('');
    }

    // Filter click handlers
    document.querySelectorAll('.filter-pill').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-pill').forEach(b => {
          b.className = 'filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3.5 py-1.5 font-mono text-xs font-medium text-slate-400 hover:border-sky-400/40 hover:text-sky-200 transition';
        });
        btn.className = 'filter-pill rounded-full border border-sky-400/50 bg-sky-500/20 px-3.5 py-1.5 font-mono text-xs font-medium text-sky-200 transition';
        renderProjects(btn.dataset.filter);
      });
    });

    // ---------- 3. SLIDE-OVER DETAIL DRAWER ----------
    function openDrawer(id) {
      const p = PROJECTS.find(x => x.id === id);
      if (!p) return;

      const content = document.getElementById('drawer-content');
      const litHtml = p.literature.length
        ? `<ul class="space-y-1.5 text-xs text-slate-300">${p.literature.map(l => `<li>• ${l}</li>`).join('')}</ul>`
        : `<p class="text-xs text-slate-500">No external literature titles listed for this engineering benchmark.</p>`;

      const provenanceHtml = p.provenanceAlert
        ? `<div class="rounded-xl border border-amber-400/30 bg-amber-500/10 p-3.5 text-xs leading-relaxed text-amber-200">${p.provenanceAlert}</div>`
        : '';

      content.innerHTML = `
        <div class="flex items-start justify-between gap-4 border-b border-slate-800 pb-4">
          <div>
            <div class="mb-2 flex flex-wrap items-center gap-2">
              <span class="h-2.5 w-2.5 rounded-full ${p.dotClass}"></span>
              <span class="font-mono text-xs text-slate-400">${p.domain}</span>
              <span class="rounded-full border px-2 py-0.5 font-mono text-[10px] font-medium ${p.statusClass}">${p.status}</span>
              ${p.priority ? `<span class="rounded-full border border-amber-400/30 bg-amber-500/15 px-2 py-0.5 font-mono text-[10px] text-amber-200">${p.priority}</span>` : ''}
            </div>
            <h2 class="font-display text-xl font-bold text-white leading-tight">${p.title}</h2>
          </div>
          <button onclick="closeDrawer()" class="rounded-lg border border-slate-700 bg-slate-900 p-2 text-slate-400 hover:border-sky-400/40 hover:text-white transition" aria-label="Close drawer">
            <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>

        <div class="mt-5 space-y-5">
          ${provenanceHtml}

          <div>
            <h3 class="mb-1.5 font-mono text-[11px] uppercase tracking-wider text-sky-400">Deep Technical Overview</h3>
            <p class="text-sm leading-relaxed text-slate-300">${p.overview}</p>
          </div>

          <div>
            <h3 class="mb-2 font-mono text-[11px] uppercase tracking-wider text-violet-400">Methods &amp; Stack</h3>
            <div class="flex flex-wrap gap-1.5">
              ${p.methods.map(m => `<span class="rounded-lg border border-violet-400/20 bg-violet-500/10 px-2.5 py-1 font-mono text-[11px] text-violet-200">${m}</span>`).join('')}
            </div>
          </div>

          <div>
            <h3 class="mb-1.5 font-mono text-[11px] uppercase tracking-wider text-emerald-400">Key Findings / Failure Modes</h3>
            <p class="text-sm leading-relaxed text-slate-300">${p.findings}</p>
          </div>

          <div>
            <h3 class="mb-1.5 font-mono text-[11px] uppercase tracking-wider text-amber-400">Open Questions &amp; Weaknesses</h3>
            <p class="text-sm leading-relaxed text-slate-300">${p.openQuestions}</p>
          </div>

          <div class="rounded-xl border border-slate-800 bg-slate-950/70 p-4">
            <h3 class="mb-1 font-mono text-[11px] uppercase tracking-wider text-slate-300">Related Literature</h3>
            <p class="mb-2.5 text-[10px] text-slate-500">Related references only — not claims of authorship or exact source attribution.</p>
            ${litHtml}
          </div>
        </div>
      `;

      const drawer = document.getElementById('detail-drawer');
      const backdrop = document.getElementById('drawer-backdrop');
      backdrop.classList.remove('hidden');
      requestAnimationFrame(() => {
        backdrop.classList.remove('opacity-0');
        drawer.classList.remove('translate-x-full');
      });
    }

    function closeDrawer() {
      const drawer = document.getElementById('detail-drawer');
      const backdrop = document.getElementById('drawer-backdrop');
      drawer.classList.add('translate-x-full');
      backdrop.classList.add('opacity-0');
      setTimeout(() => backdrop.classList.add('hidden'), 300);
    }

    document.addEventListener('keydown', e => {
      if (e.key === 'Escape') closeDrawer();
    });

    // ---------- 4. 8-STAGE PIPELINE TOGGLE ----------
    function togglePipeline() {
      const panel = document.getElementById('pipeline-panel');
      const chevron = document.getElementById('pipeline-chevron');
      const isHidden = panel.classList.toggle('hidden');
      chevron.style.transform = isHidden ? 'rotate(0deg)' : 'rotate(180deg)';
    }

    // ---------- 5. RAW README.MD CONTENT & VIEW MODE TOGGLE ----------
    const RAW_README_TEXT = `# ✨ Ruparani Thupakula

<div align="center">

<!-- Animated Typing Header -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&duration=2800&pause=1000&color=FF6B9D&center=true&vCenter=true&width=800&lines=☕+Coffee+%2B+Code+%2B+Consciousness;🌸+AI+Engineer+%7C+Author+%7C+Dreamer;🧠+ML+%7C+NLP+%7C+Generative+AI;⚛️+Computational+Mathematical+Physics;✨+Where+Logic+Meets+Literature" alt="Typing SVG" />

<br/>

<!-- Cosmic Wave Divider -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=24,12,6&height=200&section=header&text=Welcome%20to%20My%20Universe&fontSize=50&fontColor=fff&animation=fadeIn&fontAlignY=35" width="100%"/>

<br/>

<!-- Profile Views & Social Badges -->
<img src="https://komarev.com/ghpvc/?username=Ruparani777&label=Cosmic%20Visitors&color=FF69B4&style=for-the-badge" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-FF6B9D?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thupakularuparani/)
[![Amazon](https://img.shields.io/badge/Amazon-Author-FFB6C1?style=for-the-badge&logo=amazon&logoColor=white)](https://amazon.com/author/ruparani)
[![Email](https://img.shields.io/badge/Email-Reach%20Me-FFC0CB?style=for-the-badge&logo=gmail&logoColor=white)](mailto:thupakularuparani17@gmail.com)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy_Me_A_Coffee-Fuel_The_Code-FFB6C1?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/ruparani)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_The_Mission-FFC0CB?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/ruparani)

</div>

---

## 🌸 The AIML Engineer & Author

<div align="center">

### *"In the space between algorithms and awareness, I build universes"*

**🧠 Technical Soul** • **📚 Literary Heart** • **🌌 Cosmic Mind** • **☕ Caffeinated Spirit**

</div>

\`\`\`python
class RuparaniThupakula:
    def __init__(self):
        self.identity = {
            "role": "AI/ML Engineer & Scientific Benchmark Researcher 🤖",
            "soul": "Author & Philosopher 📚",
            "location": "India",
            "status": "Forever Learning ♾️"
        }
        self.fuel = ["☕ Espresso", "📖 Books", "🌌 Stargazing", "🎨 Creativity"]
        self.tech_universe = {
            "languages": ["Python", "C", "C++", "JavaScript", "SQL"],
            "ml_frameworks": ["PyTorch", "TensorFlow", "Keras", "Hugging Face"],
            "specializations": ["GANs", "CycleGAN", "NLP", "Deep Learning", "Mathematical Physics"],
            "philosophy": "Build with intention, code with consciousness"
        }
        self.creative_side = {
            "published_books": 2,
            "genres": ["Mindfulness", "Love", "Philosophy"],
            "next_project": "The Algorithm of Awareness: Where AI Meets Ancient Wisdom"
        }
\`\`\`

---

## 💫 The Multiverse I Inhabit

\`\`\`mermaid
mindmap
  root((✨ Ruparani))
    🤖 AI & Machine Learning
      Deep Learning
      NLP & LLMs
      Generative AI / GANs / CycleGAN
      Computer Vision
    ⚛️ Mathematical Physics
      Quantum Random Circuits
      Kerr–Newman & QNMs
      Stratified Plasma Statistics
      Scientific AI Benchmarks
    📖 Author & Storyteller
      The Epitome of Slow Living
      Echoes of Her Intact Heart
      The Algorithm of Awareness
    🧘‍♀️ Philosophy & Consciousness
      Mindful Technology
      Ancient Wisdom
      Open Source & Mentorship
\`\`\`

---

## 🎨 My Published Universe

- **📖 The Epitome of Slow Living** — A meditative journey through mindfulness and authenticity. ([Amazon Author](https://amazon.com/author/ruparani))
- **💝 Echoes of Her Intact Heart** — A daughter's love letter to her mother's unbreakable spirit. ([Amazon Author](https://amazon.com/author/ruparani))
- **🌌 Upcoming — The Algorithm of Awareness: Where AI Meets Ancient Wisdom**

> **"Code teaches machines to think. Writing teaches humans to feel. Together, they weave the fabric of consciousness."**

---

## ⚛️ Computational Mathematical Physics & Scientific AI Benchmark Portfolio

> **Research Focus:** Computational Mathematical Physics, Quantum Information, Black-Hole Perturbation Theory, and Scientific AI Benchmark Engineering.

### Four-Level Scientific Progression
1. **Physical Theory & Assumptions** — Boundary conditions, symmetries, and hidden ensemble assumptions.
2. **Mathematical Formulation** — Analytical derivations, recurrences, Hamiltonians, and cost structures.
3. **Numerical & Symbolic Methods** — SymPy, continued fractions, RK4 integration, Sinkhorn scaling, spectral eigenvalues, and vector fitting.
4. **Verification, Failure Analysis & Reproducibility** — Passivity constraints, identifiability, oracle-vs-verifier consistency, and weak-model probing.

### 8-Stage Paper-to-Benchmark Pipeline
\`Paper Screening\` → \`Scientific Analysis\` → \`Problem Construction\` → \`Mathematical Validation\` → \`Oracle Development\` → \`Verifier Development\` → \`Model Evaluation\` → \`Difficulty Improvement\`

### Project Catalogue (10 Projects)

| # | Project | Domain | Status | Notes / Priority |
|---|---------|--------|--------|------------------|
| 1 | Haar-Random Quantum Measurement Moments | Quantum Info | Developed | \`answer(n: int) -> float\`, n = 3, 4, 5 |
| 2 | Heisenberg-Gate Random Circuit Third Moments | Quantum Circuits | Under Development | High Potential |
| 3 | Kerr–Newman Scalar-Coupled Particle Dynamics | General Relativity | Research-Inspired Draft | High Potential |
| 4 | Tidal-Charge Black-Hole Quasinormal Modes | BH Perturbation Theory | Difficulty Experiments | Leaver CF, \`M ∈ [10⁻⁶, 10⁶]\`, \`Υ ∈ [-3, 0.95]\` |
| 5 | Finite-Resolution Statistical Temperature in Stratified Magnetised Plasma | Plasma Physics | Benchmark Development | Strong Provenance (Sinkhorn; see correction note) |
| 6 | Detector-Network ppE Fisher Inference | Gravitational Waves | Experimental | Deprioritized |
| 7 | DFIG Subsynchronous Resonance Eigenvalue Analysis | Electrical Eng. | Successful Benchmark | Pass@1 after 94 attempts |
| 8 | Multi-Corner Static Timing Analysis | Electrical Eng. | Model-Dependent Eval | Process corners |
| 9 | S-Parameter Vector Fitting (\`channel_112g.s4p\`) | Signal Processing | Developed | scikit-rf 0.83.1 |
| 10 | Synchronous-Generator Inverse Identification | Power Systems | Verification Challenges | Passivity ≈ 2.003 vs max 1.000001 |

### Key Research & Provenance Notes
- **Tidal-Charge QNMs:** A weaker model solved the task in ~13 turns using Leaver's continued fractions and four-term recurrences — confirming that *"a problem requiring advanced mathematics is not automatically a difficult LLM benchmark."*
- **Plasma Provenance Correction:** Hosking, Wasserman & Cowley (2025) in *Journal of Plasma Physics* is actually *"Metastability of Stratified Magnetohydrostatic Equilibria and Their Relaxation"*, distinct from the density-inversion/Sinkhorn formulation. Exact source citation pending confirmation.
- **Generator Inverse Identification:** Passivity violation ≈ \`2.003\` vs maximum allowed \`1.000001\`, plus feature-frequency and peak-response errors.

### Qualitative Research Maturity & Status Ledger
- Cross-disciplinary problem formulation: **Strong** | Scientific benchmark engineering: **Strong** | Failure analysis: **Strong**
- Mathematical & physical modelling: **Substantial** | Numerical methods: **Substantial**
- Publication-ready derivations: **Needs project-by-project assessment**
- Independent theoretical novelty / peer-reviewed publications / experimental validation: **Not yet established**

### Related Literature (References Only — No Claims of Authorship)
- *Fast Pseudorandom Quantum State Generators via Inflationary Quantum Gates* (2024)
- *Estimating the Randomness of Quantum Circuit Ensembles up to 50 Qubits* (2022)
- *Kerr–Newman Scalar Clouds* (2014)
- *Exact Solutions of the Klein–Gordon Equation in the Kerr–Newman Background and Hawking Radiation* (2014)
- *Analytic Study of Superradiant Stability of Kerr–Newman Black Holes* (2021)
- *Constraining Extra Dimensions Using Observations of Black-Hole Quasinormal Modes* (2022)
- *Quasinormal Frequencies of Black Hole in the Braneworld* (2016)
- *Bounds on Tidal Charges from Gravitational-Wave Ringdown Observations* (2024)
- *Testing General Relativity Using Low-Frequency, Space-Based Gravitational-Wave Detectors*

---

## 🕸️ Live Research & Paper Architecture Graph

[![Live Knowledge Graph](https://img.shields.io/badge/Interactive-Movable_Knowledge_Graph-FF6B9D?style=for-the-badge&logo=graphql&logoColor=white)](https://ruparani777.github.io/)

\`\`\`mermaid
flowchart LR
  subgraph Projects["Research Projects (10)"]
    P1["Haar-Random Moments"]
    P2["Heisenberg 3rd Moments"]
    P3["Kerr-Newman Scalar Dynamics"]
    P4["Tidal-Charge QNMs"]
    P5["Stratified Plasma Stat Temp"]
    P6["ppE Fisher Inference"]
    P7["DFIG-SSR Eigenvalues"]
    P8["Vector Fitting S-Params"]
    P9["Generator Inverse ID"]
    P10["Multi-Corner STA"]
  end

  subgraph Papers["Related Literature"]
    L1["Fast Pseudorandom State Gen (2024)"]
    L2["Randomness up to 50 Qubits (2022)"]
    L3["Kerr-Newman Scalar Clouds (2014)"]
    L4["Superradiant Stability KN (2021)"]
    L5["Constraining Extra Dim QNMs (2022)"]
    L6["Tidal Charges Ringdown (2024)"]
    L7["Testing GR Space-Based GW"]
    L8["Hosking-Wasserman-Cowley 2025 (To Confirm / Distinct)"]
  end

  subgraph Methods["Core Architecture Pillars"]
    M1["Continued Fractions / Leaver"]
    M2["Sinkhorn Optimal Transport"]
    M3["Hamiltonian & Symplectic ODEs"]
    M4["Fisher Info Matrix"]
    M5["Passivity & Identifiability"]
    M6["Oracle vs Verifier Mutation Testing"]
  end

  P1 --> L1 & L2 & M6
  P2 --> L1 & L2 & M6
  P3 --> L3 & L4 & M3 & M6
  P4 --> L5 & L6 & M1 & M6
  P5 --> L8 & M2 & M6
  P6 --> L7 & M4
  P7 --> M5 & M6
  P8 --> M5
  P9 --> M5 & M6
  P10 --> M6
\`\`\`

---

## 💻 Technical Arsenal — Tools of Creation

- **Languages:** Python, C, C++, JavaScript, SQL
- **AI/ML Frameworks:** PyTorch, TensorFlow, Keras, Hugging Face, scikit-learn, OpenCV
- **Scientific & Data Stack:** NumPy, SciPy, SymPy, mpmath, scikit-rf 0.83.1, Pandas, Matplotlib, Jupyter
- **Dev Ecosystem:** Git, GitHub, VS Code, Linux, Docker, Colab

## 🎨 The Four Pillars
- **Conscious Computing** • **Narrative-Driven Development** • **Ethical Innovation** • **Cosmic Perspective**

## 🚀 Currently Brewing in My Lab
- 🎨 **Generative Art with GANs** — Visual poetry through adversarial networks
- 🔮 **CycleGAN Experiments** — Unpaired image translation
- 🗣️ **NLP for Creative Writing** — Fine-tuning LLMs to write like philosophers
- 🧠 **Custom Neural Architectures** & 🌐 **Open Source Contributions**
- 📖 **Third Book:** *The Algorithm of Awareness: Where AI Meets Ancient Wisdom*
- 🌌 **AI × Philosophy Blog** — Weekly essays on consciousness and computation

---

## 📊 GitHub Cosmos — Analytics & Insights

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Ruparani777&show_icons=true&theme=material-palenight&hide_border=true&bg_color=1a1b27&title_color=FF6B9D&icon_color=FFB6C1&text_color=FFC0CB&rank_icon=github" height="170" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ruparani777&layout=compact&theme=material-palenight&hide_border=true&bg_color=1a1b27&title_color=FF6B9D&text_color=FFC0CB" height="170" />
<br/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Ruparani777&theme=material-palenight&hide_border=true&background=1a1b27&ring=FF6B9D&fire=FFB6C1&currStreakLabel=FFC0CB" />
<br/>
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Ruparani777&theme=tokyo-night&hide_border=true&bg_color=1a1b27&color=FF6B9D&line=FFB6C1&point=FFC0CB" />

</div>

---

<div align="center">

![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical&quote=The%20question%20is%20not%20whether%20machines%20think%2C%20but%20whether%20humans%20do.&author=B.F.%20Skinner)

### 🌸 *Crafted with coffee, consciousness, and cosmic love* 🌸

*"Between the zeros and ones, I found infinity"*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=24,12,6&height=120&section=footer&text=Thank%20You%20for%20Visiting%20My%20Universe&fontSize=28&fontColor=fff&animation=twinkling&fontAlignY=70" width="100%"/>

</div>
`;

    document.getElementById('raw-markdown-content').textContent = RAW_README_TEXT;

    function copyManifesto() {
      const code = `class RuparaniThupakula:\n    def __init__(self):\n        self.identity = {"role": "AI/ML Engineer & Scientific Benchmark Researcher", "soul": "Author & Philosopher", "location": "India", "status": "Forever Learning"}\n        self.fuel = ["Espresso", "Books", "Stargazing", "Creativity"]`;
      const ta = document.createElement('textarea');
      ta.value = code;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); showToast('Copied Python manifesto'); } catch (e) {}
      document.body.removeChild(ta);
    }

    // Animated Typing Tagline
    const TYPING_LINES = [
      'Coffee + Code + Consciousness',
      'AI Engineer | Author | Dreamer',
      'ML | NLP | Generative AI',
      'Computational Mathematical Physics',
      'Where Logic Meets Literature'
    ];
    let typingIdx = 0, charIdx = 0, isDeleting = false;
    function tickTyping() {
      const el = document.getElementById('typing-text');
      if (!el) return;
      const line = TYPING_LINES[typingIdx];
      el.textContent = isDeleting ? line.slice(0, charIdx--) : line.slice(0, charIdx++);
      let delay = isDeleting ? 35 : 70;
      if (!isDeleting && charIdx > line.length) {
        delay = 1400;
        isDeleting = true;
      } else if (isDeleting && charIdx < 0) {
        isDeleting = false;
        typingIdx = (typingIdx + 1) % TYPING_LINES.length;
        charIdx = 0;
        delay = 350;
      }
      setTimeout(tickTyping, delay);
    }
    tickTyping();

    // Animated Coffee Ritual Code Snippet
    const COFFEE_LINES = [
      'self.train_neural_networks()',
      'self.read_research_papers()',
      'self.write_poetry_in_prose()',
      'self.contemplate_existence()',
      'self.build_scientific_benchmarks()'
    ];
    let coffeeIdx = 0;
    function cycleCoffeeLine() {
      const el = document.getElementById('coffee-code-line');
      if (!el) return;
      coffeeIdx = (coffeeIdx + 1) % COFFEE_LINES.length;
      el.textContent = COFFEE_LINES[coffeeIdx];
    }
    setInterval(cycleCoffeeLine, 2600);

    // ---------- 6. VIEW MODE TOGGLE, COPY, DOWNLOAD & TOAST ----------
    function setViewMode(mode) {
      const interactiveView = document.getElementById('interactive-view');
      const rawView = document.getElementById('raw-view');
      const headerNav = document.getElementById('header-nav');
      const btnInt = document.getElementById('btn-mode-interactive');
      const btnRaw = document.getElementById('btn-mode-raw');

      if (mode === 'raw') {
        interactiveView.classList.add('hidden');
        rawView.classList.remove('hidden');
        if (headerNav) headerNav.classList.add('opacity-0', 'pointer-events-none');
        btnRaw.className = 'rounded-lg bg-sky-500/20 px-3 py-1.5 font-medium text-sky-200 transition';
        btnInt.className = 'rounded-lg px-3 py-1.5 font-medium text-slate-400 hover:text-slate-200 transition';
      } else {
        rawView.classList.add('hidden');
        interactiveView.classList.remove('hidden');
        if (headerNav) headerNav.classList.remove('opacity-0', 'pointer-events-none');
        btnInt.className = 'rounded-lg bg-sky-500/20 px-3 py-1.5 font-medium text-sky-200 transition';
        btnRaw.className = 'rounded-lg px-3 py-1.5 font-medium text-slate-400 hover:text-slate-200 transition';
        resizeCanvas();
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function showToast(message) {
      const toast = document.getElementById('toast');
      if (!toast) return;
      toast.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-4');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-4');
      }, 2400);
    }

    function copyReadme() {
      const ta = document.createElement('textarea');
      ta.value = RAW_README_TEXT;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast('Copied README.md to clipboard');
      } catch (e) {
        showToast('Copy failed — please select manually');
      }
      document.body.removeChild(ta);
    }

    function downloadReadme() {
      const blob = new Blob([RAW_README_TEXT], { type: 'text/markdown;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'README.md';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Downloaded README.md');
    }

    // ---------- 7. READING PROGRESS & SCROLL REVEAL ----------
    window.addEventListener('scroll', () => {
      const bar = document.getElementById('reading-progress');
      if (!bar) return;
      const docHeight = document.documentElement.scrollHeight - window.innerHeight;
      const pct = docHeight > 0 ? Math.min(100, (window.scrollY / docHeight) * 100) : 0;
      bar.style.width = `${pct}%`;
    });

    const revealObserver = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          revealObserver.unobserve(entry.target);
        }
      });
    }, { threshold: 0.08 });

    document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

    // ---------- 8. HYBRID PHYSICS CANVAS ----------
    const canvas = document.getElementById('physics-canvas');
    const ctx = canvas ? canvas.getContext('2d') : null;
    let width = 0, height = 0, t = 0;
    let activeLayer = 'all';
    let isPaused = false;
    const pointer = { x: 0, y: 0 };

    const PLASMA_NODES = Array.from({ length: 12 }, (_, i) => ({
      bx: 0.1 + ((i * 0.17) % 0.8),
      by: 0.18 + ((i * 0.23) % 0.68),
      phase: i * 1.1
    }));

    const SYMBOLS = [
      { text: '⟨p³⟩', x: 0.14, y: 0.22, color: 'rgba(167, 139, 250, 0.35)' },
      { text: 'Rμν - ½Rgμν', x: 0.72, y: 0.24, color: 'rgba(251, 191, 36, 0.32)' },
      { text: 'ψ(x, t)', x: 0.22, y: 0.78, color: 'rgba(56, 189, 248, 0.35)' },
      { text: 'Υ ∈ [-3, 0.95]', x: 0.68, y: 0.76, color: 'rgba(52, 211, 153, 0.32)' },
      { text: 'Pass@1', x: 0.56, y: 0.18, color: 'rgba(255, 107, 157, 0.36)' },
      { text: 'Sinkhorn(K)', x: 0.84, y: 0.54, color: 'rgba(52, 211, 153, 0.30)' }
    ];

    function resizeCanvas() {
      if (!canvas) return;
      const rect = canvas.parentElement.getBoundingClientRect();
      width = canvas.width = Math.max(1, Math.floor(rect.width));
      height = canvas.height = Math.max(1, Math.floor(rect.height));
    }

    window.addEventListener('resize', resizeCanvas);
    window.addEventListener('mousemove', e => {
      pointer.x = (e.clientX / window.innerWidth - 0.5) * 24;
      pointer.y = (e.clientY / window.innerHeight - 0.5) * 24;
    });

    document.querySelectorAll('.layer-pill').forEach(pill => {
      pill.addEventListener('click', () => {
        activeLayer = pill.dataset.layer;
        document.querySelectorAll('.layer-pill').forEach(p => {
          p.className = 'layer-pill rounded-xl px-2.5 py-1.5 font-medium text-slate-400 hover:text-sky-200 transition';
        });
        pill.className = 'layer-pill rounded-xl bg-sky-500/25 px-2.5 py-1.5 font-medium text-sky-200 transition';
      });
    });

    const toggleAnimBtn = document.getElementById('btn-toggle-anim');
    if (toggleAnimBtn) {
      toggleAnimBtn.addEventListener('click', () => {
        isPaused = !isPaused;
        toggleAnimBtn.textContent = isPaused ? 'Resume' : 'Pause';
      });
    }

    function drawFrame() {
      if (!ctx || width === 0 || height === 0) {
        requestAnimationFrame(drawFrame);
        return;
      }
      ctx.clearRect(0, 0, width, height);
      const cx = width * 0.68 + pointer.x * 0.5;
      const cy = height * 0.46 + pointer.y * 0.5;

      // 1. Relativity: Spacetime Grid & Kerr–Newman Black Hole
      if (activeLayer === 'all' || activeLayer === 'relativity') {
        // Subtle spacetime grid warped toward black hole
        ctx.save();
        ctx.strokeStyle = 'rgba(56, 189, 248, 0.08)';
        ctx.lineWidth = 1;
        const gridStep = 48;
        for (let gx = -gridStep; gx <= width + gridStep; gx += gridStep) {
          ctx.beginPath();
          for (let gy = 0; gy <= height; gy += 24) {
            const dx = gx - cx;
            const dy = gy - cy;
            const dist = Math.hypot(dx, dy) + 60;
            const pull = (3200 / (dist * dist)) * 18;
            const wx = gx - dx * pull;
            const wy = gy - dy * pull;
            if (gy === 0) ctx.moveTo(wx, wy);
            else ctx.lineTo(wx, wy);
          }
          ctx.stroke();
        }
        ctx.restore();

        // Bent gravitational-lensing photon arcs
        const bhRadius = Math.min(width, height) * 0.125;
        ctx.save();
        ctx.translate(cx, cy);
        ctx.rotate(-0.26 + Math.sin(t * 0.12) * 0.03);

        // Doppler-tinted accretion glow
        const accGrad = ctx.createLinearGradient(-bhRadius * 2.5, 0, bhRadius * 2.5, 0);
        accGrad.addColorStop(0, 'rgba(56, 189, 248, 0.0)');
        accGrad.addColorStop(0.25, 'rgba(56, 189, 248, 0.65)');
        accGrad.addColorStop(0.5, 'rgba(251, 191, 36, 0.78)');
        accGrad.addColorStop(0.75, 'rgba(249, 115, 22, 0.52)');
        accGrad.addColorStop(1, 'rgba(251, 191, 36, 0.0)');

        ctx.strokeStyle = accGrad;
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.ellipse(0, 0, bhRadius * 2.35, bhRadius * 0.58, 0, 0, Math.PI * 2);
        ctx.stroke();

        ctx.strokeStyle = 'rgba(251, 191, 36, 0.28)';
        ctx.lineWidth = 1.6;
        ctx.beginPath();
        ctx.ellipse(0, 0, bhRadius * 1.48, bhRadius * 1.18, 0, Math.PI * 1.08, Math.PI * 1.92);
        ctx.stroke();
        ctx.beginPath();
        ctx.ellipse(0, 0, bhRadius * 1.38, bhRadius * 1.05, 0, Math.PI * 0.12, Math.PI * 0.88);
        ctx.stroke();

        // Black-hole shadow core
        const shadowGrad = ctx.createRadialGradient(0, 0, bhRadius * 0.5, 0, 0, bhRadius * 1.35);
        shadowGrad.addColorStop(0, '#02040a');
        shadowGrad.addColorStop(0.7, '#03060f');
        shadowGrad.addColorStop(1, 'rgba(56, 189, 248, 0)');
        ctx.fillStyle = shadowGrad;
        ctx.beginPath();
        ctx.arc(0, 0, bhRadius * 1.35, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#020409';
        ctx.beginPath();
        ctx.arc(0, 0, bhRadius * 0.88, 0, Math.PI * 2);
        ctx.fill();
        ctx.strokeStyle = 'rgba(251, 191, 36, 0.45)';
        ctx.lineWidth = 1.2;
        ctx.stroke();
        ctx.restore();
      }

      // 2. Plasma & Gravitational-Wave Strain Ripples
      if (activeLayer === 'all' || activeLayer === 'plasma') {
        for (let r = 0; r < 3; r++) {
          const rad = ((t * 38 + r * 115) % 345) + 45;
          const alpha = Math.max(0, (1 - rad / 390) * 0.16);
          ctx.strokeStyle = `rgba(52, 211, 153, ${alpha})`;
          ctx.lineWidth = 1.2;
          ctx.beginPath();
          ctx.arc(cx, cy, rad, 0, Math.PI * 2);
          ctx.stroke();
        }

        // Optimal-transport plasma filaments connecting node pairs
        ctx.save();
        ctx.lineWidth = 1;
        for (let i = 0; i < PLASMA_NODES.length - 1; i += 2) {
          const a = PLASMA_NODES[i];
          const b = PLASMA_NODES[i + 1];
          const ax = a.bx * width + Math.sin(t * 0.6 + a.phase) * 14 + pointer.x * 0.4;
          const ay = a.by * height + Math.cos(t * 0.5 + a.phase) * 14 + pointer.y * 0.4;
          const bx = b.bx * width + Math.sin(t * 0.5 + b.phase) * 14 + pointer.x * 0.4;
          const by = b.by * height + Math.cos(t * 0.6 + b.phase) * 14 + pointer.y * 0.4;
          const mx = (ax + bx) / 2;
          const my = (ay + by) / 2 - 22;

          ctx.strokeStyle = 'rgba(52, 211, 153, 0.22)';
          ctx.beginPath();
          ctx.moveTo(ax, ay);
          ctx.quadraticCurveTo(mx, my, bx, by);
          ctx.stroke();

          ctx.fillStyle = 'rgba(52, 211, 153, 0.72)';
          ctx.beginPath();
          ctx.arc(ax, ay, 2.2, 0, Math.PI * 2);
          ctx.arc(bx, by, 2.2, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.restore();
      }

      // 3. Quantum Probability Wave Interference Curves ψ(x,t)
      if (activeLayer === 'all' || activeLayer === 'quantum') {
        const waves = [
          { amp: 28, freq: 0.011, speed: 1.1, color: 'rgba(167, 139, 250, 0.36)', yOff: 0.66 },
          { amp: 18, freq: 0.017, speed: -1.4, color: 'rgba(56, 189, 248, 0.28)', yOff: 0.72 },
          { amp: 14, freq: 0.023, speed: 0.85, color: 'rgba(196, 181, 253, 0.18)', yOff: 0.69 }
        ];
        waves.forEach(w => {
          ctx.strokeStyle = w.color;
          ctx.lineWidth = 1.6;
          ctx.beginPath();
          for (let x = 0; x <= width; x += 6) {
            const env = Math.sin((x / width) * Math.PI);
            const y = height * w.yOff + Math.sin(x * w.freq + t * w.speed) * w.amp * env;
            if (x === 0) ctx.moveTo(x, y);
            else ctx.lineTo(x, y);
          }
          ctx.stroke();
        });
      }

      // 4. Soft Drifting Mathematical Symbols
      ctx.save();
      ctx.font = '500 12px "JetBrains Mono", monospace';
      SYMBOLS.forEach((s, idx) => {
        const sx = s.x * width + Math.sin(t * 0.25 + idx) * 14 + pointer.x * 0.25;
        const sy = s.y * height + Math.cos(t * 0.3 + idx * 1.4) * 12 + pointer.y * 0.25;
        ctx.fillStyle = s.color;
        ctx.fillText(s.text, sx, sy);
      });
      ctx.restore();

      if (!isPaused) t += 0.018;
      requestAnimationFrame(drawFrame);
    }

    window.addEventListener('load', () => {
      renderProjects('all');
      resizeCanvas();
      drawFrame();
      initKnowledgeGraph();
    });

    // ---------- 6. INTERACTIVE MOVABLE FORCE-DIRECTED KNOWLEDGE GRAPH ----------
    const KG_NODES_DATA = [
      // 10 Research Projects
      { id: 'P1', label: 'Haar-Random Moments', type: 'project', cats: ['quantum', 'ai'], color: '#a78bfa', desc: 'Measurement probability moments for finite-dimensional Hilbert spaces (n=3,4,5).', status: 'Developed', methods: 'Hilbert-space averaging, Python' },
      { id: 'P2', label: 'Heisenberg 3rd Moments', type: 'project', cats: ['quantum', 'ai'], color: '#a78bfa', desc: 'Third central moment ⟨p³⟩ in deep random Heisenberg-gate circuits.', status: 'Under Development (High Potential)', methods: 'Exchange symmetry, moment expansion' },
      { id: 'P3', label: 'Kerr-Newman Scalar Dynamics', type: 'project', cats: ['relativity', 'ai'], color: '#fbbf24', desc: 'Variable-mass particles with charge-sourced scalar field, lensing, and timing.', status: 'Research-Inspired Draft (High Potential)', methods: 'Hamiltonian ODEs, multipole expansion' },
      { id: 'P4', label: 'Tidal-Charge QNMs', type: 'project', cats: ['relativity', 'ai'], color: '#fbbf24', desc: 'QNM spectra & greybody factors over M∈[10⁻⁶,10⁶], Υ∈[-3,0.95].', status: 'Difficulty Experiments', methods: 'Leaver continued fractions, SymPy, RK4' },
      { id: 'P5', label: 'Stratified Plasma Stat Temp', type: 'project', cats: ['plasma', 'ai'], color: '#34d399', desc: 'Finite-resolution statistical temperature via density inversion & Sinkhorn scaling.', status: 'Benchmark Development (Strong Provenance)', methods: 'Sinkhorn scaling, energy matching' },
      { id: 'P6', label: 'ppE Fisher Inference', type: 'project', cats: ['plasma', 'relativity'], color: '#34d399', desc: 'Parametrized post-Einsteinian beyond-GR waveform sensitivity.', status: 'Experimental (Deprioritized)', methods: 'Fisher information matrix' },
      { id: 'P7', label: 'DFIG-SSR Eigenvalues', type: 'project', cats: ['engineering', 'ai'], color: '#38bdf8', desc: 'Doubly-fed induction generator subsynchronous resonance stability.', status: 'Successful Benchmark (Pass@1 / 94)', methods: 'Linearized state-space eigenvalues' },
      { id: 'P8', label: 'Vector Fitting S-Params', type: 'project', cats: ['engineering'], color: '#38bdf8', desc: 'Rational approximation of channel_112g.s4p with scikit-rf 0.83.1.', status: 'Developed', methods: 'Vector fitting, Touchstone .s4p' },
      { id: 'P9', label: 'Generator Inverse ID', type: 'project', cats: ['engineering', 'ai'], color: '#38bdf8', desc: 'Transient reactance & time constant estimation. Passivity ≈ 2.003 vs 1.000001.', status: 'Verification Challenges', methods: 'Inverse optimization, passivity checks' },
      { id: 'P10', label: 'Multi-Corner STA', type: 'project', cats: ['engineering', 'ai'], color: '#38bdf8', desc: 'Static timing analysis across process corners and model comparisons.', status: 'Model-Dependent Eval', methods: 'Corner constraint verification' },

      // 8 Related Literature Papers
      { id: 'L1', label: 'Fast Pseudorandom State Gen (2024)', type: 'paper', cats: ['quantum'], color: '#FF6B9D', desc: 'Related literature reference for random circuit state generation.', status: 'Related Literature (Ref Only)', methods: 'Quantum randomness' },
      { id: 'L2', label: 'Randomness up to 50 Qubits (2022)', type: 'paper', cats: ['quantum'], color: '#FF6B9D', desc: 'Related literature reference for estimating circuit ensemble randomness.', status: 'Related Literature (Ref Only)', methods: 'Circuit ensembles' },
      { id: 'L3', label: 'Kerr-Newman Scalar Clouds (2014)', type: 'paper', cats: ['relativity'], color: '#FF6B9D', desc: 'Related literature reference for scalar fields on Kerr-Newman spacetimes.', status: 'Related Literature (Ref Only)', methods: 'Relativistic scalar fields' },
      { id: 'L4', label: 'Superradiant Stability KN (2021)', type: 'paper', cats: ['relativity'], color: '#FF6B9D', desc: 'Related literature on analytic superradiant stability of Kerr-Newman BHs.', status: 'Related Literature (Ref Only)', methods: 'Analytic stability' },
      { id: 'L5', label: 'Constraining Extra Dim QNMs (2022)', type: 'paper', cats: ['relativity'], color: '#FF6B9D', desc: 'Related literature on braneworld/extra-dimension QNM constraints.', status: 'Related Literature (Ref Only)', methods: 'QNM spectroscopy' },
      { id: 'L6', label: 'Tidal Charges Ringdown (2024)', type: 'paper', cats: ['relativity'], color: '#FF6B9D', desc: 'Related literature bounding tidal charges from GW ringdown observations.', status: 'Related Literature (Ref Only)', methods: 'Ringdown inference' },
      { id: 'L7', label: 'Testing GR Space-Based GW', type: 'paper', cats: ['plasma', 'relativity'], color: '#FF6B9D', desc: 'Related literature for low-frequency space-based GW tests of GR.', status: 'Related Literature (Ref Only)', methods: 'ppE waveforms' },
      { id: 'L8', label: 'Hosking-Wasserman-Cowley 2025*', type: 'paper', cats: ['plasma'], color: '#fb7185', desc: 'PROVENANCE NOTE (To Confirm / Distinct Formulation): Published JPP 2025 paper is "Metastability of Stratified Magnetohydrostatic Equilibria and Their Relaxation", distinct from the density-inversion/Sinkhorn formulation.', status: 'To Confirm / Distinct Formulation', methods: 'Provenance audit' },

      // 6 Shared Core Methods / Architecture Pillars
      { id: 'M1', label: 'Continued Fractions / Leaver', type: 'method', cats: ['relativity'], color: '#fbbf24', desc: 'Four-term recurrence relations and continued-fraction spectral root-finding.', status: 'Core Method Pillar', methods: 'SymPy, Leaver CF' },
      { id: 'M2', label: 'Sinkhorn Optimal Transport', type: 'method', cats: ['plasma'], color: '#34d399', desc: 'Cost-matrix construction and Sinkhorn scaling coupled to energy matching.', status: 'Core Method Pillar', methods: 'Optimal transport' },
      { id: 'M3', label: 'Hamiltonian & Symplectic ODEs', type: 'method', cats: ['relativity'], color: '#fbbf24', desc: 'Variable-mass particle dynamics, trajectories, and timing derivatives.', status: 'Core Method Pillar', methods: 'Symplectic/RK4 ODEs' },
      { id: 'M4', label: 'Fisher Info Matrix', type: 'method', cats: ['plasma', 'relativity'], color: '#34d399', desc: 'Parameter covariance, correlations, and detector-network sensitivity.', status: 'Core Method Pillar', methods: 'Statistical inference' },
      { id: 'M5', label: 'Passivity & Identifiability', type: 'method', cats: ['engineering'], color: '#38bdf8', desc: 'Physical consistency invariants (e.g., passivity limit 1.000001 vs 2.003).', status: 'Core Method Pillar', methods: 'Invariant verification' },
      { id: 'M6', label: 'Oracle vs Verifier Mutation Testing', type: 'method', cats: ['ai', 'quantum', 'relativity', 'plasma', 'engineering'], color: '#c084fc', desc: 'Deterministic grading, hidden test cases, and weak-model shortcut probing.', status: 'Core Benchmark Pillar', methods: 'Pass@1, Mutation testing' }
    ];

    const KG_EDGES_DATA = [
      { source: 'P1', target: 'L1', label: 'ref' }, { source: 'P1', target: 'L2', label: 'ref' }, { source: 'P1', target: 'M6', label: 'verifies' },
      { source: 'P2', target: 'L1', label: 'ref' }, { source: 'P2', target: 'L2', label: 'ref' }, { source: 'P2', target: 'M6', label: 'verifies' },
      { source: 'P3', target: 'L3', label: 'ref' }, { source: 'P3', target: 'L4', label: 'ref' }, { source: 'P3', target: 'M3', label: 'uses' }, { source: 'P3', target: 'M6', label: 'verifies' },
      { source: 'P4', target: 'L5', label: 'ref' }, { source: 'P4', target: 'L6', label: 'ref' }, { source: 'P4', target: 'M1', label: 'uses' }, { source: 'P4', target: 'M6', label: 'verifies' },
      { source: 'P5', target: 'L8', label: 'to confirm' }, { source: 'P5', target: 'M2', label: 'uses' }, { source: 'P5', target: 'M6', label: 'verifies' },
      { source: 'P6', target: 'L7', label: 'ref' }, { source: 'P6', target: 'M4', label: 'uses' },
      { source: 'P7', target: 'M5', label: 'checks' }, { source: 'P7', target: 'M6', label: 'verifies' },
      { source: 'P8', target: 'M5', label: 'checks' },
      { source: 'P9', target: 'M5', label: 'violates' }, { source: 'P9', target: 'M6', label: 'verifies' },
      { source: 'P10', target: 'M6', label: 'verifies' }
    ];

    let kgCanvas, kgCtx, kgWidth = 800, kgHeight = 540;
    let kgNodes = [], kgEdges = [];
    let kgRunning = true, kgShowLabels = true, kgFilter = 'all';
    let kgZoom = 1, kgPanX = 0, kgPanY = 0;
    let kgHovered = null, kgDragging = null, kgDragMoved = false;
    let kgAnimT = 0;

    function initKnowledgeGraph() {
      kgCanvas = document.getElementById('kg-canvas');
      if (!kgCanvas) return;
      kgCtx = kgCanvas.getContext('2d');

      // Deep-clone nodes and initialize positions in a balanced ring layout
      kgNodes = KG_NODES_DATA.map((n, i) => {
        const angle = (i / KG_NODES_DATA.length) * Math.PI * 2;
        const radius = n.type === 'method' ? 110 : n.type === 'project' ? 210 : 290;
        return {
          ...n,
          x: Math.cos(angle) * radius,
          y: Math.sin(angle) * radius,
          vx: 0,
          vy: 0
        };
      });
      kgEdges = KG_EDGES_DATA.map(e => ({ ...e }));

      const resizeKg = () => {
        const rect = kgCanvas.parentElement.getBoundingClientRect();
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        kgWidth = rect.width || 800;
        kgHeight = rect.height || 540;
        kgCanvas.width = kgWidth * dpr;
        kgCanvas.height = kgHeight * dpr;
        kgCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
      };
      resizeKg();
      window.addEventListener('resize', resizeKg);

      const getWorldPos = (clientX, clientY) => {
        const rect = kgCanvas.getBoundingClientRect();
        const sx = clientX - rect.left;
        const sy = clientY - rect.top;
        return {
          x: (sx - kgWidth / 2 - kgPanX) / kgZoom,
          y: (sy - kgHeight / 2 - kgPanY) / kgZoom,
          sx, sy
        };
      };

      const findNodeAt = (wx, wy) => {
        for (let i = kgNodes.length - 1; i >= 0; i--) {
          const n = kgNodes[i];
          if (kgFilter !== 'all' && !n.cats.includes(kgFilter)) continue;
          const r = n.type === 'method' ? 17 : n.type === 'project' ? 16 : 14;
          if (Math.hypot(n.x - wx, n.y - wy) <= r + 4) return n;
        }
        return null;
      };

      kgCanvas.addEventListener('pointerdown', e => {
        const { x, y } = getWorldPos(e.clientX, e.clientY);
        const hit = findNodeAt(x, y);
        if (hit) {
          kgDragging = hit;
          kgDragMoved = false;
          kgCanvas.setPointerCapture(e.pointerId);
        }
      });

      kgCanvas.addEventListener('pointermove', e => {
        const { x, y, sx, sy } = getWorldPos(e.clientX, e.clientY);
        const tooltip = document.getElementById('kg-tooltip');

        if (kgDragging) {
          kgDragging.x = x;
          kgDragging.y = y;
          kgDragging.vx = 0;
          kgDragging.vy = 0;
          kgDragMoved = true;
          tooltip.classList.add('hidden');
          return;
        }

        const hit = findNodeAt(x, y);
        kgHovered = hit;
        if (hit) {
          tooltip.textContent = `${hit.label} — ${hit.status}`;
          tooltip.style.left = `${Math.min(sx + 14, kgWidth - 220)}px`;
          tooltip.style.top = `${Math.max(sy - 32, 8)}px`;
          tooltip.classList.remove('hidden');
          kgCanvas.style.cursor = 'pointer';
        } else {
          tooltip.classList.add('hidden');
          kgCanvas.style.cursor = 'grab';
        }
      });

      kgCanvas.addEventListener('pointerup', e => {
        if (kgDragging) {
          if (!kgDragMoved) openKgNodeDrawer(kgDragging);
          kgDragging = null;
          try { kgCanvas.releasePointerCapture(e.pointerId); } catch (_) {}
        }
      });

      document.querySelectorAll('.kg-filter-pill').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('.kg-filter-pill').forEach(b => {
            b.className = 'kg-filter-pill rounded-full border border-slate-700 bg-slate-900/70 px-3 py-1 font-mono text-[11px] font-medium text-slate-400 hover:border-sky-400/40 hover:text-sky-200 transition';
          });
          btn.className = 'kg-filter-pill rounded-full border border-[#FF6B9D]/50 bg-[#FF6B9D]/20 px-3 py-1 font-mono text-[11px] font-medium text-[#FFB6C1] transition';
          kgFilter = btn.dataset.kgFilter;
        });
      });

      requestAnimationFrame(stepKnowledgeGraph);
    }

    function resetKgLayout() {
      kgNodes.forEach((n, i) => {
        const angle = (i / kgNodes.length) * Math.PI * 2;
        const radius = n.type === 'method' ? 110 : n.type === 'project' ? 210 : 290;
        n.x = Math.cos(angle) * radius;
        n.y = Math.sin(angle) * radius;
        n.vx = 0;
        n.vy = 0;
      });
      fitKgView();
    }

    function toggleKgMotion() {
      kgRunning = !kgRunning;
      document.getElementById('kg-btn-motion').textContent = kgRunning ? 'Pause Motion' : 'Play Motion';
    }

    function toggleKgLabels() {
      kgShowLabels = !kgShowLabels;
      document.getElementById('kg-btn-labels').textContent = kgShowLabels ? 'Edge Labels: On' : 'Edge Labels: Off';
    }

    function zoomKg(delta) {
      kgZoom = Math.max(0.55, Math.min(2.0, kgZoom + delta));
    }

    function fitKgView() {
      kgZoom = Math.min(kgWidth / 760, kgHeight / 620, 1.05);
      kgPanX = 0;
      kgPanY = 0;
    }

    function openKgNodeDrawer(node) {
      const connections = kgEdges
        .filter(e => e.source === node.id || e.target === node.id)
        .map(e => {
          const otherId = e.source === node.id ? e.target : e.source;
          const other = kgNodes.find(n => n.id === otherId);
          return other ? `• <span class="text-white font-medium">${other.label}</span> <span class="text-slate-500">(${e.label})</span>` : '';
        }).filter(Boolean).join('<br/>');

      const content = document.getElementById('drawer-content');
      content.innerHTML = `
        <div class="flex items-start justify-between gap-4 border-b border-slate-800 pb-4">
          <div>
            <span class="rounded-full border border-[#FF6B9D]/30 bg-[#FF6B9D]/10 px-2.5 py-0.5 font-mono text-[10px] uppercase text-[#FFB6C1]">${node.type}</span>
            <h2 class="mt-2 font-display text-xl font-bold text-white leading-tight">${node.label}</h2>
            <p class="mt-1 font-mono text-[11px] text-sky-300">${node.status}</p>
          </div>
          <button onclick="closeDrawer()" class="rounded-lg border border-slate-700 bg-slate-900 p-2 text-slate-400 hover:border-sky-400/40 hover:text-white transition" aria-label="Close drawer">
            <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>
        <div class="mt-5 space-y-5 text-sm leading-relaxed text-slate-300">
          <div>
            <h3 class="mb-1.5 font-mono text-[11px] uppercase tracking-wider text-sky-400">Architecture Summary</h3>
            <p>${node.desc}</p>
          </div>
          <div>
            <h3 class="mb-1.5 font-mono text-[11px] uppercase tracking-wider text-amber-400">Methods / Focus</h3>
            <p class="font-mono text-xs text-slate-200">${node.methods}</p>
          </div>
          <div class="rounded-xl border border-slate-800 bg-slate-950/70 p-4">
            <h3 class="mb-2 font-mono text-[11px] uppercase tracking-wider text-[#FFB6C1]">Direct Graph Connections</h3>
            <div class="text-xs leading-loose">${connections || 'None visible'}</div>
          </div>
        </div>
      `;
      const drawer = document.getElementById('detail-drawer');
      const backdrop = document.getElementById('drawer-backdrop');
      backdrop.classList.remove('hidden');
      requestAnimationFrame(() => {
        backdrop.classList.remove('opacity-0');
        drawer.classList.remove('translate-x-full');
      });
    }

    function stepKnowledgeGraph() {
      if (!kgCtx) return;

      // Force-directed physics step
      if (kgRunning) {
        const nodeMap = new Map(kgNodes.map(n => [n.id, n]));
        for (let i = 0; i < kgNodes.length; i++) {
          const a = kgNodes[i];
          if (a === kgDragging) continue;
          // Gentle centering force
          a.vx += -a.x * 0.004;
          a.vy += -a.y * 0.004;

          // Repulsion
          for (let j = i + 1; j < kgNodes.length; j++) {
            const b = kgNodes[j];
            let dx = b.x - a.x;
            let dy = b.y - a.y;
            let dist = Math.hypot(dx, dy) || 1;
            if (dist < 190) {
              const force = (190 - dist) * 0.015;
              const fx = (dx / dist) * force;
              const fy = (dy / dist) * force;
              a.vx -= fx;
              a.vy -= fy;
              if (b !== kgDragging) {
                b.vx += fx;
                b.vy += fy;
              }
            }
          }
        }

        // Spring attraction along edges
        kgEdges.forEach(e => {
          const a = nodeMap.get(e.source);
          const b = nodeMap.get(e.target);
          if (!a || !b) return;
          const dx = b.x - a.x;
          const dy = b.y - a.y;
          const dist = Math.hypot(dx, dy) || 1;
          const targetLen = 135;
          const force = (dist - targetLen) * 0.008;
          const fx = (dx / dist) * force;
          const fy = (dy / dist) * force;
          if (a !== kgDragging) { a.vx += fx; a.vy += fy; }
          if (b !== kgDragging) { b.vx -= fx; b.vy -= fy; }
        });

        kgNodes.forEach(n => {
          if (n === kgDragging) return;
          n.vx *= 0.82;
          n.vy *= 0.82;
          n.x += n.vx;
          n.y += n.vy;
        });

        kgAnimT += 0.012;
      }

      // Render graph
      kgCtx.clearRect(0, 0, kgWidth, kgHeight);
      kgCtx.save();
      kgCtx.translate(kgWidth / 2 + kgPanX, kgHeight / 2 + kgPanY);
      kgCtx.scale(kgZoom, kgZoom);

      const nodeMap = new Map(kgNodes.map(n => [n.id, n]));
      const visibleIds = new Set(kgNodes.filter(n => kgFilter === 'all' || n.cats.includes(kgFilter)).map(n => n.id));
      const connectedToHover = new Set();
      if (kgHovered) {
        connectedToHover.add(kgHovered.id);
        kgEdges.forEach(e => {
          if (e.source === kgHovered.id) connectedToHover.add(e.target);
          if (e.target === kgHovered.id) connectedToHover.add(e.source);
        });
      }

      // Draw edges + animated energy packets
      kgEdges.forEach((e, idx) => {
        if (!visibleIds.has(e.source) || !visibleIds.has(e.target)) return;
        const a = nodeMap.get(e.source);
        const b = nodeMap.get(e.target);
        if (!a || !b) return;

        const isHighlighted = !kgHovered || (e.source === kgHovered.id || e.target === kgHovered.id);
        kgCtx.strokeStyle = isHighlighted
          ? (e.label === 'violates' ? 'rgba(251, 113, 133, 0.7)' : e.label === 'to confirm' ? 'rgba(251, 191, 36, 0.65)' : 'rgba(56, 189, 248, 0.42)')
          : 'rgba(148, 163, 184, 0.08)';
        kgCtx.lineWidth = isHighlighted && kgHovered ? 1.8 : 1.1;
        kgCtx.beginPath();
        kgCtx.moveTo(a.x, a.y);
        kgCtx.lineTo(b.x, b.y);
        kgCtx.stroke();

        // Traveling energy packet dot
        if (isHighlighted && kgRunning) {
          const prog = (kgAnimT * 0.7 + idx * 0.17) % 1;
          const px = a.x + (b.x - a.x) * prog;
          const py = a.y + (b.y - a.y) * prog;
          kgCtx.fillStyle = e.label === 'violates' ? '#fb7185' : '#FF6B9D';
          kgCtx.beginPath();
          kgCtx.arc(px, py, 2.2, 0, Math.PI * 2);
          kgCtx.fill();
        }

        // Edge label
        if (kgShowLabels && isHighlighted) {
          const mx = (a.x + b.x) / 2;
          const my = (a.y + b.y) / 2;
          kgCtx.font = '500 9px "JetBrains Mono", monospace';
          kgCtx.fillStyle = kgHovered ? 'rgba(226, 232, 240, 0.9)' : 'rgba(148, 163, 184, 0.55)';
          kgCtx.textAlign = 'center';
          kgCtx.fillText(e.label, mx, my - 3);
        }
      });

      // Draw nodes
      kgNodes.forEach(n => {
        if (!visibleIds.has(n.id)) return;
        const dim = kgHovered && !connectedToHover.has(n.id);
        kgCtx.save();
        kgCtx.globalAlpha = dim ? 0.2 : 1;
        kgCtx.fillStyle = n.color;
        kgCtx.strokeStyle = '#05070d';
        kgCtx.lineWidth = 2;

        if (n.type === 'project') {
          kgCtx.beginPath();
          kgCtx.arc(n.x, n.y, 12, 0, Math.PI * 2);
          kgCtx.fill();
          kgCtx.stroke();
        } else if (n.type === 'paper') {
          kgCtx.fillRect(n.x - 9, n.y - 9, 18, 18);
          kgCtx.strokeRect(n.x - 9, n.y - 9, 18, 18);
        } else {
          kgCtx.translate(n.x, n.y);
          kgCtx.rotate(Math.PI / 4);
          kgCtx.fillRect(-9, -9, 18, 18);
          kgCtx.strokeRect(-9, -9, 18, 18);
          kgCtx.setTransform(1, 0, 0, 1, 0, 0);
          kgCtx.restore();
          kgCtx.save();
          kgCtx.globalAlpha = dim ? 0.2 : 1;
          kgCtx.translate(kgWidth / 2 + kgPanX, kgHeight / 2 + kgPanY);
          kgCtx.scale(kgZoom, kgZoom);
        }

        // Node label
        kgCtx.font = '600 10px "Inter", sans-serif';
        kgCtx.fillStyle = '#e2e8f0';
        kgCtx.textAlign = 'center';
        kgCtx.fillText(n.label, n.x, n.y + 24);
        kgCtx.restore();
      });

      kgCtx.restore();
      requestAnimationFrame(stepKnowledgeGraph);
    }
  </script>
</body>
</html>
