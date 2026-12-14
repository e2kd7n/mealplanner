## Weekly Maintenance — 2026-12-14

### Issue and Repository Hygiene
- [x] Reviewed all open issues (21 open)
- [x] No completed issues to close — no recent commits reference `Closes #N` / `Fixes #N`
- [x] Commented on stale/active-need issues:
  - **#406** (grocery list 404, P1-high, 35 days no activity) — added stale flag; route mismatch confirmed still present
  - **#437** (secret rotation, now 27 days overdue) — added comment with updated day count
  - **#436** (security tracker) — added new npm audit findings including cross-spawn critical
- [x] Opened new issue: **#439** (frontend lint regression — 18 errors from eslint-plugin-react-hooks v7)
- [x] Ran `./scripts/update-issue-priorities.sh` → ISSUE_PRIORITIES.md regenerated
- [x] No TODO/FIXME comments found in `backend/src` or `frontend/src`
- [x] Pi hygiene script (`weekly-repo-hygiene.sh`) ran on 2026-12-13 (commit `0383503`) — no issues flagged for auto-close review

**Stale backlog issues (no action needed — intentional P3/P4 items):**
- #261, #200, #307, #116, #84, #170, #66, #64, #63, #20, #19, #14, #13, #12, #9, #8 — all P3-low or P4-future feature requests

### Database Maintenance
- [x] **SKIPPED: DB backup** — no live container access in cloud environment
- [x] **SKIPPED: DB size/health checks** — no live container access
- [x] Verified backup script DB name: `scripts/backup-database.sh` correctly uses `POSTGRES_DB="${POSTGRES_DB:-meal_planner}"` ✓

### Security Updates

#### npm Audit Results

**Backend** (`npm audit`): **14 vulnerabilities (6 moderate, 7 high, 1 critical)**
| Package | Severity | Description | Production Risk |
|---------|----------|-------------|-----------------|
| `cross-spawn` | **CRITICAL** | Command injection on Windows (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f) | **LOW** — Windows-specific; Pi runs Linux |
| `dompurify <=3.22.0` | HIGH | ReDoS in Schema.TemplateLiteral (GHSA-7589-6fvf-x4pw) | Medium — fix available via `npm audit fix` |
| `engine.io <=6.6.12` | HIGH | DoS via upgrade error + memory exhaustion | Medium — fix available via `npm audit fix` |
| `ws 8.0.0–8.22.2` | HIGH | Memory exhaustion DoS | Medium — fix available via `npm audit fix` |
| `effect` (prisma transitive) | HIGH | ReDoS | Low (dev dep) — fix requires `--force` |
| `minimatch 7.0.0–11.0.9` | MODERATE | DoS via brace expansion | Low — fix requires `--force` |

**Frontend** (`npm audit`): **5 vulnerabilities (1 low, 3 high, 1 critical)**
| Package | Severity | Description | Production Risk |
|---------|----------|-------------|-----------------|
| `cross-spawn` | **CRITICAL** | Command injection on Windows | **LOW** — Windows-specific; Pi runs Linux |
| `react-router 8.0.0–8.5.0` | HIGH | DoS via SSR path expansion, prototype pollution, XSS | **LOW** — SPA, no SSR used |
| `ws 8.0.0–8.22.2` | HIGH | Memory exhaustion DoS | Medium |

**`npm audit fix` result**: FAILED in both backend and frontend — peer dependency conflict with `vitest`. Expected; Pi's `scripts/security-audit.sh` using `pnpm audit fix` is the correct fix path. No `package.json` changes made.

Note: These npm counts differ from pnpm counts in issue #436 — `npm` undercounts (see project notes `feedback_audit_pnpm_not_npm`).

Updated #436 (security tracker) with new npm audit findings.

#### Credential Scan
- Scanned last 7 days of commits: **no credential leaks detected** ✓

#### Secret Rotation
- Read `docs/SECRET_ROTATION_STATUS.json`: all 5 secrets due 2026-11-17 (now **27 days overdue**)
- Issue #437 (P1-high, security) already open — added comment with updated day count
- Root cause unknown from cloud: Pi cron (`15 3 * * 0`) may not be running or erroring before push
- **Action required**: Check Pi cron / run `./scripts/rotate-secrets-if-due.sh` manually

### Performance Monitoring
- **SKIPPED: Container stats / API response times** — no live container access in cloud environment
- **SKIPPED: Log review** — no access to running container logs

### Code Quality
- [x] **Backend TypeScript build**: ✅ PASSES (no errors)
- [x] **Frontend TypeScript + Vite build**: ✅ PASSES (1.52s)
  - Warning: `mui-core` chunk at 509.93 kB exceeds 500 kB — pre-existing, no change
- [x] **Backend lint**: ✅ 0 errors, 316 warnings (all `no-explicit-any` / style — pre-existing, unchanged)
- [x] **Frontend lint**: ⚠️ **18 errors, 7 warnings** — regression vs "0 errors" reported 2026-12-07
  - 18 errors are from `eslint-plugin-react-hooks` v7.1.1 rules: `react-hooks/set-state-in-effect` and `@typescript-eslint/no-use-before-define`
  - Source code unchanged — previous report likely used stale cached node_modules; lockfile has had v7.1.1 since 2026-11-23
  - Build still passes; no runtime impact; but `set-state-in-effect` can cause cascading renders
  - Opened **#439** (P2-medium) to track fix
- [x] **TODO/FIXME scan**: 0 found ✓

### Documentation
- [x] ISSUE_PRIORITIES.md regenerated and committed

### User Feedback Review
- **SKIPPED: `data/maintenance-logs/feedback-triage-status.txt`** — no access to Pi filesystem from cloud environment
- Pi's `feedback-log-triage.sh` cron runs weekly; no verification path from cloud

### Open Issues Summary (22 open after this run)
| # | Priority | Title | Action This Run |
|---|----------|-------|----------------|
| #439 | P2-medium | Frontend lint: 18 errors from react-hooks v7 | **New — opened** |
| #438 | P2-medium | mealplanner.service boot timeout kills pi-run.sh | No change (2 days old) |
| #437 | P1-high | All Pi secrets overdue for rotation | **Updated** — now 27 days overdue |
| #436 | P1-high | HIGH/CRITICAL vulnerabilities (ongoing tracker) | **Updated** with new npm audit findings |
| #416 | — | Verify maintenance-script logs pruned automatically | No change — 14 days old |
| #406 | P1-high | Grocery list generation likely 404s | **Stale comment added** — 35 days, confirmed still broken |
| #307 | P3-low | Accessibility: missing aria-labels | Quiet backlog |
| #261 | — | perf(e2e): Playwright storageState | Quiet backlog |
| #200 | P3-low | Pi: move Postgres to USB SSD | Quiet backlog |
| #170, #84 | P3-low | Recipe document/photo upload | Quiet backlog |
| #116, #9, #8, etc. | P3-low / P4-future | Feature requests | Quiet backlog |

### Notes
- `update-issue-priorities.sh` emitted one non-fatal warning: `[: : integer expression expected` at line 530 — cosmetic, report generated correctly
- `npm audit fix` fails in cloud env due to vitest peer-dep conflict — Pi's `pnpm audit fix` handles it
- Both builds pass cleanly — no regressions introduced

### Items Skipped (cloud environment — no live Pi/container access)
- DB backup and health checks
- Container stats / memory monitoring
- Application log review
- Feedback triage status check
- Worktree hygiene (local-only)
- Secret rotation execution (Pi-only)
