<div align="center">

# Amine Mabrouk

**Full-stack engineer in Tunis, Tunisia.** I take web products from an empty repository to a live URL: database schema, API, interface, payments, and the CI that keeps it running.

<a href="mailto:amx72001@gmail.com"><img src="https://img.shields.io/badge/Available_for_freelance-2ea44f?style=flat-square&logo=gmail&logoColor=white" alt="Available for freelance work" /></a>
&nbsp;
<a href="https://my-portfolio-seven-chi-94.vercel.app"><img src="https://img.shields.io/badge/Portfolio-4f46e5?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
&nbsp;
<a href="https://www.linkedin.com/in/amine-mabroukk/"><img src="https://img.shields.io/badge/LinkedIn-181717?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

</div>

## What I do, end to end

Projects lose requirements when work passes from a designer to a frontend developer, to a backend developer, to whoever deploys. I do every stage myself, so nothing is lost between them.

**Schema → API → interface → payments → CI → deploy → handover.**

One person is accountable for the whole product, and every week you get a live URL you can open and judge.

I use AI where it helps. The architecture, the tests, the security boundaries and the decisions about what your product needs are mine, and I document them in the repository.

## What I can build for you

| You need | What I deliver |
|---|---|
| **A product, from zero** | Schema and migrations, authentication, role-based access, API, interface and deploy. You get working software in weeks. |
| **A dashboard on live data** | WebSocket and market feeds, charts, alerts, and caching that survives real traffic. |
| **AI inside your product** | Chat assistants and RAG that cite their sources, with streaming answers. |
| **An online store that takes money** | Stripe checkout, orders, admin fulfillment, verified reviews and stock handling, including the admin screens nobody enjoys building. |
| **Arabic and RTL products** | Right-to-left interfaces and Tunisian market constraints handled from the first screen. |
| **An app that stays cheap to run** | Cloudflare Workers and D1, serverless deploys, Docker on a VPS when you need it, and CI that catches breakage before your users do. |

## Selected work

These products are live, and the source is public for most of them. Each card links to the running app.

### BudgetIQ, an AI finance app

*Type a sentence and the budget updates itself.*

Budget apps fail because logging every expense is tedious, and most people quit in the second week. A conversational assistant turns "I spent 45 dinars on groceries" into a confirmed transaction and an updated dashboard. The app tracks income, expenses and assets, plans a salary, and handles several currencies. Row-level security in PostgreSQL keeps each user's data separate, and you can self-host it against your own Supabase project.

`Next.js 16` · `React 19` · `Supabase + RLS` · `Gemini / OpenRouter` · `Recharts`

<a href="https://budget-iq-smoky.vercel.app"><img src="https://img.shields.io/badge/Live_demo-4f46e5?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a>
&nbsp;
<a href="https://github.com/AmineMabrouk17/BudgetIQ"><img src="https://img.shields.io/badge/Source-181717?style=flat-square&logo=github&logoColor=white" alt="Source Code" /></a>

---

### Crypto and Stocks, a live market terminal

*It shows live prices without polling.*

Most market dashboards poll a public API every few seconds and fall apart under real traffic. Here crypto prices stream from Binance over WebSockets, and server-side proxies serve Yahoo Finance quotes for stocks and ETFs. The terminal draws live charts, keeps price alerts in the browser, and shows crowd odds from Polymarket. A separate Rust service runs on a VPS, and the repository carries ADRs, a glossary and a decision log so the reasoning survives.

`Next.js` · `WebSocket` · `Rust` · `Turborepo` · `lightweight-charts` · `Vitest`

<a href="https://crypto-stocks-web-taupe.vercel.app"><img src="https://img.shields.io/badge/Live_demo-4f46e5?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a>
&nbsp;
<a href="https://github.com/AmineMabrouk17/crypto-stocks"><img src="https://img.shields.io/badge/Source-181717?style=flat-square&logo=github&logoColor=white" alt="Source Code" /></a>

---

### Cast n Cue, an edge-hosted app

*I built it because the existing tool annoyed me.*

Trackers make episode-level watchlists painful, and most of them need a server you pay for. Cast n Cue tracks episodes, searches TMDB and Trakt, and takes half-star ratings. Private notes autosave while you type, and a roulette picks what to watch next. The app runs on Cloudflare Workers and D1 with Better Auth, so it stays fast and cheap at any traffic level.

`Next.js` · `Cloudflare Workers` · `D1` · `Better Auth`

<a href="https://cast-cue.cast-cue.workers.dev"><img src="https://img.shields.io/badge/Live_demo-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Live Demo" /></a>
&nbsp;
<a href="https://github.com/AmineMabrouk17/Cast-Cue"><img src="https://img.shields.io/badge/Source-181717?style=flat-square&logo=github&logoColor=white" alt="Source Code" /></a>

---

### Folia, a private reading library

*Your books and your notes stay in your own account.*

Reading apps usually want your notes in a social feed. Folia keeps the library private: reading progress, highlights, bookmarks and multi-sentence selections save as you select them. Private PDFs up to 20 MB go to R2 and open in the browser viewer. The reader offers daylight, warm paper and night themes, keyboard shortcuts, and a text export for notes. D1 and Drizzle hold the data, and Better Auth keeps each person's library separate.

`TanStack Start` · `React 19` · `Cloudflare Workers` · `D1 + Drizzle` · `R2` · `Better Auth`

<a href="https://folia.cast-cue.workers.dev"><img src="https://img.shields.io/badge/Live_demo-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Live Demo" /></a>

---

### Smart-Paste Notebook, a clipboard-first notebook

*Paste Markdown, HTML, an image or a video link and it becomes a saved block.*

A copied table, chart or snippet usually dies in the clipboard: note apps ask you to pick a block type, and the save step is easy to forget. Smart-Paste Notebook is built around one gesture. Paste anywhere and a global engine detects Markdown, HTML, an image or a YouTube link, renders it as a block, and auto-saves to Supabase 600 ms later. Pasted HTML runs in a sandboxed iframe with scripts, so live charts keep working. Pages are isolated by row-level security, and images live in a private bucket behind signed URLs.

`React 19` · `Vite` · `TypeScript` · `Tailwind CSS` · `Supabase` · `PostgreSQL + RLS` · `react-markdown`

<a href="https://smart-paste-notebook.vercel.app"><img src="https://img.shields.io/badge/Live_demo-4f46e5?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a>

More work: [portfolio](https://my-portfolio-seven-chi-94.vercel.app) · [other repositories](https://github.com/AmineMabrouk17?tab=repositories).

## How I work with a client

**1. One call, then a scope.** We agree what ships in week one, week two and week three. You know the price before I write code.

**2. A live URL for every change.** Each change arrives as a pull request with its own preview deploy and screenshots. You open it on your phone and judge it yourself.

**3. Tests where money and data live.** Checkout, authentication, and anything that writes to your database gets a test that runs in CI. When something breaks, I learn before you do.

**4. Handover that holds up.** You get the repository, the environment variables, the deploy steps and the recorded decisions. Anyone you hire later can read the code and understand it.

*We work on fixed-price milestones. You approve each one before it starts, so the invoice never grows while you wait.*

## Languages, and where to see them

| Proven in my repos | Where |
|---|---|
| **TypeScript · React · Next.js · Tailwind** | BudgetIQ, Cast n Cue, crypto-stocks |
| **Python** | BudgetIQ assistant backend, CI scripts |
| **Rust** | crypto-stocks market service, Dockerised on a VPS |
| **Go** | gotn-shop, a pluggable store scraper |
| **Solidity** | TrustlessEscrow, Foundry, deployed on Sepolia |
| **SQL / PostgreSQL** | row-level security policies and migrations in BudgetIQ and Smart-Paste Notebook |
| **Bash / Shell** | telegram-ci-notify, plus CI in every repository |
| **Astro · HTML · CSS** | landing pages and this portfolio |

I integrate Stripe Checkout, Gemini, Groq, OpenAI, Anthropic, Cloudflare Workers and D1, Supabase, Playwright, Docker and GitHub Actions.

## GitHub

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./github-snake.svg" />
    <img alt="github contribution snake animation" src="./github-snake.svg" width="100%" />
  </picture>
  <br /><br />
  <a href="https://github.com/AmineMabrouk17">
    <img src="./streak.svg" width="49%" alt="Streak Stats" />
  </a>
  <a href="https://github.com/AmineMabrouk17">
    <img src="./stats.svg" width="49%" alt="Stats" />
  </a>
</div>

## Talk to me

Send one short paragraph: what you are building, when you need it, and roughly what you can spend. I will answer with whether I am the right fit, what it takes and the price. There is no sales call.

<a href="mailto:amx72001@gmail.com"><img src="https://img.shields.io/badge/Email_me-amx72001@gmail.com-2ea44f?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
&nbsp;
<a href="https://www.linkedin.com/in/amine-mabroukk/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-181717?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
