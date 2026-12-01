# Isabella’s Study Plan — Workspace Rules

## Core Purpose & Audience
- This app (`spark-kids-studio/index.html`) is **Isabella’s Learning Studio**, built primarily for planning a **6-year-old girl’s** gentle study, reading, and activity routine.
- Keep the tone calm, playful, and parent-friendly—avoid heavy grading, complex analytics, or adult productivity jargon.

## Subject & Feature Constraints
- **No Mathematics:** Do not add Math/Mathematics lessons, schedules, or tasks unless explicitly requested.
- **Physical Word Cards (No In-App Word Bank):** Isabella uses physical word cards at home. Keep word practice as the daily **20:00 (10–20 min, 3-step)** `Time to read word cards` routine—do not re-add an in-app vocabulary list.
- **Daily Reading & Own Books at Home:** Isabella reads **2 stories books** every day (`Mon`–`Sun`). Use the labels **`Read a book together`** and **`2 stories books`** (never `"at least 2 books"` or `"Fun & reading"`). Center **Reading plan** on **My Books at Home** (`sk-my-books`, reread counts, favourites) and **Log Today’s 2 Books** (`sk-reading-log`), keeping 12-month sample ideas collapsible.
- **Activity Times & Clean `My Day`:** Keep **Piano** at `16:30–17:30` (Mon/Tue), **Tennis** at `16:30–17:30` (Wed/Fri), and **Swimming** at `16:00–17:30` (Sat). Keep **Isabella’s Sticker Jar** removed from **My Day** and avoid duplicating **Word cards** inside **Today’s plan**.
- **Calendar & Tasks:** Match **Month** view to **Week** view using clean pastel day-cards (4-week rows). Keep **Tasks & reminders → This week** grouped by day and **Routines** as a 1-card-per-rule manager.

## Safe Single-File Editing & Verification
- Never remove a DOM element or modal without also removing or null-guarding every `$('#id')` and `.onsubmit` / `.onclick` reference to it in `<script>`.
- Keep top-level initialization (`renderAll()`, `renderReadingPlan()`, `syncReadingPlanToSchedule()`) at the bottom of `<script>` after all `const`/`let` data declarations.
- After editing `spark-kids-studio/index.html`, verify:
  1. Balanced `<section>`, `<div>`, and `<button>` tag counts.
  2. `node --check` on `<script>` plus a Node DOM harness check confirming `renderAll()` and nav/calendar button clicks succeed with `exit: 0`.
