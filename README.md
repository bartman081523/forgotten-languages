# Forgotten Languages & Reddit Complete Archive

Öffentliches Archiv der **Forgotten Languages**-Website (`https://forgottenlanguages-full.forgottenlanguages.org/`) und der zugehörigen **Reddit-Diskussionen** (Stand: **2026-12-06**).

- **GitHub Pages (alle 10.989+ Seiten direkt durchsuchbar & offen indexierbar):**  
  https://bartman081523.github.io/forgotten-languages/
- **Offene `robots.txt` (ohne Beschränkungen):**  
  https://bartman081523.github.io/forgotten-languages/robots.txt
- **Internet Archive (vollständiger Rohspiegel, alle 15.617 Assets & 8.042 extrahierten Inline-Bilder):**  
  https://archive.org/details/forgotten-languages-archive-2026-12

## Struktur dieses Repositories

- `docs/` (**138 MB**) — Statische Web-Version für GitHub Pages:
  - Alle **10.354** Artikel unter `YYYY/MM/<slug>.html` + **6** statische `/p/`-Seiten + **20** Jahres-Indexseiten (`archive/<YYYY>.html`)
  - Alle **607** archivierten Reddit-Threads (`reddit/r_ForgottenLanguages/` mit 501 Threads / 3.742 Kommentaren und `reddit/related_threads/` mit 106 Threads / 3.271 Kommentaren aus 9 Subreddits)
  - Direkt verlinkte Bild- und Medien-Einbettung (`<img src="https://archive.org/download/forgotten-languages-archive-2026-12/...">`)
  - Offene `robots.txt` (`User-agent: *` / `Allow: /`), `.nojekyll` und vollständige XML-Sitemaps (`sitemap.xml` + `sitemaps/sitemap_1.xml`–`11.xml`)
- `sources/forgotten-languages/feeds/`, `sitemaps/`, `sitemap_urls.json`, `assets_manifest.jsonl` — Vollständige Metadaten, Sitemaps und Asset-Manifeste (die 4,6 GB großen lokalen Roh-HTMLs und Assets in `sources/forgotten-languages/site/` sind über `.gitignore` ausgeschlossen und vollständig im Internet Archive gespiegelt)
- `sources/reddit/` — Vollständige Reddit-Rohdaten (`posts.jsonl`, `comments.jsonl`, `index.json`, gerenderte `threads/*.md`)
