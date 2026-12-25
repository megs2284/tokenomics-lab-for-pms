# TokenomicsLab Org — AI Unit Economics Workbench for Product Managers

Most AI product teams benchmark eval accuracy first and discover unit-economics failure in a post-launch Finance review. **TokenomicsLab Org** is a zero-dependency, browser-based workbench that helps Product Managers, Finance, and Engineering model AI gross margin *before* writing the first line of production code.

* **Live Interactive Simulator:** [megs2284.github.io/tokenomics-lab-for-pms](https://megs2284.github.io/tokenomics-lab-for-pms/)
* **Companion Governance Gate:** [PauseButton (`pausebutton-ai-guardrails`)](https://github.com/megs2284/pausebutton-ai-guardrails)

---

## Why I Built This
Across most frontier and balanced LLM APIs, **output tokens cost ~5× more than input tokens**. Routing 100% of queries to a flagship model with uncapped prose quietly erodes SaaS gross margin—especially when traffic scales from a `1×` pilot to `5×` enterprise adoption.

**TokenomicsLab Org** turns token math into an interactive, executive-ready decision tool so teams can agree on cost ceilings and architectural trade-offs inside the PRD.

---

## Key Features
* **Org-Level Workload Presets:** One-click baselines for *Customer Support Triage*, *Enterprise RAG Copilot*, *Nightly Batch Enrichment*, and *Executive Research Agent*.
* **Scale & Currency Stress-Testing:** Toggle between **`USD ($)` / `INR (₹)`** and **`1×` / `3×` / `5×` traffic growth** to see where healthy pilot margins break.
* **Sequential Cost-Compression Waterfall:** Live breakdown showing how four levers compress spend step-by-step down to cost per 1K requests and implied gross margin.
* **PauseButton Budget Gate Handshake:** Live **GREEN / YELLOW / RED** banner flagging when projected spend approaches or exceeds the org’s monthly FinOps cap.
* **PRD Snapshot Export:** Copies a structured JSON summary of assumptions, unit costs, and margin outputs straight to your clipboard for PRD reviews.

---

## The 4 Architectural Levers (and PM Trade-Offs)

| Lever | Typical Impact | How It Works | Real Trade-Off / Caveat |
| :--- | :--- | :--- | :--- |
| **1. Prompt Caching** | Up to 90% off cached input | Pins static system prompts and shared context so repeated prefixes aren't re-billed at full rate. | Breaks easily if dynamic timestamps or reordered tools invalidate the prefix. |
| **2. Output Guardrails** | ~35% less verbosity | Uses structured JSON, bullets, or max-token contracts instead of open-ended prose. | Over-tight caps can truncate reasoning or degrade UX on open-ended tasks. |
| **3. Model Routing** | 5×–20× tier spread | Sends simple intents (FAQ, triage) to budget tiers; reserves flagship models for escalations. | Requires offline/online evals and confidence thresholds to prevent regressions. |
| **4. Async Batching** | ~50% batch discount | Moves nightly enrichment and non-SLA jobs off synchronous real-time endpoints. | Unusable for live chat or latency-sensitive user workflows. |

---

## Quick Start (Zero Setup)
This project is intentionally built as a single self-contained HTML file (`index.html`) with no backend, bundler, or API keys required:

1. **Use it live:** Open [https://megs2284.github.io/tokenomics-lab-for-pms/](https://megs2284.github.io/tokenomics-lab-for-pms/) in any browser.
2. **Run locally:** Clone this repo and double-click `index.html`.
3. **Customize rates:** Edit the `RATES` and `PRESETS` objects in `index.html` to reflect your organization’s negotiated API pricing or blended token ratios.

---

## Limitations & Production Notes
* Rate tables in this client-side simulator are static benchmarks for planning and education—in production, pair them with live gateway billing reconciliation and per-tenant trace logging.
* Linear `1×`–`5×` scaling models variable token spend; it does not include fixed platform overhead, eval pipelines, or enterprise rate-limit tiers.

---

## Author
Built by **Megha Verma** — Enterprise AI & Platform Product Leader focused on agentic workflows, HITL governance, and AI FinOps guardrails.
