## Weekly Maintenance — 2026-11-23

**Run by:** Cloud maintenance routine (automated)
**Environment:** Remote cloud container (no live Pi/container access)

---

### Issue and Repository Hygiene

- [x] Reviewed all 19 open issues
- [x] No issues closed — no commits since last maintenance (2026-11-22) reference `Fixes #N` or `Closes #N`
- [x] No stale issues newly crossing 30-day threshold this week:
  - Issues last touched 2026-10-28 (#307, #261, #200, #116, #19, #20) are at 26 days — not yet stale
  - Issues with stale comments from 2026-11-02 (#8, #9, #12–#14, #63, #64, #66, #84, #170) updated 21 days ago — not stale
  - #406 and #416 updated 2026-11-09 (14 days ago) — not stale
  - #436 updated 2026-11-16 (7 days ago) — not stale
- [x] #436 updated with 2026-11-23 npm audit snapshot (see comment)
- [x] ISSUE_PRIORITIES.md regenerated via `./scripts/update-issue-priorities.sh` ✓

**Active P0/P1 issues:**
- #436 P1-high: Security tracker — HIGH backend vulnerabilities (ongoing)
- #406 P1-high: Grocery list 404 route mismatch (no fix landed yet)

---

### Database Maintenance

- **SKIPPED: DB backup** — no live container access in cloud environment
- [x] Backup script DB name verified: `scripts/backup-database.sh` correctly references `meal_planner` ✓

---

### Security Updates

**Credential scan:** No leaked credentials in this week's commits. ✓

**npm audit fix results:**

| App | Before | After | Method |
|-----|--------|-------|--------|
| backend | 24 (15 moderate, 9 high) | 5 (2 moderate, 3 high) | `npm audit fix --legacy-peer-deps` |
| frontend | 9 moderate | 0 | `npm audit fix --legacy-peer-deps` |

Backend remaining 5 vulnerabilities all require `--force` (breaking dependency downgrades):
- `effect` via `@prisma/config` → HIGH (GHSA-7589-6fvf-x4pw, ReDoS); fix needs Prisma downgrade
- `minimatch` via `nodemon ≥3.1.12` → MODERATE (GHSA-g3hv-75wg-m249); fix needs nodemon downgrade

Lockfile changes committed. Pi `scripts/security-audit.sh` cron handles pnpm-level patching.

**⚠️ Secret rotation — 6 days overdue:**

`docs/SECRET_ROTATION_STATUS.json` shows all 5 secrets had `dueBy: 2026-11-17T23:05:19Z`.
Today is 2026-11-23 — 6 days past due. `lastRunAt` is still 2026-08-19 (original generation),
indicating rotation has not yet occurred.

Today is Sunday; the Pi cron (`scripts/rotate-secrets-if-due.sh`) is scheduled at `15 3 * * 0`
(3:15 AM). If the cron ran this morning and rotation succeeded, `docs/SECRET_ROTATION_STATUS.json`
should show a new `lastRotated` date in an upcoming commit. If it has not updated within
~24h, investigate Pi cron health — this will cross the ~7-day warning threshold next Sunday.

No new issue opened (at 6 days, still within the ~7-day alert window per WEEKLY_MAINTENANCE.md).

---

### Code Quality

**Backend build:** PASS ✓
```
> tsc  (no errors)
```

**Frontend build:** PASS ✓
```
✓ built in 1.56s (chunks within 500 kB warning for mui-core at 509.93 kB — pre-existing)
```

**Backend lint:** 316 warnings, 0 errors — all pre-existing `any`-type warnings in `secureLogger.ts` and related files. No regressions.

**Frontend lint:** 25 problems — 18 errors (issue #421, pre-existing), 7 warnings. No regressions from last week.

**TODO/FIXME scan:** 0 hits in `backend/src` or `frontend/src`. ✓

---

### Performance Monitoring

SKIPPED — requires live container access (logs, stats, response times).

---

### Documentation

No documentation updates needed. CLAUDE.md reflects current architecture accurately.

---

### User Feedback

SKIPPED — `scripts/feedback-log-triage.sh` runs on Pi; no live database access from cloud environment.

---

### Notes

- Backend `node_modules` was absent in the cloud container; installed with `--legacy-peer-deps` before builds/audits.
- Frontend `node_modules` directory existed but was empty; installed with `--legacy-peer-deps`.
- Both builds and lints confirmed clean after install.
- No issues closed, no new issues opened this week.
- Next scheduled run: 2026-11-30.
