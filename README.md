# SutraOS

SutraOS is a lightweight, responsive study command center for CO1–CO3 preparation.

## Features
- Four subject syllabus checklists: Mathematics, IoT, Java DSA, and Full Stack.
- Live progress graph that updates when topics are checked.
- Subject-wise multiple-choice quizzes with explanations and scoring.
- Java DSA coding practice with hints, sample solutions, and complexity notes.
- Daily timetable, task list, study notes, and JSON backup.
- Progress saved locally in the browser using localStorage.

## Deploy
This is a standalone static website. In Vercel select **Other** as the framework preset, leave the build command empty, and set the output directory to `.`.

## Notes
- Syllabus coverage is limited to CO1–CO3 for the four subjects.
- The Mathematics checklist follows the Mathematics for Computation CO1–CO3 study guide.
- Local browser storage does not synchronize progress across devices. Download a JSON backup to keep a copy.
