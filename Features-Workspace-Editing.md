# Reading, navigation, and structured question editing

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Feature Guide](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Workspace-Editing-zh-CN)

![Evidence model: a normalized region on the unrotated source page links to structured question blocks, answers, grades, and nested parts.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

## Find and open material

Exams supports title/subject search, subject filtering, newest/oldest order, title/subject order, and descending score rate. Rate is earned/possible when possible is positive. These are exam-list operations; they are not an advertised full-text search engine over every question.

Open an exam for its own questions, Question bank for saved questions across exams, or Wrong questions for the derived mistake collection. Edit exam details separately from a question: title, subject, and paper totals belong to the exam.

## Read the evidence

View original expands the page viewer. Locate in original uses a selected question's stored region. Zoom and fit-to-page affect display; rotation is independent of the original coordinate frame. In a narrow window, closing the original returns space to the question view.

Keyboard shortcuts are Ctrl+O import, Ctrl+S save quick edits/settings, Ctrl+E edit question, Ctrl+0 fit, and Ctrl+1/2/3/4 for Exams/Question bank/Wrong questions/Tasks. Open dialogs keep their own keyboard handling.

## Model a question as blocks

The editor's stem is an ordered list, not a single text box. Add text for prose, formula for LaTeX, a table for rows/cells, and a figure for a page region. Move blocks to match reading order. Keep a diagram caption separate from the mathematical symbols it labels when that helps verification.

Example: a stem with an instruction, an equation, and a diagram can be three blocks. Replacing the entire stem with a cropped image keeps visual evidence but sacrifices some editable text; use that consciously for material that cannot be transcribed reliably.

## Edit evidence and parts

Source percentages refer to the unrotated page. Left 10%, top 20%, width 30%, height 10% means x=0.1, y=0.2, width=0.3, height=0.1. Values must keep the rectangle within the page. Picking a new crop changes the figure source; it does not erase handwriting.

Nested parts retain independent numbering, sources, answers, and grades. The domain limits depth to eight and requires unique stable keys. You edit printed numbers, not the internal key used to preserve identity across runs.

## Save deliberately

The editor holds a draft. Validation checks required content/source, score rules, nesting, and reference relationships before committing. A failed save leaves you able to fix the fields.

A ten-point parent with parts worth four and six needs compatible totals. If a part's earned score is unknown, do not invent a known parent earned total. Structured saving marks attempt grades manual, but does not create a complete history of every stem edit. Save quick edits before export and back up before extensive re-recognition.

Implementation and reference: [MainWindow.Editing.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Editing.cs) · [MainWindow.Accessibility.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Accessibility.cs) · [MainWindow.Papers.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Papers.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Import) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-References)
