# Project memory

## Product intent & audience

- Student Management System for a school covering grades 1–8 (Ethiopian school context implied by Amharic subject).
- Core features: dashboard with stats/charts, student records CRUD, grade entry per grade/subject/term, daily attendance tracking, printable per-student report cards, and teacher remarks on report cards.

## Brand personality & voice

- Clean, modern, friendly school-admin tool; approachable rather than corporate.

## Visual design & UX direction

- Teal-to-cyan color scheme ("arif color" request); clean modern aesthetic.
- Dashboard: stat cards (active students, school average, attendance rate, top performer) + bar chart of enrollment/average per grade.
- Tabs pattern: Dashboard / Students / Grades / Attendance / Reports.
- Students: searchable list with filters (grade, status); each row has a report-shortcut button.
- Grades: select grade → subject → term, then inline score entry (0–100); letter grades A–F auto-calculated.
- Attendance: date + grade picker, per-student Present/Late/Absent toggle, "Mark all present" shortcut, live counts, single Save per class.
- Report card view: student details (name, class, gender, status, DOB, guardian contact), grades table across Terms 1–3 with per-subject averages, overall academic average + letter grade, attendance record (present %, present/late/absent counts), "Teacher's remarks" section (term remark + behavioral notes per term; dash when empty), signature lines for teacher and school director. Print button uses print CSS hiding app chrome; graceful "no marks recorded yet" empty state.
- Remarks editing: on-screen "Teacher's remarks" panel in Reports (per-term remark + behavioral note, Save per term, save confirmation) — editor is hidden in print, only the remarks content prints between attendance summary and signatures.

## Decisions, constraints & rationale

- Vite + React, Tailwind classes, lucide-react icons, `@/` path alias — global instructions in `.bolt/prompt` apply.
- User requested MERN; environment provides React + Supabase instead of MongoDB/Express — Supabase is the data layer.
- Deleting a student cascades to removing their marks, attendance history, and remarks; departures use lifecycle status (active/transferred/graduated) instead of delete.
- Teacher remarks stored in a `report_remarks` table (per student, per term: remark + behavioral note); saving updates existing rows rather than duplicating.
- Report card aggregates grades, attendance, and remarks in one view; print layout isolated via dedicated print styles so only the card prints.
- Fixed a dashboard crash: average-score calculation failed when no grades recorded yet; empty-state handling also applied to report cards and remarks (dash shown when nothing written).

## Open questions & assumptions

- Single-school, single-admin assumption; no roles/permissions defined yet.
- No authentication implemented yet; if added, credentials must live in secure storage (never in memory or code).
- Term structure (Terms 1–3) and A–F grading scale assumed standard; not confirmed by user.
- Whether additional reports/exports (e.g., class-wide or attendance analytics) are wanted is unknown.
- Remarks save/print flow verified in code and build only; not yet confirmed in a live browser preview.