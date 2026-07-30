# Antithesis weekly platform reports

Status journal for the **Antithesis** engagement on this repository (Antithesis internal client name: **pragma**).

These pages are authored by Antithesis staff. They are separate from the CF [development logbook](Logbook-July-2026).

## Cadence

- One page per **ISO week**: `Antithesis-Report-YYYY-Www` (example: [Antithesis-Report-2026-W31](Antithesis-Report-2026-W31)).
- **Due every Thursday before the Discord meeting** (covers that ISO week so far; finish the page if anything material lands after the meeting).
- Missed Thursday: publish before the next meeting rather than skipping the week.
- Edit the wiki directly (repo Write access is enough), or use the [uploader skill](https://github.com/cardano-foundation/cardano-node-antithesis/tree/main/tools/antithesis-wiki-report). No PR required.

## Access

- Collaborators with **Write** on `cardano-foundation/cardano-node-antithesis` can edit the wiki.
- Contact CF maintainers if you need an invite.

## Tooling (preferred)

- **Agent skill:** [antithesis-wiki-report](https://github.com/cardano-foundation/cardano-node-antithesis/tree/main/tools/antithesis-wiki-report) — [SKILL.md](https://github.com/cardano-foundation/cardano-node-antithesis/blob/main/tools/antithesis-wiki-report/SKILL.md)
- **Uploader:** [scripts/upload-report.sh](https://github.com/cardano-foundation/cardano-node-antithesis/blob/main/tools/antithesis-wiki-report/scripts/upload-report.sh)

From a clone of this repository:

```bash
# scaffold this ISO week
tools/antithesis-wiki-report/scripts/upload-report.sh init \
  --authors "Your Name (@github)"

# edit Antithesis-Report-YYYY-Www.md, then publish
tools/antithesis-wiki-report/scripts/upload-report.sh publish \
  --authors "Your Name (@github)" \
  Antithesis-Report-YYYY-Www.md
```

Optional: symlink the skill into `~/.claude/skills/antithesis-wiki-report` for slash-command discovery.  
The script updates the week page, this index, and the sidebar, and **rejects authenticated report URLs**.

## Rules

1. **No authenticated Antithesis report URLs.** Those URLs embed short-lived tokens. Use **run IDs** only; CF opens reports from the tenant UI.
2. Keep the page public-safe: no secrets, no SSO cookies, no private customer data beyond what belongs in this public repo.
3. Prefer links to GitHub issues/PRs for work items over long prose.
4. When the week is done, add a row to the **Index** below and a sidebar link if the year section needs it.

## Index

| Week | Period (UTC) | Authors | Status |
|---|---|---|---|
| [2026-W31](Antithesis-Report-2026-W31) | 2026-07-27 → 2026-08-02 | — | stub |

## How to start a new week

1. Copy the [template](#template) into a new page named `Antithesis-Report-YYYY-Www`.
2. Fill metadata and sections (leave unused sections as `—` rather than deleting them).
3. Add a row to the **Index** on this page.
4. Add a link under **Antithesis reports** in [_Sidebar](_Sidebar).

## Template

Copy everything below the line into the new week page.

---

```markdown
# Antithesis platform report — YYYY-Www

**Authors:** Name (@github)  
**Period:** YYYY-MM-DD → YYYY-MM-DD (UTC)  
**Client / engagement:** pragma (Cardano Foundation / cardano-node-antithesis)

## 1. Runs executed

| When (UTC) | Test / directory | Commit | Status | Failing props | Run ID |
|---|---|---|---|---|---|
| | | | | | |

## 2. New / notable findings

- Property or symptom → short description → severity → GH issue if any

## 3. Platform / infra status

- Queue, flakes, access, image pull, composer, Antithesis-side incidents
- Anything blocking Cardano workloads this week

## 4. Coverage / product progress (Antithesis side)

- New capabilities, template changes, tooling, SLA notes

## 5. Asks for CF / open questions

- Concrete asks (owner if known)

## 6. Next week

- Planned runs and focus areas
```
