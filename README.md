# DocDrift

**A breaking-change radar for third-party docs.**

Point DocDrift at one docs URL. It crawls that docs section politely and safely, re-checks it later, diffs each page section by section, and labels every change as **breaking**, **deprecation**, **additive**, **clarification** or **cosmetic**, quoting the text that changed as evidence.

> Status: planning. No application code yet. The sprint runs Mon 14 to Fri 18 Dec 2026; see the Milestones and the Project board.

## Why this project exists

Built to turn the "Design a Web Crawler" chapter of *System Design Interview* (Alex Xu, Vol. 1) into a real, measured product: URL frontier, URL and content dedup, politeness, safe fetching, extraction and recrawl for freshness, with an optional LLM classifier compared against a non-AI baseline.

## Planned shape

- **Frontend:** Next.js, TypeScript, Tailwind CSS, shadcn/ui (Vercel)
- **API + worker:** Python, FastAPI, one long-running crawl worker (container host)
- **Storage and queue:** PostgreSQL (frontier claimed with `FOR UPDATE SKIP LOCKED`; no Redis)
- **AI:** optional; heuristic classifier is the baseline, LLM output is schema-validated with fallback

Benchmarks will be published in `BENCHMARKS.md` only once measured.
