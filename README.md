# Illuminati Elite Extractor

Archive extractor from **A Elite Estrangeira**, built to replace
third-party extractors in daily use. It lives in the Windows Explorer
context menu only — there is no application window to open.

## Supported formats

ZIP, JAR, EPUB, Office documents, 7Z, RAR, TAR, TAR.GZ, TAR.BZ2, TAR.XZ,
TAR.ZST, single-file GZ, BZ2, XZ and ZST, and the house **Illuminati**
format. Detection checks the Illuminati magic first, then extension
with a magic-byte fallback. Password-protected ZIP and 7Z archives are
not handled; encrypted Illuminati archives ask for their password.

## Illuminati format

The company archive format (`.illuminati`); legacy `.elite` archives
remain readable:

- TAR payload compressed with Zstandard (levels 1, 3, 9, 19)
- SHA-256 integrity verified on extraction
- Optional AES-256-GCM password encryption with Argon2id key derivation
- `.illuminati` files carry the house icon and the "Illuminati Archive" file type
- Custom extension creation writes the same Illuminati container under
  a user-chosen extension; magic-first detection reopens it

## Windows context menu

On archive files, on folders, and on folder background:

- **Extract here with A Elite Estrangeira**
- **Extract to folder with A Elite Estrangeira**
- **List with A Elite Estrangeira** — writes a contents text file next
  to the archive and opens it in Notepad
- **Add to archive with A Elite Estrangeira** — archive name, format
  (Illuminati, custom extension, or ZIP), compression level, and optional password

On folders:

- **Folder theme: Silver Graphite** — applies the Silver Graphite
  folder theme system-wide and refreshes Explorer automatically
- **Restore Windows default folder theme**

Running the executable with no arguments only registers the context
menu again.

## Safety

Archive entries are checked before extraction. Entries that would
escape the destination folder are blocked. Extracted files are
reported with size and SHA-256.

## WhatsApp reporting and page-processing notifications (planned)

This optional operational module will report extraction, archive and document-processing progress through WhatsApp. It does not include prices, budgets, contracts, margins, invoices, charges or payments. The extractor remains a standalone Windows context-menu application; notifications must not be required for archive operations.

The separate GPT Commander currently exposes notification status, destinations, preview, send, history and configuration tools. Its existing event catalog includes CHECKPOINT_OK, CHECKPOINT_REJECTED, TEST_FAILED, APPROVAL_REQUIRED, GOAL_COMPLETED and orchestration completion/blockage. Its existing send operation requests native authorization for one registered event to the predefined CTI destination. Extractor-specific events, page processing, additional destinations and automatic delivery are proposed, not implemented or verified. Do not bypass native authorization.

### Proposed event catalog

| Event | Meaning |
|---|---|
| EXTRACTION_STARTED | Archive extraction started |
| EXTRACTION_COMPLETED | Archive extraction completed |
| EXTRACTION_FAILED | Archive extraction failed |
| PAGE_PROCESSED | One uniquely identified document page processed |
| PAGE_BATCH_COMPLETED | Configured non-overlapping page batch processed |
| DOCUMENT_COMPLETED | Document processing finished |
| ARCHIVE_COMPLETED | Archive creation finished |
| INTEGRITY_VERIFIED | Applicable integrity checks passed |
| INTEGRITY_FAILED | An integrity check failed |
| PROCESS_BLOCKED | Processing stopped or requires intervention |
| PROCESS_COMPLETED | The scoped operation finished |

### Configurable notification policy

Opt in per operation, recipient, event and severity. Select each page, a configurable batch of pages, each completed document, each extracted or compressed archive, percentage milestones, periodic digests, failures only, completion only, or disabled notifications. Allow pause and cancellation of reporting without stopping extraction. Group and individual WhatsApp destinations require explicit authorization and supported transport capability; existing CTI routing does not authorize additional recipients.

Archive entry counts are not page counts. Add a separate bounded document parser for supported paginated formats before enabling page events; never claim page-level extraction from an archive file count. Track document/run identity, physical page index, exact page range, distinct processed pages, failures, known total and remaining pages, text-extraction status and applicable integrity evidence. Report unknown totals as unknown; do not invent percentages. Separate physical page processing, text extraction, visual review and semantic review. A page with no extracted text does not imply that it was blank or fully reviewed.

### Example notifications (synthetic; no message sent)

```text
ILLUMINATI ELITE EXTRACTOR
PAGE PROCESSED
Document: BOOK-001
Current page: 125
Total pages: 559
Processed pages: 125
Remaining pages: 434
Progress: 22.36%
Status: PROCESSING
```

```text
ILLUMINATI ELITE EXTRACTOR
PAGE BATCH COMPLETED
Document: BOOK-001
Batch: 005
Pages: 101-125
Processed pages: 125/559
Batch integrity: VERIFIED (illustrative)
Status: BATCH COMPLETED
```

```text
ILLUMINATI ELITE EXTRACTOR
DOCUMENT COMPLETED
Document: BOOK-001
Total physical pages: 559
Pages with extracted text: 542
Pages without extracted text: 17
Processing coverage: 100%
Semantic review: PENDING
Visual review: PENDING
Status: EXTRACTION COMPLETED
```

### Integration architecture

```mermaid
flowchart TD
  A[Archive extractor] --> B[Archive operations]
  B --> C[Optional document page processor]
  B --> D[Operation event journal]
  C --> D
  D --> E[Opt-in notification policy]
  E --> F[Intelligent Writing Engine review adapter]
  F --> G[GPT Commander notification adapter]
  G --> H[Authorized WhatsApp delivery]
  D --> I[Local operation history]
  H --> J[Delivery receipts]
  J --> I
```

Use the [Intelligent Writing Engine](https://github.com/kaua-silbershlach-parodes/intelligent-writing-engine) principles to review clarity, conciseness, relevance, audience, analytical distinction and objectivity. Its existing semantic retrieval engine is not a message generator; a separate review adapter is required. Use structured event data as the authoritative basis for messages.

Enforce preview, recipient consent, redaction, quiet hours, bounded delivery rate, outbox deduplication and receipt reconciliation. Never include file contents, credentials, passwords, private library paths or sensitive document titles by default. Track queued, approved, dispatched, delivered (only when evidenced), failed and unknown states separately. Never automatically resend an uncertain delivery; reconcile first. A notification failure must not change a successful extraction result or prevent independent operation. Store a minimized local history with configurable retention.

### Implementation acceptance

First verify page-level counting and bounded parsing using synthetic fixtures, including repeated pages, missing text, failed pages and unknown totals. Test batch boundaries, exact progress, interruption/resume, event deduplication, recipient isolation, message preview and uncertain delivery without contacting real recipients. Confirm native authorization and supported WhatsApp transport before any live notification. Keep the extractor's existing archive validation and signed update policies intact.

**Status:** documentation only. No page parser, notification adapter, automated messaging or external recipient has been implemented or activated by this specification. No message, payment or release is generated.

## Canonical Website Engine ? original userscript integration and client reporting (planned)

The first integration baseline is the original published [Exporter Canonical Elite Website userscript](https://github.com/kaua-silbershlach-parodes/exporter-elite-website/blob/1cd3f6f3ab4fe7c7d6ebd0da028e1fbdf69e7596/exporter-canonical-elite-website.user.js), internally versioned **3.2.0**. Its first published source commit is 1cd3f6f3ab4fe7c7d6ebd0da028e1fbdf69e7596. The existing script runs in Violentmonkey, starts from its menu command and reports progress in the console. It exports the current authorized web page as a static ZIP, not a complete server, database, API or interactive website backup. The proposed future desktop interface will incorporate this baseline as an independently testable browser-context engine; preserve the original source and do not silently substitute a different implementation.

This section defines the primary meaning of page notifications for website export. A web page is one authorized URL capture; the optional document-page parser described separately is a different, unimplemented capability. Do not confuse archive entries, website pages, document pages, resources or processing stages.

### Seven actual export stages

| Stage | Original method | Operation | Equal-weight completed-stage progress |
|---|---|---|---:|
| 1 | scanPage | Sweep and stabilize the page | 14.29% |
| 2 | cloneAndPair | Capture DOM and Shadow DOM | 28.57% |
| 3 | archiveScripts | Archive scripts as inert text | 42.86% |
| 4 | buildStyles | Consolidate global and Shadow CSS | 57.14% |
| 5 | rewriteHTML | Rewrite resource paths locally | 71.43% |
| 6 | downloadAssets | Download assets | 85.71% |
| 7 | finish | Generate ZIP and initiate browser download | 100% |

The current source defines STAGES, METHODS, progress(msg), runAll() and a manifest. The existing progress function writes to console.info; the loop reports each stage before awaiting its method. Add structured start, completion and failure events at those boundaries, not a completion inferred from a console start message. In parallel downloads, count resources after their outcomes settle, not from worker start indexes. Report found, saved, failed and unresolved counts separately. Stage percentages reflect completed stage count, not estimated time or bytes. Track actual elapsed time and ZIP bytes independently. A browser download click is not proof that a ZIP was written: report download requested until a trusted local receipt confirms the file, then separately verify integrity and record delivery if confirmed. A checksum alone does not establish content completeness.

The script captures closed shadow roots only where intercepted before creation or serializable. Archived scripts are not executed by the static copy; dynamic interactions, login, APIs and iframes are not reproduced. Resource failures or inaccessible elements must be reported as limitations rather than silently calling the result complete. Use COMPLETED_WITH_WARNINGS when applicable and reserve VERIFIED for checks actually performed.

### Operational event and notification modes

Proposed website-specific events: EXPORT_STARTED, STAGE_STARTED, STAGE_COMPLETED, RESOURCE_PROGRESS, EXPORT_FAILED, DOWNLOAD_REQUESTED, FILE_SAVED, INTEGRITY_VERIFIED, COMPLETED_WITH_WARNINGS, EXPORT_COMPLETED, WEBSITE_PAGE_COMPLETED and WEBSITE_BATCH_COMPLETED. These are proposed adapters, not currently exposed API events.

| Mode | Scope |
|---|---|
| Silent | No external messages |
| Internal | Authorized internal team only |
| Customer | Authorized customer only |
| Dual | Separate internal and customer projections |
| Critical | Critical failures only |
| Completion | Final outcome only |
| Live Progress | Selected stages or throttled milestones |
| Batch | Selected sets of website pages |

Audience and frequency are independently configurable; no sales, pricing, costs, contracts, payments or commercial solicitations. Opt in per project and recipient. Use only authorized individual or group channels where supported by the official business transport; otherwise use individual reporting, approved manual sharing or an optional authenticated company portal projection. Existing GPT Commander CTI single-event native authorization remains in force. No customer destination is inferred from project data.

Internal reporting may include stage timing, resource counts and sanitized technical diagnostics. Customer reporting includes approved project alias, stage progress, completed pages, backup size, relevant limitations and verified integrity status. Never send raw logs, local paths, credentials, tokens, page content, private URLs or another customer's data externally. Use a minimized, structured event journal, audience-aware Intelligent Writing Engine review, preview, consent, quiet hours, rate limits, idempotent outbox and independently reconciled receipts. No automatic retry when delivery is uncertain. Extraction remains independent from notification failures.

### Example internal progress message (synthetic)

```text
ILLUMINATI ELITE EXTRACTOR | CANONICAL WEBSITE ENGINE
Project: WEBSITE-001 | Operation: EXP-0001
Engine baseline: v3.2.0
Stages completed: 5/7 (71.43%)
Current stage: 6 - Download resources
Resources processed: 150/200 (75%)
Status: PROCESSING
```

### Example customer progress message (synthetic)

```text
A ELITE ESTRANGEIRA | WEBSITE ARCHIVING
Project: WEBSITE-001
HTML captured; scripts archived; CSS consolidated.
Download of images and other resources in progress.
Stages completed: 5/7 (71.43%).
We will report the final result after file and integrity checks.
```

### Example verified completion (synthetic, conditional on evidence)

```text
A ELITE ESTRANGEIRA | WEBSITE EXPORT REPORT
Project: WEBSITE-001
Stages completed: 7/7 (100%)
Resources found: 200 | saved: 198 | failed: 2
ZIP: 47.8 MB | elapsed: 02m 35s
File saved: CONFIRMED | integrity: VERIFIED
Status: COMPLETED_WITH_WARNINGS
Two resource failures documented in the report.
Static archive ready for authorized delivery.
```

If file persistence is not proven, replace the saved and verified claims with DOWNLOAD_REQUESTED and verification pending. If the recipient is a customer, summarize relevant limitations in clear language and show elapsed time only when enabled.

### Multiple website pages and future native interface

The current script exports one active page. A future bounded batch controller may accept an explicit approved URL list, maintain per-page operation IDs and outcomes, and report pages completed versus the known total. It must not autonomously crawl unrelated pages or bypass access controls. For example, three of six authorized page exports completed is 50% page progress; each page separately has seven export stages. Preserve failed/partial results distinctly.

The planned interface contains Archive Extractor, Archive Creator, Canonical Website Engine (original JS baseline), Website Batch Engine, Progress Monitor, WhatsApp Notifications, Operation History, Integrity Verification and Intelligent Writing review. Use an isolated authorized browser context and scoped communication with the native app; never grant arbitrary websites privileged native IPC or expose messaging credentials to injected JS. Preserve the standalone Explorer context menu and archive behavior.

```mermaid
flowchart TD
  A[Future Extractor interface] --> B[Existing archive operations]
  A --> C[Original Canonical JS engine]
  C --> D[Seven export stages]
  B --> E[Structured event journal]
  D --> E
  E --> F[Progress monitor and local history]
  E --> G[Writing review and audience policy]
  G --> H[Authorized GPT Commander adapter]
  H --> I[Internal WhatsApp]
  H --> J[Authorized customer WhatsApp]
  G --> K[Optional authenticated customer portal]
  F --> L[Optional Evolution Engine evidence adapter]
```

### Implementation gates

Preserve the original userscript and pin the tested revision. First test structured stage boundaries, resource outcomes, cancellation, partial failures and browser download versus confirmed local file receipt. Then validate the isolated desktop interface, page-batch bounds and manifest/integrity evidence. Test internal/customer separation, redaction, duplicate event prevention, preview, consent, transport failure and unknown receipt using synthetic recipients; live sends and releases require separate approval.

**Status:** planned integration only. The userscript remains a separate existing browser tool. No native interface, automated notification, client routing, page-batch controller, portal integration or new release is implemented by this README section.

## Releases and updates

Installers are published in this repository's GitHub Releases. The
extractor checks the release feed for signed updates.

Copyright (c) A Elite Estrangeira.
