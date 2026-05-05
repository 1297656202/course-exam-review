# course-exam-review

Exam-focused course review skill for Cursor: turns lecture PDFs and past papers into source-grounded bilingual study notes and targeted exam answers with lecture/page citations.

## What It Does

This Cursor skill helps convert a folder of course PDFs and past exam papers into practical revision materials:

- Separate study notes and exam-answer files.
- Answers grounded first in lecture slide wording.
- Targeted answers for every exam sub-question.
- Original question text before each answer.
- `Lecture` and `page` citations for traceability.
- Optional bilingual format with English on one line and Chinese translation on the next.

## Installation

Copy this repository into your Cursor skills directory:

```bash
~/.cursor/skills/course-exam-review/
```

The required skill file is:

```bash
SKILL.md
```

## When To Use

Use this skill when asking Cursor to:

- Read lecture slides or course PDFs.
- Analyze past exam papers.
- Build exam-focused revision notes.
- Produce source-grounded answers.
- Add bilingual translations for study.
- Cite lecture/page locations.

## Output Style

The skill emphasizes:

- Notes and answers in separate markdown files.
- Slide-first wording before model synthesis.
- Strict two-line bilingual format:

```markdown
The encoder stack creates an embedding vector from the input.
译：encoder stack 从输入中创建 embedding vector。
```
