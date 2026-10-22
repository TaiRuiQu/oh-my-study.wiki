# Tech for nerds

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Quick Start](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start) · [Feature Guide](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · **Tech for nerds** · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN)

This page explains the current implementation, including the boundaries behind its user-visible behavior. Source links target `main`; installed releases and future commits may differ.

## Chapter reading path

Follow the seven implementation chapters from architecture to printed output. Each explains the boundary, the design tradeoff, failure handling, and relevant source files.

![Data boundaries: the local library retains originals and records; selected providers receive images and context; optional code follows a separate execution policy.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/data-boundaries.png)

| Chapter | What you will learn |
| --- | --- |
| [Architecture, build constraints, and verification](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Architecture) | Layers, action tracing, AOT constraints and verification by risk. |
| [Document preparation, page identity, and coordinate transforms](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Document-Pipeline) | Asset/page identity, roles, coordinate calculations and caching. |
| [Provider adapters, tool-loop protocol, streaming, and usage](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop) | Native continuation, streaming, tools, loop limits and usage. |
| [Question schema, grading invariants, and preservation rules](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading) | Shape/semantic examples, scores, preservation and finish checks. |
| [Job lifecycle, cancellation barriers, and code isolation](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution) | Durable state, cancellation barriers, digest-bound approval and isolation. |
| [SQLite schema, asset ownership, backups, and migrations](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Storage-Recovery) | Table relationships, serialized repository, coherent snapshots and migration. |
| [Native reading, formula assets, and controlled PDF compilation](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Rendering-Export) | Native display, formula SVG, fixed templates and diagnostics. |

The overview below is a reference; open a chapter for the detailed walkthrough.

## Contents

- [Architecture](#architecture)
- [The complete processing pipeline](#the-complete-processing-pipeline)
- [Import, originals, and coordinates](#import-originals-and-coordinates)
- [Provider configuration and streaming](#provider-configuration-and-streaming)
- [Recognition as a bounded tool loop](#recognition-as-a-bounded-tool-loop)
- [Grading and preserving edits](#grading-and-preserving-edits)
- [Jobs, progress, and execution](#jobs-progress-and-execution)
- [Usage and costs](#usage-and-costs)
- [Storage, copying, and recovery](#storage-copying-and-recovery)
- [Reading, mathematics, and PDF export](#reading-mathematics-and-pdf-export)
- [Localization, packaging, and verification](#localization-packaging-and-verification)

## Architecture

Oh My Study uses C# 14, .NET 10, and WinUI, with Native AOT/trimming compatibility as a build constraint. Responsibilities are split to keep domain validation independent of Windows controls and external services.

| Project | Responsibility |
| --- | --- |
| `Domain` | Typed documents, question trees, grades, provider configuration, execution models, and validation. |
| `Application` | Job orchestration, cancellation, execution permission contracts, and diagnostic events. |
| `Infrastructure` | SQLite repositories, files, credentials, provider clients, grading loop, and process execution. |
| `Documents` | PDF rasterization, coordinate transforms, formula rendering, and print-document generation. |
| `App` | WinUI navigation, editors, reading surfaces, dialogs, localization, and view models. |
| `Setup` | Installation engine and Windows installation integration; packaging scripts produce distribution artifacts. |

The UI uses view models plus focused `MainWindow` partial files for feature orchestration. It calls asynchronous repositories/services so database and document work can stay off the UI thread. Source-generated JSON contexts encode the supported models without requiring runtime reflection-based serialization.

Sources: [domain models](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/Models.cs), [JSON context](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/DomainJson.cs), [workspace view model](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/ViewModels/WorkspaceViewModel.cs).

## The complete processing pipeline

```mermaid
flowchart TD
    A[Choose files, mode, model, execution policy] --> B[Validate limits and prepare local pages]
    B --> C[Preserve originals and create library records]
    C --> D[Queue task with configuration snapshot]
    D --> E[Send task context to selected provider]
    E --> F[Model requests page reads and tools]
    F --> G[Read full pages or crops]
    G --> E
    F --> H[Validate and commit references or questions]
    H --> E
    F --> I[Optional approved or sandboxed computation]
    I --> E
    F --> J[Finish: validate coverage and saved results]
    J --> K[Review originals, references, and uncertainty]
    K --> L[Save manual corrections]
    L --> M[Local PDF generation]
```

Every successful save is durable independently of eventual task completion. Cancellation or failure can therefore leave useful partial results. The UI presents those results while the task continues. Export later reads saved structured records, not an unvalidated final model message.

## Import, originals, and coordinates

The import service checks file, batch, page, and pixel limits. Media decoding belongs outside the database worker: PDFium rasterizes PDF pages, and Windows imaging/native media helpers prepare images and thumbnails. The repository stores original assets alongside page records and derived images. A page can identify both a rendered asset and its original PDF/page index.

Question content is a typed sequence of **text, formula, table, or image-region** blocks. Nested `Parts` represent subquestions. A figure is a reference to a page region, retaining its evidence rather than depending on an arbitrary model-supplied filesystem path.

Regions use `(x, y, width, height)` normalized to the **unrotated full page**. For a 1,000 × 2,000 page, `(0.1, 0.2, 0.3, 0.1)` describes a rectangle starting at pixel `(100, 400)` with size `300 × 200`. Display rotation/cropping is handled separately; crop-relative coordinates would otherwise make source links drift. Domain checks enforce page ownership, material/reference roles, positive area, and page bounds. The page manager refuses removal when question, answer, or teacher evidence still refers to a page.

Sources: [import/storage](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryAssets.cs), [media preparation](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Services/NativeMediaProcessor.cs), [PDFium](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/PdfiumRasterizer.cs), [coordinate transforms](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/PageViewportTransform.cs), [page management](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Documents.cs).

## Provider configuration and streaming

Provider records hold protocol, endpoint, model metadata, and a credential reference. The key is resolved through Windows Credential Manager when needed. A stored JSON `has_key` value cannot assert that a real key exists; credential availability is observed from the credential store.

Responses and Messages use separate SDK adapters behind a common client contract. The integration preserves each protocol's conversation/tool context and normalizes usage and activity for the app. Image/tool/thinking compatibility is validated before requests; unconfirmed capability trials are explicit. This avoids guessing model behavior from a familiar ID.

Model-list import and models.dev enrichment are distinct. Catalog lookup matches exact IDs and does not automatically persist its suggestions. The catalog and USD/CNY exchange-rate feed use bounded JSON fetches, at most one network attempt per local day, atomic cache replacement, and last-good-data fallback where available. These auxiliary lookups fetch metadata, while recognition uploads exam images and saved task context.

Sources: [client](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderClient.cs), [Responses adapter](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ResponsesSdkClient.cs), [Messages adapter](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/MessagesSdkClient.cs), [catalog](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ModelCatalog.cs), [feed cache](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/DailyJsonFeed.cs), [credentials](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Credentials/ProviderCredentialService.cs).

## Recognition as a bounded tool loop

The grading runner processes **one paper in one model conversation**. Its initial context contains the document, existing questions, and references. Shared instructions treat page content and saved records as evidence, preserve transcription language, and request generated explanations in Simplified Chinese.

| Tool | Role |
| --- | --- |
| `read_page` | Return a full page or crop with explicit page ID, display rotation, dimensions, and coordinate system. Only full-page reads count toward completion. |
| `save_references` | Replace the complete validated reference list, retaining keys already used by questions. |
| `save_paper_info` | Save inferred subject/totals without overriding manually edited paper information. |
| `save_question` | Save a top-level question with its full part tree after domain/storage validation. |
| `python`, `shell` | Optional calculation assistance through the execution-policy boundary; calls receive a 60-second timeout. |
| `finish` | Validate required page coverage, references, and saved results; successful finish ends the run. |

Reference-only tasks expose only reading, reference saving, and finish. They cannot save questions, change paper information, regrade, or execute code. Whole-paper runs are bounded to 60 model turns and a 20-minute linked deadline. A third consecutive reply without tool calls fails after two continuation prompts. These are processing limits, not an accuracy guarantee.

Closed tool schemas reject unexpected properties. Model tool parameters are deserialized into typed records and then validated again before persistence. Invalid tool/business arguments return correction feedback; cancellation and transport/credential/I/O failures are not treated as ordinary argument-repair loops. A fluent text answer alone never writes a question.

At finish, each required page must occur exactly once in coverage and have been read in full. Whole-paper runs must save every current top-level question in that run; matched references must target actual saved question/part keys. An unreadable page can be reported with a reason, so completion still requires user review.

Sources: [runner](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingRunner.cs), [tool schemas](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingTools.cs), [prompts](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingPrompts.cs), [persistence checks](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryGrading.cs).

## Grading and preserving edits

`Question` keeps content, standard answer, explanation, knowledge points, source regions, uncertainties, and nested parts. `Attempt` separately holds student work, teacher evidence, reference key, AI solution, conflict, and grade. Provenance is explicit: `Teacher`, `AiReference`, `AiSolution`, or `Manual`.

Blank mode requires no attempt. Teacher mode protects explicit teacher results. Other answered papers prefer verified references and retain disagreements as conflicts; without a match they use AI solutions. Unreadable/undetermined work becomes uncertain rather than fabricated zero credit. The validator checks verdict/score agreement, known maxima, source roles, reference relationships, and parent/part totals.

Stable draft keys allow re-recognition to update existing questions. Omitted optional fields preserve old values, while explicit empty fields replace them. Repository rules protect existing manual grades and, in teacher mode, teacher grades/evidence, including protected nested parts. This is not blanket version history for every text field. The structured editor saves a draft atomically and marks its attempt grades manual; backups remain useful before broad reprocessing.

Wrong questions is a derived view: `partial`, `incorrect`, or `unanswered` on the question or any part qualifies. Uncertain alone does not. Page-level reference/coverage review comes from stored grading results, not a second independent model judgment.

Sources: [validation](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/GradingValidation.cs), [grade protection](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryGrading.cs), [editor](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Editing.cs), [wrong-question predicate](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/ViewModels/QuestionViewModel.cs), [result review](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Results.cs).

## Jobs, progress, and execution

The application job queue uses a bounded channel and a single processing worker. It records state changes and activity events, coordinates commits/cancellation, and snapshots execution policy per task. Progress counts observed page reads and successful saves; model-turn-based percentages are not time predictions. Streaming activity supplies receiving/thinking feedback without requiring a completed answer.

On startup, unfinished persisted jobs become interrupted. The app does not replay an old authorization or pretend a partially completed conversation resumed. Successfully committed question records remain available.

The permission broker binds approval to a serialized snapshot and digest of the exact call. Authorized calls are consumed once; cancellation revokes live authorization, and task grants do not survive restart. The runner supplies the working directory rather than accepting one from model arguments.

Host execution uses Windows processes under the current account. Sandbox execution creates a per-call AppContainer with copied inputs, read access to the private computation runtime, and its own writable result folder. The request/response protocol includes job/call identity, nonce, and digest checks. Network capability is separate and off by default. Sandbox failures do not cause silent host retries. The current default execution mode bypasses per-call permission, so users who want review must select ask mode before submission.

Sources: [queue](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobQueue.cs), [permissions](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Execution/PermissionBroker.cs), [host executor](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/HostToolExecutor.cs), [sandbox executor](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/SandboxToolExecutor.cs), [AppContainer](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/AppContainerControl.cs).

## Usage and costs

Each successful model turn records usage, configured prices, currency, and an estimate. Four non-overlapping buckets are charged:

`cost = (uncached_input × input_rate + cache_read × read_rate + cache_write × write_rate + output × output_rate) / 1,000,000`

A zero-token bucket costs zero even without a rate. Missing required bucket counts, missing prices for nonzero buckets, inconsistent totals, or overflow produce an unknown estimate. Protocol adapters normalize provider reports before this calculation; missing cache metrics are not invented. This deliberately favors an unavailable estimate over a misleading zero.

Sources: [protocol and estimator](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderProtocol.cs), [library usage](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Jobs/LibraryUsage.cs), [task UI](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Tasks.cs), [CNY reference](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/CnyExchangeRates.cs).

## Storage, copying, and recovery

The library uses `study.sqlite3` and an `assets` directory. A single owner thread executes repository operations in enqueue order. SQLite foreign keys, WAL mode, transactions, and a writer lease coordinate consistency. Structured question data is source-generated JSON stored alongside relational document/job metadata. The current schema is version 3; supported upgrades run embedded migrations, with a database backup before upgrading an existing older schema.

The backup implementation creates a staged directory, takes a SQLite online snapshot, copies managed assets, writes a hash manifest, and validates the result before finalizing. Copy-and-switch uses this service and retains the old library. Recovery/migration code creates new destinations rather than replacing originals. These implementation services are broader than the current menu surface: dedicated backup/restore/legacy-import handlers and an original-print handler exist, but are not wired into the current user menus. The user guide therefore documents full-folder backup after exit, current-library selection, copy-and-switch, and PDF-reader printing.

Credentials are outside library backups. App language preference and library-location selection are also computer-level concerns. Ordinary study materials are local, but local storage is not an encrypted vault. Recognition shares images/context with the selected service; direct host code has the account's permissions.

Sources: [repository](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryRepository.cs), [SQL migrations](https://github.com/TaiRuiQu/oh-my-study/tree/main/src/OhMyStudy.Infrastructure/Storage/Migrations), [backup](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryBackup.cs), [migration](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryMigrationService.cs), [library settings](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.LibrarySettings.cs), [credential storage](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Credentials/WindowsCredentialStore.cs).

## Reading, mathematics, and PDF export

Reading uses native page images, bounded caching, viewport transforms, and WinUI presentation. Formula reading uses VelociTex/native rendering; it does not require an embedded web page. The structured editor preserves LaTeX source separately from rendered presentation.

Export translates saved questions into an `ExamDocument`, with question/answer editions and A4 portrait/A3 landscape layouts. The app crops figures from managed page assets, deduplicates export images, checks handwriting flags, and enforces image/text/question limits. Nested parts retain their structure. Original numbers are included while export numbers are assigned sequentially.

VelociTex converts supported formulas to SVG for the print document. Typst compiles a fixed template with escaped text and controlled local assets; model/user text is not accepted as an executable Typst template. Export uses a private temporary root, bounded process execution, and an empty package path. Unsupported/oversized formulas can fall back to source text with diagnostics instead of silently disappearing. Print typography currently targets Chinese/English using Windows NSimSun. The completed PDF is read before the destination write; inspect it before physical printing.

Sources: [reading session](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Services/NativeReadingSession.cs), [bounded cache](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/BoundedPageCache.cs), [formula rendering](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/VelociTexFormulaRenderer.cs), [export assembly](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Documents.cs), [Typst service](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/TypstDocumentService.cs).

## Localization, packaging, and verification

XML resources provide Simplified Chinese, English, Japanese, and Korean UI strings. Language selection and fallback live in the app, independent of exam content; document fonts and AI response instructions have separate behavior.

The build pins the SDK in `global.json`, centralizes package versions, and keeps profile-specific lock files. Native prerequisites and runtime payloads are prepared by packaging scripts. Release variants include AOT, AVX512 AOT, self-contained, and framework-dependent builds, with MSI/portable distribution and supported-baseline patch packaging. Package choice affects runtime/CPU prerequisites, not the question data model.

The CI entry point runs lint, repository/build checks, executable test suites, and packaging verification. Tests cover domain, storage, providers, execution, grading, media/documents, integration, and setup. Console suites are published as Native AOT for the CI test phase; desktop visual acceptance and physical printing remain separate checks. This describes the verification design, not a claim that every check has run for every checkout.

Sources: [localization](https://github.com/TaiRuiQu/oh-my-study/tree/main/src/OhMyStudy.App/Localization), [SDK pin](https://github.com/TaiRuiQu/oh-my-study/blob/main/global.json), [package versions](https://github.com/TaiRuiQu/oh-my-study/blob/main/Directory.Packages.props), [CI entry point](https://github.com/TaiRuiQu/oh-my-study/blob/main/packaging/Invoke-CI.ps1), [workflow](https://github.com/TaiRuiQu/oh-my-study/blob/main/.github/workflows/ci.yml), [tests](https://github.com/TaiRuiQu/oh-my-study/tree/main/tests), [setup](https://github.com/TaiRuiQu/oh-my-study/tree/main/src/OhMyStudy.Setup).
