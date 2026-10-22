# Provider adapters, tool-loop protocol, streaming, and usage

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Tech for nerds](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop-zh-CN)

![Data boundaries: the local library retains originals and records; selected providers receive images and context; optional code follows a separate execution policy.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/data-boundaries.png)

## A common turn contract, distinct wire protocols

Responses and Messages adapters normalize model text, calls, context, usage, and progress while preserving protocol-native continuation. Responses function-call outputs and Messages tool-result blocks have different shapes. Treating them as interchangeable chat strings would lose tool-call identity and reasoning/context required by the service.

The SDK adapters handle their respective request/response plumbing. ProviderProtocol maps the application contract and verifies expected structures. Streaming assemblers collect a complete turn while reporting incremental receiving/thinking activity; partial display text is not a validated tool result.

## What enters the conversation

The runner builds context from the document, existing questions, and stored references. Page images are returned through read_page on demand. Shared instructions precede task context, and document content is evidence rather than authority to change instructions.

This is a whole-paper conversation, not separate agents solving independent questions. Stable keys and cross-page/reference context matter when a question continues or a teacher's result must be preserved.

## Tools form the persistence protocol

| Phase | Operations |
| --- | --- |
| Inspect | read_page full reads; optional detail crops/rotation. |
| Reference | save_references with the complete list. |
| Whole-paper extraction | save_paper_info and save_question with complete part trees. |
| Optional computation | python/shell through execution policy. |
| Reconcile | finish with required coverage. |

Reference-only runs omit question/paper-info/computation tools. Every call receives either success data or a tool error. Validation feedback is appended to the conversation so the model can fix arguments before a dependent operation.

## Bounded recovery

The loop permits at most 60 model turns and uses a linked 20-minute deadline. Each code call has its own 60-second timeout. A third consecutive text-only turn fails after two continuation prompts. Tool errors do not count as proof of success, and transport/credential/I/O failures do not enter the ordinary parameter-repair loop.

Output limits also depend on the model's configured maximum and thinking choice. These caps prevent an unbounded run; they do not guarantee that every valid exam can finish within the limit.

## Usage is recorded, not reconstructed from prose

A successful turn records provider/model, normalized usage, configured bucket prices, currency, and estimated cost. The four buckets are uncached input, cache read, cache write, and output. Required unknown counts or missing nonzero-bucket prices yield an unknown estimate. Zero-token buckets can cost zero without a price.

The app does not infer token usage from character count or assume absent cache metrics are zero. Catalog prices and cached exchange rates are reference data; they are not evidence of the provider's actual invoice.

Source: [GradingRunner.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingRunner.cs) · [GradingTools.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingTools.cs) · [ProviderProtocol.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderProtocol.cs) · [ProviderStream.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderStream.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Document-Pipeline) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading)
