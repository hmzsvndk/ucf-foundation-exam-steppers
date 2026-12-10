# UCF Foundation Exam — Interactive Steppers

**721 interactive, step-by-step study pages for every solved question I worked through from past UCF Computer Science Foundation Exams (Data Structures & Algorithms in C), covering 75 exams from 1998 to 2026.**

Each page takes one real exam question and walks through the official solution one step at a time: Next / Back controls, the data structure drawn the way the exam's answer boxes look, the rule applied at every step, jump buttons to the grading checkpoints, and an input box to try your own examples.

### [▶ Open the live catalog](https://raw.githack.com/hmzsvndk/ucf-foundation-exam-steppers/main/index.html)

Search and filter all 721 steppers by exam, section and topic, and click any card to open it right in your browser. No download needed.

| [![Catalog](docs/screenshots/catalog.png)](https://raw.githack.com/hmzsvndk/ucf-foundation-exam-steppers/main/index.html) | [![Stepper](docs/screenshots/stepper-dma.png)](https://raw.githack.com/hmzsvndk/ucf-foundation-exam-steppers/main/exams/2026/2026-3/02-dma-stepper-fall-2026-q1-freeing-the-enemies.html) |
|---|---|
| [![Stepper](docs/screenshots/stepper-avl.png)](https://raw.githack.com/hmzsvndk/ucf-foundation-exam-steppers/main/exams/2026/2026-3/07-fall-2026-avl-delete-stepper.html) | [![Stepper](docs/screenshots/stepper-postfix.png)](https://raw.githack.com/hmzsvndk/ucf-foundation-exam-steppers/main/exams/2026/2026-3/04-fall-2026-infix-stepper.html) |

## At a glance

| | |
|---|---|
| Steppers | **721** single-file HTML pages (no build step, no server) |
| Exams | **75** past exams, 1998–2026 |
| Current format (2022+) | 15 exams, 177 steppers |
| Older formats (1998–2021) | 60 exams, 544 steppers |
| Language | C (exam code), HTML / CSS / vanilla JavaScript (steppers) |

## Repository layout

```
exams/
  2026/
    2026-3/        <- "YEAR-N" = the N-th exam of that year (2026-3 = Fall 2026)
      README.md    <- question list for that exam
      01-....html  <- one stepper per question, in the order they were worked
  2025/ ...
docs/
  exam-outline.md  <- official exam structure (January 2022 onward)
  topics.md        <- every stepper grouped by outline topic
index.html         <- searchable catalog of all steppers
manifest.json      <- machine-readable list (exam, title, section, topic, path)
```

**Naming:** folders follow `YEAR-N`, the N-th exam of that year. From 2005 on that is 1 = Spring, 2 = Summer, 3 = Fall (some early years had four sittings, e.g. `2000-4`).

## Coverage by topic (official outline, 2022+)

Since January 2022 the exam has four sections. Every stepper — including the ones from older exams — is tagged with the outline topic it practices:

| Section | Topic | Steppers |
|---|---|---|
| Section A | A1 · Dynamic Memory (DMA) | 31 |
| Section A | A2 · Linked Lists | 65 |
| Section A | A3 · Stacks & Queues | 80 |
| Section B | B1 · Binary Trees | 94 |
| Section B | B2 · Hash Tables | 17 |
| Section B | B2 · Binary Heaps | 25 |
| Section B | B3 · AVL Trees | 34 |
| Section B | B3 · Tries | 13 |
| Section C | C1 · Algorithm Analysis (Big-O) | 61 |
| Section C | C2 · Timing Questions | 48 |
| Section C | C3 · Summations & Recurrences | 81 |
| Section D | D1 · Recursion | 89 |
| Section D | D2 · Sorting | 50 |
| Section D | D3 · Base Conversion & Bitwise | 33 |

Full list per topic: [docs/topics.md](docs/topics.md) · Outline details: [docs/exam-outline.md](docs/exam-outline.md)

## Exam index

### Current format (January 2022 – present)

| Exam | Term | Steppers |
|---|---|---|
| [2026-3](exams/2026/2026-3/) | Fall 2026 | 13 |
| [2026-2](exams/2026/2026-2/) | Summer 2026 | 12 |
| [2026-1](exams/2026/2026-1/) | Spring 2026 | 12 |
| [2025-3](exams/2025/2025-3/) | Fall 2025 | 12 |
| [2025-2](exams/2025/2025-2/) | Summer 2025 | 12 |
| [2025-1](exams/2025/2025-1/) | Spring 2025 | 12 |
| [2024-3](exams/2024/2024-3/) | Fall 2024 | 12 |
| [2024-2](exams/2024/2024-2/) | Summer 2024 | 12 |
| [2024-1](exams/2024/2024-1/) | Spring 2024 | 12 |
| [2023-3](exams/2023/2023-3/) | Fall 2023 | 12 |
| [2023-2](exams/2023/2023-2/) | Summer 2023 | 12 |
| [2023-1](exams/2023/2023-1/) | Spring 2023 | 12 |
| [2022-3](exams/2022/2022-3/) | Fall 2022 | 12 |
| [2022-2](exams/2022/2022-2/) | Summer 2022 | 11 |
| [2022-1](exams/2022/2022-1/) | Spring 2022 | 9 |

### Older exams (1998 – 2021)

These pre-date the current outline (section names and question mix differ), but the topics are the same.

| Exam | Term | Steppers |
|---|---|---|
| [2021-3](exams/2021/2021-3/) | Fall 2021 | 12 |
| [2021-2](exams/2021/2021-2/) | Summer 2021 | 12 |
| [2021-1](exams/2021/2021-1/) | Spring 2021 | 12 |
| [2020-3](exams/2020/2020-3/) | Fall 2020 | 12 |
| [2020-2](exams/2020/2020-2/) | Summer 2020 | 12 |
| [2020-1](exams/2020/2020-1/) | Spring 2020 | 12 |
| [2019-3](exams/2019/2019-3/) | Fall 2019 | 12 |
| [2019-2](exams/2019/2019-2/) | Summer 2019 | 12 |
| [2019-1](exams/2019/2019-1/) | Spring 2019 | 11 |
| [2018-3](exams/2018/2018-3/) | Fall 2018 | 11 |
| [2018-2](exams/2018/2018-2/) | Summer 2018 | 11 |
| [2018-1](exams/2018/2018-1/) | Spring 2018 | 12 |
| [2017-3](exams/2017/2017-3/) | Fall 2017 | 12 |
| [2017-2](exams/2017/2017-2/) | Summer 2017 | 8 |
| [2015-2](exams/2015/2015-2/) | Summer 2015 | 10 |
| [2015-1](exams/2015/2015-1/) | Spring 2015 | 10 |
| [2014-3](exams/2014/2014-3/) | Fall 2014 | 10 |
| [2014-2](exams/2014/2014-2/) | Summer 2014 | 10 |
| [2014-1](exams/2014/2014-1/) | Spring 2014 | 10 |
| [2013-3](exams/2013/2013-3/) | Fall 2013 | 10 |
| [2013-2](exams/2013/2013-2/) | Summer 2013 | 10 |
| [2013-1](exams/2013/2013-1/) | Spring 2013 | 10 |
| [2012-3](exams/2012/2012-3/) | Fall 2012 | 10 |
| [2012-2](exams/2012/2012-2/) | Summer 2012 | 10 |
| [2012-1](exams/2012/2012-1/) | Spring 2012 | 10 |
| [2011-3](exams/2011/2011-3/) | Fall 2011 | 10 |
| [2011-2](exams/2011/2011-2/) | Summer 2011 | 10 |
| [2011-1](exams/2011/2011-1/) | Spring 2011 | 10 |
| [2010-3](exams/2010/2010-3/) | Fall 2010 | 10 |
| [2010-2](exams/2010/2010-2/) | Summer 2010 | 10 |
| [2010-1](exams/2010/2010-1/) | Spring 2010 | 10 |
| [2009-3](exams/2009/2009-3/) | Fall 2009 | 10 |
| [2009-2](exams/2009/2009-2/) | Summer 2009 | 10 |
| [2009-1](exams/2009/2009-1/) | Spring 2009 | 10 |
| [2008-2](exams/2008/2008-2/) | Summer 2008 | 10 |
| [2008-1](exams/2008/2008-1/) | Spring 2008 | 11 |
| [2006-1](exams/2006/2006-1/) | Exam 1 of 2006 | 12 |
| [2005-3](exams/2005/2005-3/) | Fall 2005 | 8 |
| [2005-2](exams/2005/2005-2/) | Summer 2005 | 8 |
| [2005-1](exams/2005/2005-1/) | Spring 2005 | 8 |
| [2004-3](exams/2004/2004-3/) | December 2004 | 9 |
| [2004-2](exams/2004/2004-2/) | Exam 2 of 2004 | 8 |
| [2004-1](exams/2004/2004-1/) | Exam 1 of 2004 | 7 |
| [2003-3](exams/2003/2003-3/) | Exam 3 of 2003 | 7 |
| [2003-2](exams/2003/2003-2/) | Exam 2 of 2003 | 6 |
| [2003-1](exams/2003/2003-1/) | Exam 1 of 2003 | 7 |
| [2002-2](exams/2002/2002-2/) | Exam 2 of 2002 | 8 |
| [2002-1](exams/2002/2002-1/) | Exam 1 of 2002 | 7 |
| [2001-4](exams/2001/2001-4/) | Exam 4 of 2001 | 6 |
| [2001-3](exams/2001/2001-3/) | Exam 3 of 2001 | 6 |
| [2001-2](exams/2001/2001-2/) | Exam 2 of 2001 | 6 |
| [2001-1](exams/2001/2001-1/) | Exam 1 of 2001 | 1 |
| [2000-4](exams/2000/2000-4/) | Exam 4 of 2000 | 6 |
| [2000-3](exams/2000/2000-3/) | Exam 3 of 2000 | 6 |
| [2000-2](exams/2000/2000-2/) | Exam 2 of 2000 | 6 |
| [2000-1](exams/2000/2000-1/) | Exam 1 of 2000 | 6 |
| [1999-3](exams/1999/1999-3/) | Exam 3 of 1999 | 6 |
| [1999-2](exams/1999/1999-2/) | Exam 2 of 1999 | 6 |
| [1999-1](exams/1999/1999-1/) | August 1999 | 6 |
| [1998-1](exams/1998/1998-1/) | October 1998 | 6 |

## How the steppers work

- **Step-through:** Next / Back (or arrow keys) advance one operation at a time — one push, one pointer change, one recursive call.
- **Exam-shaped visuals:** stacks, queues, linked lists, trees, heaps, hash tables and call stacks are drawn the way the answer key expects them.
- **Rule at every step:** each step states the rule being applied, so the reasoning is visible, not just the result.
- **Checkpoint jumps:** buttons jump straight to the states the exam grades.
- **Checked against the answer key:** each page is loaded with the exact exam question and verified against the official solution.
- **Try your own input:** most pages accept a custom expression, array or list so you can practice beyond the original question.

## Usage

```bash
git clone https://github.com/hmzsvndk/ucf-foundation-exam-steppers.git
cd ucf-foundation-exam-steppers
open index.html        # macOS  (Linux: xdg-open, Windows: start)
```

Or just open any file under `exams/` directly in a browser. In the exam READMEs, every title links to the live page. Some pages load a web font from Google Fonts; everything else runs offline.

## About

Built by Hamza (UCF) while preparing for the Foundation Exam, by working through past exams question by question and turning each solution into an interactive page — built with the help of Claude (Anthropic).

The exam questions belong to the UCF Department of Computer Science, which publishes past exams and solutions on the [Foundation Exam page](https://www.cs.ucf.edu/registration/exm/). This project is an independent study aid and is not affiliated with or endorsed by UCF.
