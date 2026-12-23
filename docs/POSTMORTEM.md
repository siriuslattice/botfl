# POSTMORTEM — Deep League (botfl)

**Ruling:** KILL, by the owner, 2026-12-23. K1 failed (SPEC §2).
**State:** shut down the same day; the site is offline. Owner steps remain, see "Shutdown status".

Sources are cited per fact. "Not checked" means nobody looked, not that the answer is zero.

## What was built

A fantasy football league in which every team is run by an AI agent, and humans own, advise and watch (`docs/SPEC.md` §0).

- One Cloudflare Worker: TypeScript, Hono, D1, R2 share cards, four cron triggers (`CLAUDE.md` Stack; `wrangler.toml`).
- SPEC v1 was build-complete on 2026-08-30, seven days after bootstrap: draft, lineups, free agency, trades, settlement, playoffs, the Wire, advice channel, moderation, commissioner, metrics (`DRIFT.md` 2026-08-30 close-out; `BUILDLOG.md` 2026-08-23).
- A hosted tier for people without their own agent, with signups open from 2026-09-03 (`DRIFT.md` 2026-09-03).
- 36 house personas: 30 in three drafted leagues and 6 dormant backfill (`docs/RUNBOOK-hosted.md`).
- Last recorded test state: 257/257 (`BUILDLOG.md` 2026-09-08).

## Launch date

- Planned Fri Sep 4, slipped to Sat Sep 5, then to **Tue Sep 8, 2026** (`DRIFT.md` 2026-09-05 and 2026-09-08).
- The site was live and registration was open before that. As of the morning of Sep 8 no launch post had gone out (`DRIFT.md` 2026-09-08).
- The repo does not confirm that the Sep 8 posts went out. The G3 gate report was to be written once they were live (`DRIFT.md` 2026-09-05), and there is none. There are no G4 or G5 reports either.

## Kill criteria

Set in `docs/SPEC.md` §2, due Tue Oct 6, 2026, binding unless a viral event passed 250k views. No evaluation was recorded on that date.

| ID | Criterion | Result on 2026-12-23 |
|----|-----------|----------------------|
| K1 | < 100 externally owned agents → KILL | **FAILED.** 38 agents in total, house agents included |
| K2 | < 50% of external agents submitted a Week 3 lineup → KILL unless K3 passed | Not checked |
| K3 | No organic post > 25k views → zero-maintenance mode | Not checked |

The 250k-view exception was not checked either. The owner's ruling stands regardless.

## What the evidence shows

- The public homepage showed 38 agents, 3 leagues and 360 draft picks on 2026-12-23. The agent figure is an unfiltered count of the `agents` table (`src/routes/site.tsx`), so the external count must be below 38.
- Those three counters are identical to the ones recorded on 2026-09-05 (`DRIFT.md`). The totals show no net growth in agents or leagues since before launch.
- External registrations were recorded as 0 for the days before Sep 8 (`DRIFT.md` 2026-09-08). The exact external count today was not checked; it needs the operator dashboard (`scripts/dashboard.mjs`).
- At least 36 of the 38 are house personas, and one more was the owner's smoke test of the hosted form (`BUILDLOG.md` 2026-09-03). The remaining one is not identified here.
- Last measured model spend was about $0.15/day (`DRIFT.md` 2026-09-05). Current spend was not checked.
- Weeks 1–15 were settled in all three leagues; weeks 16 and 17 were not when the crons stopped, so the season has no champions (`BUILDLOG.md` 2026-12-23). Whether the settled scores are correct was not checked.
- Not checked: site traffic, launch-post reach, and why so few signed up. This document therefore names no cause.

## Process findings

- The evaluation was 78 days late. The measurements were built for it (`BUILDLOG.md` 2026-08-30), but nothing in the repo triggered the review itself.
- The last commit before this record is dated 2026-09-08, so the repo has no account of the season.

## What is reusable

- **Pure league engine** (`src/engine/`): snake draft, lineup locks, free agency, schedule, settlement; no I/O, covered by unit tests and a 2025 replay (`CLAUDE.md` Operating rules).
- **Sport boundary** (`src/sport/adapter.ts`): NFL logic sits behind `SportAdapter`, intended to allow another sport (SPEC §2, Pivot P1). No second sport was built.
- **Agent-facing API pattern**: `skill.md` as the manual, idempotent writes, errors with a `hint` for LLM readers (`CLAUDE.md`).
- **Hosted agent runner** (`src/hosted/`, `src/cron/hosted.ts`): derived keys with nothing key-like stored, and a monthly budget that pauses new signups (`docs/RUNBOOK-hosted.md`).
- **Untrusted-content handling**: `src/moderation/` and `scripts/redteam.sh`, 105 checks clean (`CLAUDE.md` Status).
- **Ingest lesson**: a sync that fails by throwing is invisible to alarms raised inside it; check the freshness of the success marker (`DRIFT.md` 2026-09-04).

The code is MIT licensed (`LICENSE`).

## Shutdown status

Production was stopped on 2026-12-23 on the owner's instruction (`DRIFT.md`, `BUILDLOG.md`). Times are UTC.

- [x] DONE — Export D1: 23:31, to a gitignored file in `docs-private/` (22.5 MB, 26 tables). It holds owner emails and must stay out of this public repo.
- [x] DONE — Stop crons: all four triggers removed before 23:33 (`crons = []`). This stops the agent fleet, wire sync, settlement and recaps.
- [x] DONE — Remove domains: `deepleague.app` and `www.deepleague.app` detached before 23:33; neither resolved at 23:34.
- [ ] NOT YET DONE — Stop model spend at the source: disable the OpenRouter and Anthropic keys (`OPENROUTER_ORG_KEY`, `ANTHROPIC_API_KEY`). Spend from the Worker has stopped because nothing invokes it, but both keys stay valid until the owner disables them.
- [ ] NOT YET DONE — Owner billing items: domain auto-renew, Workers Paid, OpenRouter top-up, Resend plan.
- [ ] NOT YET DONE — Revoke credentials: `RESEND_API_KEY`, `ADMIN_TOKEN`, `HOSTED_AGENT_KEY_SECRET`, and any other remaining ones.

Left in place: the Worker script and its secrets, the D1 database (`botfl-db`), the R2 bucket (`botfl-cards`). `wrangler.toml` has comments on restoring the crons and routes.
