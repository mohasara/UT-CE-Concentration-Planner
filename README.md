# UT Computer Engineering Concentration & Elective Planner

[![Live App](https://img.shields.io/badge/Launch_Live_App-GitHub_Pages-4f46e5?style=for-the-badge&logo=github)](https://mohasara.github.io/UT-CE-Concentration-Planner/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0)

An interactive, single-file web application designed for **University of Tehran (UT) Computer Engineering** undergraduate students to explore specialization tracks (concentrations), inspect course details and offering history, compare track overlaps, and plan semesters 6–8.

> **Note:** While this repository documentation is in English, the application interface (`index.html`) is in **Persian (RTL)** to match official university course titles and schedules.

---

## Use Online (No Download Required)

Click the link below to open and use the tool directly in your browser:

👉 **[Open UT CE Concentration Planner](https://mohasara.github.io/UT-CE-Concentration-Planner/)**

### Privacy & Auto-Save
- All changes (checklist statuses, selected courses, target concentration, and semester assignments) are **automatically saved in your browser's `localStorage`**.
- Everything runs **100% client-side**—no backend, no login, and your academic data never leaves your device.
- You can reset everything back to the default **Term 5 baseline** anytime using the **Reset** button in the header.

---

## Key Features

- **Academic Status Checklist (140-Unit Tracker):**
  - Pre-configured with a **Term 5 baseline** (all 19 basic-science units passed, Terms 1–4 core courses passed, Term 5 core courses marked as in-progress, and general courses left blank).
  - Tri-state toggle (**Passed** / **In Progress** / **Remaining**) with real-time unit progress bars.
  - Clickable concentration & elective courses right inside the checklist to view full course details.
- **4 Concentration Tracks Explorer:**
  - **Software Systems**, **Systems & Networks**, **Information Technology (IT)**, and **Digital Design (Hardware)**.
  - Displays exact credit rules (16 concentration units + 13 elective units = 29 units) and separates active courses from legacy 96-chart courses.
- **Track Comparison & Overlap Discovery:**
  - Select any 2, 3, or 4 tracks to see shared courses and a full comparison matrix so you can pick courses that count across multiple tracks.
- **Categorized Electives & Graduate Courses:**
  - Organized by topic (AI & Data Science, Systems & Graphics, Applied Math, Management, Hardware, 2-unit skill courses, and MSc-level courses).
  - Filter by offering semester (`1404-2`, `1405-1`, or both) and level (undergraduate vs. graduate).
- **Smart Semester 6–8 Planner:**
  - Automatically validates concentration requirements, overflows extra track courses into the 13-unit elective pool, enforces the **1 graduate course limit**, and provides quick-start presets plus one-click summary export.
- **Course Detail Modal & Live Search:**
  - Click any course anywhere in the app to view its description, prerequisites, skills gained, career relevance, track roles, and recent instructors/schedules.

---

## Run Locally

If you prefer to run it offline:
1. Download [`index.html`](index.html).
2. Open it in any modern web browser.

---

## Tech Stack

- **HTML5** (single self-contained file)
- **Tailwind CSS** (via CDN, with dark/light mode support)
- **Vanilla JavaScript** (`localStorage` persistence)
- **Vazirmatn** Persian font

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details. Any derivative work must remain open-source under the same license.
