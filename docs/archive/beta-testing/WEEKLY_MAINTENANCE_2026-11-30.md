## Weekly Maintenance — 2026-11-30

**Run by:** Cloud maintenance routine (automated)
**Environment:** Remote cloud container (no live Pi/container access)

---

### Issue and Repository Hygiene

- [x] Reviewed all 19 open issues
- [x] No issues closed — no commits since last maintenance (2026-11-29) reference `Fixes #N` or `Closes #N`
- [x] Stale issues reviewed (30+ day threshold):
  - **#416** (created 2026-08-31, 91 days old, no real activity) — stale comment added flagging for resolution or closure
  - Issues last touched 2026-10-28 (#307, #261, #200, #116, #19, #20): 33 days since update — stale by policy; these are intentional P3-low/P4-future backlog items with no pending action, left open
  - P4-future enhancement issues (#66, #64, #63, #19, #20): intentionally deferred roadmap items, no comment added
- [x] #436 updated with 2026-11-30 npm audit snapshot (see comment on issue)
- [x] **New issue #437 opened**: `security: all Pi secrets overdue for rotation` (P1-high, security) — all 5 secrets are 13 days past their `dueBy` date with no rotation commit in git history; Pi cron investigation required
- [x] ISSUE_PRIORITIES.md regenerated via `./scripts/update-issue-priorities.sh` ✓

**Active P0/P1 issues:**
- #437 P1-high: **NEW** Secret rotation overdue — 13 days past dueBy, Pi cron not running or failing silently
- #436 P1-high: Security tracker — HIGH backend vulnerabilities (ongoing, pnpm audit: 18 HIGH backend / 12 HIGH frontend)
- #406 P1-high: Grocery list 404 route mismatch (no fix landed yet — confirmed still present this week)

---

### Database Maintenance

- **SKIPPED: DB backup** — no live container access in cloud environment
- [x] Backup script DB name verified: `scripts/backup-database.sh` correctly references `meal_planner` ✓

---

### Security Updates

**Credential scan:** No leaked credentials in this week's commits (scanned last 7 days via git log -p). ✓

**npm audit results (after install):**

| App | Before | After | Method |
|-----|--------|-------|--------|
| backend | 5 (3 high, 2 moderate) | 5 (3 high, 2 moderate) | `npm audit fix` — no changes (all require --force breaking changes) |
| frontend | 0 | 0 | — |

Backend remaining 5 vulnerabilities all require `--force` (breaking changes), not applied:
- `effect` via `@prisma/config@>=6.13.0` → HIGH (GHSA-7589-6fvf-x4pw, ReDoS); fix requires Prisma downgrade to 6.12.0
- `minimatch` via `nodemon>=3.1.12` → MODERATE (GHSA-g3hv-75wg-m249, DoS); fix requires nodemon downgrade
- Note: `npm audit fix` also failed due to peer dependency conflict (vitest@4.1.10 / @vitest/coverage-v8@4.1.10); no lockfile changes committed

Per automation notes (#436), the Pi's `scripts/security-audit.sh` using `pnpm audit` is authoritative — 18 HIGH backend / 12 HIGH frontend count from the last Pi run remains accurate.

**Secret rotation status — 13 days overdue (ACTION REQUIRED):**

`docs/SECRET_ROTATION_STATUS.json` shows all 5 secrets had `dueBy: 2026-11-17T23:05:19Z`.
Today is 2026-11-30 — 13 days past due. `lastRunAt` remains 2026-08-19 (original generation).

This exceeds the WEEKLY_MAINTENANCE.md "~7 days in the past" alert threshold.
**Issue #437 opened.** SSH to Pi and investigate `crontab -l | grep rotate` and `data/maintenance-logs/cron-secret-rotation.log`.

---

### Code Quality

**Backend build:** PASS ✓
```
> tsc  (no errors)
```

**Frontend build:** PASS ✓
```
✓ built in 1.43s
(!) mui-core chunk at 509.93 kB — pre-existing size warning, not a regression
```

**Backend lint:** 316 warnings, 0 errors — all pre-existing `@typescript-eslint/no-explicit-any` warnings. No regressions.

**Frontend lint:** 25 problems — 18 errors (pre-existing, related to issue #421), 7 warnings. No regressions from last week.

**TODO/FIXME scan:** 0 hits in `backend/src` or `frontend/src`. ✓

---

### Performance Monitoring

SKIPPED — requires live container access (logs, stats, response times).

---

### Documentation

No documentation updates needed.

---

### User Feedback

SKIPPED — `scripts/feedback-log-triage.sh` runs on Pi; no live database access from cloud environment.

---

### Notes

- Backend `node_modules` absent in cloud container; installed with `--legacy-peer-deps` before builds/audits (recurring cloud environment pattern — see prior maintenance reports).
- `npm audit fix` aborted with peer dependency conflict (vitest peer mismatch) on both apps; no lockfile changes committed this run.
- Issue #437 (secret rotation) is the most time-sensitive finding this week — 13 days overdue warrants immediate Pi investigation.
- Issue #406 (grocery list 404) confirmed still unresolved: `frontend/src/services/api.ts:252-253` posts to `/grocery-lists/generate`; backend only has `/grocery-lists/from-meal-plan/:mealPlanId`.
- Next scheduled run: 2026-12-07.
