# Release 1: Deployment Checklist & Recovery Procedure

**Scope:** Phases 0.5, 1, 2, PIN protection, the UI/UX redesign and the D12 fix (CR-001 to CR-006), released as one upgrade (DEC-018, DEC-021).

**Also included:**
- CR-007 (savings);
- **CR-008, the DB-7 public deployment boundary** (DEC-031): the app moves to `app/`, Netlify publishes only `app/`, interim security headers, and a prepared rollback build. It is configuration only; the app's behaviour is unchanged.
**From:** live `main` @ `8e33d44` (schema 9).
**To:** the work-branch head at approval time (schema 10).
**Status: NOT DEPLOYED. Waiting for the owner's preview review and explicit approval.**

---

## 1. Release gate (DEC-018)

| # | Condition | Status | Evidence |
|---|---|---|---|
| 1 | Owner reviews the preview on their phone with realistic made-up data | ⏳ **Owner** | §3 below |
| 2 | Migration tested on representative copies of existing data | ✅ (re-run after the redesign: `evidence/redesign-migration.txt`) | `tests/migration.js` → `evidence/release-1-migration.txt`: 4 data sets (earliest/no-schema, schema 5, heavy 1,498-entry schema 9, messy values) |
| 3 | Balances, transactions, goals, debts, bills and account histories correct after upgrade | ✅ | Same suite. Every record is compared with the original live app. Balances match an independent re-implementation, in total and for every account card. |
| 4 | Successful rollback test | ✅ | The pre-accounts copy imports into the **original** live app with results identical to before the upgrade (4/4). Upgraded data survives the emergency rollback build unchanged (4/4). |
| 5 | Deployment checklist and recovery procedure | ✅ | This document, §5–§8 |
| 6 | D3 / D9 / D10 assessed as release blockers | ✅ | §4: none blocking |
| — | Regression suite | ✅ | 54 passed, 0 failed after the redesign (`evidence/redesign-tests.txt`); 76/76 UI snapshots stable |
| — | Redesign changed nothing in the engine | ✅ | `evidence/redesign-engine-fingerprint.txt`: 106/106 unchanged |
| — | Accessibility (overflow, touch targets, WCAG AA contrast; light+dark; 320/360/390/1280px) | ✅ | `evidence/redesign-ui-audit.txt`: 0 issues |
| — | **Owner's explicit approval to deploy** | ⏳ **Owner** | Must be a clear message, e.g. "Deploy Release 1" |

## 2. What changes for users (plain language)
- On first opening, their data upgrades automatically **on their own phone**. An untouched copy is kept on the device.
- **Their total goes up by the money they had saved towards goals.** The old app wrongly counted savings as spending.
- Their spending figures go down by savings and debt repayments. Neither is spending.
- **Accounts** appear (M-Pesa, Cash, Bank, …). Older entries are placed by payment method, so some accounts may show below zero until the user taps **Reconcile**. A banner explains this.
- **The app looks new:** calmer colours, clearer screens, a bottom bar on phones. Nothing they could do before is removed.
- Their **PIN keeps working**. It is now stored in a protected form and never put in backups.
- A backup reminder appears until they download a backup.

## 3. Owner preview review (phone, about 20 minutes)
**Detailed step-by-step guide (verified 26 Nov against preview commit `1325ee9`):** `RELEASE_1_OWNER_TEST_GUIDE.md` (T1–T19, with expected figures and failure conditions). The short list below is kept for reference.
The preview is **https://deploy-preview-1--pesa-pilot.netlify.app**. It is a separate address with its own empty storage, so **nothing you do there touches the live app or anyone's data**.

1. Open the preview. Complete the welcome screen with any name and a test PIN, e.g. 1234.
2. **Load the demo data.**
   - **Claude sends you the demo file directly in the chat** (it's made-up data). Save it to your phone. Since DB-7 it is no longer published on the preview, and once the repository is private the GitHub link won't work either.
   - In the preview: Settings (under **More** on a phone) → **Import backup** → choose that file.
   - This is made-up data in the *old* format, so importing it also exercises the upgrade.
3. **Check, and note anything confusing:**
   - **Home:** total, the "set aside for goals" line, safe to spend, and the backup reminder.
   - **First impressions of the new design:** is it clear what each screen shows, with no explanation needed? Try the bottom bar and **More**.
   - **Money:** account cards. Reconcile *Cash* to an amount you choose. Then reverse that adjustment and see that both entries remain.
   - **Transfer:** move money M-Pesa → a new "M-Shwari" account (Money → ＋ Account, type Savings).
   - **Goals:** Set aside → Move money (to M-Shwari) → Use / release. Try to set aside more than is available; it must refuse.
   - **Plan:** Edit plan → "Irregularly", 1 week, buffer 1,000. Read the breakdown. Add an expected income and mark it Received.
   - **Debts:** "Loan from Otieno" shows "No repayment plan". Record a Fuliza repayment.
   - **Settings:** change the PIN. Close the browser, reopen, and unlock with the new PIN. Download a backup and see the reminder disappear.
4. Tell me what felt wrong, unclear or slow. Nothing is too small.

## 4. Release-blocker assessment of open defects

| ID | Issue | Risk to data or trust in Release 1 | Verdict |
|---|---|---|---|
| D3 | No "money owed to me" | Missing feature. Users can't track lending yet; the workaround is a note. No effect on existing records. | **Not blocking.** Phase 3 |
| D9 | No PWA manifest / service worker | "Install app" doesn't work and offline loading isn't supported. Data is unaffected. Adding a service worker later needs a careful update strategy so users don't get stuck on old versions. | **Not blocking.** Phase 4, with its own decision |
| D10 | Dates use the phone's timezone | Tested: the upgrade gives identical records in Nairobi, New York and Kolkata timezones. Only "today" follows the phone's clock, which is correct for a phone set to Kenyan time. | **Not blocking** |
| R1 | **New:** the app open in two tabs during the upgrade | An old-version tab could save over new data. The new version reloads when another tab saves (tested). The *old* version can't be changed, so a tab left open from before deployment is a small residual risk. | **Mitigated.** Deploy at a quiet hour (§6) |
| R2 | **New:** redeploying the original build after release | The original loader converts unknown entries to expenses and drops accounts. **Proven destructive** for upgraded data. | **Never redeploy `8e33d44`.** Use §8 instead |
| R3 | Browser serving an old cached page | Netlify normally tells browsers to recheck HTML on every load (`max-age=0, must-revalidate`), so a reload gets the new version. To be confirmed after deployment (§7). | Low |
| R4 | **New (26 Nov): Release 1 displays cancelled expected payments.** Release 1 knows only "received" and "not received". If it ever runs against data from a future schema 11 version (an old tab left open, or a rollback to Release 1), a payment cancelled in schema 11 **appears in Release 1's expected-income list (Plan) and in Home's "If expected income arrives" line**. Tested: `prototypes/schema11/e2e-release1.js`, step 3. | **No effect on available money:** expected income is never counted in Left to spend or safe to spend. Display only, and temporary: the cancellation is restored from `cancelledAt` when the newer version reopens. Release 1 itself creates no cancelled payments, so this can't happen until schema 11 exists. | **Accepted for Release 1 (display only).** Mitigations at schema 11: D13 released first; schema 11 backups refused by Release 1; `cancelledAt` as the source of truth; never roll back to Release 1 after schema 11; the cancellation test re-run against the real DB-5 code before that release. **Related (if the D14 proposal is approved):** Release 1 reversing a planned expense wouldn't restore planned spending. Same safeguards. |

## 5. Pre-deployment steps (Claude, on the day)
- [ ] Work branch up to date. `npm test` passes in full (regression + migration). UI snapshot stable.
- [ ] Preview rebuilt from the exact commit being released, and its status is "Deploy Preview ready".
- [ ] Record the release commit hash here: `________`.
- [ ] Confirm `main` is still `8e33d44`, so nothing slipped in.
- [x] **Keep `docs/` (research, prototypes, demo data) off the live site:** **DB-7 implemented on the branch (DEC-031, CR-008).** Netlify publishes only `app/`. **Real preview checks PASSED** (owner, on the phone, 30 Nov): internal addresses not found, app opens, headers present.
- [ ] **Android owner tests on the DB-7 preview** (owner guide T1–T6, T14–T17): **outstanding**.
- [ ] **Repository made private by the owner** after DB-7 passes preview testing, then access re-verified (Claude, Netlify, PR #1, history, production unchanged). **Required before any production deployment** (owner, 26 Nov).
- [ ] Owner has completed §3 and **explicitly approved**.

## 6. Deployment steps
1. Choose a quiet time (late evening EAT). Owner and Claude are both available for an hour afterwards.
2. Owner: download a backup from the **live** app on your own phone first (Settings → Download backup), as a personal safety copy.
3. Claude:
   - updates PR #1's title and description to "Release 1";
   - marks it ready;
   - merges it into `main` (squash or merge commit, no force-push).
   - Netlify then deploys automatically. Alternatively the owner taps **Merge** in GitHub after Claude prepares it.
4. Claude confirms the Netlify production deploy succeeded (GitHub status on the merge commit).

## 7. Post-deployment verification (first hour)
- [ ] Owner opens https://pesa-pilot.netlify.app on their phone. The new version loads (you see "Accounts" on the Money screen), your PIN still unlocks, and your records are present.
- [ ] Your total = old total + goal savings, and your goals and debts show the same amounts as before.
- [ ] Settings shows **Download pre-accounts copy**. Download it once and keep it.
- [ ] Download a normal backup. The reminder disappears.
- [ ] No error messages. Claude reviews any issue you report immediately.

## 8. Recovery procedure

**A. A display or usability bug, data correct** (most likely)
- Fix forward on the branch, test, preview, approve, deploy.
- Users' data needs no action.

**B. A serious bug: the app must be taken back quickly**
- **Do not** redeploy the original version (R2).
- **Never deploy commit `8370097` directly** (DB-7 7.7). Its tree contains `docs/` and `tests/` and has no `netlify.toml`, so it would publish internal files.
- **Deploy the prepared rollback build** (`release/rollback/`):
  - **What it is:** the safe app from `8370097` (byte-identical), placed in the **current** layout.
  - **What it's proven to do:** keep upgraded data intact (accounts, allocations, transfers and adjustments survive unchanged and reappear when Release 1 is redeployed). It also runs under the security headers with no violations.
  - **Steps:**
    1. Create a branch from the current `main`.
    2. Replace `app/index.html` with `release/rollback/schema10-safe-index.html`, keeping its CRLF line endings. Change nothing else.
    3. Run `node tests/rollback-check.js` and check the PR preview.
    4. The owner approves the merge.

    Claude prepares it.
  - **Tested** by `tests/rollback-check.js`, which is part of `npm test`: the guard passes; nothing internal is published; the data is unchanged through rollback and re-release.
  - **Only valid for schema 10.** After a schema change, prepare a new safe build first (rollback floor, DEC-029 6.8).
- **Known effects of the rollback build:**
  - Totals are shown with the old rules.
  - The PIN lock is off: it doesn't read protected PINs. Users can set a temporary PIN.
- Then fix forward and redeploy.

**C. A user's data looks wrong after the upgrade**
1. The user downloads a backup immediately (Settings).
2. The user downloads the **pre-accounts copy**: the untouched pre-upgrade data, without PIN.
3. Claude investigates using made-up data that reproduces the problem. Real files are never committed, because the repo is public.
4. If needed, the user imports the pre-accounts copy into a fixed version.

**D. A user loses their phone or browser data**
- See `DATA_RECOVERY.md`: restore from their latest backup file.
- There is no server copy. This is why the backup reminder exists.

## 9. Safeguards for later releases (recorded 26 Nov; DEC-027, DEC-028, DEC-029)
These **don't apply to Release 1**. They are recorded here so every later release checklist includes them.

**Every release after Stage C (installable / offline, DEC-029)**
- [ ] **Update integrity:** the worker version is bumped; an install is all-or-nothing; tested that a failed update leaves the current version working, online and offline.
- [ ] **Offline data protection:** `sw.js` caches app files only. The automated check passes: no storage API, no `/docs/`, no demo data. The records are byte-identical before and after install, update and emergency switch.
- [ ] **Multi-tab coordination:** tested with two tabs, one with an unsaved form. No reload while a form is open; no unsaved work lost; the D13 guard stops the older tab saving.
- [ ] **Emergency switch ready:** the self-removing `sw.js` is prepared and tested; on real phones it removes all PesaPilot caches and the worker after reconnecting.
- [ ] **Rollback floor:** the named safe rollback build for the **current schema** is identified. It is never a build that can't read the current data (after schema 11: never Release 1). The rollback is deployed **together with** the emergency switch.
- [ ] **Real Android tests:** install, offline open, update with Reload, an interrupted update, the emergency switch, a rollback, and slow-network fallback, on at least one low-end and one mid-range phone.

**The DB-5 / schema 11 release (DEC-027, DEC-030)**
- [ ] The schema 11 cancellation test re-run against the **actual** DB-5 code (not the reference model), passing.
- [ ] Migration, rollback and backup-compatibility tests for schema 11 (6 optional fields, including `plannedUsed` and `plannedLedger`). **The upgrade must never reset an existing `plannedLedger`.**
- [ ] The D14 rules and ledger checks (`prototypes/planned-spending/model.js`, P1–P6) plus persistence checks R0–R5, and both parts of the Release 1 ledger test (`release1-ledger.js`), re-run against the actual code, passing.

**The DB-4 release (DEC-028)**
- [ ] Real low-end Android unlock timing; restore with the password and with the code alone; several backups across a password change; repair; damaged-file refusal; share sheet (WhatsApp, Drive, Gmail); crypto implementation review.

