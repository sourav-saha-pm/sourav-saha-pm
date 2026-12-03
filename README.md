## Hi, I'm Sourav

Principal Product Manager building enterprise AI for retail and CPG, based in Bengaluru.

I've spent 10+ years in product, the last 6 on AI that buyers renew and users trust. At SymphonyAI I lead the CINDE AI assistants, which grew from $10M to $50M ARR with ~12,000 weekly users. Before that I took Asper.ai's revenue growth management platform from 0 to $18M ARR across four regions.

I build to think. The projects below are working prototypes I use to test product calls about agents: what the model should and shouldn't do, where a person approves, and how you'd know it's working.

### What I'm building

| Project | What it is | The product call it tests |
|---|---|---|
| **[Autopilot](https://autopilot-steel-six.vercel.app)** | A control panel for scheduled AI agents that run inside rules they can't override. The first agent, Recall Radar, reads US FDA and EU food-safety alerts each morning for a fictional spice exporter and proposes holds and emails. | Agents earn autonomy with evidence: layered policy engine, shadow runs for new agents, and a trust record that gates promotion. |
| **[Dwellgate](https://dwellgate.vercel.app)** | A chat-first assistant for property managers that reads freely and asks before it acts: renewals, complaints, owner reports, compliance. | The model only gets read tools. Every action declares its blast radius, reversibility and approver, and approved emails wait in a 10-minute undo window. |

The code is private; happy to walk through any of it.

### What I believe about AI products

- **Numbers come from code, words from the model.** If a figure can't be traced to evidence, it doesn't ship.
- **Autonomy is earned.** Start with drafts and human approval, then promote actions as the track record builds.
- **Evals are the spec.** Golden sets, LLM-as-judge and regression runs decide what's ready, not demos.

### Toolkit

**Product:** discovery and persona-level usage analysis, platform strategy, pricing and go-to-market, release quality bars
**AI:** agentic workflows (LangGraph), hybrid RAG (BM25 + dense, re-ranking), LLM evaluation, human-in-the-loop design
**Build:** Next.js, TypeScript, Python, SQL, Vercel AI SDK and AI Gateway, n8n, Neon Postgres

### Elsewhere

[LinkedIn](https://linkedin.com/in/souravs0604) · [Portfolio](https://sourav-saha-iota.vercel.app)
