# Productivity Suite

**Everyday tools, built to work independently.**

A collection of four personal productivity applications by [TruongZTrinh](https://github.com/TruongZTrinh), covering expense tracking, file transfer, content preparation, and account organization.

<p>
  <img src="assets/icons/smart-expense.png" width="64" alt="Smart Expense icon" />
  <img src="assets/icons/file-hub.png" width="64" alt="File Hub icon" />
  <img src="assets/icons/content-hub.png" width="64" alt="Content Hub icon" />
  <img src="assets/icons/account-hub.png" width="64" alt="Account Hub icon" />
</p>

**Productivity first. Standalone first. Integration ready.**

## Continue development on another PC

Read the [cross-PC handoff](docs/CONTINUE_ON_ANOTHER_PC.md) for the current implementation state, fresh CI results, clone/setup commands, private signing/data transfer checklist, and a ready-to-paste resume prompt. A [machine-readable snapshot](docs/handoff-state-2026-12-08.json) records the app source heads and evidence boundaries.

## Applications

| Application                                                        | Purpose                                                                                                       | Platforms        | Current preview           |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- | ---------------- | ------------------------- |
| **[Smart Expense](https://github.com/TruongZTrinh/smart-expense)** | Track VND income and expenses; turn banking screenshots and documents into editable transaction drafts.       | Android, web     | Android 0.4.0 / web 0.3.0 |
| **[File Hub](https://github.com/TruongZTrinh/file-hub)**           | Transfer files and text over a local network with explicit pairing, recipient approval, and integrity checks. | Windows, Android | 0.2.0                     |
| **[Content Hub](https://github.com/TruongZTrinh/content-hub)**     | Match media with captions, organize a content library, and prepare posts for manual publishing.               | Android, web     | Android 0.3.1 / web 0.3.2 |
| **[Account Hub](https://github.com/TruongZTrinh/account-hub)**     | Organize digital account records, relationships, subscriptions, and trial or expiration reminders.            | Android, web     | 0.3.0                     |

These are development previews. All four application source repositories are available: [Smart Expense](https://github.com/TruongZTrinh/smart-expense), [File Hub](https://github.com/TruongZTrinh/file-hub), [Content Hub](https://github.com/TruongZTrinh/content-hub), and [Account Hub](https://github.com/TruongZTrinh/account-hub). Release downloads will be linked when they are published. This overview does not provide hosted applications or downloadable builds yet.

## Mobile preview

Smart Expense 0.4.0: dashboard and capture workspace. Both screenshots use synthetic demo data.

<p>
  <img src="assets/screenshots/smart-expense-home.png" width="250" alt="Smart Expense dashboard showing a clearly labeled demo workspace, balance, income, and expenses" />
  <img src="assets/screenshots/smart-expense-scan.png" width="250" alt="Smart Expense capture workspace with screenshot, camera, and PDF import actions and a review queue" />
</p>

## Engineering focus

### Smart Expense: conservative document capture

React Native UI, a Kotlin bridge, local ML Kit image OCR, PDF extraction, and shared TypeScript parsing turn documents into drafts. Integer VND calculations avoid floating-point money arithmetic. Amount, date, account, and transaction type remain editable before saving; ambiguous amounts require review.

The latest capture work handles MB success-card layouts and adds a bounded local contrast retry. The shared synthetic suite passed 57 tests. Native synthetic OCR, correction, save, and history flows passed on a pre-final UI candidate. The final 0.4.0 APK installed and rendered its Home and Scan screens; the complete final OCR/save rerun remains open after emulator system ANRs under low host memory. Recognition of arbitrary real documents is not established by these fixtures.

### File Hub: explicit trust and streaming

Electron on Windows and native Android exchange files and text directly over TLS. Pairing uses pinned identities and matching codes confirmed on both devices. Transfers require recipient approval, stream file data, and verify SHA-256 before acknowledging completion. Destination selection, cancellation, current-session retry, and local metadata history are implemented.

Packaged Windows instances and an Android emulator exercised two-way byte verification and text transfer. Physical LAN discovery, firewall/hotspot behavior, OEM background behavior, and large-file performance still need acceptance testing.

### Content Hub: structured import and safe editing

Next.js and Expo / React Native clients share TypeScript domain logic. Import workflows match media and caption files, retain attribution, support ordered photo carousels, and prepare channel-specific posts for user-confirmed sharing. Backup handling and stale-tab write protection address data integrity across editing sessions.

Publishing remains manual. Web and Android use independent storage; synchronization is not implemented.

### Account Hub: lifecycle and recovery

Next.js and Expo / React Native clients organize account metadata, relationships, renewals, trials, and expiration dates. Shared date rules support deadline review and opt-in reminder scheduling. Encrypted storage and recovery flows are implemented; physical-device security and reminder delivery still need acceptance testing.

Account Hub is an account directory. It is not intended to store passwords, OTPs, or authentication tokens.

## Architecture and repository structure

Each application has its own repository, version history, build process, and releases. For the web/Android applications, shared domain logic and platform-specific clients stay together within the application repository. File Hub contains its Windows and Android implementations.

```text
productivity-suite      This overview, curated screenshots, and project links
smart-expense           Expense ledger and document capture
file-hub                Windows / Android local transfer
content-hub             Content library and publishing preparation
account-hub             Account and subscription organization
```

Each application above has its own published source repository. The overview links to those repositories and keeps only curated project descriptions and screenshots. No submodules or duplicated application source are needed in this overview.

Shared design principles:

- Keep core workflows local and independently usable.
- Require explicit review for financial drafts, file transfers, and publishing actions.
- Share domain rules within an app while keeping native integrations platform-specific.
- Use synthetic data for automated tests and portfolio screenshots.
- Record build, runtime, and physical-device evidence separately.

## Delivery and quality

Work is organized around independently usable preview milestones, with versioned artifacts and validation records. Depending on the application, checks include domain tests, strict TypeScript checks, browser journeys, native builds, and emulator or packaged-desktop flows.

Preview status does not imply production readiness. Physical-device security, accessibility, operating-system lifecycle behavior, and broader real-world acceptance remain active work. The four-app suite is not represented as complete.

## Roadmap

- Maintain reproducible setup instructions, technical documentation, and CI in each application repository.
- Link versioned preview downloads and validation notes from each application repository.
- Complete physical-device and real-world acceptance, including accessibility and recovery behavior.
- Continue improving each standalone application before introducing cross-app integration.

---

Built by [TruongZTrinh](https://github.com/TruongZTrinh). Overview updated December 8, 2026.
