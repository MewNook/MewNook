<p align="center">
  <img src="./assets/00-mewnook-github-banner.svg" alt="Mewnook — Web &amp; Data Micro-Studio" width="800" />
</p>

<h1 align="center">Mewnook — Web &amp; Data Micro-Studio</h1>

<p align="center">
  <strong>Clean Frontend UI · Layered REST APIs · Reliable Databases · Python Data Pipelines</strong><br/>
  Root-cause debugging, clear written scope, and reproducible handoffs (UTC+7 · TH / EN)
</p>

<p align="center">
  <a href="https://mewnook-portfolio.vercel.app"><strong>Interactive Studio Hub &amp; Bug Labs (TH / EN)</strong></a>
</p>

---

### What We Build & Fix

| Area | Core Stack | Focus |
| :--- | :--- | :--- |
| **Frontend & UI** | React (Vite), Tailwind CSS, daisyUI, Lucide, HTML5/CSS3 | Responsive landing pages, 375px overflow & React bug fixes, data tables |
| **Backend & Bots** | Python (`FastAPI`, `Flask`), Node.js (`Express`), LINE / Telegram API | Layered CRUD APIs, Pydantic/Zod validation, Swagger docs, webhook bots |
| **Database & SQL** | MySQL / MariaDB (`utf8mb4`), SQLite, MongoDB | Normalized DDL scripts, `EXPLAIN`-tuned queries, safe migrations & backups |
| **Scraping & Automation** | Python (`requests`, `BeautifulSoup`, `Playwright`, `pandas`, `openpyxl`), GAS, n8n | Public data extraction, Thai-safe `utf-8-sig` Excel exports, deduplicated alerts |
| **Managed Deploy & Local Docker** | GitHub, GitLab, Vercel, GitHub Pages, Render, Basic Local Docker | Green production builds, clean `.gitignore`/`.env.example`, local container setup |

---

### Pinned Proof Pack Repositories

| Repository | Live Demo | What It Proves |
| :--- | :---: | :--- |
| [**`mewnook-frontend-rescue-lab`**](https://github.com/MewNook/mewnook-frontend-rescue-lab) | [Open Demo](https://mewnook-frontend-rescue-lab.vercel.app) | Before/After slider for 3 real frontend bugs (`375px` overflow, form crash, OG/Vercel build) + full SME storefront |
| [**`mewnook-price-monitor-pipeline`**](https://github.com/MewNook/mewnook-price-monitor-pipeline) | [Open Demo](https://mewnook-price-monitor-pipeline.vercel.app) | Python scraper -> idempotent SQLite store -> SHA-256 deduplicated LINE/Telegram alerts -> `utf-8-sig` Excel -> React dashboard (`4/4` unit tests) |
| [**`mewnook-order-api-db`**](https://github.com/MewNook/mewnook-order-api-db) | Local Swagger (`/docs`) | Layered FastAPI (`Router -> Service -> Repo`), unified error envelopes, `Idempotency-Key`, SQLite & MySQL `utf8mb4` DDL, backup/restore drill (`13` tests) |
| [**`mewnook-data-universe-demo`**](https://github.com/MewNook/mewnook-data-universe-demo) | [Open Demo](https://mewnook-data-universe-demo.vercel.app) | Python ETL pipeline -> zero-framework HTML5 2D Canvas 3-layer graph explorer with CEFR orbits, UK/US dual audio & pinch-zoom |

---

### Mewnook Engineering Quality Floor

1. **Inspect before quoting:** Reproduce the real issue or verify target URLs before committing to a timeline.
2. **Backup before every edit:** Fresh Git branch or database backup before touching existing files.
3. **Zero leaked secrets:** Credentials handled strictly via `.env.example` and self-destructing one-time links, purged 7 days post-warranty.
4. **Honest boundaries:** Every deliverable ships with a clear README, 2 in-scope revisions, and a 7-day bug warranty. We do not take on production Linux VPS ops, live card payment gateways, or private PDPA scraping.
