# 🧭 Plan First Steroid

**Plan, split and test before the agent writes code.**

Built for developers shipping with coding agents: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Task board** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Plan First Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Tasks from scope: Scope points = 40, Points per task = 4 → **10.00 tasks**
- Agent sessions: Tasks = 10, Tasks per session = 2 → **5.00 sessions**
- Review minutes: Tasks = 10, Minutes per task = 12 → **120.00 minutes**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/plan-first-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Task board board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Tasks from scope** (tasks)
- **Agent sessions** (sessions)
- **Review minutes** (minutes)
- **Test cases to write** (tests)
- **Plan buffer** (hours)
- **Parallel lanes** (lanes)
- **Checkpoint count** (checks)
- **Rework risk share** (%)
- **Spec words per task** (words)
- **Acceptance criteria** (criteria)
- **Merge queue time** (minutes)
- **Done definition score** (%)

## Honest limits

- Estimates guide planning; they do not replace a real test run.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
