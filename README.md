# NoExtraTime

Building **[NoExtraTime](https://noextratime.kr/finance)** — a KR/US financial statement analysis service powered by official disclosures and AI agents, growing toward an **X-integrated fintech platform**.

- **Live App:** [noextratime.kr/finance](https://noextratime.kr/finance)
- **Public Snapshot:** [Noextratime/Stock-Search-Service](https://github.com/Noextratime/Stock-Search-Service) *(August 2026 MIT snapshot; production codebase is private)*
- **Build in Public:** [@No_Extra_Time on X](https://x.com/No_Extra_Time)

---

## What NoExtraTime Does

- **Official Disclosure Engine:** Pulls and normalizes Korean (**DART OpenAPI**) and US (**SEC EDGAR**) financial statements with a strict *never fabricate a number* principle.
- **Coverage:** `2,040+` cached stocks (`KR 1,197` · `US 843`) and `7,541` pre-analysis targets.
- **Screening & Channels:** Masters Standard value screener, free public stock pages, KakaoTalk bot integration, and daily automated AI news & ops insight pipelines.

## Tech Stack

| Layer | Stack |
| --- | --- |
| **Backend & Web** | Python, FastAPI, Uvicorn, Jinja2 SSR, `slowapi` |
| **Data & Workers** | PostgreSQL 17, `finance-worker.service` (DART OpenAPI & SEC EDGAR) |
| **Infrastructure** | AWS Lightsail, Caddy, Cloudflare DNS / Proxy |
| **AI & Automation** | Grok Bot (multi-agent routines), Grok Build (cloud coding agents) |

## How I Build with Grok Bot & Grok Build

```text
  [ Grok Bot Fleet (21 Specialist Bots · 16 Active Routines) ]
     ├── Coordinator & Roadmap ──▶ Monthly NoExtraTime roadmap & audit routines
     ├── Dev Lead + Grok Build ──▶ Cloud agents open scoped PRs (UI, Kakao bot, docs)
     │                             └─ Human review & explicit merge approval
     ├── Build-in-Public (X)   ──▶ Drafts & reply checks for @No_Extra_Time (draft-only)
     └── Second Brain Vault    ──▶ Daily inbox sync, synthesis & backup (Obsidian)
```

- **Grok Build (Cloud Agents):** Used for scoped PR workflows across UI audits, KakaoTalk bot reliability/concurrency improvements, documentation, and hardware CAD/firmware iterations. Auto-merge is off by default; every merge and deploy is reviewed first.
- **Grok Bot (Multi-Agent Operations):** Runs daily/monthly routines for product audits, market/AI briefings, X content drafting, and knowledge archiving under a strict *draft-then-approve* policy for all external actions.
- **Side Project:** Building a palm-sized AI companion robot (ESP32-S3, voice/face/CAD workflows) with Grok Bot & Grok Build.
