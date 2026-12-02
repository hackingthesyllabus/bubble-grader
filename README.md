# Bubble Sheet Grader

A lightweight, privacy-first alternative to Scantron machines. Scan a stack of completed multiple-choice bubble sheets into one PDF, drop it into the app, and get grades, flagged sheets to check, and per-question statistics.

Everything runs inside the web browser. Scans, answers and grades are never uploaded anywhere, and the app works with the internet turned off.

> **Status:** proof of concept. Spot-check a few sheets against the paper before releasing grades.

## Getting started

1. Download [`bubble-sheet-grader.html`](bubble-sheet-grader.html).
2. Double-click it. It opens in Chrome, Edge or Firefox. There is nothing to install.

You'll also need a scanner or copier that can scan a stack of pages into one PDF. A class list (CSV with a student-number column and a name column, such as a Quercus export) is optional.

## How to use it

The app has numbered tabs across the top. Work through them in order.

1. **Answer sheet (tab 1).** Pick the sheet your students will fill in.
   - *Built-in sheet:* choose 25 to 100 questions, add a course title, and print at 100% (actual size).
   - *Scantron or another existing form:* add a new form from one scan of it (blank is best), check the fields the app detects, and save it. You only do this once per form.
2. **Answer key (tab 2).** Click the correct letter for each question, or paste the answers as one string (e.g. `BDACE ABDCE`). Tick the versions box to enter a key per test version.
   - *Shortcut:* bubble a sheet with the correct answers and fill **0 in every student-number column**. Put it anywhere in the scan stack and it becomes the key.
3. **Read scans (tab 3).** Scan all completed sheets into one PDF and drop it in. Pages can be in any order or upside down. Add your class list here if you have one.
4. **Results (tab 4).** Check the sheets marked **Needs review** (double marks, faint marks, erasures, student numbers that don't match the class list). Click a row to see the sheet, click a bubble to fix it, then **Mark reviewed**.
5. **Export.** Grades CSV (opens in Excel, imports into Quercus/Canvas), per-student answer breakdown, printable one-page student reports, full responses, and item analysis (tab 5).

## Good to know

- **Scan settings:** 200–300 dpi, grayscale. Forms with light pink or blue bubbles (most Scantron forms) must be scanned in grayscale or colour, not black-and-white.
- **Export before closing the tab.** Results are not saved; only the answer key is remembered on the computer.
- **Names** are read from the name bubbles, not handwriting.
- **Limits:** up to 100 questions, five choices per question, one point per question, up to four versions.

## How it works

Each page is rendered in the browser with [pdf.js](https://mozilla.github.io/pdf.js/). The built-in sheet is aligned using its four corner squares; any other form is aligned by matching the page against the reference scan saved during form setup. The darkness inside each bubble is measured, and bubbles are read by their position in the grid, so it works whether a form labels choices A–E or 1–5.

Item analysis reports difficulty, discrimination (top 27% minus bottom 27%) and KR-20 reliability.

## Credits

Built by Ikee Gibson. Includes [pdf.js](https://github.com/mozilla/pdf.js) by Mozilla, licensed under the Apache License 2.0.
