<p align="center">
  <img src="assets/banner.svg" alt="Scholar Trail" width="100%">
</p>

<h1 align="center">Scholar Trail</h1>

<p align="center">
  A single-file research companion that tracks the papers you read, captures your
  <b>insights</b> and <b>research gaps</b>, and quietly learns your interests so it can
  surface the papers that matter next.
</p>

<p align="center">
  <img alt="single file" src="https://img.shields.io/badge/build-none%20·%20single%20file-e8a35c">
  <img alt="vanilla js" src="https://img.shields.io/badge/stack-vanilla%20JS-6cb2a4">
  <img alt="storage" src="https://img.shields.io/badge/data-local%20only-7aa2d8">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-8b91a7">
</p>

---

## Why

Researchers read constantly but lose the *thinking* — the takeaway from a paper, the
gap it left open, the way it connects to something read three months ago. Scholar Trail
keeps that context in one place and turns it into a working memory: the more you write,
the better it gets at finding relevant work and pointing at open problems.

There is **no build step and no backend** — open one HTML file and everything runs in
your browser. Your notes (and your API key, if you add one) never leave your device.

---

## At a glance

### Quantitative dashboard
Counts, trends, and a live view of the themes the app has learned from your writing.

<p align="center"><img src="assets/dashboard.svg" alt="Dashboard" width="100%"></p>

### Connections graph
Papers auto-link by content + note similarity (TF-IDF cosine). Node size grows with how
much you've written about a paper; line thickness reflects similarity.

<p align="center"><img src="assets/graph.svg" alt="Connections graph" width="85%"></p>

---

## Features

| Area | What it does |
|------|--------------|
| **Discover** | Search **Semantic Scholar, OpenAlex, Crossref, and arXiv** (individually or all at once), de-duplicated across sources, with citation counts. Google Scholar has no public API, so these four — which cover essentially the same corpus — are used instead. A CORS relay is used only as a fallback when a direct browser fetch is blocked. |
| **Learning profile** | Your insight/gap text (weighted highest), titles, and abstracts build a weighted keyword profile. New search results get a **"% match to your profile"** score and are re-ranked accordingly, so results improve as you write. |
| **Insights & gaps** | Timestamped notes per paper, separated into what you *understood* and what the paper *left open*. |
| **Auto-interlinking** | TF-IDF cosine similarity links related papers, shown per-paper and as a draggable **force-directed graph**. |
| **Figures & graphs** | **Clip any figure straight from the paper's open-access PDF** (rendered in-app with PDF.js — works for vector charts too, which image-extraction misses), or upload a screenshot. Then **annotate** with pen, box, arrow, and text. |
| **AI layer (optional)** | With an Anthropic API key, **Claude (`claude-opus-4-8`)** writes paper summaries and explains *why* papers connect. Without a key, it falls back to extractive summarization + TF-IDF similarity — the app is fully functional either way. |
| **Dashboard** | Papers / insights / gaps / links / figures / annotations, papers-by-year, notes activity, top learned themes, recurring gap themes, and most-connected "hub" papers. |
| **Portable** | One-click JSON export / import. All state lives in `localStorage`. |

---

## How the learning works

```
 you read & annotate a paper
            │
            ▼
 insights (×4)  gaps (×4)  title (×2)  abstract (×0.5)
            │
            ▼
   weighted keyword profile  ──►  new search results scored & ranked by match
            │
            ▼
   TF-IDF similarity  ──►  auto-links + connection graph + "related papers"
```

The weights mean the app prioritizes what *you actively think about* (the notes you
write) over what you merely saved.

---

## Architecture

<p align="center"><img src="assets/architecture.svg" alt="Architecture" width="100%"></p>

Everything is one `index.html`: UI, the learning model, the PDF clipper, and the API
adapters. External calls go only to the public scholarly APIs, open-access PDF hosts,
and — if you opt in — the Anthropic API.

---

## Getting started

**Fastest:** download `index.html` and open it in any modern browser. That's it.

**Recommended (avoids occasional file-URL fetch quirks):** serve the folder locally —

```bash
# Python
python -m http.server 4174
# then open http://localhost:4174

# …or Node
npx http-server -p 4174
```

**Optional — enable Claude:** open **Settings**, paste an
[Anthropic API key](https://console.anthropic.com), and Save. The key is stored only in
your browser's `localStorage` and is sent directly to the Anthropic API from your machine.

---

## Privacy

- All papers, notes, and figures are stored in your browser's `localStorage` — nothing
  is uploaded to any server of ours (there is no server).
- Your Anthropic API key stays in `localStorage` and is sent only to Anthropic, only
  when you trigger a summary.
- Use **Export** to back up or move your library between machines.

---

## Roadmap

- [ ] **Knowledge map** — model which topics you've *understood*, auto-generate candidate
      research gaps, and give each paper a **readiness check** ("read these foundational
      papers first"). *(UI scaffolded; logic in progress.)*
- [ ] Citation-graph import to seed connections beyond text similarity.
- [ ] Spaced-review reminders for papers with open gaps.

---

## Tech

Plain HTML/CSS/JavaScript — no framework, no bundler. PDF rendering via
[PDF.js](https://mozilla.github.io/pdf.js/). Optional AI via the Anthropic Messages API.

## License

[MIT](LICENSE) © Naga Harshith
