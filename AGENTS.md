# Isabella’s Study Plan — Workspace Rules

## Core Purpose & Audience
- **Adult/Parent Operator:** Although the plan is for **6-year-old Isabella**, an **adult/parent operates the app**. Never hide controls behind a child/parent toggle, and keep navigation/header copy parent-facing (`Today’s Plan`, `Weekly Calendar`, `Activities`, `Parent Planner · For Isabella (Age 6)`).
- Keep the tone calm, playful, and parent-friendly—avoid heavy grading, complex analytics, or adult productivity jargon.

## Subject & Feature Constraints
- **Math (Homework Only):** Include **Math (homework)** (`Mon–Fri 20:30–21:00`, 30 mins) as a simple daily homework check-off on **Today’s Plan** and **Weekly Calendar**. Do **not** add Math lessons, curriculum pages, or quizzes.
- **Word Cards (No In-App Word Bank):** Isabella uses word cards at home. Keep word practice as the daily **19:30–19:40 (Mon–Fri)** / **20:00–20:10 (Sat–Sun)** `Read word cards together` (`Read 5–8 cards`) routine—do not re-add an in-app vocabulary list.
- **Reading Tracker (No Book Uploads or Built-In Library):** Isabella reads the physical books she already owns at home. Do **not** include book upload forms, book-title entry requirements, or a built-in book library/catalog. Use **1-tap `Book 1` / `Book 2` check-offs** (`Read two books together`, **Mon–Fri `20:00–20:30` · 30 mins** + **Sat `13:30–15:30`**, `12 books/week`), a **Mon–Sun weekly reading tracker**, **parent read-aloud prompts**, and **Reading Journey (`Dec`–`May`)** showing series ideas as parent inspiration only.
- **Activity Times & Clean `Today’s Plan`:** Keep **Piano** at `16:30–17:30` (Mon/Tue), **Tennis** at `16:30–17:30` (Wed/Fri), and **Swimming** at `16:00–17:30` (Thu/Sat). Keep **Isabella’s Sticker Jar** removed and avoid duplicating **Word cards** inside **Today’s Plan**.
- **Calendar & Tasks:** Match **Month** view to **Week** view using clean pastel day-cards (4-week rows). Keep **Tasks & reminders → This week** grouped by day and **Routines** as a 1-card-per-rule manager.
- **Weekend Video Projects:** Keep **Weekend projects** (`#view-videos`) focused on the 10 Music & Science episodes (*Music with Isabelle* / *Science Club with Isabelle*) with scripts, Cue Card mode, and direct YouTube reference links.

## Safe Single-File Editing & Verification
- Never remove a DOM element or modal without also removing or null-guarding every `$('#id')` and `.onsubmit` / `.onclick` reference to it in `<script>`.
- Keep top-level initialization (`renderAll()`, `renderReadingPlan()`, `syncReadingPlanToSchedule()`) at the bottom of `<script>` after all `const`/`let` data declarations.
- After editing `spark-kids-studio/index.html`, verify:
  1. Balanced `<section>`, `<div>`, and `<button>` tag counts.
  2. `node --check` on `<script>` plus a Node DOM harness check confirming `renderAll()` and nav/calendar button clicks succeed with `exit: 0`.
