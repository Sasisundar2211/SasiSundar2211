<img src="./assets/bsvs.svg" width="100%" alt="B. S. V. Sasi Sundar · AI &amp; Full-Stack Builder · BSVS · Spec → Build → Verify → Ship" />

**I build AI agents, test where they fail, and ship full-stack products for real users.**

I'm **Sasi Sundar**, based in Visakhapatnam, India (IST). I work in Python and TypeScript, with a focus on agent memory, evaluation, and web applications. I’m open to **paid remote startup roles** and **scoped freelance projects**.

[Portfolio](https://sasisundar.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sasi-sundar) · [Email](mailto:sasisundhar2211@gmail.com) · [Work with me](#work-with-me)

## Selected work

### 01 / Cross-Modal Memory Orchestrator

**What should an agent remember when you switch from chat to image generation?**

If you tell the agent your name and mention that you like neon watercolors, a later request for a cat illustration should use the style and leave your name out. I built a Python memory store that separates identity, visual preferences, and constraints before composing a prompt.

The offline suite covers **20 scenarios** using mocked providers. The agent recalled the right style in **5/5 visual recall cases**. All **5 privacy checks** passed, keeping the tested names, locations, and file identifiers out of prompts.

[Source](https://github.com/Sasisundar2211/memory-enabled-conversation-agent) · [Evaluation cases](https://github.com/Sasisundar2211/memory-enabled-conversation-agent/blob/main/eval_memory.py) · [Results](https://github.com/Sasisundar2211/memory-enabled-conversation-agent#measured-benchmarks--tests)

### 02 / Finance PSU Guide

**What happens if a payment notification arrives twice?**

I built and handed over a client exam-prep platform. Registered students read topic-wise question sets in a protected in-browser reader. The server verifies each Razorpay notification and records course access in a single PostgreSQL transaction. A repeat notification cannot grant the same access twice.

Checkout and onboarding were tested across **120 runs**. The repo includes a decision log covering payments, content access, and deployment.

[Live platform](https://financepsuguide.com) · [Source](https://github.com/Sasisundar2211/finance_psu_guide) · [Architecture decisions](https://github.com/Sasisundar2211/finance_psu_guide/blob/main/docs/DECISIONS.md)

### 03 / Reel-to-Brief

**How do you turn a short video into a brief another app can use?**

I built a Next.js app that turns short videos into creative briefs. It returns structured JSON so the next step in a workflow can read individual fields without parsing free-form text. Gemini mode is wired behind an API key. The public demo runs a labelled deterministic fallback.

[Live demo](https://reel-brief.vercel.app)

The app passed **12/12 evaluation cases** and **19/19 automated tests**.

## How I build

- **Spec** — I define what the user needs, what can go wrong, and which actions require human approval.
- **Build** — I own the architecture and use coding agents to speed up implementation.
- **Verify** — I review the diff, run tests, and turn failures into repeatable evaluation cases.
- **Ship** — I check the live user flow and document how to maintain it after handover.

## Tools I use

| Area | Tools |
| --- | --- |
| AI agents and evaluation | Python, LangGraph, Gemini, Pydantic, pytest |
| Web and APIs | TypeScript, React, Next.js, FastAPI |
| Data and deployment | PostgreSQL, Supabase, Docker, GitHub Actions |
| Workflow automation | n8n, Make |

## Work with me

**For startup teams** — I’m looking for paid Applied AI, Forward Deployed Engineering, and software engineering roles at startups hiring remotely from India. I’m finishing my B.Tech in AI and Machine Learning at PSCMR in 2027.

**For clients** — I take on scoped full-stack and AI automation projects, including customer portals, API integrations, and workflows that need a human approval step.

[Email me](mailto:sasisundhar2211@gmail.com) with the role or the workflow you want to improve. For project inquiries, a sample input and the result you want are a good starting point.
