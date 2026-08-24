# Hi, I'm Daniel Xu

Biomedical Engineering student building software on the side — generative AI pipelines, data/scraping systems, and automation. Looking for **SWE / ML internships**.

[LinkedIn](https://www.linkedin.com/in/daniel-xu-nyc/) · [Email](mailto:peimingxud@gmail.com)

---

## Projects

### AI-Generated UGC Video Pipeline
End-to-end system that generates hyperrealistic, character-consistent short-form video for social media and auto-publishes it to TikTok.

- Multi-model **generative video pipeline** on fal.ai — identity-locked keyframe generation (Flux) feeding an image-to-video stage with a swappable model registry (Kling, Veo, Seedance), chosen per-run without code changes
- **FFmpeg post-processing** engine that removes the tell-tale "AI look" — simulated handheld camera shake, film grain, motion-speed correction, and custom color grading — plus caption burn-in
- **REST API integration** for automated, scheduled multi-account publishing
- Fully **data-driven**: scene/content definitions live in JSON, decoupled from pipeline code

**Stack:** Python, fal.ai, FFmpeg, REST APIs, JSON-schema-driven config

---

### Creator Discovery & Outreach Engine
Tool that replaces manual influencer sourcing — discovers, scores, and qualifies Instagram/TikTok creator accounts against a target profile, then finds their contact info.

- **Platform-agnostic scraping architecture** (Instagram + TikTok via Apify) sharing one qualification/scoring engine across platforms
- **Curation-driven feedback loop**: human-verified accounts feed back into seed graphs, hashtag/query expansion, and ranking — each review pass improves the next discovery run
- **LLM-powered niche configuration** (Claude): turns a plain-English brief into a structured, runnable search config and auto-generates hashtag/query candidates
- **Embedding-based re-ranking** (sentence-transformers) to surface creators that semantically resemble curated examples, beyond keyword matching
- **Automated contact discovery** — extracts creator emails from platform fields, bios, and linked external sites
- **Slack bot** (Slack Bolt, Socket Mode): takes a natural-language request, asks clarifying questions via interactive buttons, dispatches a GitHub Actions pipeline run, and returns a ready-to-use CSV in-thread
- **CI/CD**: cloud-run scraping jobs via GitHub Actions

**Stack:** Python, Apify, SQLite, Claude (Anthropic API), sentence-transformers, Slack Bolt, GitHub Actions

---

## Skills

**Languages:** Python
**AI/ML:** LLM application development (prompt engineering, structured generation), generative video/image models, embeddings & semantic re-ranking
**Systems:** REST API design & integration, data pipelines, web scraping, SQL
**Tooling:** FFmpeg, GitHub Actions (CI/CD), Slack app development, git
