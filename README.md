<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>YourBrand — Modern One‑Page Website</title>
  <meta name="description" content="A clean, modern one‑page website you can publish on GitHub Pages in minutes." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    html{scroll-behavior:smooth}
    body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,"Apple Color Emoji","Segoe UI Emoji"}
    /* Simple fade-in */
    [data-reveal]{opacity:0; transform:translateY(8px); transition:opacity .5s ease, transform .5s ease}
    [data-reveal].in{opacity:1; transform:none}
  </style>
</head>
<body class="bg-neutral-50 text-neutral-900">
  <!-- NAVBAR -->
  <header class="sticky top-0 z-50 backdrop-blur bg-white/70 border-b border-neutral-200">
    <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
      <a href="#" class="font-semibold tracking-tight text-xl" id="brand">YourBrand</a>
      <nav class="hidden md:flex gap-6 text-sm">
        <a href="#about" class="hover:text-neutral-600">About</a>
        <a href="#services" class="hover:text-neutral-600">Services</a>
        <a href="#work" class="hover:text-neutral-600">Work</a>
        <a href="#testimonials" class="hover:text-neutral-600">Testimonials</a>
        <a href="#faq" class="hover:text-neutral-600">FAQ</a>
        <a href="#contact" class="hover:text-neutral-600">Contact</a>
      </nav>
      <button id="menuBtn" class="md:hidden p-2 rounded-lg border border-neutral-300" aria-label="Toggle menu">☰</button>
    </div>
    <div id="mobileMenu" class="hidden md:hidden border-t border-neutral-200">
      <div class="px-4 py-3 flex flex-col gap-3 text-sm">
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#work">Work</a>
        <a href="#testimonials">Testimonials</a>
        <a href="#faq">FAQ</a>
        <a href="#contact">Contact</a>
      </div>
    </div>
  </header>

  <!-- HERO -->
  <section class="relative isolate">
    <div class="absolute inset-0 -z-10 bg-gradient-to-b from-indigo-50 to-white"></div>
    <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-10 items-center px-4 py-16 md:py-24">
      <div data-reveal>
        <p class="uppercase tracking-wide text-xs text-indigo-700/80">Welcome</p>
        <h1 class="mt-3 text-4xl md:text-5xl font-bold leading-tight">A clean, modern starter for your website</h1>
        <p class="mt-4 text-neutral-700 max-w-prose">Swap the text, drop in your images, and publish with GitHub Pages. No build tools required.</p>
        <div class="mt-6 flex flex-wrap gap-3">
          <a href="#contact" class="inline-block rounded-2xl px-5 py-3 bg-indigo-600 text-white shadow">Book a Call</a>
          <a href="#services" class="inline-block rounded-2xl px-5 py-3 border border-neutral-300 bg-white">See Pricing</a>
        </div>
      </div>
      <div data-reveal>
        <img src="https://images.unsplash.com/photo-1522075469751-3a6694fb2f61?q=80&w=1600&auto=format&fit=crop" alt="Hero" class="w-full h-[360px] object-cover rounded-2xl shadow" />
      </div>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about" class="max-w-6xl mx-auto px-4 py-16">
    <div class="grid md:grid-cols-5 gap-8">
      <div class="md:col-span-2" data-reveal>
        <h2 class="text-2xl font-semibold">About Us</h2>
      </div>
      <div class="md:col-span-3 space-y-4" data-reveal>
        <p class="text-neutral-700">We help people ship ideas on the internet. Strategy, design, build — delivered with clarity and speed.</p>
        <ul class="grid sm:grid-cols-2 gap-3">
          <li class="flex items-start gap-2"><span class="mt-1">✅</span><span class="text-neutral-800">Clear scope and fixed timelines</span></li>
          <li class="flex items-start gap-2"><span class="mt-1">✅</span><span class="text-neutral-800">Design‑first builds with responsive layouts</span></li>
          <li class="flex items-start gap-2"><span class="mt-1">✅</span><span class="text-neutral-800">Launch support: domain, analytics, basic SEO</span></li>
          <li class="flex items-start gap-2"><span class="mt-1">✅</span><span class="text-neutral-800">Friendly maintenance packages</span></li>
        </ul>
      </div>
    </div>
  </section>

  <!-- SERVICES -->
  <section id="services" class="bg-white border-y border-neutral-200">
    <div class="max-w-6xl mx-auto px-4 py-16">
      <h2 class="text-2xl font-semibold mb-8">What we do</h2>
      <div class="grid md:grid-cols-3 gap-6">
        <div class="p-6 rounded-2xl border bg-neutral-50" data-reveal>
          <div class="text-3xl" aria-hidden>✍️</div>
          <h3 class="mt-3 font-semibold text-lg">Brand & Copy</h3>
          <p class="mt-2 text-neutral-700">Messaging, tone of voice, and visual identity to match.</p>
        </div>
        <div class="p-6 rounded-2xl border bg-neutral-50" data-reveal>
          <div class="text-3xl" aria-hidden>🎨</div>
          <h3 class="mt-3 font-semibold text-lg">Web Design</h3>
          <p class="mt-2 text-neutral-700">Responsive pages that look good on any screen.</p>
        </div>
        <div class="p-6 rounded-2xl border bg-neutral-50" data-reveal>
          <div class="text-3xl" aria-hidden>🚀</div>
          <h3 class="mt-3 font-semibold text-lg">Build & Launch</h3>
          <p class="mt-2 text-neutral-700">From idea to production with clean, accessible code.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- WORK -->
  <section id="work" class="max-w-6xl mx-auto px-4 py-16">
    <h2 class="text-2xl font-semibold mb-6">Selected Work</h2>
    <div class="grid md:grid-cols-3 gap-4">
      <img src="https://images.unsplash.com/photo-1529336953121-a0ce123b48f1?q=80&w=1200&auto=format&fit=crop" alt="Work 1" class="w-full h-56 object-cover rounded-2xl border" data-reveal />
      <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=1200&auto=format&fit=crop" alt="Work 2" class="w-full h-56 object-cover rounded-2xl border" data-reveal />
      <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?q=80&w=1200&auto=format&fit=crop" alt="Work 3" class="w-full h-56 object-cover rounded-2xl border" data-reveal />
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section id="testimonials" class="bg-white border-t border-neutral-200">
    <div class="max-w-6xl mx-auto px-4 py-16">
      <h2 class="text-2xl font-semibold mb-8">What clients say</h2>
      <div class="grid md:grid-cols-2 gap-6">
        <figure class="p-6 rounded-2xl border bg-neutral-50" data-reveal>
          <blockquote class="text-neutral-800">“Fast, thoughtful, and on‑point. We shipped in a week and conversions improved immediately.”</blockquote>
          <figcaption class="mt-4 text-sm text-neutral-600">— Aarav Shah, Founder</figcaption>
        </figure>
        <figure class="p-6 rounded-2xl border bg-neutral-50" data-reveal>
          <blockquote class="text-neutral-800">“They kept things simple and focused on outcomes. Exactly what we needed.”</blockquote>
          <figcaption class="mt-4 text-sm text-neutral-600">— Meera Iyer, CMO</figcaption>
        </figure>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section id="faq" class="max-w-6xl mx-auto px-4 py-16">
    <h2 class="text-2xl font-semibold mb-6">Frequently Asked Questions</h2>
    <div class="divide-y rounded-2xl border bg-white">
      <details class="p-6" data-reveal>
        <summary class="font-medium cursor-pointer list-none">How long to launch?</summary>
        <p class="mt-3 text-neutral-700">A focused single‑page site typically launches in 5–10 days once content is ready.</p>
      </details>
      <details class="p-6" data-reveal>
        <summary class="font-medium cursor-pointer list-none">What stack is this?</summary>
        <p class="mt-3 text-neutral-700">Plain HTML with Tailwind via CDN. No build step needed. Works great on GitHub Pages.</p>
      </details>
      <details class="p-6" data-reveal>
        <summary class="font-medium cursor-pointer list-none">Can you add a blog or store?</summary>
        <p class="mt-3 text-neutral-700">Yes. You can add a CMS (e.g., Notion/Sanity) or link to Shopify. I can help wire that up.</p>
      </details>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="bg-gradient-to-b from-indigo-50 to-white border-t border-neutral-200">
    <div class="max-w-6xl mx-auto px-4 py-16">
      <div class="grid md:grid-cols-2 gap-10 items-start">
        <div data-reveal>
          <h2 class="text-2xl font-semibold">Let’s talk</h2>
          <p class="mt-2 text-neutral-700">Tell us about your project and timeline.</p>
          <div class="mt-6 text-sm">
            <p><strong>Email:</strong> <a class="underline" href="mailto:hello@yourbrand.com">hello@yourbrand.com</a></p>
            <p class="mt-1"><strong>Phone:</strong> +91 90000 00000</p>
            <p class="mt-1"><strong>Address:</strong> Mumbai, India</p>
          </div>
        </div>
        <form class="p-6 rounded-2xl border bg-white grid gap-4" onsubmit="sendMail(event)">
          <label class="grid gap-1">
            <span class="text-sm">Name</span>
            <input name="name" required class="px-3 py-2 rounded-xl border" placeholder="Your name" />
          </label>
          <label class="grid gap-1">
            <span class="text-sm">Email</span>
            <input name="email" type="email" required class="px-3 py-2 rounded-xl border" placeholder="you@domain.com" />
          </label>
          <label class="grid gap-1">
            <span class="text-sm">Message</span>
            <textarea name="message" rows="4" required class="px-3 py-2 rounded-xl border" placeholder="Tell us a bit about the project"></textarea>
          </label>
          <button class="mt-2 rounded-2xl px-5 py-3 bg-indigo-600 text-white">Send</button>
        </form>
      </div>
      <footer class="mt-12 pt-8 border-t text-sm text-neutral-600 flex flex-col sm:flex-row items-center gap-3 justify-between">
        <p>© <span id="year"></span> <span id="brandFoot">YourBrand</span>. All rights reserved.</p>
        <div class="flex gap-4">
          <a href="#" class="underline">Privacy</a>
          <a href="#" class="underline">Terms</a>
        </div>
      </footer>
    </div>
  </section>

  <script>
    // Mobile menu toggle
    document.getElementById('menuBtn').addEventListener('click', () => {
      const m = document.getElementById('mobileMenu');
      m.classList.toggle('hidden');
    });

    // Reveal on scroll
    const reveal = () => {
      const els = document.querySelectorAll('[data-reveal]');
      const h = window.innerHeight;
      els.forEach(el => {
        const rect = el.getBoundingClientRect();
        if (rect.top < h - 60) el.classList.add('in');
      });
    };
    window.addEventListener('scroll', reveal);
    window.addEventListener('load', () => { reveal(); document.getElementById('year').textContent = new Date().getFullYear(); });

    // Simple mailto handler
    function sendMail(e){
      e.preventDefault();
      const f = e.target;
      const name = encodeURIComponent(f.name.value);
      const email = encodeURIComponent(f.email.value);
      const message = encodeURIComponent(f.message.value);
      window.location.href = `mailto:hello@yourbrand.com?subject=Website%20Inquiry&body=Name:%20${name}%0AEmail:%20${email}%0A%0A${message}`;
    }
  </script>
</body>
</html>
