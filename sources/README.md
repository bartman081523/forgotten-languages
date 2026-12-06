# Sources Archive

Archiv-Klon der öffentlichen **Forgotten Languages**-Website (`https://forgottenlanguages-full.forgottenlanguages.org/`) sowie der zugehörigen **Reddit-Diskussionen** (Stand: **2026-12-06**).

> Hinweis: `https://www.forgottenlanguages.org/` leitet per HTTP 302 auf den Google/Blogger-Login (`blogger.com/blogin`) weiter (einladungsgeschützter Bereich). Alle öffentlich zugänglichen Artikel, Indexseiten und Medien liegen auf `forgottenlanguages-full.forgottenlanguages.org` und sind hier vollständig geklont.

## 1. Forgotten Languages (`forgotten-languages/`)

- `site/index.html` — Startseite
- `site/p/` — 6 statische Seiten (`blog-page_19.html`, `blog-page_22.html`, `books-2021.html`, `books-2022-2024.html`, `books-by-title-2008-2019.html`, `fl-sitemap.html`)
- `site/<YYYY>/<MM>/<slug>.html` — **10.354** Beitragsseiten aus allen 13 Sitemaps (`0` fehlend, `0` fehlerhaft/abgeschnitten)
- `site/assets/` — **15.617** heruntergeladene eingebettete Bilder, Grafiken und CSS-Dateien (von 15.821 gefundenen URLs; 204 externe/historische URLs lieferten HTTP 404/400 oder DNS-/TLS-Fehler, dokumentiert in `assets_manifest.jsonl`)
- `feeds/posts_metadata.jsonl` — Strukturierte Metadaten zu allen **10.354** Beiträgen (URL, relativer Dateipfad, Titel, Veröffentlichungsdatum, Labels, Autor, HTML-Größe)
- `feeds/pages.json` — Blogger-Pages-Feed
- `sitemap.xml`, `sitemaps/sitemap_page_1.xml` .. `sitemap_page_13.xml`, `sitemap_urls.json`, `robots.txt`
- `assets_manifest.jsonl`, `asset_urls.json`, `progress.json`

## 2. Reddit-Diskussionen (`reddit/`)

Archiviert über Arctic Shift (`arctic-shift.photon-reddit.com`) mit vollständigen Post-Metadaten (JSONL) und verschachtelten Kommentar-Bäumen als Markdown (`threads/*.md`):

### `reddit/r_ForgottenLanguages/`
- **501** Posts (`posts.jsonl`) und **3.742** Kommentare (`comments.jsonl`) von 2016 bis Dezember 2026
- **501** gerenderte Thread-Dateien in `threads/` + `index.json` + `subreddit_about.json`

### `reddit/related_threads/`
- **106** Posts (`posts.jsonl`) und **3.271** Kommentare (`comments.jsonl`) mit Bezug zu *Forgotten Languages* aus weiteren Subreddits:
  - `r/UFOs` (56), `r/conspiracy` (21), `r/HighStrangeness` (17), `r/linguistics` (3), `r/InternetMysteries` (3), `r/occult` (2), `r/ARG` (2), `r/mystery` (1), `r/cryptography` (1)
- **106** gerenderte Thread-Dateien in `threads/` + `index.json`
- Gesamtübersicht in `reddit/summary.json`
