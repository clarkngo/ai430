# AI 430: MLOps and AgentOps — Interactive Lesson Lab

The public student site for AI 430 (City University of Seattle, School of Technology & Computing). Static HTML, no build step: open `index.html`.

- `start-here/` — accounts (GitHub, Gemini, Hugging Face, Langfuse), tools, AI Use Guide
- `module-1/` … `module-4/` — lesson, AIC (AI Challenge) guide, Part B challenge guide and simulator for each two-week module (`hos-guide.html` and `application-challenge.html` keep their old names because Brightspace links to them)
- `module-5/` — Term Project guide (Weeks 9–10), a fictional example project and its System map
- `reference/` — Concept Companion, Concept Debate example, Starter Code Walkthrough
- `CHANGELOG.md` — what changed for students in each version; `archive/` — frozen, browsable copies of earlier versions (made with `tools/archive_version.py`)
- `assets/` — shared CSS and JS; `tools/check_site.py` checks links, anchors and basic accessibility

**Planned, not yet built:** the AIC starter templates (`AI430-AIC01`…`04`, with Part B in each repo's `challenge/` folder) and their Classroom50 invites. Pages say so where the links will go.

Check the site before publishing:

```bash
python3 tools/check_site.py
```

If a change affects what students do, submit, or how it is graded, add a line under **Unreleased** in `CHANGELOG.md` in the same PR.

Content is © 2026 Clark Ngo under CC BY 4.0; code is MIT. See `LICENSE.md`.
