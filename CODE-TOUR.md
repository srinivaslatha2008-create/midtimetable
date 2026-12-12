# SutraOS — Beginner Code Tour

Welcome! This is a backup and learning copy of the SutraOS project.

## Files
- `index.html` — the actual website source. It contains the page structure, styling and JavaScript.
- `README.md` — a short project overview.
- `CODE-TOUR.md` — this beginner-friendly explanation.
- `.github/workflows/export-sutraos-source.yml` — an optional GitHub Actions workflow added for future source exports.

## Where to look in index.html
The source now contains comments beginning with **CODE GUIDE**, **QUIZ DATA**, **DSA PRACTICE DATA**, **SUPABASE CONFIG**, **ACCOUNT HELPERS**, **CREATE ACCOUNT**, **SIGN IN**, **LOAD CHAT**, **SEND CHAT**, **LOCAL SAVE**, **SCREEN RENDERING**, and **DORAEMON COMPANION**.

### Main parts in simple words
1. **HTML** — the basic page structure: navigation, heading and app area.
2. **CSS** — colours, spacing, cards, buttons and mobile layout.
3. **Syllabus data** — subjects and topics displayed in the checklist.
4. **Quiz data** — questions, answer choices, correct answers and explanations.
5. **DSA practice data** — Java exercises, sample answers and complexity notes.
6. **Supabase configuration** — tells the website which Supabase project to connect to.
7. **Account functions** — create account, sign in and sign out using Profile ID and password.
8. **Chat functions** — load messages, upload images and send messages.
9. **localStorage** — stores a student's checklist progress, tasks and notes in that browser only.
10. **Render and event handlers** — choose which screen to show and respond to clicks and changes.
11. **Doraemon companion** — welcome message, motivation buttons and browser speech.

## Important terms
- **Frontend:** the part students see and interact with.
- **Backend:** online services that store accounts and shared information.
- **Database:** organized tables that hold shared information.
- **API:** a way for the website to communicate with another service.
- **Realtime:** lets the app receive new group-chat messages without manually refreshing.
- **localStorage:** browser-only storage. It does not automatically sync notes or progress between devices.

## How to open the backup
1. Download the ZIP from the repository's **Code → Download ZIP** option, or use the ZIP download link.
2. Extract the ZIP.
3. Open `index.html` in Chrome or Edge to inspect the website.
4. The group chat needs internet access and the configured Supabase project.
5. To publish changes, update the GitHub repository. Vercel is connected to the production branch.

## Safety and backup notes
- Never put passwords, Supabase service-role keys or private API keys in frontend code.
- The Supabase key in this project is a publishable browser key. Database access must still be protected by Supabase Row Level Security.
- Keep another copy of this ZIP somewhere besides the USB drive.
- This is a source-code backup, not a backup of the live Supabase database or students' chat messages.
