## Weekly Maintenance — 2026-11-16

**Run by:** Cloud maintenance routine  
**Environment:** Remote cloud (no live Pi / container access)

---

### Issue and Repository Hygiene

- [x] Reviewed all open issues (19 open total)
- [x] No issues found to close — recent commits do not reference completing any open issue
- [x] No stale issues found — all 19 open issues were updated within the last 19 days (most recent maintenance run was 2026-11-09)
- [x] `./scripts/update-issue-priorities.sh` run — ISSUE_PRIORITIES.md regenerated (1 file changed)
- [x] Pi-flagged "appears resolved" candidates: none flagged in latest log (no issue-hygiene cron log accessible from cloud)
- [x] No duplicate issues detected
- [x] All issue labels up to date per script output

**Open issue summary (19 total):**
| # | Title | Priority |
|---|-------|----------|
| #436 | security: HIGH vulnerabilities — ongoing tracker | P1-high |
| #416 | Verify maintenance-script logs actually get pruned | (none) |
| #406 | Grocery list generation likely 404s: frontend/backend route mismatch | P1-high |
| #307 | Missing aria-labels on icon-only buttons | P3-low |
| #261 | perf(e2e): use storageState to avoid per-test UI login | (none) |
| #200 | Pi: move Postgres data volume to USB SSD | P3-low |
| #170 | Add photo capture and PDF upload | P3-low |
| #116 | Add Cost Tracking for Budget-Conscious Users | P3-low |
| #84 | Add recipe document upload | P3-low |
| #66 | Publish Meals to ICS Calendar feed | P4-future |
| #64 | Implement Advanced Features (Nutrition Tracking) | P4-future |
| #63 | Evaluate Scaling Strategy | P4-future |
| #20 | Pantry Integration with Grocery Lists | P4-future |
| #19 | Grocery List Regeneration and Sync Detection | P4-future |
| #14 | Implement Nutrition Guideline Warnings | P3-low |
| #13 | Implement Nutrition Dashboard | P3-low |
| #12 | Integrate Nutrition Database for Auto-Population | P3-low |
| #9 | MyFitnessPal Integration | P3-low |
| #8 | Grocery List Optimization | P3-low |

---

### Database Maintenance

- [x] **Backup skipped** — no live container access in cloud environment
- [x] Backup script DB name verified: `scripts/backup-database.sh` correctly references `meal_planner` ✅

---

### Security Updates

- [x] `pnpm audit` run on backend: **49 vulnerabilities (18 HIGH, 25 moderate, 6 low)**
- [x] `pnpm audit` run on frontend: **32 vulnerabilities (12 HIGH, 16 moderate, 4 low)**
- [x] No CRITICAL findings — no immediate escalation required
- [x] Issue #436 updated with 2026-11-16 pnpm audit snapshot (renamed to ongoing tracker)
- [x] `pnpm audit fix` not supported by pnpm v11.1.2 in cloud env — Pi's `scripts/security-audit.sh` cron handles patching
- [x] Credential leak scan: **no matches** in commits from past 7 days ✅

**Notable security items:**
- Production-reachable HIGH findings: **engine.io** (Socket.io DoS), **zod** (memory exhaustion in validation), **body-parser** (Express DoS), **follow-redirects** (credential headers exposure via axios)
- Action needed on Pi: run `./scripts/security-audit.sh` to apply non-breaking patches

**Secret rotation status** (from `docs/SECRET_ROTATION_STATUS.json`):
- Last rotated: **2026-08-19** (all 5 secrets)
- Due by: **2026-11-17** (TOMORROW) — `postgres_password`, `jwt_secret`, `jwt_refresh_secret`, `session_secret`, `redis_password`
- ⚠️ All secrets are due for rotation tonight. The Pi's `scripts/rotate-secrets-if-due.sh` cron (Sunday 03:15) should handle this automatically. Verify it ran successfully by checking `docs/SECRET_ROTATION_STATUS.json` after it fires.

---

### Performance Monitoring

- [x] **Skipped** — no live container/log access in cloud environment

---

### Code Quality

- [x] Backend TypeScript build: **PASS** (tsc, clean output) ✅
- [x] Frontend Vite build: **PASS** (1.69s, with pre-existing chunk size warning: `mui-core` 509.93 kB > 500 kB limit) ✅
- [x] Backend ESLint: **PASS** — 316 warnings, 0 errors (all pre-existing `@typescript-eslint/no-explicit-any`) ✅
- [x] Frontend ESLint: **PASS** — 7 warnings, 0 errors (all pre-existing `react-hooks/exhaustive-deps`) ✅
- [x] TODO/FIXME scan: **0 hits** in `backend/src` or `frontend/src` ✅

**Note:** pnpm v11.1.2 (`/opt/node22/bin/pnpm`) used for install and linting to match Pi lockfile resolution. `npm install --legacy-peer-deps` installs different ESLint plugin versions that cause 18 spurious lint errors — always use pnpm.

---

### Documentation Updates

- [x] No documentation updates required this week

---

### User Feedback Review

- [x] **Skipped** — feedback-log-triage.sh runs on Pi (requires live database access); cloud routine has no DB access

---

### Worktree Hygiene

- [x] **Skipped** — worktrees are local-machine only state; prune-worktrees.sh runs via Windows Scheduled Task

---

### Items Committed and Pushed

1. ISSUE_PRIORITIES.md regenerated (update-issue-priorities.sh)
2. This maintenance report

---

### Critical / Action Items

| Priority | Item | Action |
|----------|------|--------|
| ⚠️ HIGH | Secret rotation due **tomorrow (2026-11-17)** | Verify Pi cron fires tonight (`rotate-secrets-if-due.sh`); check `docs/SECRET_ROTATION_STATUS.json` after Sunday |
| P1 | 18 HIGH backend / 12 HIGH frontend vulns (engine.io, zod, body-parser, follow-redirects are production-reachable) | Run `./scripts/security-audit.sh` on Pi to apply patches |
| P1 | Issue #406 — grocery list generation 404 (frontend/backend route mismatch) | Still open, unresolved |

### Notes

- All 19 open issues are within normal staleness thresholds (all updated within 19 days)
- Builds and lints are clean
- No new issues opened this week (all HIGH vulns already tracked in #436)
