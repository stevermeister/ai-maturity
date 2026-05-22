# AI Maturity Assessment

> Free, open-source AI maturity assessment for SaaS companies (20–200 employees). Benchmark your company across up to 8 departments using concrete practices from 2025 industry research.

**🌐 Live:** https://stevermeister.github.io/ai-maturity/

## What is this

Most "AI maturity" assessments are vague ("Do you use AI?") and built by consultancies trying to sell you something. This one is:

- **Concrete** — every level references real practices and named tools (Cursor, Gong, Intercom Fin, Pigment, Ironclad, etc.), not abstract jargon
- **Calibrated for mid-market SaaS** (20–200 employees) — not enterprise, not pre-PMF startups
- **Open-source** — the content lives in [`content/questions.json`](./content/questions.json). You can read it, fork it, suggest improvements
- **Static** — no backend, no tracking, no email gate. Runs entirely in your browser

Based on 2025 research from McKinsey (State of AI), DORA, Salesforce (State of Sales/Service), a16z (CIO Survey), and EU AI Act guidance.

## Stack

Just a single `index.html` + a JSON file. No build step, no dependencies, no framework.

- `index.html` — UI and scoring logic
- `content/questions.json` — all departments, questions, levels, maturity stages
- Deployed via GitHub Pages

## Run locally

```bash
git clone https://github.com/stevermeister/ai-maturity.git
cd ai-maturity
python3 -m http.server 8000
# open http://localhost:8000
```

(A simple file server is needed because `index.html` fetches `questions.json` — `file://` won't work due to CORS.)

## How to contribute

The AI landscape moves fast. A best practice from 6 months ago can be outdated today. This assessment is meant to evolve.

**You can suggest:**

- New questions or levels
- Updates to existing levels (e.g., a tool changed pricing, market position shifted, new dominant player emerged)
- New tools to mention alongside existing ones
- Corrections (factual errors, broken examples, outdated benchmarks)
- New maturity stage descriptions or scoring tweaks

### For developers — open a PR

1. Fork the repo
2. Edit [`content/questions.json`](./content/questions.json)
3. Open a PR with:
   - A clear description of what you changed and why
   - A source (link to research, vendor docs, or industry report)
   - Conflict-of-interest disclosure if you work for any tool mentioned

### For everyone else — open an issue

Don't know git? No problem. [Open an issue](https://github.com/stevermeister/ai-maturity/issues/new/choose) with your suggestion. We'll discuss and someone (often me) will turn good ones into PRs.

### What I look for when reviewing

- **Sourced** — claims grounded in research, vendor data, or named customer stories
- **Specific** — names tools or practices, not abstract concepts
- **Calibrated** — matches the 20–200 SaaS reality (not F500, not pre-seed)
- **No vendor astroturfing** — if you work at a tool, disclose it. I won't reject your contribution, but I'll be extra critical

### What I'll likely reject

- "Add my tool" without showing why it's relevant to most companies in this size range
- Changes that make answers more vague rather than more specific
- Unsourced claims about market share or adoption
- Self-promotion disguised as a best-practice update

## Project status

This is a side project maintained by [@stevermeister](https://github.com/stevermeister) ([YouTube: @productivedevelopers](https://youtube.com/@productivedevelopers)).

- Versioning: when content changes meaningfully, bump `version` in `questions.json`
- No SLA on PR reviews — usually within a week
- No domain yet, lives on GitHub Pages

## License

MIT for code. Content (questions, descriptions) under CC BY 4.0 — share, adapt, just credit the project.

## Acknowledgements

Inspired by the maturity-model approach of DORA, ThoughtWorks Technology Radar, and OWASP ASVS. Research synthesis by Claude (Anthropic).
