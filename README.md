# Bubble Sheet Grader

A lightweight, privacy-first alternative to Scantron machines. Print the answer sheet, scan the completed stack into one PDF, drop it into the app, and get grades, flagged sheets to check, and per-question statistics.

**Open it:** https://hackingthesyllabus.ca/bubble-grader/

> **Status:** proof of concept. Spot-check a few sheets against the paper before releasing grades.

## Privacy

Everything runs inside your web browser, even when you open it from the link above. Scans, answers, names and grades are never uploaded anywhere.

- The page contains no tracking, analytics, or calls to any server. GitHub only serves the page file. Like any website, it can see that the page was loaded, but never what you do in it.
- The page carries a strict [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) (`connect-src 'none'`, no external scripts, images, fonts or form posts). Your browser therefore blocks the page from sending anything to any server, even if a bug or injected code tried to.
- It also works fully offline. Save the page (or download [`index.html`](index.html)) and open the file. It keeps working with the internet turned off.
- Closing the tab discards the scans and results. Only the answer key (and any custom forms you set up) is remembered in your own browser's local storage, for convenience.

## The answer sheet

The built-in sheet is printed from the app (tab 1). Enter the course name, an optional test name, and the number of questions (1–200).

- **Front:** course name in large type, student number (10 digits), test version (A–D), **last name** (22 letters) and **first name** (18 letters) bubble grids, and questions 1–50.
- **Back:** questions 51–200. It's only printed when the test has more than 50 questions.

For tests over 50 questions, print **double-sided (flip on long edge)** and scan **double-sided**. The app joins each back page to the front just before it, so each student is graded as one sheet. Blank backs of one-sided sheets are skipped automatically.

Sheets printed from the earlier one-page design (100 questions, no name bubbles) are still read.

### Paper

- **24 lb bond (90 g/m²)** copy or laser paper. It has noticeably less show-through than standard 20 lb paper and still feeds through office copier document feeders.
- If students write in gel pen or marker, use **28 lb (105 g/m²)**. Don't go heavier: many copier feeders are rated only up to about 105 g/m² for double-sided scanning.
- Use plain white, uncoated paper. No card stock, glossy or textured paper.
- Ask students for an **HB pencil or ballpoint pen**. Gel pens and markers are what usually bleed through.

## How to use it

1. **Answer sheet (tab 1).** Choose the sheet your students will fill in. The app grades whichever one is marked **✓ Grading with this**.
   - *Built-in sheet:* print it from this tab.
   - *A Scantron or other form you already use:* click **Add a Scantron or other existing form**, drop in one scan of it (blank is best), check the fields the app finds, then **Save and grade with this form**. You only set up each form once; use **Grade with this sheet/form** to switch back and forth.
2. **Answer key (tab 2).** Click the correct letter for each question, or paste the answers as one string (e.g. `BDACE ABDCE`). Tick the versions box to enter a key per test version.
   - *Shortcut:* bubble a sheet with the correct answers and fill **0 in every student-number column**. Put it anywhere in the scan stack and it becomes the key.
3. **Read scans (tab 3).** Scan all completed sheets into one PDF (200–300 dpi, grayscale) and drop it in. Pages can be in any order or upside down, as long as each back follows its front. Add a class list (CSV with student numbers and names) to catch mis-bubbled student numbers.
4. **Results (tab 4).** Check the sheets marked **Needs review**: double marks, faint marks, erasures, missing back pages, student numbers that don't match the class list. Click a row to see the sheet (use **Side 2 ›** for the back), click a bubble to fix it, then **Mark reviewed**.
5. **Export.** Grades CSV (opens in Excel, imports into Quercus/Canvas), per-student answer breakdown, printable one-page student reports, full responses, and item analysis (tab 5).

## Good to know

- Forms with light pink or blue bubbles (most Scantron forms) must be scanned in grayscale or colour, not black-and-white.
- **Export before closing the tab.** Results are not saved.
- Names are read from the bubbles, not handwriting: letters A–Z, and a skipped box reads as a space.
- Limits: up to 200 questions, five choices per question, one point per question, up to four versions.

## How it works

Each page is rendered in the browser with [pdf.js](https://mozilla.github.io/pdf.js/). The built-in sheet is aligned using its four corner squares, and a short bar beside the top-left square tells the reader whether a page is the front or the back. Any other form is aligned by matching the page against the reference scan saved during form setup. The darkness inside each bubble is measured, and bubbles are read by their position in the grid, so it works whether a form labels choices A–E or 1–5. Faint show-through from the other side of the paper is ignored.

Item analysis reports difficulty, discrimination (top 27% minus bottom 27%) and KR-20 reliability.

## Credits

Built by Ikee Gibson. Includes [pdf.js](https://github.com/mozilla/pdf.js) by Mozilla, licensed under the Apache License 2.0.
