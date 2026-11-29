# PRISM

**Plan, Rank, Itinerary, Share, Manage.**

PRISM is a group travel decision room. It combines curated city data, explainable Trip Fit scores, a shared itinerary, chat, booking documents, expenses, and an MCP server so agents can operate the trip.

> Google Maps shows what is nearby. ChatGPT writes a plan. PRISM decides with your group, shows the trade-offs, and keeps the whole trip in one place.

## Project docs

- [Simple plan — start here](plan-simple.md) — beginner-friendly tasks, learning list, work-picking advice
- [Full project plan](plan.md) — team split, phases, playbooks, architecture, tech stack
- [Editable architecture map](architecture.html) — open in a browser, drag nodes, add links, saves locally
- [Build cycle template](docs/MIC_AIML_Build_Cycle_Project_Template.pdf)

## Team

**Project Leads:** Ishan Mani Singh & Daksh Sablok

Two equal pods:

| Pod | Lead | Backend | AI/ML | Frontend |
|---|---|---|---|---|
| Plan Pod | Ishan | M1 + Ishan | M2 + Ishan | M3 + Ishan |
| Together Pod | Daksh | M4 + Daksh | M5 + Daksh | M6 + Daksh |

M7 (Data & Platform) is shared 50/50 between both pods.

## Stack

Next.js + TypeScript · FastAPI · Postgres + Redis · Python ML · FastMCP

## Status

Planning. Phase 1 starts with contracts, auth, trip CRUD, the Goa city pack, and the MCP skeleton.

## Repo layout

```text
frontend/          Next.js app
backend/           FastAPI app
ai/                ranking, optimizer, agent, RAG, evals
data/              city packs, ingestion, synthetic data
docs/              ADRs, product notes, demo notes
infra/             Docker, CI, deployment
architecture.html  editable system map
plan.md            full project plan
```

---

Part of the [MIC AIML Build Cycle 2026-27](https://github.com/MIC-AIML-Build-Cycle-2026-27), the AIML Department's project cycle at Microsoft Innovation Club.
