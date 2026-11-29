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

## Releases and updates

Installers are published in this repository's GitHub Releases. The
extractor checks the release feed for signed updates.

Copyright (c) A Elite Estrangeira.
