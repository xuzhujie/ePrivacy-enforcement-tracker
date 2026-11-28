# ePrivacy Tracker Maintenance Closeout Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close the remaining post-release maintenance items by replacing the Massimo Dutti date placeholder with a first-party corroborated date, removing the GitHub Actions Node.js runtime warning, and preserving explicit source-monitoring boundaries.

**Architecture:** Keep the static React/Vite tracker and its source-backed local registry unchanged in structure. Add the official AEPD reconsideration decision as corroborating evidence for the existing Massimo Dutti case, update only its stable event/date fields, and modernize the three GitHub Actions workflows to their current official major versions. Record the evidence and operational decisions in the existing maintenance documents.

**Tech Stack:** React 19, TypeScript, Vite, Node test runner, ESLint, GitHub Actions, GitHub Pages.

**Spec:** `docs/superpowers/specs/2026-11-20-post-release-optimization-design.md`

## Global Constraints

- Use the official AEPD reconsideration PDF to corroborate the initial Massimo Dutti decision date; do not use HTTP `Last-Modified` as a legal date.
- Keep SOLOCAL and CALOGA mixed-basis amounts unresolved unless an official decision allocates the amount.
- Keep HTTP access blocks and transient 5xx responses as automated reachability `needs_review`; only confirmed missing responses (404/410) or network errors remain blocking, never as evidence invalidation or confirmed source removal.
- Do not change ePrivacy/GDPR counting rules or add SDK cases without explicit official SDK wording.
- Run the full quality gate and verify GitHub Actions/Pages after publishing.

## Review Focus

- Massimo Dutti’s case date must reflect the initial sanction, not the later reconsideration date; test the exact `decisionDate`, `latestDate`, event date, and official source link.
- All workflows must use compatible current action major versions and retain their existing permissions, triggers, and failure semantics; inspect every workflow after the edit.
- Documentation must distinguish the legal decision date from publication/transport metadata and must not silently rewrite the historical 403 treatment.
- A clean local build is insufficient if the published workflow still reports runtime warnings; verify the post-push Actions annotations.

---

### Task 1: Close Massimo Dutti’s official date evidence

**Files:**
- Modify: `src/data/cases.ts`
- Test: `tests/cases.test.ts`
- Modify: `docs/source-audit-2026-11-29.md`
- Modify: `docs/data-maintenance.md`
- Modify: `docs/maintenance-log.md`
- Modify: `docs/verification/eprivacy-fidelity-ledger.md`
- Modify: `README.md`

**Interfaces:**
- `cases.find(item => item.id === 'EP-2023-001')` continues to expose a verified, included €5,000 LSSI Article 22(2) case.
- The case’s `decisionDate`, `latestDate`, event date, and primary official sources all use the initial decision date `2023-06-13`; the reconsideration PDF is corroborating evidence, not a replacement for the initial decision.

- [x] **Step 1: Write the failing test** asserting `2023-06-13` for Massimo Dutti’s decision/latest/event dates and asserting the official AEPD reconsideration URL is present.
- [x] **Step 2: Run `node --import tsx/esm --test tests/cases.test.ts` and confirm the new assertions fail against the `2023-12-31` placeholder and current source list.
- [x] **Step 3: Implement the smallest data change**: add the official reconsideration source constant/link, change the three date fields, and keep the €5,000 amount and LSSI basis unchanged.
- [x] **Step 4: Run the focused test and then `npm test`; expect all tests to pass.**
- [x] **Step 5: Update the current audit/maintenance documents** with the official AEPD reconsideration evidence and explicitly retain the rule that file transport metadata is not a legal date.
- [x] **Step 6: Commit** with `data: close Massimo Dutti date evidence`.

### Task 2: Modernize GitHub Actions runtimes

**Files:**
- Modify: `.github/workflows/quality-and-pages.yml`
- Modify: `.github/workflows/source-monitor.yml`
- Modify: `.github/workflows/export-updates.yml`
- Modify: `docs/maintenance-log.md`

**Interfaces:**
- Existing workflow triggers, permissions, cache behavior, source snapshot publication, artifact upload, and Pages deployment remain unchanged.
- Official current major versions recorded during planning: `checkout@v7`, `setup-node@v7`, `configure-pages@v6`, `upload-pages-artifact@v5`, `deploy-pages@v5`, `upload-artifact@v7`.

- [x] **Step 1: Update workflow action majors** using the official release versions above; do not change job logic or permissions.
- [x] **Step 2: Inspect all workflow references** and confirm no old `checkout@v4`, `setup-node@v4`, `configure-pages@v5`, `upload-pages-artifact@v3`, `deploy-pages@v4`, or `upload-artifact@v4` references remain.
- [x] **Step 3: Run `npm run data:check`, `npm test`, `npm run lint`, `npm run build`, and `git diff --check` locally.**
- [x] **Step 4: Commit** with `ci: refresh GitHub Actions runtimes`.

### Task 3: Whole-branch review and published verification

- Inspect all changed files and workflow definitions.
- Modify: `src/lib/sourceMonitoring.ts`
- Test: `tests/source_monitor.test.ts`
- Update: this plan’s progress ledger.

- [x] **Step 1: Run the complete quality gate**: `npm run data:check`, `npm test`, `npm run lint`, `npm run build`, and `git diff --check`.
- [x] **Step 2: Write and run the source-status regression test** proving HTTP 429/5xx responses are `needs_review`, while 404/410/network errors remain blocking.
- [x] **Step 3: Implement the minimal classifier change**, then rerun the focused test and the live source monitor without changing manual evidence status.
- [x] **Step 4: Perform a final diff/status review**, confirm no secrets or generated temporary files are tracked, and review the changed data/doc/workflow boundaries.
- [x] **Step 5: Push `main` and wait for the quality-and-pages workflow to complete successfully; inspect annotations for the prior Node.js runtime warning.**
- [x] **Step 6: Verify the published Pages URL, deployed `source-status.json`, and updates feed over HTTPS.**
- [x] **Step 7: Record the final verification and any remaining minor operational risks in this plan.**

## Execution Rulings

- **Ruling:** Use the initial sanction date `2023-06-13` for the case’s `decisionDate` because the official AEPD reconsideration decision explicitly identifies the date of the underlying sanction; the cost if wrong is a legal chronology error, mitigated by retaining both official decision URLs and the reconsideration context.
- **Ruling:** Update workflow actions to the current official major versions obtained from the GitHub API rather than pinning stale versions; the cost if wrong is a workflow compatibility regression, mitigated by the full local gate and post-push Actions run.
- **Ruling:** Treat HTTP 429 and 5xx responses as `needs_review` rather than `unreachable`; the new official AEPD reconsideration PDF is first-party and web-readable but returned a transient 503 to the local monitor, so blocking deployment would falsely imply confirmed removal. The cost if wrong is a delayed alert for a genuinely unavailable source, mitigated by retaining 404/410 and network errors as blocking and preserving the raw status code.

## Progress ledger

- 2026-11-29: Task 1 committed as `e5eda02`; Massimo Dutti’s initial sanction date is now 2023-06-13, corroborated by the official AEPD reconsideration decision, with 21 cases and 36 case-source records.
- 2026-11-29: Task 2 committed as `cd00a1d`; workflows now use checkout/setup-node v7, configure-pages v6, upload-pages-artifact v5, deploy-pages v5 and upload-artifact v7.
- 2026-11-29: Task 3 committed as `0b069c5`; source monitoring now treats 429/5xx as `needs_review`, while 404/410/network errors remain blocking. The committed snapshot is 34 URLs, 20 2xx, 14 needs-review, 0 blocking, with 6 history snapshots.
- 2026-11-29: Independent review of `c01ec69..0b069c5` found no Critical or Important issues and assessed the branch ready to merge.
- 2026-11-29: Published main at `0b069c5`; quality-and-pages run [46169607887](https://github.com/xuzhujie/ePrivacy-enforcement-tracker/actions/runs/46169607887) and Export updates feed run [46169607886](https://github.com/xuzhujie/ePrivacy-enforcement-tracker/actions/runs/46169607886) both succeeded. The prior “Node.js 20 is deprecated” action warning is absent; unrelated npm `eslint@9.39.5` and Node `punycode` deprecation messages remain deferred.
- 2026-11-29: HTTPS verification returned 200 for [GitHub Pages](https://xuzhujie.github.io/ePrivacy-enforcement-tracker/); deployed `source-status.json` reported 34/20/14/0 at `2026-11-28T17:17:20.257Z`, and `data/updates.json` parsed successfully with `updated_at = 2026-11-21`.

