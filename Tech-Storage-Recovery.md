# SQLite schema, asset ownership, backups, and migrations

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Tech for nerds](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Storage-Recovery-zh-CN)

![Data boundaries: the local library retains originals and records; selected providers receive images and context; optional code follows a separate execution policy.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/data-boundaries.png)

## Relational identity, structured question payloads

The library keeps study.sqlite3 plus managed assets. Relational tables track providers, assets, documents, source pages, jobs/events, grading runs, questions, model calls, settings, and paper information. Question content and run inputs are typed JSON payloads; document identity and unique keys are relational constraints.

| Area | Important relationship |
| --- | --- |
| source_pages | Belongs to a document; references assets and optional original PDF identity. |
| questions | Belongs to a document; unique document/draft-key pair. |
| grading_runs | Binds a job to the exam and input snapshot, references, and coverage. |
| model_calls | Unique job/ordinal pair with usage and price details. |
| paper_info | Per-document subject/totals and a manual-protection marker. |

The current user_version is 3. SQL constraints complement domain checks but do not replace them; for example, detailed grade/part consistency lives in the domain.

## Serialize database ownership

LibraryRepository has one owner thread and an ordered bounded work queue. Connections use foreign keys, busy timeouts, and WAL; a writer lease prevents cooperating native writers from racing. Operations use transactions for atomic mutation.

A queued background database operation is different from unsaved UI text: only a completed save establishes persistence. The repository also rejects unsupported schema versions and checks filesystem boundaries rather than trusting arbitrary managed-asset paths.

## Copy a coherent library

BackupAsync refuses an existing target and a destination inside the source. It creates a staging folder, coordinates a database snapshot, copies managed files, hashes them, writes backup.json, and validates before publishing the destination.

A SQLite online backup includes committed WAL data. A manual raw copy of only the main database while running does not provide the same guarantee. Asset enumeration and database state must describe the same library, which is why copy-and-switch uses the backup service.

## Recover into a new destination

Restore validates backup data and uses a new target rather than replacing an open library. Migration code similarly aims to preserve originals and verify material integrity. Supported schema upgrades execute embedded SQL; an existing older schema receives a pre-upgrade database backup.

Not every internal recovery service has a current menu entry. The user-visible workflow remains full-folder backup after exit, selection of a compatible current-version copy, and copy-and-switch. Internal handlers are not evidence that a documented button exists.

## Credentials and data exposure

Provider keys live in Windows Credential Manager, outside the database backup. A copied provider record can retain a key reference without a usable credential on the new account. Language preference and library-location selection are also local-machine state.

Local-first storage preserves control of study assets, but it is not encryption. Protect copies with ordinary filesystem/device safeguards and remember that recognition deliberately sends images and existing context to the selected provider.

Source: [LibraryRepository.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryRepository.cs) · [LibraryBackup.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryBackup.cs) · [LibraryMigrationService.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryMigrationService.cs) · [003_paper_info.sql](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/Migrations/003_paper_info.sql)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Rendering-Export)
