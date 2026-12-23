# SAT Path

A 23-week SAT study dashboard for a ninth grader working toward the June 5, 2027 SAT. It includes weekly checklists, a dedicated Reading and Writing study route, 12 original English and 4 Math warm-up questions, a practice-score log, and a mistake log.

**Site:** https://atulwan80.github.io/sat-path-2027/

## How to use it

1. Take a baseline adaptive practice test in College Board's Bluebook app.
2. Complete the week's short Math, Reading and Writing, and review tasks.
3. Record Bluebook section scores and log missed or guessed questions by skill and cause.
4. Export a progress JSON backup after each practice test. Import it to move progress to another browser.

The warm-up quiz is original foundation practice. It is not an official SAT test or score predictor. Use [Bluebook](https://satsuite.collegeboard.org/practice/practice-tests/bluebook), [Official SAT Prep](https://satsuite.collegeboard.org/practice/khan-academy), and the [Student Question Bank](https://satsuite.collegeboard.org/practice/student-question-bank) for official practice.

## Privacy and content

This is a **public** static site. Progress is stored only in each browser's `localStorage`; there is no account, server-side storage, or cross-device sync. Exported progress JSON is personal and should be kept private. The site contains descriptions of selected books, but no downloaded PDFs, file inventory, or student progress data.

## Deployment

The workflow in `.github/workflows/deploy.yml` publishes this folder to GitHub Pages from the `main` branch. Set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The site is generated from the separate `webFileDownloader` workspace; publish only the files in this repository.

