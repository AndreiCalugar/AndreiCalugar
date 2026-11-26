# Andrei Calugar

**Full-Stack & AI Engineer** · Remote, EU

I design and ship production systems end to end, from customer conversations to deployment. 6+ years of experience, including Saxo Bank and SimCorp. I work mostly in TypeScript, React and Next.js with Postgres/Supabase, and I build with the Claude API and Claude Code every day.

[andreicalugar.dev](https://andreicalugar.dev) · [LinkedIn](https://www.linkedin.com/in/andreicalugar/)

## What I'm building

**[Social Growth](https://getsocialgrowth.tech)** · founder and developer, 2026 to present
Instagram comment-to-DM automation for Romanian creators and small businesses, built solo on Meta's official Instagram Graph API.
- Webhook delivery pipeline with a queue, retries, rate-limit handling and idempotent sending, so replies arrive inside Meta's 30-second window.
- Stripe subscriptions in RON with automatic e-Factura invoices.
- 41 production migrations, 322 unit tests, 19 Playwright end-to-end tests.
- AI agent that answers DMs from each business's own content: RAG on pgvector with hybrid retrieval, a Claude tool loop, a deterministic grounding check and full tracing. 88/100 on a 100-case eval set, 0 of 10 prompt injections succeeded, 2.45 s median latency. [Read the case study](https://github.com/AndreiCalugar/ai-dm-agent-case-study).
- Next.js, TypeScript, Supabase/Postgres, Claude API, n8n in Docker on DigitalOcean. Private repository.

**VeloMES** · software architect and developer, 2026 to present
A manufacturing execution system for a velomobile factory: order configurator, production planning and shop-floor execution. Live in production within about 10 weeks.
- A Postgres/plpgsql engine that turns each order into a dependency-graphed task network, plus a resource-constrained multi-order scheduler with a Gantt view.
- Automated operations on GitHub Actions, including a weekly schema-drift check across 149 tables.
- Next.js, TypeScript, Supabase/Postgres. Client project, private repository.

**Client sites** · 2026
OzonBike, an e-bike tour booking site with an admin panel and a seasonal campaign engine, and [Fir Narativ](https://narativ.space), a site for an immersive couples' experience.

## Open source here

| Project | What it is |
|---|---|
| [job-matcher](https://github.com/AndreiCalugar/job-matcher) | Paste a job ad and get a calibrated match score, the requirements you miss, and an application kit where every claim is checked against the CV. Next.js, Supabase, versioned prompts and an eval harness. |
| [FertiHub](https://github.com/AndreiCalugar/FertiHub) | Procurement platform for IVF labs: collect and compare supplier quotes. Next.js, Supabase with Row Level Security, SendGrid. |
| [Clinical-Trial](https://github.com/AndreiCalugar/Clinical-Trial) | Clinical trial metadata repository on FastAPI, MongoDB and Neo4j, with semantic search over vector embeddings (FAISS). |
| [MyCommunity](https://github.com/AndreiCalugar/MyCommunity) | Community app MVP in React Native (Expo) and TypeScript on Supabase, with Jest tests. |
| [NewsGenerator](https://github.com/AndreiCalugar/NewsGenerator) | Turns news articles or custom text into narrated videos with stock footage, in 16:9 and 9:16. Python. |

## Stack

**Languages and frameworks:** TypeScript, JavaScript, Python, C#, React, Next.js, Node.js, Tailwind CSS
**AI and LLM:** Claude API (tool use, structured outputs), RAG, vector search (pgvector), AI agents, LLM evals and observability, OpenAI API, MCP
**Backend and data:** PostgreSQL, Supabase, plpgsql, schema design and migrations, webhooks, queues
**Testing and delivery:** Vitest, Playwright, Cypress, Jest, Vercel, GitHub Actions, Docker

Open to remote roles and contract work.
