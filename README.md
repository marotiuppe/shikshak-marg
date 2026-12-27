# शिक्षक भरती मार्गदर्शक (public site)

A free Marathi and English website for anyone preparing to be a school teacher in Maharashtra, classes 1–12.

## What it does

- Asks for education, subjects, marks, D.Ed/B.Ed, TET/TAIT status, district and study hours.
- Lists posts worth checking, the exams needed, and the page of the government resolution behind each row. It never declares anyone eligible.
- Works in Marathi and English.
- Shows a personal road map with the next step.
- Offers five questions a day with a streak and badges, 150 practice questions, timed mock tests, notes and an 8-week plan.
- Has MAHA TET papers for 2025, 2024 and 2021 (with answer keys for 2025 and 2024), copied from mahatet.in.
- Gives an on-screen answer sheet for the 2025 and 2024 papers that scores against the final key (`keys.js`).
- Lets visitors share the website address by WhatsApp or copied link, once it is published.
- Explains the application steps, documents, upload sizes and official links, and makes calendar reminders.

It cannot submit applications, take fees or show admit cards or results.

## Privacy

No login, server or tracking. Answers stay in the visitor's browser (localStorage). It does not ask for name, Aadhaar, caste, date of birth or passwords.

## Publish on GitHub Pages

1. Create a new repository on GitHub.
2. Upload the **contents of this folder only** (`index.html`, `questions.js`, `keys.js`, `README.md`, `fonts/`, `papers/` and `references/`). The papers are about 215 MB, so use git or GitHub Desktop rather than the browser upload. Do not upload the `teacher-preparation` folder: it has personal details.
3. In the repository: Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.
4. Wait a few minutes and open the address GitHub shows.

Search engines are allowed to list the page. To hide it from search, add `<meta name="robots" content="noindex">` to the head of `index.html`.

## Before publishing

- Ask a teacher to check the Marathi, notes and answers.
- Recheck exam dates on mahatet.in and mscepune.in.
- Read the note about institution advertisements in [references/REFERENCES.md](references/REFERENCES.md).

## Keeping it current

- Status box and footer date: edit in `index.html`.
- Qualification rules: the `R68`, `R910`, `R1112` lists.
- Questions: `questions.js`. Notes: the `NOTES` list in `index.html`.
- New source document: add it to `references/`, to the source list in `index.html` and to `REFERENCES.md`.
