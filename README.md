<div align="center">

<img src="assets/penguin.png" width="96" height="96" alt="Penguin">

# Penguin

### Your own AI office, running on your machine.

A local-first **multi-agent workspace**. Build a team of AI agents that plan together, hand off work, and ship finished files: slide decks, dashboards, Word, Excel, PDF and PowerPoint.

<p>
<img src="https://img.shields.io/badge/platform-Windows-1f6feb?style=for-the-badge&logo=windows" alt="Windows">
<img src="https://img.shields.io/badge/runs-100%25%20local-16a34a?style=for-the-badge" alt="Local first">
<img src="https://img.shields.io/badge/agents-multi--agent-2e90ff?style=for-the-badge" alt="Multi-agent">
<img src="https://img.shields.io/badge/skills-15%20packs-7c3aed?style=for-the-badge" alt="15 skills">
<img src="https://img.shields.io/badge/license-MIT-555?style=for-the-badge" alt="MIT License">
</p>

<br>

<img src="assets/menu.png" width="760" alt="Penguin slide template library">

</div>

---

## Table of contents

- [What is Penguin?](#what-is-penguin)
- [Highlights](#highlights)
- [Skills: installable expertise](#skills-installable-expertise)
- [The slide template library](#the-slide-template-library)
- [System architecture](#system-architecture)
- [How one agent turn works](#how-one-agent-turn-works)
- [Project layout](#project-layout)
- [Office MCP tools](#office-mcp-tools)
- [Privacy](#privacy)
- [Tech stack](#tech-stack)
- [License](#license)

---

## What is Penguin?

Penguin is a desktop AI workspace. A normal chatbot hands you text in a box; Penguin hands you a **team**. You open a **task**, bring in the **agents** you configured, equip them with **skills**, and they split the work, hand off to each other, and hand back **finished files** you can open and send, not a wall of chat to copy-paste.

|  | A single chatbot | **Penguin** |
|---|---|---|
| **Output** | text in a chat box | finished `.docx` · `.xlsx` · `.pptx` · `.pdf` files |
| **Workers** | one model | a team of agents you configure and name |
| **Expertise** | generic | installable **skill packs**, per agent |
| **Coordination** | none | manager plans, delegates, merges results |
| **Data** | on someone's server | **100% local**, behind a local password |

Everything runs on your own machine. Chats, tasks and files live in a local folder; the only thing that ever leaves is the prompt you send to whichever model provider you pick.

---

## Highlights

### A team of agents, configured by you

- **Fully configurable agents.** Every agent is a persona *you* define: name, role, system prompt, model, and which skills it can use. A starter set ships in the box, then you rename, retune, add or delete to fit how you work.
- **Multi-agent rooms.** Add several agents to one task and they answer in parallel; address a specific one with `@Name`.
- **Manager / worker flow.** A coordinating agent plans a task, delegates sub-work, and merges the results back together.
- **Private 1-on-1 helpers.** Mark an agent as a private assistant (e.g. a prompt-refining helper) that is never auto-pulled into group rooms.
- **Persistent, per-task memory.** Each task keeps its own conversation and context.

### Real deliverables, not just text

- **Documents:** export **Word (.docx)** and **PDF**; read back `.docx` / `.pdf` / `.xlsx` / text you upload.
- **Spreadsheets:** write **Excel (.xlsx) with live formulas**, and read existing workbooks.
- **Presentations:** export **PowerPoint** two ways, pixel-perfect **image** slides or **native, fully editable** slides with embedded fonts; reuse an existing `.pptx` theme, colors and layouts; or bake a **corporate brand background** under every slide.
- **Dashboards:** generate interactive **HTML dashboards** from data.
- **Files in, files out.** Drop files into a task for an agent to read; everything an agent produces lands in that task's **Files** tab.

### Edit slides right in the app

- **Visual editor:** click an element to change its text, font size, color and box; drag to reposition.
- **AI editor:** draw a box over part of a slide and **describe the change in plain language**, and the model rewrites just that fragment.

### Provider-agnostic & fast

- Agents run on **Claude** through the **Claude Agent SDK**, or on any **OpenRouter / Gemini** model, selectable **per agent**.
- A **warm session pool** keeps the agent runtime alive between turns and **pre-warms** while you type, so replies start fast.
- **100% local data** with a password-protected login, and one-click **self-update**.

---

## Skills: installable expertise

Agents aren't just a name and a model. Each agent can be equipped with **skills**: focused capability packs that carry concrete, opinionated how-to guidance. A skill is **prepended to the agent's system prompt at runtime**, so the agent gains that expertise only while it's equipped, and the manager can install or remove skills per role without touching the base persona.

That is how a generic agent becomes a *Python analyst*, a *Vietnamese insurance actuary*, or a *slide designer*, on demand.

```mermaid
flowchart LR
  P["Agent persona<br/>name · role · base prompt"] --> M["Runtime system prompt"]
  S["Installed skills<br/>focused how-to packs"] --> M
  M --> A(("Equipped<br/>agent"))
```

Penguin ships **15 skills** across four domains:

```mermaid
pie showData
  title 15 skills by domain
  "Vietnam insurance" : 6
  "Design" : 5
  "Data & reporting" : 3
  "Research" : 1
```

**Data & reporting**

| Skill | What it gives the agent |
|---|---|
| 📊 Python Data Analysis | Pandas/NumPy workflow (load → inspect → clean → analyze), reproducibility rules and common-pitfall guards |
| 📗 Excel data hygiene | Conventions for clean `.xlsx` that stays filter- and pivot-friendly |
| 📝 Executive Report Writing | Pyramid Principle (Minto): answer-first, MECE arguments, executive structure |

**Design**

| Skill | What it gives the agent |
|---|---|
| 📈 BI Dashboard Design | KPI selection, chart choice, dashboard layout |
| 🎞️ HTML Slide Deck | Animation-rich, zero-dependency web decks that fit 100vh, no "AI slop" |
| 👥 UX Research | Interviews, JTBD, personas, journey maps, qual → quant |
| 🪄 Distinctive Frontend | UI with character: sets an aesthetic direction before any code |
| 🎨 Theme Factory | Apply one of 12 ready palette + font-pairing themes to any deliverable |

**Vietnam insurance domain**

| Skill | What it gives the agent |
|---|---|
| 🏦 Insurance Fundamentals | Premium, claims, ratios, reinsurance, PML/MFL, VN benchmarks |
| 🔍 Market Research | 4-phase methodology with full VN life + non-life sources |
| 📐 Product Design | Coverage, exclusions, riders, NCD, surrender, deductibles |
| ⚖️ Compliance (VN) | Insurance Business Law 2022, bancassurance decrees, AML, data protection |
| 📈 Actuarial Analysis | GLM, chain-ladder, Bornhuetter-Ferguson, Cape Cod, RBC, Solvency II direction |
| 🏪 Distribution & Channels | Channel strategy, commission rules, productivity, InsurTech |

**Research**

| Skill | What it gives the agent |
|---|---|
| 🌐 Cited Web Research | Search and fetch, source evaluation, proper citations |

---

## The slide template library

Twenty styles, from clean executive dashboards to dense consulting decks, warm editorial and dark analytics. All light-first friendly and Vietnamese-ready.

- **20 ready-made slide languages**, grouped by use (pitch, corporate & report, editorial, infographic / data / planning).
- Refined **jewel palettes** (emerald · sapphire · plum · gold) on warm-ivory or deep-dark backgrounds.
- **Live hover preview.** Hover any card and the slides auto-play, so you see the whole deck before opening it.
- **Search by color or style** ("blue", "đỏ", "dark", "minimal", "jewel"…), accent-insensitive and bilingual.
- Each template is **self-contained HTML** the agents reuse as a starting point and fill with your real content.

<div align="center">
<img src="assets/templates.png" width="760" alt="A selection of Penguin slide templates">
</div>

---

## System architecture

Penguin is a single **Next.js** app that runs locally. The browser UI talks to Next.js API routes; those routes drive the agent runtime, a local **Office MCP** tool server, a local **SQLite** database, and a rendering pipeline (Edge via Puppeteer + an embedded Python runtime) for documents and slide previews.

```mermaid
flowchart TB
  subgraph Browser["Browser UI (Next.js client)"]
    UI["Chat rooms · Tasks · Files<br/>Slide editor · Settings"]
  end

  subgraph Server["Local Next.js server"]
    API["API routes<br/>/chat /tasks /files /warm<br/>/templates /preview"]
    RT["Agent runtime<br/>lib/claude.ts · session-pool"]
    MCP["Office MCP server<br/>lib/office-mcp + office-tools"]
    DB[("SQLite<br/>.data/office.db")]
    RND["Render pipeline<br/>Puppeteer + Edge<br/>embedded Python"]
  end

  subgraph Providers["Model providers"]
    CL["Claude<br/>Agent SDK"]
    OR["OpenRouter / Gemini<br/>OpenAI-compatible"]
  end

  UI <-->|HTTP| API
  API --> RT
  RT -->|warm subprocess| CL
  RT -->|OpenAI-compat| OR
  RT <-->|tool calls| MCP
  MCP --> RND
  API --> DB
  RT --> DB
```

**Key pieces**

- **Agent runtime (`lib/claude.ts`, `lib/session-pool.ts`).** Routes each agent to the right backend by model. A **warm session pool** keeps one subprocess alive per `(task, agent)` so follow-up turns skip the ~5–9s cold start, with idle reaping and DB-backed session resume across restarts.
- **OpenAI-compatible backend (`lib/openai-compat.ts`).** Serves OpenRouter / Gemini agents through the same streaming contract.
- **Office MCP server (`lib/office-mcp.ts`, `lib/office-tools/`).** Exposes the file/export tools agents call to read and produce documents, spreadsheets, PDFs, dashboards and slides.
- **Render pipeline.** HTML is rendered with **Puppeteer driving Microsoft Edge**; an **embedded Python runtime** (`python-embed/`) powers native PPTX generation and template cloning. No system Python needed.
- **Storage (`lib/db.ts`).** A local **SQLite** database (`node:sqlite`) holds agents, tasks, messages, settings and session ids. Uploads and exports live alongside it under `.data/`.
- **Skills (`lib/skills-library.ts`).** Capability packs prepended to an agent's system prompt at runtime; installed per role by the manager.
- **Auth (`lib/auth.ts`, `lib/api-auth.ts`).** A local password gate; an auth token guards the API routes.

## How one agent turn works

```mermaid
sequenceDiagram
  participant U as You
  participant API as Chat API
  participant Pool as Session pool
  participant M as Model
  participant MCP as Office MCP

  U->>API: message (+ optional files)
  API->>Pool: reuse warm subprocess for (task, agent)?
  alt warm hit
    Pool-->>M: stream prompt into live session
  else cold
    Pool->>M: spawn subprocess, then stream
  end
  M-->>MCP: tool call (e.g. export PPTX / write xlsx)
  MCP-->>M: tool result (file written to task)
  M-->>API: streamed reply
  API-->>U: live tokens + new files in Files tab
```

## Project layout

```
penguin/
├─ app/                  Next.js App Router
│  ├─ api/               chat · tasks · files · warm · templates · preview · auth · settings · skills · employees
│  └─ page.tsx           main office UI
├─ components/           chat drawer, office canvas, file/slide editor, dialogs, dashboards
├─ lib/
│  ├─ claude.ts          agent runtime (Claude Agent SDK)
│  ├─ session-pool.ts    warm subprocess pool + pre-warm
│  ├─ openai-compat.ts   OpenRouter / Gemini backend
│  ├─ office-mcp.ts      Office MCP tool server
│  ├─ office-tools/      html→pptx (image + native), exporters
│  ├─ skills-library.ts  installable skill packs
│  ├─ ai-edit.ts         "AI edit" slide fragment rewriter
│  ├─ db.ts              SQLite (agents, tasks, messages, settings)
│  ├─ models.ts          provider routing (claude / openrouter / gemini)
│  ├─ memory.ts          per-agent memory injection
│  └─ seed.ts            starter agent personas
├─ templates/            20 slide templates + searchable gallery (index.html)
├─ python-embed/         embedded Python runtime for native PPTX
└─ public/               icons, fonts, manifest
```

## Office MCP tools

The tools agents use to read and produce files:

| Tool | What it does |
|------|--------------|
| `write_text` / `edit_text` / `read_text` | Create, patch and read text / Markdown / HTML |
| `export_docx` / `read_docx` | Write and read Word documents |
| `xlsx_write` / `read_xlsx` | Write Excel **with live formulas**, read workbooks |
| `export_pdf` / `read_pdf` | Generate and read PDFs |
| `export_dashboard` | Build an interactive HTML dashboard |
| `slide_template` | List / fetch a slide template as a quality starting point |
| `pptx_inspect_template` | Read a `.pptx` theme, palette, fonts and layouts to match a brand |
| `pptx_export` | Export a deck to PowerPoint, image-perfect or native editable |

---

## Privacy

All chats, tasks and files are stored locally in a `.data/` folder and protected behind a local password. Penguin uploads nothing on its own; the only data that leaves your machine is the prompt content you send to whichever model provider powers each agent.

## Tech stack

Next.js 16 · TypeScript · Tailwind 4 · `@anthropic-ai/claude-agent-sdk` · OpenAI-compatible providers (OpenRouter / Gemini) · local SQLite (`node:sqlite`) · Puppeteer (Microsoft Edge) · embedded Python for native PPTX.

## License

Released under the [MIT License](LICENSE).

<div align="center">
<br>
<sub>Made with 🐧 for people who'd rather delegate than copy-paste.</sub>
</div>
