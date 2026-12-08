# Studyverse – Learning Center Update

This update adds an interactive curriculum browser for Mathematics/Physics, Experimental Sciences, and Humanities for grades 10–12.

## Run locally (Windows)
1. Extract the ZIP.
2. Open the `studyverse` folder in File Explorer.
3. In the address bar type `cmd` and press Enter.
4. Run `python -m http.server 8000`.
5. Open `http://localhost:8000` in your browser.

## Learning Center in this build
- Track and grade selectors (three tracks, grades 10–12).
- Initial course/chapter roadmap across the three tracks.
- Original sample lessons with definitions, explanations, formulas/examples and interactive quizzes for selected chapters.
- Other mapped chapters are clearly marked as awaiting lesson authoring; the app does not pretend those chapters already have complete content.
- Links to the official textbook portal (`https://chap.sch.ir`) and Sanjesh (`https://www.sanjesh.org`).

## Important scope and accuracy notes
- This is still a static front-end prototype. Student accounts, admin CMS, database, secure uploads, verified study sessions, and cross-device sync are not implemented.
- The curriculum map is an initial navigation outline, not a guarantee of the exact official 1406 exam scope. Before publishing a chapter as an exam source, verify the current book edition, textbook code, and the annual Sanjesh source list. The official textbook portal and Sanjesh are linked in the app.
- Lesson text and quiz questions are original educational explanations, not copied textbook pages or official past-paper reproductions.
- Do not use this prototype to collect real student personal information until authentication, database security, privacy controls, and hosting are implemented.

## PWA
The manifest and service worker are included. Installability on public domains requires HTTPS and valid app icons. Localhost is suitable for development testing.
