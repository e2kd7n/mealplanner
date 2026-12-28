## Weekly Maintenance - 2026-12-28

(Automated cloud run; no access to the Pi or containers.)

### Issue and Repository Hygiene
- [x] Reviewed all 22 open issues (REST API; `gh issue list` GraphQL is blocked in cloud sessions)
- [x] Closed completed issues: none (no commits since 2026-12-21 other than maintenance)
- [x] Updated in-progress issues: #436, #437, #406, #439 (progress comments)
- [x] Stale issues (30+ days): P3/P4 backlog (#307, #261, #200, #170, #116, #84, #66, #64, #63, #20, #19, #14, #13, #12, #9, #8), already flagged earlier; not re-commented. #406 (P1) still unfixed.
- [ ] ISSUE_PRIORITIES.md regeneration SKIPPED: the script needs GraphQL (blocked here) and truncates output. Pi cron handles it.

### Database Maintenance
- [ ] Backup SKIPPED (no container access)
- [x] `scripts/backup-database.sh` defaults: `POSTGRES_DB=meal_planner`, container `meals-postgres`, user `mealplanner` (correct)

### Security Updates
- `pnpm audit`: backend 74 (2 critical, 30 high); frontend 49 (2 critical, 20 high). Worse than last week (64/46).
- Criticals: `cross-spawn` (both) and `vite` dev-server RCE GHSA-p4f5-76q4-ffq7 (both). Tracked in #436 (updated). No new issues needed.
- `npm audit` (no lockfile install): backend 24 (1 critical, 19 high), frontend 9 (2 critical, 5 high).
- `npm audit fix`: ERESOLVE in both dirs; no changes, nothing committed.
- Secret rotation: all five secrets 41 days overdue (dueBy 2026-11-17). Tracked in #437 (updated).
- Credential commit scan, access logs, SSL: not performed.

### Performance Monitoring
- SKIPPED (no container access)

### Code Quality
- [x] Backend build: passes (after `pnpm install --frozen-lockfile`; `npm run build` fails without installed deps)
- [x] Frontend build: passes (chunk-size warning only)
- [x] Backend lint: 0 errors, 316 warnings
- [x] Frontend lint: 0 errors, 7 warnings (#439 not reproduced)
- [x] TODO/FIXME: none found

### Documentation / User Feedback
- Not reviewed this run (Pi-side automation owns feedback triage).

### Notes
- Needing attention: #437 (secrets 6 weeks overdue), critical vulns (#436), #406 (P1 grocery route mismatch).
