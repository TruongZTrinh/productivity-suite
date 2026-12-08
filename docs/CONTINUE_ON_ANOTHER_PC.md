# Continue on another PC

Handoff date: **December 8, 2026**. This is the current resume point for the four priority applications. Each app is independently usable as a development preview; production readiness and physical-device acceptance remain incomplete.

## What is already done

- Moved personal-app work out of the FIORA workspace into its own ProductivitySuite directory. FIORA remains a separate project.
- Concentrated implementation on Smart Expense, File Hub, Content Hub and Account Hub. Dev/Prompt/Media/Portfolio and unified-platform expansion are outside the current priority scope.
- Built local Android previews for all four apps, standalone web previews where applicable, and a Windows portable File Hub preview. Artifacts are retained locally with versioned hash/signing receipts.
- Published four independent source repositories, preserving existing commit history, and this overview repository. All use `main`; the overview links to every app.
- Added English READMEs, owner-provided icons, actual synthetic QA screenshots, setup instructions, engineering decisions and explicit evidence limits.
- Scanned complete app histories with Gitleaks. Smart/Content/Account had no findings. File Hub's 54 initial matches were verified as SHA-256 package-manifest entries and annotated by exact immutable historical fingerprints; no broad exclusion was added.
- Kept generated binaries, signing files, user data and private test state out of the publication. No hosted app, GitHub binary release, profile README, pin action, or production/store signing was configured.

## Source baseline

| Application   | Repository                                                     | Published source head | Current local preview     |
| ------------- | -------------------------------------------------------------- | --------------------- | ------------------------- |
| Smart Expense | [smart-expense](https://github.com/TruongZTrinh/smart-expense) | `e003367`             | Android 0.4.0 / web 0.3.0 |
| File Hub      | [file-hub](https://github.com/TruongZTrinh/file-hub)           | `39e7afa`             | Windows/Android 0.2.0     |
| Content Hub   | [content-hub](https://github.com/TruongZTrinh/content-hub)     | `e342d2b`             | Android 0.3.1 / web 0.3.2 |
| Account Hub   | [account-hub](https://github.com/TruongZTrinh/account-hub)     | `12e5ccc`             | Android/web 0.3.0         |

Full commit IDs, artifact hashes, CI steps and clone-directory mappings are in [the machine-readable snapshot](handoff-state-2026-12-08.json). Published source heads include later documentation changes; existing APKs have their own build-source commits in the app receipts.

## Implementation and acceptance

### Smart Expense

Implemented integer-VND income/expense/transfer tracking, accounts/categories, history/search/filters, budgets/reports, recurring drafts, encrypted persistence/backups, and a local screenshot/PDF/document pipeline with editable drafts, structured item metadata and duplicate review.

Android 0.3.1 removed the registered bank notification listener and unused overlay/broad-storage permissions after an owner-reported installation problem. The owner confirmed installation worked; the exact installer warning/cause was never established. Notification capture remains disabled.

Android 0.4.0 refreshes mobile Home, Scan, history and transaction review, exposes Android type/account controls, and uses the supplied purple-wallet icon with a faint welcome backdrop. MB success-card parsing now supports the standalone logo, adjacent VND amount/unit and complete card date/time. A bounded local contrast retry was added. Old uncertain drafts require discard/re-import to use the new parser.

Recorded local evidence: **57 shared tests**, strict types, actual final APK build/signature/alignment checks, and final Home/Scan renders. Synthetic native OCR/correction/save/history, missing-amount correction, filters, themes and narrow/large-text checks passed on a pre-final UI candidate. The **exact-final full OCR/review/save rerun is incomplete** after emulator system ANRs with approximately 270 MB host RAM free. An earlier ART JIT crash remains unexplained; do not dismiss it as proven emulator-only behavior. Original owner-image OCR and physical ARM64/biometric/security/accessibility/lifecycle acceptance are not verified.

The internal 0.3.2 candidate reused a stale shared-core JS bundle and was rejected, never delivered. The build plugin now tracks shared parser inputs. Retain older versioned APKs; use 0.4.0 as the current mobile preview.

Read [release](https://github.com/TruongZTrinh/smart-expense/blob/main/docs/RELEASE_0.4.0.md) and [validation](https://github.com/TruongZTrinh/smart-expense/blob/main/docs/VALIDATION_0.4.0.md).

### File Hub

Implemented Windows/Android direct LAN file/text transfer over TLS, persistent pinned identities, fresh two-sided pairing-code confirmation, per-offer approval, streaming, SHA-256 verification, receive destinations, progress/cancel/current-session retry and metadata history. Android includes Keystore, SAF/pickers, incoming Sharesheet and a visible service. The original authorized Windows organizer, duplicate review, confirmed rename and session undo remain available.

Recorded local evidence: **17 tests**, actual Electron/Java interop, Android emulator two-way byte checks, packaged Windows verification and rendered theme/layout checks. GitHub Windows CI now passes. Physical LAN discovery/firewalls/hotspots, OEM behavior, Android version coverage, multi-GiB/full-disk/provider behavior, TalkBack and independent security review remain open. Windows receiving requires exclusive hard-link support such as local NTFS; no byte-range/crash resume is implemented.

Read [preview](https://github.com/TruongZTrinh/file-hub/blob/main/docs/PREVIEW_0.2.0.md) and [validation](https://github.com/TruongZTrinh/file-hub/blob/main/docs/VALIDATION_0.2.0.md).

### Content Hub

Implemented local media/caption import and deterministic pairing, channels, ordered carousels and individual-photo repair, manual publishing tasks/history, Smart Inbox with authorized Android folder discovery, and local media preparation. Web uses FFmpeg.wasm; Android uses Media3/platform codecs.

Latest web/Android work adds complete media+metadata ZIP backups, SHA-256 verification, staged restore and source-folder reauthorization. Browser writes and cleanup reject stale-tab revisions atomically. Current schema is V3 with validated V1/V2 migration. **Content ZIP/JSON backups are unencrypted.**

Recorded local evidence: **36 unit tests**, strict types/exports, browser backup/concurrency/rollback journeys and packaged web smoke, plus an actual inspected Android build. Native OS sharing/restore/SAF, low-disk/process behavior and rendered accessibility need physical acceptance. Review FFmpeg corresponding-source/build-material and notice obligations before distributing a built browser application containing the GPL-declared core; no such binary was published here.

Read [preview](https://github.com/TruongZTrinh/content-hub/blob/main/docs/PREVIEW_2026-12-02.md) and [web/native validation](https://github.com/TruongZTrinh/content-hub/blob/main/docs/VALIDATION_WEB_0.3.2.md).

### Account Hub

Implemented an encrypted account directory, identities/relationships, subscriptions and renewals, independent trial/access-expiration dates, generic opt-in Android reminder reconciliation, reviewed imports, readable account exports and portable encrypted full backups. It is not a password manager; passwords, recovery secrets, OTP seeds and API keys are out of scope.

Native recovery now stages and reads back a fresh encrypted database before switching the active-vault pointer, retaining old files/key aliases. Domain schema remains V2. Full backups are encrypted; explicit account-only JSON/CSV exports are **unencrypted**, bounded to 500 records/10 MB.

Recorded local evidence: **33 unit tests**, strict types/exports, nine browser journeys, packaged-web smoke and an actual inspected Android build. Real SQLCipher/biometric behavior, process/disk-failure recovery, folder exports, reminder delivery/battery restrictions and native accessibility remain unverified.

Read [preview](https://github.com/TruongZTrinh/account-hub/blob/main/docs/PREVIEW_0.3.0.md) and [validation](https://github.com/TruongZTrinh/account-hub/blob/main/docs/VALIDATION_0.3.0.md).

## Fresh GitHub CI snapshot

Updated December 8, 2026 after the requested CI repair. All four application workflows passed for the source heads above. These results supersede the earlier failed/in-progress snapshots; follow the links for later runs.

| Application  | Result     | Run                                                                                |
| ------------ | ---------- | ---------------------------------------------------------------------------------- |
| SmartExpense | **Passed** | [Workflow](https://github.com/TruongZTrinh/smart-expense/actions/runs/47977626666) |
| FileHub      | **Passed** | [Workflow](https://github.com/TruongZTrinh/file-hub/actions/runs/47973241057)      |
| ContentHub   | **Passed** | [Workflow](https://github.com/TruongZTrinh/content-hub/actions/runs/47976895969)   |
| AccountHub   | **Passed** | [Workflow](https://github.com/TruongZTrinh/account-hub/actions/runs/47976325552)   |

The initial three Ubuntu failures were caused by `ubuntu-latest` selecting Ubuntu 26.04, unsupported by pinned Playwright 1.58.2. The workflows now use `ubuntu-24.04`. Once browser checks ran, Content Hub exposed a transient selected-filter contrast issue during theme changes; its background now switches together with text. Smart Expense exposed omitted local OCR assets in a fresh clone; dev/build now prepare OCR and PDF resources automatically. Existing tests were retained.

Completed GitHub logs show Smart Expense: 57 unit + 18 browser tests; Content Hub: 36 unit + 14 browser + 2 offline tests; Account Hub: 33 unit + 8 browser + 1 offline test. Full source checks, browser tests and configured exports/offline checks passed on GitHub. These CI results do not verify physical Android behavior. Existing packaged APK/web previews were not rebuilt for the runner, web CSS or asset-setup follow-ups.

## Set up the new PC

Use a separate parent directory for these projects. Windows is the established development target for File Hub and the bounded Android build helpers. Install Git/Git Credential Manager, Node.js 22 LTS (22.12+), pnpm 10.23.0, JDK 21, Android Studio/SDK and Python 3 for the helpers. File Hub uses SDK 35; install the SDK required by each pinned Expo build as well. Configure `JAVA_HOME` and `ANDROID_HOME` or `ANDROID_SDK_ROOT` on the new machine.

Clone into the original product directory names to preserve sibling-relative context:

```powershell
mkdir ProductivitySuite
cd ProductivitySuite
git clone https://github.com/TruongZTrinh/productivity-suite.git productivity-suite
git clone https://github.com/TruongZTrinh/smart-expense.git SmartExpense
git clone https://github.com/TruongZTrinh/file-hub.git FileHub
git clone https://github.com/TruongZTrinh/content-hub.git ContentHub
git clone https://github.com/TruongZTrinh/account-hub.git AccountHub
```

Run the following **inside each app repository**:

```powershell
pnpm.cmd install --frozen-lockfile
pnpm.cmd typecheck
pnpm.cmd test
```

For the three web/Expo apps, `pnpm.cmd dev` serves Smart Expense on **3100**, Content Hub on **3300**, Account Hub on **3200**. Check each README for production preview and browser-test commands. For File Hub, install Electron with `pnpm.cmd exec install-electron`, then `pnpm.cmd build` and `pnpm.cmd start`.

For Expo Android apps, generate native projects with `pnpm.cmd --dir apps/mobile exec expo prebuild --platform android --no-install` after dependency installation; use the app README for native launch/build commands. The first machine build needs dependency downloads; use offline mode only after caches exist. Reinstall dependencies and regenerate projects instead of carrying machine-specific autolinking/native caches across PCs.

Authenticate GitHub on the new PC before pushing. Read each app's `AGENTS.md`, current README and versioned validation notes. Older milestone documents intentionally retain historical statements; this handoff and current validation boundaries identify what supersedes them.

## Transfer privately from the old PC

Source code is on GitHub. The following are **not** restored by cloning and should be transferred separately if you need continuity:

1. **Existing preview artifacts:** the suite's `Delivery/Android-Previews-2026-12-04` folder, app `artifacts/` directories, the entire File Hub Windows portable directory, and complete packaged web folders. Keep versioned files intact and compare SHA-256 values with app receipts. No GitHub Release was uploaded.
2. **Android signing continuity:** preserve the exact signing material and local configuration used by installed previews. Smart/Content/Account currently have a generated `apps/mobile/android/app/debug.keystore`; File Hub's existing debug keystore was found at `FileHub/.test-runtime/android-home/debug.keystore`. Copy these privately, never commit them. Check each receipt's certificate SHA-256 and point the new machine's signing configuration to the preserved key before building an update. A fresh debug signer may prevent installation over an existing app. These are development keys, not an owner production-signing setup.
3. **Private data/backups:** export user vaults through the app's backup flow and retain backup passphrases privately. Account/Smart backups are encrypted; Content backups are not. Copying source does not move browser/app storage, Android Keystore identities, biometric keys, File Hub pairing trust or OS folder grants. Reauthorize grants/re-pair devices where required; preserve originals while validating recovery.
4. **Parent-only work records:** the old suite root `AGENTS.md`, `ECOSYSTEM_EXECUTION_STATE.md`, `engineering/`, and audit/progress files are not part of any published repository. Copy privately if you need the full historical evidence; this handoff captures the current essential state. Inspect older no-publication instructions against the explicit later authorization for these five repos.
5. **Uncommitted/local assets:** File Hub's pre-existing untracked `docs/dependency-audit.json` remains unpublished. The original `TPT-app-icons` directory is separate; the four used icons are already committed to the relevant overview/app docs, but other original assets require a private copy if needed.

Build caches, `node_modules`, `.next`, exported outputs, Gradle caches and emulators can be recreated. No personal-suite QA emulator was left running after the latest runtime work. Recheck process/device selection on the new machine; never select a real owner device automatically for synthetic tests.

## Next work, in order

1. Keep the four successful workflows green and verify current main before continuing. The Ubuntu runner, Content filter transition and Smart OCR asset-setup CI fixes above are complete; retain all browser checks.
2. Finish Smart Expense's **exact-final** mobile OCR/review/save smoke on a sufficiently resourced dedicated emulator. Use committed synthetic fixtures. Keep the earlier ART/system ANRs in the evidence until resolved; physical stability is not proven.
3. Have the owner re-import the original MB image in 0.4.0 after discarding an old uncertain unsaved draft. Confirm amount/date/account manually. Never commit real screenshots, raw OCR, financial details or private vaults.
4. Continue physical-device/security/accessibility/lifecycle acceptance for the existing previews. Preserve app/storage identities, signing continuity and prior artifacts. All four apps still have acceptance gaps.
5. Keep work on these four standalone apps. Revisit broader ecosystem or integration work only when explicitly requested. Profile pins are a manual portfolio follow-up; no pins were changed.

## Prompt to resume with another coding agent

```text
Continue the four priority apps in this ProductivitySuite directory.
Read productivity-suite/docs/CONTINUE_ON_ANOTHER_PC.md and its handoff JSON,
then each target app's AGENTS.md, README and current validation notes.
The four apps and overview already have separate GitHub repositories on main.
Preserve existing implementations, storage/package identities, signing continuity,
private/uncommitted work, and previous artifacts. Use synthetic fixtures only.
All four CI workflows passed at this handoff. Preserve the Ubuntu 24.04 pins,
Content filter contrast fix, Smart OCR/PDF asset setup, and browser coverage.
Next finish SmartExpense 0.4.0 exact-final native OCR/review/save acceptance
using an adequately resourced dedicated emulator.
Report current evidence separately from older passes and physical-device gaps.
Keep scope to these four apps; never touch FIORA or expand to other products.
Do not upload private data, signing files, APKs or new releases implicitly.
```
