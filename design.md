<!DOCTYPE html>

<html class="scroll-smooth" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700&amp;family=Inter:wght@400;500&amp;family=Geist:wght@400;500&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<style>
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 300, 'GRAD' 0, 'opsz' 24;
        }
        .technical-grid {
            background-image: radial-gradient(circle, #d7c2c1 0.5px, transparent 0.5px);
            background-size: 32px 32px;
        }
        .border-technical {
            border-width: 0.5px;
        }
    </style>
<script id="tailwind-config">
        tailwind.config = {
          darkMode: "class",
          theme: {
            extend: {
              "colors": {
                      "tertiary-fixed-dim": "#d4c4b0",
                      "on-error": "#ffffff",
                      "on-surface-variant": "#524343",
                      "tertiary-fixed": "#f0e0cb",
                      "surface-tint": "#8a4d4e",
                      "on-tertiary-fixed-variant": "#504536",
                      "surface-container-lowest": "#ffffff",
                      "on-primary-container": "#582527",
                      "error": "#ba1a1a",
                      "inverse-primary": "#ffb3b3",
                      "on-secondary-fixed": "#021e2a",
                      "secondary-fixed-dim": "#b0cada",
                      "primary-fixed": "#ffdad9",
                      "secondary-container": "#c9e4f4",
                      "surface-container-low": "#f6f3f2",
                      "surface-container-high": "#eae7e7",
                      "on-primary-fixed-variant": "#6e3637",
                      "primary-fixed-dim": "#ffb3b3",
                      "inverse-surface": "#313030",
                      "on-secondary": "#ffffff",
                      "surface-container": "#f0eded",
                      "on-tertiary": "#ffffff",
                      "surface": "#fcf9f8",
                      "on-error-container": "#93000a",
                      "secondary-fixed": "#cce6f6",
                      "outline": "#857372",
                      "surface-bright": "#fcf9f8",
                      "surface-container-highest": "#e5e2e1",
                      "on-surface": "#1c1b1b",
                      "inverse-on-surface": "#f3f0ef",
                      "tertiary-container": "#aa9c89",
                      "on-secondary-fixed-variant": "#314a57",
                      "secondary": "#49626f",
                      "surface-dim": "#dcd9d9",
                      "tertiary": "#685d4c",
                      "on-tertiary-fixed": "#221a0d",
                      "surface-variant": "#e5e2e1",
                      "primary": "#8a4d4e",
                      "on-tertiary-container": "#3d3425",
                      "on-secondary-container": "#4d6674",
                      "outline-variant": "#d7c2c1",
                      "on-primary": "#ffffff",
                      "primary-container": "#d38b8b",
                      "on-background": "#1c1b1b",
                      "background": "#fcf9f8",
                      "error-container": "#ffdad6",
                      "on-primary-fixed": "#380c0f"
              },
              "borderRadius": {
                      "DEFAULT": "0.125rem",
                      "lg": "0.25rem",
                      "xl": "0.5rem",
                      "full": "0.75rem"
              },
              "spacing": {
                      "gutter": "24px",
                      "margin-mobile": "20px",
                      "container-max": "1280px",
                      "margin-desktop": "64px",
                      "base": "8px"
              },
              "fontFamily": {
                      "label-sm": ["Geist"],
                      "body-md": ["Inter"],
                      "display-lg": ["Montserrat"],
                      "headline-lg-mobile": ["Montserrat"],
                      "body-lg": ["Inter"],
                      "headline-md": ["Montserrat"],
                      "label-md": ["Geist"],
                      "headline-lg": ["Montserrat"]
              },
              "fontSize": {
                      "label-sm": ["12px", {"lineHeight": "16px", "letterSpacing": "0.08em", "fontWeight": "500"}],
                      "body-md": ["16px", {"lineHeight": "24px", "fontWeight": "400"}],
                      "display-lg": ["64px", {"lineHeight": "72px", "letterSpacing": "-0.02em", "fontWeight": "700"}],
                      "headline-lg-mobile": ["32px", {"lineHeight": "40px", "fontWeight": "600"}],
                      "body-lg": ["18px", {"lineHeight": "28px", "fontWeight": "400"}],
                      "headline-md": ["24px", {"lineHeight": "32px", "fontWeight": "600"}],
                      "label-md": ["14px", {"lineHeight": "20px", "letterSpacing": "0.05em", "fontWeight": "500"}],
                      "headline-lg": ["40px", {"lineHeight": "48px", "letterSpacing": "-0.01em", "fontWeight": "600"}]
              }
            },
          },
        }
    </script>
</head>
<body class="bg-background text-on-background font-body-md selection:bg-primary-container selection:text-on-primary-container">
<!-- TopNavBar -->
<nav class="bg-surface/80 dark:bg-surface-dim/80 backdrop-blur-md border-b border-outline-variant/30 dark:border-outline/20 docked full-width top-0 sticky z-50">
<div class="flex justify-between items-center w-full px-margin-desktop py-4 max-w-container-max mx-auto">
<div class="flex items-center gap-4">
<img alt="Ethos &amp; Edge Logo" class="h-10 w-10 object-contain" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDYOMr2qx1wzbYDSoo-_dU-rQAyCAurVlDmdFEb_gv2PID4Ar7wtuOjOL8SvR_aIaji2T1EMEzYR2TAU_b8nnm3vCC_MrwX6sRHT3GLeMN5REAEeHU6oiiFrGuVOthjz1yJRmjcTKXNHpxvHx55dxqiFUWxRfDq-MjXcyb0_LmR86EnzLWvcXMZDiUGhWsN_I2EcKyPvcBKTCmJdatqT42X04aVBhfa0VMsjWbUvZbcP7op5r0NF7c5hKkS7txXeN40hEg"/>
<span class="text-headline-md font-headline-md font-bold tracking-tight text-on-surface dark:text-on-surface-variant">Ethos &amp; Edge</span>
</div>
<div class="hidden md:flex gap-8 items-center">
<a class="text-on-surface-variant dark:text-on-tertiary-fixed-variant font-label-md text-label-md hover:text-primary dark:hover:text-primary-fixed-dim transition-colors duration-300" href="#pillars">Discover the OS</a>
<a class="text-on-surface-variant dark:text-on-tertiary-fixed-variant font-label-md text-label-md hover:text-primary dark:hover:text-primary-fixed-dim transition-colors duration-300" href="#services">Services</a>
<button class="bg-primary text-on-primary px-6 py-2.5 rounded-lg font-label-md text-label-md hover:opacity-80 transition-all duration-200">Get it NOW!</button>
</div>
</div>
</nav>
<main class="technical-grid">
<!-- Hero Section -->
<section class="relative pt-24 pb-32 overflow-hidden border-b border-outline-variant/30">
<div class="max-w-container-max mx-auto px-margin-desktop">
<div class="inline-block px-4 py-1 border border-primary text-primary font-label-sm text-label-sm mb-8 tracking-widest uppercase">MANIFESTO V1.0</div>
<h2 class="font-headline-md text-headline-md text-secondary mb-4">Dear AI Founders,</h2>
<h1 class="font-display-lg text-display-lg md:text-[80px] leading-tight mb-8 max-w-4xl tracking-tighter">
                    An Open Letter: <span class="text-primary">Traditional Product Management is Dead</span>
</h1>
<div class="grid grid-cols-1 md:grid-cols-12 gap-gutter items-start">
<div class="md:col-span-7">
<p class="font-body-lg text-body-lg text-on-surface-variant leading-relaxed">
                            The era of shipping features for the sake of shipping is over. In the age of high-stakes AI innovation, the delta between a breakthrough and a catastrophic compliance failure is shrinking. You don't need another Jira monkey; you need a strategic architect who navigates the intersection of rigor and speed.
                        </p>
</div>
<div class="md:col-span-5 relative">
<div class="aspect-video w-full bg-tertiary-fixed-dim/20 border-technical border-secondary/30 relative overflow-hidden">
<img class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-700" data-alt="A cinematic, high-contrast overhead shot of a minimalist architectural model made of white and slate blue materials. The scene is lit with sharp, geometric shadows and soft natural light, conveying precision, engineering excellence, and modern consultation. The palette is dominated by off-whites and cool grays with a hint of warm coral light reflecting on one edge." src="https://lh3.googleusercontent.com/aida-public/AB6AXuCWmNVeUjsyjyeo7zd8RuL-tcbapjifduj6ABgNuPEPkmm2F79ekQ8hZ3oefpSLbsRnxJGGvparAZgIECs2B0lMJEpyIbbv9V3TnJ8t3z_q4ORJGKwdhaYn0aUxpIDPsLh3U2TGESSwY3ycHHP8ptV5-rm49W7alVwF6uMC91oFdldEEZrinc4AD-RjQDpzmAjKn2-ri0-g5EBJIjt7Dj6UdG2tTbpMthmqii6lWZDBl2neaMVsUkVujQ"/>
<div class="absolute bottom-4 left-4 font-label-sm text-label-sm bg-background/90 px-3 py-1 border border-outline-variant">FILE_REF: ARCHITECTURE_01</div>
</div>
</div>
</div>
</div>
</section>
<!-- The Narrative -->
<section class="py-24 bg-surface">
<div class="max-w-container-max mx-auto px-margin-desktop grid grid-cols-1 md:grid-cols-12 gap-gutter">
<div class="md:col-span-3">
<div class="sticky top-32">
<div class="h-px w-12 bg-primary mb-4"></div>
<h3 class="font-label-md text-label-md uppercase tracking-widest text-primary mb-2">The Shift</h3>
<p class="font-label-sm text-label-sm text-on-surface-variant/60">SECTION 02 / 05</p>
</div>
</div>
<div class="md:col-span-9">
<blockquote class="border-l-4 border-primary pl-8 py-4 mb-16">
<p class="font-headline-lg text-headline-lg italic text-on-surface leading-tight">
                            "Traditional product management is dead because it was built for a world of deterministic software. We now live in a probabilistic reality."
                        </p>
</blockquote>
<div class="space-y-8 max-w-2xl text-on-surface-variant font-body-md text-body-md leading-relaxed">
<p>
                            As AI Founders, you are building systems that don't just 'work'—they evolve. This requires a new operating system for product development. One that doesn't sacrifice ethics for velocity or compliance for creativity.
                        </p>
<p>
                            At Ethos &amp; Edge, we've codified this approach into a singular framework. We don't just manage your backlog; we architect your future-proof growth.
                        </p>
</div>
</div>
</div>
</section>
<!-- The 6 Pillars Bento Grid -->
<section class="py-32 bg-surface-container-low border-y border-outline-variant/30" id="pillars">
<div class="max-w-container-max mx-auto px-margin-desktop">
<div class="text-center mb-20">
<h2 class="font-headline-lg text-headline-lg text-on-surface mb-4">The Ethos &amp; Edge OS</h2>
<p class="text-on-surface-variant font-label-md text-label-md uppercase tracking-widest">6 Foundations of Precision Innovation</p>
</div>
<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
<!-- Pillar 1 -->
<div class="bg-background p-8 border-technical border-outline-variant hover:border-primary transition-colors group">
<span class="material-symbols-outlined text-4xl text-primary mb-6">shield_with_heart</span>
<h4 class="font-headline-md text-headline-md mb-3 group-hover:text-primary transition-colors">Ethical Anchoring</h4>
<p class="text-on-surface-variant text-body-md font-body-md">Embedding humanist values at the core of LLM and AI development to ensure long-term societal trust.</p>
</div>
<!-- Pillar 2 -->
<div class="bg-background p-8 border-technical border-outline-variant hover:border-primary transition-colors group">
<span class="material-symbols-outlined text-4xl text-primary mb-6">rule</span>
<h4 class="font-headline-md text-headline-md mb-3 group-hover:text-primary transition-colors">Rigorous Compliance</h4>
<p class="text-on-surface-variant text-body-md font-body-md">Navigating global AI regulations (EU AI Act, NIST) not as hurdles, but as competitive moats.</p>
</div>
<!-- Pillar 3 -->
<div class="bg-background p-8 border-technical border-outline-variant hover:border-primary transition-colors group">
<span class="material-symbols-outlined text-4xl text-primary mb-6">architecture</span>
<h4 class="font-headline-md text-headline-md mb-3 group-hover:text-primary transition-colors">Probabilistic UX</h4>
<p class="text-on-surface-variant text-body-md font-body-md">Designing interfaces that manage user expectations and hallucinations with technical elegance.</p>
</div>
<!-- Pillar 4 -->
<div class="bg-background p-8 border-technical border-outline-variant hover:border-primary transition-colors group">
<span class="material-symbols-outlined text-4xl text-primary mb-6">speed</span>
<h4 class="font-headline-md text-headline-md mb-3 group-hover:text-primary transition-colors">Velocity Frameworks</h4>
<p class="text-on-surface-variant text-body-md font-body-md">Lean product management optimized for the rapid iteration cycles of foundation model training.</p>
</div>
<!-- Pillar 5 -->
<div class="bg-background p-8 border-technical border-outline-variant hover:border-primary transition-colors group">
<span class="material-symbols-outlined text-4xl text-primary mb-6">insights</span>
<h4 class="font-headline-md text-headline-md mb-3 group-hover:text-primary transition-colors">Strategic Foresight</h4>
<p class="text-on-surface-variant text-body-md font-body-md">Mapping the 24-month horizon for AI disruption to protect and expand your market positioning.</p>
</div>
<!-- Pillar 6 -->
<div class="bg-background p-8 border-technical border-outline-variant hover:border-primary transition-colors group">
<span class="material-symbols-outlined text-4xl text-primary mb-6">diversity_3</span>
<h4 class="font-headline-md text-headline-md mb-3 group-hover:text-primary transition-colors">Technical Humanism</h4>
<p class="text-on-surface-variant text-body-md font-body-md">Bridging the gap between engineering rigor and deep human empathy in every product decision.</p>
</div>
</div>
</div>
</section>
<!-- Services Comparison -->
<section class="py-32 bg-background" id="services">
<div class="max-w-container-max mx-auto px-margin-desktop">
<div class="mb-16">
<h2 class="font-headline-lg text-headline-lg text-on-surface mb-4">Precision Engagements</h2>
<p class="text-on-surface-variant font-body-lg text-body-lg">Choose the depth of rigor your venture requires.</p>
</div>
<div class="overflow-x-auto">
<table class="w-full border-collapse border-technical border-outline-variant">
<thead>
<tr class="bg-surface-container">
<th class="p-6 border-technical border-outline-variant text-left font-label-md text-label-md uppercase tracking-wider text-secondary">Metric / Service</th>
<th class="p-6 border-technical border-outline-variant text-left">
<div class="font-headline-md text-headline-md text-primary mb-1">AI Product &amp; Compliance Diagnostic</div>
<div class="font-label-sm text-label-sm text-on-surface-variant font-normal">Strategic Audit</div>
</th>
<th class="p-6 border-technical border-outline-variant text-left bg-primary/5">
<div class="font-headline-md text-headline-md text-primary mb-1">Fractional Embedded CPO</div>
<div class="font-label-sm text-label-sm text-on-surface-variant font-normal">Deep Partnership</div>
</th>
</tr>
</thead>
<tbody class="font-body-md text-body-md text-on-surface-variant">
<tr>
<td class="p-6 border-technical border-outline-variant font-label-md text-label-md text-on-surface">Duration</td>
<td class="p-6 border-technical border-outline-variant">4 Weeks</td>
<td class="p-6 border-technical border-outline-variant bg-primary/5">6-12 Months (Retainer)</td>
</tr>
<tr>
<td class="p-6 border-technical border-outline-variant font-label-md text-label-md text-on-surface">Key Output</td>
<td class="p-6 border-technical border-outline-variant">Compliance Gap Analysis &amp; Product Roadmap</td>
<td class="p-6 border-technical border-outline-variant bg-primary/5">End-to-End Product Leadership &amp; Execution</td>
</tr>
<tr>
<td class="p-6 border-technical border-outline-variant font-label-md text-label-md text-on-surface">Involvement</td>
<td class="p-6 border-technical border-outline-variant">External Consultative Audit</td>
<td class="p-6 border-technical border-outline-variant bg-primary/5">Integrated with Leadership Team</td>
</tr>
<tr>
<td class="p-6 border-technical border-outline-variant font-label-md text-label-md text-on-surface">Compliance Focus</td>
<td class="p-6 border-technical border-outline-variant">EU AI Act Readiness Report</td>
<td class="p-6 border-technical border-outline-variant bg-primary/5">Active Regulatory Shielding &amp; Advocacy</td>
</tr>
<tr>
<td class="p-6 border-technical border-outline-variant"></td>
<td class="p-6 border-technical border-outline-variant">
<button class="w-full py-3 border border-secondary text-secondary font-label-md text-label-md hover:bg-secondary hover:text-white transition-all">Download Sample Report</button>
</td>
<td class="p-6 border-technical border-outline-variant bg-primary/5">
<button class="w-full py-3 bg-primary text-on-primary font-label-md text-label-md hover:opacity-90 transition-all">Schedule Discovery Call</button>
</td>
</tr>
</tbody>
</table>
</div>
</div>
</section>
<!-- Final Conclusion -->
<section class="py-32 bg-surface-container-highest/20 border-t border-outline-variant/30">
<div class="max-w-container-max mx-auto px-margin-desktop text-center">
<div class="max-w-3xl mx-auto">
<h2 class="font-headline-lg text-headline-lg text-on-surface mb-8">Let's build with edge, without losing our ethos.</h2>
<p class="font-body-lg text-body-lg text-on-surface-variant mb-12">
                        The future belongs to the founders who realize that technical excellence is table stakes, but compliance and ethics are the ultimate differentiators. I look forward to hearing how you plan to change the world.
                    </p>
<div class="flex flex-col items-center">
<div class="mb-12 text-left w-full md:w-auto">
<p class="font-body-md text-body-md italic text-on-surface-variant mb-2">Best regards,</p>
<p class="font-headline-md text-headline-md text-primary font-bold">Shubham Bhattacharya</p>
<p class="font-label-sm text-label-sm text-on-surface-variant">Founder, Ethos &amp; Edge</p>
</div>
<button class="bg-primary text-on-primary px-12 py-5 rounded-lg font-label-md text-label-md text-lg hover:px-16 transition-all duration-500 shadow-xl shadow-primary/20">
                            Apply for Partnership
                        </button>
</div>
</div>
</div>
</section>
</main>
<!-- Footer -->
<footer class="bg-surface-container dark:bg-surface-container-lowest border-t border-outline-variant/50 dark:border-outline/30 full-width">
<div class="grid grid-cols-1 md:grid-cols-2 gap-gutter px-margin-desktop py-16 max-w-container-max mx-auto">
<div>
<div class="flex items-center gap-4 mb-6">
<img alt="Logo" class="h-8 w-8 grayscale opacity-50" src="https://lh3.googleusercontent.com/aida-public/AB6AXuA5vQ49PTVKUUyOUZcw34HAWKdMnn2znpecvt-LkbMJz8Qluwn3OAoCZTXujq0cpSSqbxU8MmxbhcNb84ussWFCRyoFJkyXs-MEgVBSil8IwfbSrWRth3Rtd8VGg_NCJNLcZHhudVyqR-zpI2A1FF-yKUSFCBrg1zJuHlsnIzfOXQ5puMm6u-fQR-OZyXovETYrTD_UTYvGGZcjzSTXGme8blt3FrvM3HiSur9qYPFSe7ol-5PqjYxqRr-TwsPlvxMN7hM"/>
<span class="text-headline-md font-headline-md font-bold text-on-surface dark:text-on-surface-variant">Ethos &amp; Edge</span>
</div>
<p class="font-body-md text-body-md text-on-surface-variant max-w-xs mb-8">
                    © 2024 Ethos &amp; Edge. Precision in Compliance. Rigor in Innovation.
                </p>
</div>
<div class="grid grid-cols-2 gap-gutter">
<div class="flex flex-col gap-4">
<a class="text-label-sm font-label-sm text-on-surface-variant dark:text-on-tertiary-fixed-variant hover:underline decoration-1 underline-offset-4 transition-all" href="#">Privacy Policy</a>
<a class="text-label-sm font-label-sm text-on-surface-variant dark:text-on-tertiary-fixed-variant hover:underline decoration-1 underline-offset-4 transition-all" href="#">Terms of Service</a>
</div>
<div class="flex flex-col gap-4">
<a class="text-label-sm font-label-sm text-on-surface-variant dark:text-on-tertiary-fixed-variant hover:underline decoration-1 underline-offset-4 transition-all" href="#">Compliance Framework</a>
<a class="text-label-sm font-label-sm text-on-surface-variant dark:text-on-tertiary-fixed-variant hover:underline decoration-1 underline-offset-4 transition-all" href="#">LinkedIn</a>
</div>
</div>
</div>
</footer>
<script>
        // Micro-interactions for technical-humanist feel
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Add subtle scroll reveal effect
        const observerOptions = {
            threshold: 0.1
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('opacity-100');
                    entry.target.classList.remove('translate-y-10');
                }
            });
        }, observerOptions);

        document.querySelectorAll('section').forEach(section => {
            section.classList.add('transition-all', 'duration-1000', 'opacity-0', 'translate-y-10');
            observer.observe(section);
        });
    </script>
</body></html>