<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>YourSiteName - Helpful articles & guides</title>
  <meta name="description" content="Helpful how-to guides, reviews, and tips. Built to be AdSense-ready with privacy & contact pages.">
  <meta name="theme-color" content="#111827">
  <!-- Replace the following with your own site URL and favicon -->
  <link rel="icon" href="data:,">  <!-- SEO OpenGraph -->  <meta property="og:title" content="YourSiteName">
  <meta property="og:description" content="Helpful how-to guides, reviews, and tips.">
  <meta property="og:type" content="website">  <style>
    :root{--bg:#0f1724;--card:#0b1220;--muted:#9ca3af;--accent:#10b981}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Arial,sans-serif;margin:0;background:linear-gradient(180deg,#071024 0%,#0b1220 100%);color:#e6eef6}
    header{padding:18px 20px;display:flex;align-items:center;gap:18px}
    .brand{font-weight:700;font-size:18px}
    nav a{color:var(--muted);text-decoration:none;margin-right:12px}
    .container{max-width:980px;margin:18px auto;padding:0 16px}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:18px}
    .card{background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));padding:16px;border-radius:12px}
    article h1{margin-top:0}
    .post{padding:12px 0;border-bottom:1px dashed rgba(255,255,255,0.03)}
    .small{color:var(--muted);font-size:13px}
    footer{padding:28px 0;text-align:center;color:var(--muted)}
    .btn{background:var(--accent);color:#042018;padding:8px 12px;border-radius:8px;text-decoration:none;font-weight:600}
    .ad-placeholder{background:rgba(255,255,255,0.03);border:1px dashed rgba(255,255,255,0.06);padding:12px;text-align:center;border-radius:8px;color:var(--muted)}
    @media(max-width:900px){.grid{grid-template-columns:1fr}.container{padding:0 12px}}
  </style></head>
<body>
  <header>
    <div class="brand" onclick="navigateTo('home')" style="cursor:pointer">YourSiteName</div>
    <nav style="margin-left:auto">
      <a href="#home" onclick="navigateTo('home')">Home</a>
      <a href="#about" onclick="navigateTo('about')">About</a>
      <a href="#privacy" onclick="navigateTo('privacy')">Privacy</a>
      <a href="#contact" onclick="navigateTo('contact')">Contact</a>
    </nav>
  </header>  <main class="container">
    <div id="view" class="grid">
      <!-- left: content -->
      <section id="content" class="card" style="min-height:320px"></section><!-- right: sidebar -->
  <aside class="card">
    <div style="margin-bottom:12px"><strong>Get updates</strong></div>
    <form id="emailForm" onsubmit="subscribe(event)">
      <input id="email" placeholder="Your email" style="width:100%;padding:8px;border-radius:8px;border:0;background:rgba(255,255,255,0.02);color:inherit" required>
      <div style="height:10px"></div>
      <button class="btn" style="width:100%">Subscribe</button>
    </form>
    <div style="height:16px"></div>
    <div class="ad-placeholder">Ad placeholder (paste AdSense/Ad code here after approval)</div>
    <div style="height:18px"></div>
    <div class="small">Popular posts</div>
    <div id="popular" class="small" style="margin-top:8px"></div>
  </aside>
</div>

  </main>  <footer>
    <div class="container card" style="max-width:980px;margin:0 auto">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
        <div>© <span id="year"></span> YourSiteName</div>
        <div class="small">Built for quick AdSense approval • Replace content & privacy before applying</div>
      </div>
    </div>
  </footer>  <script>
    // --- SAMPLE CONTENT STORE ---
    const POSTS = [
      {
        id:'how-to-start-blog',
        title:'How to start a blog that earns with Google AdSense',
        excerpt:'Step-by-step guide to launch a WordPress or static site and apply for AdSense.',
        content:`<h2>Quick start</h2>
        <p>Pick a niche, publish original posts, add About/Contact/Privacy, then apply for AdSense.</p>
        <h3>Checklist</h3><ul><li>10+ quality posts</li><li>Privacy policy</li><li>Mobile-friendly layout</li></ul>`
      },
      {
        id:'best-phones-2025',
        title:'Best budget phones to buy (2025) — Nigeria picks',
        excerpt:'Affordable phones with great battery life and cameras.',
        content:'<p>Short reviews, price ranges, and affiliate links (replace with your affiliate IDs).</p>'
      }
    ];

    // Utility: render list of posts
    function renderHome(){
      const el = document.getElementById('content');
      el.innerHTML = `<h1>Welcome — YourSiteName</h1><p class="small">Helpful guides, reviews, and how-tos. Built to be AdSense-ready.</p>`;
      POSTS.forEach(p=>{
        const node = document.createElement('div');
        node.className='post';
        node.innerHTML = `<h3><a href=\"#post:${p.id}\" onclick=\"navigateTo('post','${p.id}')\" style=\"color:inherit;text-decoration:none\">${p.title}</a></h3><div class=\"small\">${p.excerpt}</div>`;
        el.appendChild(node);
      });
    }

    function renderPost(id){
      const post = POSTS.find(p=>p.id===id);
      if(!post){navigateTo('home');return}
      const el = document.getElementById('content');
      el.innerHTML = `<article><h1>${post.title}</h1><div class=\"small\">Published • <span id=\"pubdate\">1 Nov 2025</span></div><div>${post.content}</div></article>`;
    }

    function renderAbout(){
      const el = document.getElementById('content');
      el.innerHTML = `<h1>About</h1><p class=\"small\">YourSiteName helps people with practical guides. Replace this with your story. Include contact info and your real name or business name for trust.</p>`;
    }

    function renderPrivacy(){
      const el = document.getElementById('content');
      el.innerHTML = `<h1>Privacy Policy</h1>
      <p class=\"small\">This site uses third-party advertising networks (for example, Google AdSense) that may use cookies to serve ads. We do not sell personal data. Replace & customize this policy before applying to AdSense.</p>
      <h3>Data collection</h3>
      <p class=\"small\">We collect email addresses when users subscribe. You should add details on cookie use and how to opt out.</p>`;
    }

    function renderContact(){
      const el = document.getElementById('content');
      el.innerHTML = `<h1>Contact</h1><p class=\"small\">Email: your@email.com (replace)</p>`;
    }

    // Simple hash router
    function navigateTo(page, arg){
      if(page==='home'){renderHome(); location.hash='home'}
      else if(page==='about'){renderAbout(); location.hash='about'}
      else if(page==='privacy'){renderPrivacy(); location.hash='privacy'}
      else if(page==='contact'){renderContact(); location.hash='contact'}
      else if(page==='post'){renderPost(arg); location.hash='post:'+arg}
      window.scrollTo(0,0);
      updatePopular();
    }

    function updatePopular(){
      const el = document.getElementById('popular');
      el.innerHTML = POSTS.slice(0,3).map(p=>`<div><a href=\"#post:${p.id}\" onclick=\"navigateTo('post','${p.id}')\" style=\"color:inherit;text-decoration:none\">${p.title}</a></div>`).join('');
    }

    function subscribe(e){e.preventDefault();const email=document.getElementById('email').value;alert('Thanks — subscription saved: '+email);document.getElementById('email').value=''}

    // init
    document.getElementById('year').textContent = new Date().getFullYear();
    if(location.hash.startsWith('#post:')){const id=location.hash.split(':')[1];renderPost(id)}
    else if(location.hash){navigateTo(location.hash.replace('#',''))}
    else navigateTo('home');

    // --- ADSENSE NOTES ---
    // When approved, paste your AdSense <script> tag in <head> and ad unit code inside the .ad-placeholder div(s).
    // Example (DO NOT paste until AdSense approval):
    // <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>// <ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-XXXXXXXX" data-ad-slot="YYYYYYYY" data-ad-format="auto"></ins>
// <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>

// --- END ---

  </script>
</body>
</html>
