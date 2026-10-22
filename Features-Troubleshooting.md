# Troubleshooting, appearance, language, and practical limits

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Feature Guide](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Troubleshooting-zh-CN)

![Task lifecycle: queued, running, optional permission wait, running again, and completed; earlier saved results survive cancellation or failure.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/task-lifecycle.png)

## Find the failing stage first

Use this order: launch → local import → provider request → tool/save → final coverage → local export. Each stage has different remedies. Reinstalling cannot correct an invalid API key, while repeatedly changing model IDs cannot replace a missing local document component.

| Evidence | Investigate |
| --- | --- |
| App fails before a task starts | Complete package, installation prerequisites, Windows/CPU compatibility. |
| File will not import | Format, encryption/corruption, page/byte/pixel limits. |
| Provider call fails | API type/address, key, ID, quota, network, supported thinking/capabilities. |
| Task waits | Selected task, permission request, current provider activity. |
| Save tool fails | Required fields, source roles/bounds, scores, stable keys/reference consistency. |
| Finish fails | Unread required pages, omitted questions, invalid coverage or reference matches. |
| Export fails | Unsaved edits, handwriting flags, source images, budgets, local tools, destination. |

Start with the displayed error and last activity. Keep originals and saved work while diagnosing. For quality problems, compare the evidence manually rather than interpreting a retry as a guarantee.

## Missing cost is not a free call

Check rates, currency, and reported bucket counts. A provider can omit statistics that the estimator needs. Keep missing distinct from explicit zero and consult the provider's own usage/billing for actual charges.

## Appearance and language

Choose Follow Windows, Light, or Dark under Appearance. Interface language supports Simplified Chinese, English, Japanese, and Korean, with system following. Save work and restart for a language change. Unsupported Windows languages fall back to English; Chinese locales select Simplified Chinese.

This is interface translation. It does not translate original questions, user text, or existing model responses. Generated explanation instructions currently request Simplified Chinese. Japanese/Korean UI support also does not add corresponding print fonts; check output for those scripts.

## Know what a retry preserves

Cancelled, failed, or interrupted tasks keep successful commits. Re-recognition can update non-protected fields. Structured manual grades and explicit teacher results in teacher mode are protected, but a later run is not a full revert mechanism.

## Report a useful issue

Include app version, package variant, Windows version, input type/page count, selected mode/protocol, exact steps, task state, and relevant error. Say whether the issue is reproducible on a small non-private sample. Redact keys, personal information, student handwriting, and private document content from anything posted publicly. Prefer a minimal reproducible example over uploading your full library.

Implementation and reference: [MainWindow.Language.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Language.cs) · [MainWindow.Tasks.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Tasks.cs) · [UiText.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Localization/UiText.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Library) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide)
