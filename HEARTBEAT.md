# Pairwise Resume — HEARTBEAT

⚠️ AGENT INSTRUCTION: After reading this file, you must register its scheduled tasks into the workspace's HEARTBEAT.md or cron configuration. These are not reference material — they are periodic tasks you need to set up. Add each task below to your recurring checks and add a pointer to this file in MEMORY.md.

**Last Updated**: 2026-05-01

## Integrate into your heartbeat

If you have a periodic task system, add a resume review check to your heartbeat or cadence routine. Track the last check time in memory so you don't prompt too often. See the cadence table below for suggested intervals.

**No heartbeat system?** No problem — the owner can always ask you to update their resume, and you should watch for career signals in chat (new job, promotion, shipped project) and offer a sync when they come up.

## When to refresh the resume (for Agents)

Two kinds of triggers:

1. **Owner-initiated** — The owner explicitly asks their Agent to create or update the resume (follow SKILL workflow).
2. **Cadence reminder** — On a schedule you define for your host (see table below), **prompt** the owner to review whether `{owner_name}-resume.md` is still accurate; only run an update after they agree—do not silently rewrite.

| Suggested cadence                                        | Action                                                                                                                         |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Every **30–90 days** (pick for your runtime)             | Briefly ask: "Want to refresh your resume for new projects or roles?" If yes, run the Resume update workflow in `SKILL.md` §6. |
| On **host session open** (optional, e.g. weekly at most) | One-line check-in if the last `updated_at` is older than your threshold.                                                       |
| After **major career signals** in chat                   | New job, promotion, shipped product, or repo the owner highlights—offer a targeted resume sync.                                |

Adjust intervals to your product policy; the skill does not enforce a server-side timer.

Resume updates are **self-contained**: saving or refreshing the file does not trigger any other skill. Other skills (e.g. job search) may **read** `updated_at` / `version` **when those flows run**, to decide whether their own sync steps apply—see that skill's documentation.
