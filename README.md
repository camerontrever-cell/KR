# Keyword Suggestion Crawler (local web app)

Paste a URL in the browser, the app crawls internal pages on that site (with limits), extracts readable text, and suggests SEO-style keywords using a simple TF‑IDF ranking.

## Run

1. Install Node.js (Node 18+ recommended).
2. In this folder:

```bash
npm install
npm run dev
```

Open `http://localhost:5173`.

## What it does

- Crawls **only same-origin** links (internal pages).
- Stops early based on limits (to avoid crawling forever):
  - max pages: 30
  - max depth: 3
  - max time: 20 seconds
- Extracts visible text (removes scripts/styles/nav noise as much as possible).
- Produces keyword suggestions (unigrams + bigrams), removing basic stopwords.

## Change crawl limits

Edit `server.js` (the options passed into `analyzeSite()`).

