## Hi, I'm Sourav

**Principal PM, enterprise AI.** I ship agents people trust enough to act on, and keep coming back to.

In enterprise AI, the demo wins the deal; repeat usage wins the renewal. So I chase what brings people back: watch how they actually work, find where they get stuck, fix that first.

I test before I commit. I build prototypes and run experiments myself, check the riskiest assumption against data before engineering builds, then iterate on what users actually do, not what they say.

10+ years taking AI products from zero to scale: 5× ARR growth on an agentic assistant platform with 10K+ weekly users, and a 0→1 AI platform scaled across four regions.

### How I build

- **Repeat usage is the metric.** Usage analysis by role lifted repeat usage by 30% for one user group.
- **Watch before you build.** Two weeks of shadowing took an agent's task completion from 23% to 71%.
- **Autonomy is earned.** Agents draft, people approve, and the track record unlocks more.
- **Evals are the spec.** Golden sets, LLM-as-judge and regression gates decide what ships.

### Prototypes I run in public

| Prototype | What it does | The product call it tests |
|---|---|---|
| **[Autopilot](https://autopilot-steel-six.vercel.app)** | Scheduled agents that run inside policies they can't override | Shadow runs, layered policies, and a trust record that gates promotion |
| **[Dwellgate](https://dwellgate.vercel.app)** | An ops assistant that reads freely and asks before it acts | Read-only model tools; every action declares its blast radius and approver; 10-minute undo |
| **[LearnerWizard](https://learnerwizard.vercel.app)** | Turns any topic into a sourced brief you can come back to | Every source rated for reliability, citations checked in code, 13/15 live evals |
| **[PromoLens v2](https://promolens-v2.vercel.app)** | Decision support on transaction data: diagnose, what-if, track | Confirms scope before it runs, gives ranges not point guesses, refuses when the data can't answer |

> Demos only: fictional companies and public data, not for real-world use. Code is private; happy to walk through it.

### Stack

**Agents:** LangGraph · Vercel AI SDK · AI Gateway · n8n<br>
**Retrieval & evals:** hybrid RAG (BM25 + dense, re-ranking) · golden sets · LLM-as-judge · LangSmith<br>
**Build:** Next.js · TypeScript · Python · SQL · Neon Postgres

### Elsewhere

[Portfolio](https://souravsahapm.vercel.app) · [Newsletter: Watch Before You Build](https://souravsahapm.substack.com) · [LinkedIn](https://linkedin.com/in/souravs0604)
