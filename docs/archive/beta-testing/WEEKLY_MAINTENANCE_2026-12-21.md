## Weekly Maintenance - 2026-12-21

(Automated cloud run; no access to the Pi or containers.)

### Issue and Repository Hygiene
- [x] Reviewed all open issues (24 open, via REST API; `gh issue list` GraphQL is blocked in cloud sessions)
- [x] Closed completed issues: none (no commits since 2026-12-14 other than maintenance/priorities)
- [x] Updated in-progress issues: #436, #437, #406, #439 (progress comments)
- [x] Stale issues (30+ days): #307, #261, #200, #170, #116, #84, #66, #64, #63, #20, #19, #14, #13, #12, #9, #8 (all P3/P4 backlog, already flagged in earlier runs; not re-commented). #406 (P1) still unfixed, ~48 days.
- [ ] ISSUE_PRIORITIES.md regeneration SKIPPED: `scripts/update-issue-priorities.sh` depends on GraphQL, which is blocked here; it produced a truncated file (dropped most issues), so the output was discarded. The Pi cron job handles this.

### Database Maintenance
- [ ] Backup SKIPPED (no container access)
- [x] `scripts/backup-database.sh` defaults to `POSTGRES_DB=meal_planner`, container `meals-postgres`, user `mealplanner` (correct)

### Security Updates
- `pnpm audit` (the project lockfile): backend 64 vulns (2 critical, 25 high); frontend 46 (2 critical, 18 high).
- Criticals: `cross-spawn` (Windows command injection; both apps) and `vite` (dev-server RCE GHSA-p4f5-76q4-ffq7; frontend). Tracked in #436 (updated).
- `npm audit`: backend 15 (1 critical, 7 high), frontend 7 (2 critical, 3 high).
- `npm audit fix` failed in both dirs with ERESOLVE (vitest vs @vitest/coverage-v8 peer conflict); no changes made, nothing committed. `npm ci` fails for the same reason; `pnpm install --frozen-lockfile` works.
- Secret rotation: all five secrets 34 days overdue (dueBy 2026-11-17); status file unchanged since 2026-08-19. Tracked in #437 (updated). Pi cron needs diagnosis.
- Commit credential scan, access logs, SSL: not performed (no live access).

### Performance Monitoring
- SKIPPED (no container access)

### Code Quality
- [x] Backend `npm run build`: passes
- [x] Frontend `npm run build`: passes (chunk-size warning only)
- [x] Backend lint: 0 errors, 316 warnings (mostly no-explicit-any)
- [x] Frontend lint: 0 errors, 7 warnings (exhaustive-deps). #439 reported 18 errors; not reproduced with pnpm-installed deps (commented).
- [x] TODO/FIXME in backend/src and frontend/src: none found

### Documentation / User Feedback
- Not reviewed this run (Pi-side automation owns feedback triage).

### Notes
- Needing attention: #437 (secrets overdue, 5 weeks), critical vuln fixes (#436), #406 (grocery generation route mismatch, P1).
