## Weekly Maintenance — 2026-12-07

### Issue and Repository Hygiene
- [x] Reviewed all open issues (20 open)
- [x] No completed issues to close — no recent commits reference `Closes #N` / `Fixes #N`
- [x] Commented on stale/active-need issues: #437 (secret rotation, now 20 days overdue), #436 (security tracker updated with new CRITICAL finding)
- [x] Ran `./scripts/update-issue-priorities.sh` → ISSUE_PRIORITIES.md regenerated
- [x] No TODO/FIXME comments found in `backend/src` or `frontend/src`
- [x] Pi hygiene script (`weekly-repo-hygiene.sh`) ran on 2026-12-06 (commit `1e6a805`) — no issues flagged for auto-close review

**Stale issues noted** (no activity ≥ 30 days, no comment added — these are expected-quiet backlog items):
- #261, #200, #307, #116, #84, #170, #66, #64, #63, #20, #19, #14, #13, #12, #9, #8 — all P3-low or P4-future feature requests; no action needed

### Database Maintenance
- [x] **SKIPPED: DB backup** — no live container access in cloud environment
- [x] **SKIPPED: DB size/health checks** — no live container access
- [x] Verified backup script DB name: `scripts/backup-database.sh` correctly uses `POSTGRES_DB="${POSTGRES_DB:-meal_planner}"` ✓

### Security Updates

#### npm / pnpm Audit Results

**Backend** (`pnpm audit`): **59 total** — 1 critical, 25 high, 27 moderate, 6 low
**Frontend** (`pnpm audit`): **43 total** — 1 critical, 18 high, 20 moderate, 4 low

**New since last audit (2026-11-16):**
| Package | Severity | Description | Production Risk |
|---------|----------|-------------|-----------------|
| `cross-spawn` | **CRITICAL** | Command injection on Windows when spawning batch files | **LOW** — Windows-specific; Pi runs Linux |

Updated `#436` (security tracker) with new critical + updated counts.

**`npm audit fix` result**: Failed — peer dependency conflict with `vitest`. Expected; Pi's `scripts/security-audit.sh` using `pnpm audit fix` is the correct fix path. No package.json changes made.

#### Credential Scan
- Scanned last 7 days of commits: **no credential leaks detected** ✓

#### Secret Rotation
- Read `docs/SECRET_ROTATION_STATUS.json`: all 5 secrets due 2026-11-17 (now **20 days overdue**)
- Issue #437 (P1-high, security) already open — added comment with updated day counts
- Root cause unknown from cloud: Pi cron (`15 3 * * 0`) may not be running or script erroring before push
- **Action required**: Check Pi cron / run `./scripts/rotate-secrets-if-due.sh` manually

### Performance Monitoring
- **SKIPPED: Container stats / API response times** — no live container access in cloud environment
- **SKIPPED: Log review** — no access to running container logs

### Code Quality
- [x] **Backend TypeScript build**: ✅ PASSES (no errors)
- [x] **Frontend TypeScript + Vite build**: ✅ PASSES (1.37s, no errors)
  - Warning: `react-core` chunk at 817.89 kB exceeds 500 kB — pre-existing, tracked separately
- [x] **Backend lint**: ✅ 0 errors, 316 warnings (all `no-explicit-any` / style — pre-existing)
- [x] **Frontend lint**: ✅ 0 errors, 7 warnings (all `react-hooks/exhaustive-deps` — pre-existing)
- [x] **TODO/FIXME scan**: 0 found ✓

### Documentation
- [x] ISSUE_PRIORITIES.md regenerated and committed

### User Feedback Review
- **SKIPPED: `data/maintenance-logs/feedback-triage-status.txt`** — no access to Pi filesystem from cloud environment
- Pi's `feedback-log-triage.sh` cron runs weekly; no verification path from cloud

### Open Issues Summary (20 open)
| # | Priority | Title | Status |
|---|----------|-------|--------|
| #437 | P1-high | All Pi secrets overdue for rotation | 20 days overdue — updated comment |
| #436 | P1-high | HIGH/CRITICAL vulnerabilities (ongoing tracker) | Updated with new CRITICAL finding |
| #416 | — | Verify maintenance-script logs pruned automatically | Stale — no updates |
| #406 | P1-high | Grocery list generation likely 404s | Still open — no fix in recent commits |
| #307 | P3-low | Accessibility: missing aria-labels | Quiet backlog |
| #261 | — | perf(e2e): Playwright storageState | Quiet backlog |
| #200 | P3-low | Pi: move Postgres to USB SSD | Quiet backlog |
| #170, #84 | P3-low | Recipe document/photo upload | Quiet backlog |
| #116, #9, #8, etc. | P3-low / P4-future | Feature requests | Quiet backlog |

### Notes
- `update-issue-priorities.sh` emitted one non-fatal error: `[: : integer expression expected` at line 530 — cosmetic, report generated correctly
- `npm audit` undercounts vulnerabilities vs `pnpm audit` (confirmed per project notes) — pnpm counts used in this report
- Both builds and lints pass cleanly — no regressions introduced

### Items Skipped (cloud environment — no live Pi/container access)
- DB backup and health checks
- Container stats / memory monitoring
- Application log review
- Feedback triage status check
- Worktree hygiene (local-only)
- Secret rotation execution (Pi-only)
