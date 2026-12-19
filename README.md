[index.html](https://github.com/user-attachments/files/36600471/index.html)
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Your Blog</title>
<meta name="theme-color" content="#000000">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">

<!-- ======================================================================
     FILE MAP  (search for these headings with Ctrl+F)
       PART A · STYLES   → colors, fonts, how everything looks
       PART B · PAGE     → the HTML skeleton (header, footer)
       PART C · SETTINGS → blog name, reactions, backend link
       PART D · ABOUT    → your about text + links
       PART E · QUOTES   → your quotes
       PART F · POSTS    → your blog posts and their tags
       PART G · ENGINE   → the code that makes it all work (rarely touch)
     ====================================================================== -->

<!-- ======================= PART A · STYLES ======================= -->
<style>
  /* ---- COLORS: change these and the whole site changes ---- */
  :root{
    --bg:#000;              /* page background */
    --text:#e9e9f2;         /* main text */
    --muted:#80808f;        /* grey small text */
    --purple:#B026FF;       /* neon purple */
    --gold:#FFC83D;         /* gold */
    --green:#00FF9C;        /* neon green */
    --line:#1a1a22;        /* thin borders */
    --mono:'JetBrains Mono',ui-monospace,Menlo,Consolas,monospace;
    --sans:'Inter',system-ui,-apple-system,Segoe UI,sans-serif;
  }

  /* ---- base ---- */
  *{box-sizing:border-box;margin:0;padding:0}
  html{background:var(--bg);scroll-behavior:smooth}
  body{background:var(--bg);color:var(--text);font-family:var(--sans);line-height:1.75;font-size:17px;min-height:100vh;-webkit-font-smoothing:antialiased}
  ::selection{background:var(--purple);color:#000}
  a{color:var(--green);text-decoration:none;transition:.2s}
  a:hover{color:var(--gold);text-shadow:0 0 12px rgba(255,200,61,.6)}
  .wrap{max-width:680px;margin:0 auto;padding:0 24px}

  /* ---- header + navigation ---- */
  header{padding:72px 0 40px;text-align:center}
  .logo{font-family:var(--mono);font-weight:700;font-size:clamp(30px,7vw,46px);letter-spacing:.18em;text-transform:uppercase;background:linear-gradient(90deg,var(--purple),var(--gold),var(--green));-webkit-background-clip:text;background-clip:text;color:transparent;filter:drop-shadow(0 0 14px rgba(176,38,255,.45));display:inline-block}
  .tagline{font-family:var(--mono);font-size:13px;letter-spacing:.3em;color:var(--purple);margin-top:10px;text-transform:lowercase}
  .rule{height:2px;border:0;margin:36px auto 0;max-width:420px;background:linear-gradient(90deg,transparent,var(--purple),var(--gold),var(--green),transparent);box-shadow:0 0 14px rgba(176,38,255,.5)}
  nav{display:flex;justify-content:center;gap:28px;margin-top:26px;font-family:var(--mono);font-size:13px;letter-spacing:.15em;text-transform:uppercase}
  nav a{color:var(--muted)}
  nav a:hover,nav a.active{color:var(--green);text-shadow:0 0 12px rgba(0,255,156,.6)}
  main{padding-bottom:80px;min-height:50vh}
  footer{padding:40px 0 56px;text-align:center;font-family:var(--mono);font-size:12px;letter-spacing:.2em;color:var(--muted);border-top:1px solid var(--line)}
  footer span{color:var(--purple)}

  /* ---- tags (colors are given automatically: purple, gold, green) ---- */
  .tag.c0{--c:var(--purple)}
  .tag.c1{--c:var(--gold)}
  .tag.c2{--c:var(--green)}
  .tag{padding:2px 10px;border:1px solid currentColor;border-radius:999px;font-size:11px;color:var(--c);box-shadow:0 0 8px color-mix(in srgb,var(--c) 35%,transparent);background:none;font-family:var(--mono);text-transform:uppercase;letter-spacing:.12em;line-height:1.6;cursor:pointer;text-decoration:none;transition:.2s}
  .tag:hover{color:var(--c);background:color-mix(in srgb,var(--c) 15%,transparent)}
  .chip{opacity:.5}
  .chip:hover{opacity:1}
  .chip.on{opacity:1;background:var(--c);color:#000;box-shadow:0 0 14px var(--c)}
  .chip.on:hover{color:#000;background:var(--c)}

  /* ---- search bar ---- */
  .search{display:flex;gap:10px;margin-bottom:18px}
  .search input{flex:1;min-width:0;background:#07070c;border:1px solid var(--line);border-radius:10px;padding:13px 16px;color:var(--text);font:15px var(--mono);outline:none;transition:.2s}
  .search input::placeholder{color:#55556a}
  .search input:focus{border-color:var(--purple);box-shadow:0 0 16px rgba(176,38,255,.4)}
  .search button{background:none;border:1px solid var(--line);border-radius:10px;padding:0 16px;color:var(--muted);font:12px var(--mono);letter-spacing:.12em;text-transform:uppercase;cursor:pointer;transition:.2s}
  .search button:hover{color:var(--gold);border-color:var(--gold)}
  .chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:16px}
  .count{font-family:var(--mono);font-size:12px;letter-spacing:.12em;color:var(--muted);text-transform:uppercase;margin-bottom:4px}
  .empty{padding:40px 0;color:var(--muted);font-family:var(--mono);font-size:14px}

  /* ---- quote cards ---- */
  .quote-card{position:relative;margin:0 0 34px;padding:26px 28px 22px 34px;border:1px solid var(--line);border-radius:14px;background:linear-gradient(180deg,#09090f,#000);overflow:hidden}
  .quote-card::before{content:"";position:absolute;left:0;top:0;bottom:0;width:3px;background:linear-gradient(var(--purple),var(--gold),var(--green));box-shadow:0 0 14px var(--purple)}
  .quote-card::after{content:"\201C";position:absolute;right:20px;top:-14px;font:700 120px var(--mono);color:var(--gold);opacity:.12;pointer-events:none}
  .q-text{font-size:20px;line-height:1.55;font-style:italic;color:var(--text);text-shadow:0 0 18px rgba(176,38,255,.25)}
  .q-foot{display:flex;justify-content:space-between;align-items:center;margin-top:16px;font-family:var(--mono);font-size:12px;letter-spacing:.18em;text-transform:uppercase}
  .q-author{color:var(--green)}
  .q-shuffle{background:none;border:0;color:var(--muted);font:inherit;letter-spacing:inherit;text-transform:inherit;cursor:pointer;transition:.2s}
  .q-shuffle:hover{color:var(--gold)}
  .quotes-page .quote-card{margin-bottom:22px}

  /* ---- post list ---- */
  .post{padding:34px 0;border-bottom:1px solid var(--line)}
  .meta{font-family:var(--mono);font-size:12px;letter-spacing:.12em;color:var(--muted);text-transform:uppercase;display:flex;gap:14px;flex-wrap:wrap;align-items:center}
  .post h2{font-size:26px;line-height:1.3;margin:12px 0 10px;font-weight:600}
  .post h2 a{color:var(--text)}
  .post h2 a:hover{color:var(--purple);text-shadow:0 0 16px rgba(176,38,255,.7)}
  .excerpt{color:#a8a8b8}
  .more{display:inline-block;margin-top:14px;font-family:var(--mono);font-size:13px;letter-spacing:.1em}

  /* ---- single post ---- */
  article h1{font-size:clamp(30px,6vw,40px);line-height:1.2;margin:16px 0 28px;font-weight:600;text-shadow:0 0 22px rgba(176,38,255,.35)}
  article .body p{margin-bottom:22px}
  article .body h3{font-size:21px;margin:36px 0 14px;color:var(--gold);font-weight:600}
  article .body blockquote{border-left:2px solid var(--purple);padding:4px 0 4px 20px;margin:26px 0;color:#c4c4d4;font-style:italic;box-shadow:-6px 0 14px -8px var(--purple)}
  article .body code{font-family:var(--mono);font-size:.88em;background:#0d0d14;color:var(--green);padding:2px 7px;border-radius:5px;border:1px solid var(--line)}
  article .body pre{background:#07070c;border:1px solid var(--line);border-radius:10px;padding:18px;overflow-x:auto;margin:24px 0}
  article .body pre code{background:none;border:0;padding:0}
  article .body ul{margin:0 0 22px 22px}
  article .body li{margin-bottom:6px}
  .back{display:inline-block;margin-top:40px;font-family:var(--mono);font-size:13px;letter-spacing:.1em}

  /* ---- reactions ---- */
  .react{margin-top:48px;padding-top:28px;border-top:1px solid var(--line)}
  .react-title{font:12px var(--mono);letter-spacing:.2em;text-transform:uppercase;color:var(--muted);margin-bottom:14px}
  .react-row{display:flex;gap:10px;flex-wrap:wrap}
  .rx{display:flex;align-items:center;gap:8px;background:#07070c;border:1px solid var(--line);border-radius:999px;padding:8px 16px;color:var(--text);font:14px var(--mono);cursor:pointer;transition:.2s}
  .rx:hover{border-color:var(--purple);box-shadow:0 0 14px rgba(176,38,255,.4);transform:translateY(-2px)}
  .rx.on{border-color:var(--green);color:var(--green);box-shadow:0 0 16px rgba(0,255,156,.45)}
  .rx-e{font-size:18px}

  /* ---- about page ---- */
  .about h1{font-size:30px;margin-bottom:20px;font-weight:600}
  .about p{margin-bottom:20px;color:#c4c4d4}
  .links{display:flex;gap:22px;font-family:var(--mono);font-size:13px;letter-spacing:.1em;margin-top:10px}

  /* ---- little page-in animation ---- */
  .fade{animation:fade .45s ease both}
  @keyframes fade{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
  @media (prefers-reduced-motion:reduce){.fade{animation:none}html{scroll-behavior:auto}}
</style>
</head>

<!-- ======================= PART B · PAGE SKELETON ======================= -->
<body>
<div class="wrap">
  <header>
    <a class="logo" href="#/" id="logo"></a>
    <div class="tagline" id="tagline"></div>
    <hr class="rule">
    <nav>
      <a href="#/"       data-nav="home">Posts</a>
      <a href="#/quotes" data-nav="quotes">Quotes</a>
      <a href="#/about"  data-nav="about">About</a>
    </nav>
  </header>

  <main id="app"></main>

  <footer>© <span id="year"></span> · written by <span id="author"></span></footer>
</div>

<script>
/* ======================= PART C · SETTINGS =======================
   Basic info about your blog. Just change the text between the quotes. */
const SETTINGS = {
  name:    "Your Blog",                        // shows in the header and the browser tab
  tagline: "thoughts · notes · experiments",   // small text under the name
  author:  "you",                              // shows in the footer

  /* REACTIONS (what people can click under a post).
     - To ADD one:    copy a line, give it a new unique id + an emoji.
     - To REMOVE one: delete its line.
     - To RENAME one: change the "label" (the id should stay the same,
       otherwise old votes stop counting).
     Each person gets ONE reaction per post (they can switch or undo it). */
  reactions: [
    { id: "fire",  emoji: "🔥", label: "fire"        },
    { id: "heart", emoji: "💜", label: "love"        },
    { id: "mind",  emoji: "🤯", label: "mind blown"  },
    { id: "laugh", emoji: "😂", label: "funny"       }
  ],

  /* REACTIONS BACKEND (so everyone sees the same counts).
     GitHub Pages can't store data by itself, so reactions use a free
     Firebase Realtime Database. Paste its URL here, like:
        "https://my-blog-default-rtdb.firebaseio.com"
     Leave it as "" and reactions still work, but only on the visitor's own
     browser (nobody else sees the counts). Setup steps are in the chat. */
  firebaseUrl: ""
};

/* ======================= PART D · ABOUT PAGE =======================
   Plain HTML inside the backticks. Add as many <p> paragraphs as you like. */
const ABOUT = {
  html: `
    <p>Hi, I'm you. Write two or three lines about yourself and what this blog is about.</p>
    <p>Keep it short. Minimal looks better.</p>
  `,
  links: [                                         // add/remove links here
    { label: "GitHub", url: "https://github.com/yourname" },
    { label: "Email",  url: "mailto:you@example.com" }
  ]
};

/* ======================= PART E · QUOTES =======================
   One random quote shows on the home page (click ↻ to shuffle).
   All of them are listed on the Quotes page.
   - To ADD one:    copy a { ... }, line and edit it.
   - To REMOVE one: delete its { ... }, line. */
const QUOTES = [
  { text: "Replace this with a quote you love.",       author: "Someone" },
  { text: "Add as many quotes as you want.",           author: "You"     },
  { text: "Small and simple beats big and messy.",     author: "Anonymous" }
];

/* ======================= PART F · POSTS =======================
   HOW TO ADD A POST
     1. Copy one whole { ... }, block below.
     2. Paste it at the TOP of the list (newest first).
     3. Change slug, title, date, tags, excerpt and body.
   FIELDS
     slug    → the post's web address. Lowercase, dashes, no spaces,
               must be UNIQUE, and never change it later (reactions are tied to it).
     date    → YYYY-MM-DD
     tags    → a list like ["essay", "writing"]
     excerpt → short teaser shown on the home page
     body    → the full post, written as HTML inside the backticks
   TAGS
     There is no separate tag list. Tags are collected automatically from
     the posts. To add a tag, type it in a post's tags. To remove a tag,
     delete it from the posts that have it. When no post uses it, it
     disappears from the filter chips by itself.
   SEARCH
     Search matches title, date and tags. A post only shows if it matches
     EVERYTHING selected, so a post with only one of two chosen tags is hidden. */
const POSTS = [
  {
    slug: "my-newest-post",
    title: "My Newest Post",
    date: "2026-12-20",
    tags: ["essay", "writing"],
    excerpt: "A one or two line teaser that shows up on the home page.",
    body: `
      <p>This is the first paragraph. Normal HTML works: <strong>bold</strong>, <em>italic</em>, <a href="https://github.com">links</a> and <code>inline code</code>.</p>
      <h3>A subheading</h3>
      <p>Another paragraph under the subheading.</p>
      <blockquote>A quote or key idea goes here.</blockquote>
      <pre><code>console.log("code blocks work too");</code></pre>
      <ul>
        <li>Lists work</li>
        <li>Like this</li>
      </ul>
    `
  },
  {
    slug: "second-post",
    title: "A Second Post",
    date: "2026-12-12",
    tags: ["notes", "writing"],
    excerpt: "Short notes from the week.",
    body: `<p>Write your second post here.</p>`
  },
  {
    slug: "third-post",
    title: "A Third Post",
    date: "2026-12-01",
    tags: ["idea", "notes"],
    excerpt: "An idea worth keeping.",
    body: `<p>Write your third post here.</p>`
  }
];

/* ======================= PART G · ENGINE =======================
   Everything below makes the site work. You can leave it alone. */

const app = document.getElementById("app");

/* ---------- small helpers ---------- */
// makes text safe to put inside HTML
const esc = s => String(s).replace(/[&<>"]/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" }[c]));
// "2026-12-20" → "Dec 20, 2026"
const fmt = d => new Date(d + "T00:00:00").toLocaleDateString("en-US", { year: "numeric", month: "short", day: "numeric" });
// "2026-12-20" → "Sunday, December 20, 2026" (so searching "december" or "sunday" works)
const longDate = d => new Date(d + "T00:00:00").toLocaleDateString("en-US", { year: "numeric", month: "long", day: "numeric", weekday: "long" });

/* ---------- tags are built automatically from the posts ---------- */
POSTS.forEach(p => { p.tags = (p.tags || []).map(t => String(t).trim()).filter(Boolean); });
const ALL_TAGS = [...new Set(POSTS.flatMap(p => p.tags))].sort((a, b) => a.localeCompare(b));
const tagClass = {};                                   // gives every tag a color: c0 / c1 / c2
ALL_TAGS.forEach((t, i) => { tagClass[t] = "c" + (i % 3); });

/* what is currently typed / selected in the search area */
const state = { q: "", tags: [] };

/* ---------- apply SETTINGS to the page ---------- */
function applySettings() {
  document.getElementById("logo").textContent = SETTINGS.name;
  document.getElementById("tagline").textContent = SETTINGS.tagline;
  document.getElementById("author").textContent = SETTINGS.author;
  document.getElementById("year").textContent = new Date().getFullYear();
}

/* ============ POST LIST + SEARCH ============ */

// the date + tags line above a post. asLinks=true makes tags links (used inside a post)
function metaRow(p, asLinks) {
  const tags = p.tags.map(t => asLinks
    ? `<a class="tag ${tagClass[t]}" href="#/tag/${encodeURIComponent(t)}">${esc(t)}</a>`
    : `<button type="button" class="tag ${tagClass[t]}" data-tag="${esc(t)}">${esc(t)}</button>`
  ).join("");
  return `<div class="meta"><span>${fmt(p.date)}</span>${tags}</div>`;
}

/* Decides if a post is shown. It must pass EVERY check:
   1) every selected tag chip is on the post
   2) every #tag typed in the search bar matches a tag on the post
   3) every normal word typed is found in the title, date or tags */
function matches(p) {
  const tokens = state.q.toLowerCase().split(/\s+/).filter(Boolean);
  const hashTags = tokens.filter(t => t.startsWith("#") && t.length > 1).map(t => t.slice(1));
  const words = tokens.filter(t => !t.startsWith("#"));
  const ptags = p.tags.map(t => t.toLowerCase());

  if (!state.tags.every(t => ptags.includes(t.toLowerCase()))) return false;   // 1
  if (!hashTags.every(h => ptags.some(t => t.startsWith(h)))) return false;    // 2
  const hay = [p.title, p.date, fmt(p.date), longDate(p.date), ...p.tags].join(" ").toLowerCase();
  return words.every(w => hay.includes(w));                                    // 3
}

// redraws only the list of posts (so the search box keeps focus while typing)
function renderList() {
  const res = POSTS.filter(matches);
  const filtering = state.q.trim() || state.tags.length;
  document.getElementById("count").textContent = filtering ? `${res.length} of ${POSTS.length} posts` : `${POSTS.length} posts`;
  document.getElementById("list").innerHTML = res.length ? res.map(p => `
    <section class="post">
      ${metaRow(p)}
      <h2><a href="#/post/${p.slug}">${esc(p.title)}</a></h2>
      <p class="excerpt">${esc(p.excerpt)}</p>
      <a class="more" href="#/post/${p.slug}">read →</a>
    </section>`).join("")
    : `<p class="empty">No posts match all of those filters.</p>`;
  document.querySelectorAll("#chips .chip").forEach(c => c.classList.toggle("on", state.tags.includes(c.dataset.tag)));
}

function toggleTag(t) {
  state.tags = state.tags.includes(t) ? state.tags.filter(x => x !== t) : [...state.tags, t];
  renderList();
}

/* ============ QUOTES ============ */
function quoteHTML(q, withShuffle) {
  return `
    <div class="quote-card">
      <p class="q-text">${esc(q.text)}</p>
      <div class="q-foot">
        <span class="q-author">— ${esc(q.author)}</span>
        ${withShuffle ? `<button type="button" class="q-shuffle" id="shuffle">↻ shuffle</button>` : ""}
      </div>
    </div>`;
}

let lastQuote = -1;
function pickQuote() {
  if (QUOTES.length < 2) return 0;
  let i; do { i = Math.floor(Math.random() * QUOTES.length); } while (i === lastQuote);
  return (lastQuote = i);
}

/* ============ PAGES ============ */
function home() {
  document.title = SETTINGS.name;
  const quote = QUOTES.length ? `<div id="quote">${quoteHTML(QUOTES[pickQuote()], true)}</div>` : "";
  app.innerHTML = `
    <div class="fade">
      ${quote}
      <div class="search">
        <input id="q" type="search" placeholder="search title, date or #tag" autocomplete="off" spellcheck="false" value="${esc(state.q)}">
        <button id="reset" type="button">reset</button>
      </div>
      <div class="chips" id="chips">
        ${ALL_TAGS.map(t => `<button type="button" class="tag chip ${tagClass[t]}" data-tag="${esc(t)}">${esc(t)}</button>`).join("")}
      </div>
      <div class="count" id="count"></div>
      <div id="list"></div>
    </div>`;

  const input = document.getElementById("q");
  input.addEventListener("input", () => { state.q = input.value; renderList(); });
  document.getElementById("reset").addEventListener("click", () => {
    state.q = ""; state.tags = []; input.value = ""; renderList(); input.focus();
  });
  document.getElementById("chips").addEventListener("click", e => {
    const b = e.target.closest("[data-tag]"); if (b) toggleTag(b.dataset.tag);
  });
  document.getElementById("list").addEventListener("click", e => {
    const b = e.target.closest("button[data-tag]"); if (b) toggleTag(b.dataset.tag);
  });
  const quoteBox = document.getElementById("quote");
  if (quoteBox) quoteBox.addEventListener("click", e => {
    if (e.target.closest("#shuffle")) quoteBox.innerHTML = quoteHTML(QUOTES[pickQuote()], true);
  });
  renderList();
}

function single(slug) {
  const p = POSTS.find(x => x.slug === slug);
  if (!p) return notFound();
  document.title = p.title + " · " + SETTINGS.name;
  app.innerHTML = `
    <article class="fade">
      ${metaRow(p, true)}
      <h1>${esc(p.title)}</h1>
      <div class="body">${p.body}</div>
      <div class="react" id="react"></div>
      <a class="back" href="#/">← all posts</a>
    </article>`;
  renderReactions(p.slug);
}

function quotesPage() {
  document.title = "Quotes · " + SETTINGS.name;
  app.innerHTML = `<section class="quotes-page fade">${QUOTES.map(q => quoteHTML(q, false)).join("") || '<p class="empty">No quotes yet.</p>'}</section>`;
}

function about() {
  document.title = "About · " + SETTINGS.name;
  app.innerHTML = `
    <section class="about fade">
      <h1>About</h1>
      ${ABOUT.html}
      <div class="links">${ABOUT.links.map(l => `<a href="${l.url}">${esc(l.label)}</a>`).join("")}</div>
    </section>`;
}

function notFound() {
  document.title = "Not found · " + SETTINGS.name;
  app.innerHTML = `<section class="about fade"><h1>Nothing here</h1><p>That page doesn't exist.</p><a class="back" href="#/">← all posts</a></section>`;
}

/* ============ REACTIONS ============
   One reaction per person per post:
   - every browser gets a random private ID (saved in localStorage)
   - the vote is stored as  reactions/<post>/<reaction>/<that ID> = true
   - picking another reaction MOVES the vote, clicking the same one REMOVES it
   Honest limit: this is one per BROWSER, not one per human. Someone who clears
   their browser data or uses a private window can vote again. (Real
   one-per-person needs a login, e.g. GitHub comments via giscus.) */

let memoryId = null;
function voterId() {
  try {
    let id = localStorage.getItem("blog_voter");
    if (!id) {
      id = (crypto.randomUUID ? crypto.randomUUID() : Date.now() + Math.random().toString(36).slice(2)).replace(/[^a-z0-9]/gi, "");
      localStorage.setItem("blog_voter", id);
    }
    return id;
  } catch (e) {
    return memoryId || (memoryId = "m" + Math.random().toString(36).slice(2));   // storage blocked
  }
}
function getMine() { try { return JSON.parse(localStorage.getItem("blog_mine") || "{}"); } catch (e) { return {}; } }
function saveMine(m) { try { localStorage.setItem("blog_mine", JSON.stringify(m)); } catch (e) {} }

const dbUrl = () => (SETTINGS.firebaseUrl || "").replace(/\/$/, "");

// how many votes each reaction has on a post
async function fetchCounts(slug) {
  const counts = {};
  SETTINGS.reactions.forEach(r => counts[r.id] = 0);
  if (!dbUrl()) {                                      // no backend: only count my own vote
    const mine = getMine()[slug];
    if (mine in counts) counts[mine] = 1;
    return counts;
  }
  const data = (await (await fetch(`${dbUrl()}/reactions/${slug}.json`)).json()) || {};
  for (const id in counts) counts[id] = data[id] ? Object.keys(data[id]).length : 0;
  return counts;
}

// add (on=true) or remove (on=false) my vote in the database
async function sendVote(slug, reactionId, on) {
  if (!dbUrl()) return;
  await fetch(`${dbUrl()}/reactions/${slug}/${reactionId}/${voterId()}.json`, {
    method: on ? "PUT" : "DELETE",
    body: on ? "true" : undefined
  });
}

async function renderReactions(slug) {
  const box = document.getElementById("react");
  if (!box || !SETTINGS.reactions.length) return;

  let counts = {};
  SETTINGS.reactions.forEach(r => counts[r.id] = 0);
  try { counts = await fetchCounts(slug); } catch (e) { /* offline: show zeros */ }

  const draw = () => {
    const mine = getMine()[slug];
    box.innerHTML = `
      <div class="react-title">react</div>
      <div class="react-row">
        ${SETTINGS.reactions.map(r => `
          <button type="button" class="rx ${mine === r.id ? "on" : ""}" data-id="${r.id}" title="${esc(r.label)}">
            <span class="rx-e">${r.emoji}</span><span>${counts[r.id]}</span>
          </button>`).join("")}
      </div>`;
  };
  draw();

  box.onclick = async e => {
    const b = e.target.closest(".rx"); if (!b) return;
    const id = b.dataset.id, mine = getMine(), prev = mine[slug];

    if (prev === id) {                                 // clicked the same one → undo
      counts[id] = Math.max(0, counts[id] - 1);
      delete mine[slug];
    } else {                                           // new pick → move my vote
      if (prev) counts[prev] = Math.max(0, counts[prev] - 1);
      counts[id]++;
      mine[slug] = id;
    }
    saveMine(mine);
    draw();                                            // update the screen right away

    try {                                              // then save to the database
      if (prev) await sendVote(slug, prev, false);
      if (prev !== id) await sendVote(slug, id, true);
    } catch (err) { /* if it fails, the real count appears next time the page loads */ }
  };
}

/* ============ ROUTER (decides which page to show from the web address) ============ */
function route() {
  const h = location.hash.replace(/^#\/?/, "");
  const [page, arg] = h.split("/");

  document.querySelectorAll("[data-nav]").forEach(a => {
    const active = (page === "about" && a.dataset.nav === "about") ||
                   (page === "quotes" && a.dataset.nav === "quotes") ||
                   (page !== "about" && page !== "quotes" && a.dataset.nav === "home");
    a.classList.toggle("active", active);
  });

  if (page === "post") single(arg);
  else if (page === "tag") {                           // clicked a tag inside a post
    state.tags = [decodeURIComponent(arg || "")];
    state.q = "";
    history.replaceState(null, "", "#/");
    home();
  }
  else if (page === "quotes") quotesPage();
  else if (page === "about") about();
  else home();
  window.scrollTo(0, 0);
}

applySettings();
window.addEventListener("hashchange", route);
route();
</script>
</body>
</html>
