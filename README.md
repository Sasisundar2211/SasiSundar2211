## B. S. V. Sasi Sundar

Final-year B.Tech AI & ML student (Class of 2027, 8.14 CGPA) in Visakhapatnam, India.

I build production web platforms, stateful AI agents, and backend APIs from the command line.

> **Humans own system architecture and edge cases. AI agents handle execution speed.**

Everything below links to live deployments, source repositories, or reproducible tests.

---

### Shipped & Public Work

- **[Finance PSU Guide](https://financepsuguide.com)** (`Live Client Build · Jul 2026 - Dec 2026`)
  Solo commercial exam-prep web platform built and handed over in Next.js (App Router), TypeScript, Supabase, and PostgreSQL (4 to 5 live users). Engineered HMAC SHA-256 Razorpay webhooks with idempotent PostgreSQL state locks (48 hours manual -> 1.8 seconds automated across 120 test checkout runs) and an authenticated HTML5 Canvas view-only PDF reader (`pdfjs-dist`) with dynamic diagonal user watermarks.

- **[Memory-Enabled Conversation Agent](https://github.com/Sasisundar2211/memory-enabled-conversation-agent)** (`Open Source · LangGraph + HITL`)
  LangGraph `StateGraph` implementation and illustrated walkthrough (`code.ipynb`) demonstrating two-layer memory (`InMemorySaver` thread checkpoints + `InMemoryStore` cross-thread JSON namespaces), Pydantic structured triage routing, and Human-in-the-Loop interrupt gates.

- **[Vouqis Verify](https://github.com/Sasisundar2211/VouqisVerify)** (`Sunset · Apr 2026 - Jul 2026 · $0 Build`)
  Open-source Python CLI (PyPI v0.1.1, v0.1.2) and composite GitHub Action inspecting AI pull-request diffs and validating MCP JSON-RPC 2.0 responses across 87 `pytest` unit tests in 9 modules. Tested with users over 4 months (~80% critical feedback, zero retention) and sunset.

- **[NYC Energy Star Predictor](https://github.com/Sasisundar2211/ml-project_implementation)** (`Open Source · ML Interpretability`)
  Regression pipeline comparing 5 model families under 5-fold cross-validation and 40-trial randomized search (9,535 records, 43 features, holdout MAE 8.6064, R^2 0.824). LIME and a depth-3 surrogate tree uncovered a duplicate one-hot column caused by trailing whitespace in the borough field.

---

### Experience, Research & Credentials

- **AI/ML Intern**, Council for Skills and Competencies - CSC India (`May 2026 - Jul 2026`): Industry AI/ML training and hands-on technical assignments.
- **AI/ML Intern**, BharatVersity - Held at BITS Pilani, Hyderabad Campus (`Jun 2025 - Jul 2025`): Supervised learning pipelines and classification ensembles in Python and scikit-learn.
- **AI Intern**, Edunet Foundation - Microsoft & SAP TechSaksham via AICTE (`Feb 2025 - Mar 2025`): Built a 4-route Flask REST API for single and batch resume ranking using weighted TF-IDF similarity.
- **Research & Recognition:** Published IoT Security paper at **ICRICT-2024** (Jan 2024); Lab Champion (L1), GDG Cloud Kochi Code Vipassana Season 11; 10th Place (Certificate of Merit), GDG Vignan GenAI Hackathon 2K25; Anthropic AI Fluency (2026); Outscale AI Builders Program (2026); Google & Kaggle 5-Day AI Agents Intensive (2025).

---

### Connect

[Portfolio](https://sasisundar.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sasi-sundar) · [X](https://x.com/sasisundardev) · `sasisundhar2211@gmail.com`

Open to Applied AI, AI Engineer, Backend, and SWE roles (Class of 2027), plus select custom web portal builds. Based in India (`UTC+5:30`).
