# StudyOS — Mid-Exam Command Center

Responsive, offline-first study planner for Maths, IoT, Java DSA and Full Stack (CO1–CO3).

## Run locally
Run `python -m http.server 8000` in this folder and open http://localhost:8000.

## Deploy
Import this repository into Vercel. Framework preset: **Other**. Build command: leave blank. Output directory: `.`.

## Install
After HTTPS deployment, use Chrome/Edge menu → Install app (Windows) or Chrome → Add to Home screen (Android).

## Features
- CO1–CO3 topic checklist and progress dashboard
- Custom study tasks and study schedule
- Beginner Java DSA explanations, examples and dry-run steps
- Formula/quick-recall cards and focus timer
- Notes plus JSON import/export
- PWA manifest and offline service worker

## Storage note
Progress is currently saved in browser local storage. It does not sync automatically across devices. Cloud sync requires authentication and a database integration.

## Syllabus note
Maths topics are the course outline used for this version; compare with the latest faculty handout before relying on the checklist as a definitive exam scope. The Java DSA Academy currently provides starter lessons for selected concepts, not every syllabus topic.