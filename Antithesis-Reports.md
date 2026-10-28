# Antithesis weekly platform reports

Status journal for the **Antithesis** engagement on this repository (Antithesis internal client name: **pragma**).

These pages are authored by **Antithesis staff**. They are separate from the CF [development logbook](Logbook-July-2026).

## Format — Antithesis owns it

**Bring your own format.** CF does **not** prescribe sections, tables, or a report template.

Produce the weekly markdown with **your own Antithesis-owned skill / tooling**, then publish that file here. Whatever structure you already use for pragma status is fine, as long as the page is public-safe (see [Rules](#rules)).

CF only owns:

- **Where** it lives (this wiki, one page per ISO week)
- **When** it is due (Thursday before Discord)
- **Safety** (no authenticated report URLs / secrets)
- **Optional uploader** that writes your file to the wiki and updates this index

## Cadence

- One page per **ISO week**: `Antithesis-Report-YYYY-Www` (example: [Antithesis-Report-2026-W31](Antithesis-Report-2026-W31)).
- **Due every Thursday before the Discord meeting** (covers that ISO week so far; finish the page if anything material lands after the meeting).
- Missed Thursday: publish before the next meeting rather than skipping the week.
- Edit the wiki directly (repo Write access is enough), or use the [uploader skill](https://github.com/cardano-foundation/cardano-node-antithesis/tree/main/tools/antithesis-wiki-report). No PR required.

## Access

- Collaborators with **Write** on `cardano-foundation/cardano-node-antithesis` can edit the wiki.
- Contact CF maintainers if you need an invite.

## Tooling (optional CF uploader)

Publishes **your** markdown as-is. It does not generate report content or impose a template.

- **Agent skill:** [antithesis-wiki-report](https://github.com/cardano-foundation/cardano-node-antithesis/tree/main/tools/antithesis-wiki-report) — [SKILL.md](https://github.com/cardano-foundation/cardano-node-antithesis/blob/main/tools/antithesis-wiki-report/SKILL.md)
- **Uploader:** [scripts/upload-report.sh](https://github.com/cardano-foundation/cardano-node-antithesis/blob/main/tools/antithesis-wiki-report/scripts/upload-report.sh)

```bash
# 1. Generate the body with Antithesis's own skill (your format)
# 2. Publish that file:
tools/antithesis-wiki-report/scripts/upload-report.sh publish \
  --week 2026-W31 \
  --authors "Your Name (@github)" \
  path/to/your-report.md
```

Optional: symlink the CF skill into `~/.claude/skills/antithesis-wiki-report` for slash-command discovery.  
The script updates the week page, this index, and the sidebar, and **rejects authenticated report URLs**.

## Rules

1. **No authenticated Antithesis report URLs.** Those URLs embed short-lived tokens. Use **run IDs** only; CF opens reports from the tenant UI.
2. Keep the page public-safe: no secrets, no SSO cookies, no private customer data beyond what belongs in this public repo.
3. Prefer links to GitHub issues/PRs for work items when relevant.
4. Page filename must be `Antithesis-Report-YYYY-Www` so the index and sidebar stay consistent. The uploader enforces that naming when you pass `--week`.

## Index

| Week | Period (UTC) | Authors | Status |
|---|---|---|---|
| [2026-W43](Antithesis-Report-2026-W43) | 2026-10-19 → 2026-10-25 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W42](Antithesis-Report-2026-W42) | 2026-10-12 → 2026-10-18 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W41](Antithesis-Report-2026-W41) | 2026-10-05 → 2026-10-11 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W40](Antithesis-Report-2026-W40) | 2026-09-28 → 2026-10-04 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W39](Antithesis-Report-2026-W39) | 2026-09-21 → 2026-09-27 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W38](Antithesis-Report-2026-W38) | 2026-09-14 → 2026-09-20 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W37](Antithesis-Report-2026-W37) | 2026-09-07 → 2026-09-13 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W36](Antithesis-Report-2026-W36) | 2026-08-31 → 2026-09-06 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W35](Antithesis-Report-2026-W35) | 2026-08-24 → 2026-08-30 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W34](Antithesis-Report-2026-W34) | 2026-08-17 → 2026-08-23 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W33](Antithesis-Report-2026-W33) | 2026-08-10 → 2026-08-16 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W32](Antithesis-Report-2026-W32) | 2026-08-03 → 2026-08-09 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W31](Antithesis-Report-2026-W31) | 2026-07-27 → 2026-08-02 | Asghar Musani (@asgharmusani-antithesis-dev) | published |
| [2026-W30](Antithesis-Report-2026-W30) | 2026-07-20 → 2026-07-26 | Asghar Musani (@asgharmusani-antithesis-dev) | published |

## How to start a new week

1. Run **your** Antithesis skill to produce the weekly markdown (your format).
2. Publish with `upload-report.sh publish --week YYYY-Www your-file.md`, **or** paste into a new wiki page named `Antithesis-Report-YYYY-Www` and update this index + sidebar by hand.
