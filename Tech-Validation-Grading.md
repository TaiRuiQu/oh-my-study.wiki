# Question schema, grading invariants, and preservation rules

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Tech for nerds](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading-zh-CN)

![Evidence model: a normalized region on the unrotated source page links to structured question blocks, answers, grades, and nested parts.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

## Three layers check different things

Closed JSON tool schemas constrain shape and reject unexpected fields. Typed deserialization creates domain records. Domain/repository rules enforce meaning, ownership, existing references, active-job state, and database consistency. A schema-valid JSON object can still be an invalid grade.

Question contains a stable draft key, printed number, typed content, sources, answers/explanation, optional points, uncertainties, and parts. Attempt separately contains student work, teacher marks, a reference key, AI solution/conflict, and Grade. A source-generated discriminator selects text/formula/table/image blocks.

## Concrete validity examples

| Input | Outcome and reason |
| --- | --- |
| Partial, earned 2, possible 4 | Numerically consistent. |
| Partial, earned 4, possible 4 | Rejected: partial must be strictly between zero and maximum. |
| Uncertain, earned 0, possible 4 | Rejected: uncertain requires unknown earned points. |
| Earned 2, maximum unknown | Rejected: cannot manufacture a definite earned score. |
| Blank-mode question with an attempt | Rejected: blank mode must not create graded responses. |
| Reference region on a material page | Rejected: wrong evidence role. |

The validator also requires a printed number, nonempty content and sources, unique bounded keys, finite nonnegative scores, valid regions, and consistent references. Single-question serialized size is capped at 1 MiB, depth at eight, and the tree has a bounded key count.

## Parent totals cannot hide uncertainty

If all child maxima are known and the parent maximum is present, totals must agree. A known parent earned score requires every child earned score to be known and sum correctly. Counting both parents and children as separate paper totals would double-count; prompts explicitly prohibit that.

For a four-point plus six-point question, a ten-point parent maximum is consistent. If the second part is unreadable, a definite parent earned total is not justified.

## Preserve authority, not every field forever

Manual grades are protected during model saves. Teacher mode additionally preserves explicit teacher grades/evidence. Protected parts cannot be silently removed on regrading. AI cannot create a new manual provenance label to claim user authority.

Stable keys identify updates. Omitted auxiliary fields mean no new information and preserve stored values; explicit empties can replace non-protected values. This distinction is why re-recognition is not a full edit-history system.

## Finish reconciles the run

Coverage must contain each required page exactly once and each page must have been read in full. Covered material pages name saved keys that really source that page. Whole-paper completion requires all current top-level questions saved in this run and all reference matches targeting saved keys.

These are consistency/completeness checks over model-produced evidence. They cannot independently determine that a blurry symbol was recognized correctly; source review remains part of the workflow.

Source: [Models.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/Models.cs) · [GradingValidation.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/GradingValidation.cs) · [LibraryGrading.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryGrading.cs) · [GradingPrompts.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingPrompts.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution)
