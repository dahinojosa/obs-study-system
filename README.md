# Obsidian Textbook-Style Study Vault

A modular, single-file-per-semester Obsidian study system built around **active recall**, the **Feynman Technique**, and live **Dataview** progress tracking.

---

## Core Philosophy & Workflow

Instead of passively highlighting lecture slides, each course lives in a single master Markdown note structured like a textbook you write yourself. Every chapter follows a strict four-stage loop:

1. **Initial Knowledge (Blind Recall):** Before opening a textbook or notes, write down everything you already understand about the chapter topic from scratch—as if teaching a beginner. **No AI or lookups allowed.**
2. **Knowledge Gaps & Questions:** Whenever you get stuck or hit an unproven assumption during Step 1, log it as an actionable task (`- [ ]`).
3. **Research & Core Mechanics:** Consult textbooks, lectures, and references specifically to resolve your logged knowledge gaps. Formalize definitions, work through canonical derivations, and plot functions interactively.
4. **Synthesis & Self-Test:** Distill the chapter into high-level takeaways and active-recall Q&A prompts for exam review.

---

## Vault Structure

```text
├── dashboard.md                    # Master control center (pin to your sidebar)
├── example-subject.md              # Sample Classical Mechanics guide showing the workflow in action
├── templates/
│   ├── sample-subject.md           # Starter template for a new semester course
│   └── chapter-block.md            # Reusable 4-step chapter block for appending new chapters
└── .obsidian/                      # Pre-configured plugin settings & workspace defaults
```

---

## Features

* **Live Progress Bars:** Each course file automatically tracks **Chapters Completed** (from top-level items in your pasted syllabus/TOC) and **Knowledge Gaps Resolved** using live `dataviewjs` `<progress>` bars.
* **Automated Study Dashboard:**
  * **Active Courses:** Displays current semester courses, difficulty ratings, live chapter progress bars, open question counts, partial exam scores, and running partial averages.
  * **Completed Courses & GPA:** Automatically archives any course once a `final-grade` is entered (or `status: mastered` is set) and computes your cumulative GPA.
  * **Global Knowledge Gap Triage:** Aggregates all unchecked questions (`- [ ]`) across every active course into one clickable checklist with two-way sync.
  * **Stale Course Alerts:** Flags active courses untouched for more than 7 days.
* **Interactive Math Graphing:** Includes built-in `desmos-graph` sandboxes inside every chapter template for visualizing functions, parametric curves, and phase plots.

---

## Quick Start

1. **Clone or Download** this repository and open the folder as a vault in [Obsidian](https://obsidian.md/).
2. **Trust Plugins:** When prompted on first launch, click **"Trust author and enable plugins"**.
   * *Note:* The `.obsidian` folder comes pre-configured with **Dataview** (JavaScript & Inline JS enabled) and **Obsidian Desmos**.
3. **Pin the Dashboard:** Open `Study Dashboard.md` and drag its tab onto your right or left sidebar so it stays visible while you study.
4. **Create a Course:** Create a new note for your class, insert `templates/sample-subject.md` via Obsidian's Core Templates plugin, fill in the YAML properties (`subject-family`, `semester`, `difficulty`), and paste your syllabus into the TOC callout.

---

## Customizing Properties

Each course note uses standard YAML frontmatter to feed the dashboard:

```yaml
---
title: "Course Name"
created: "YYYY-MM-DD"
subject-family: physics   # e.g., math, physics, cs, experimental
semester: 1
difficulty: 4             # 1–5 scale
prerequisites: []
partials: []              # Add partial exam grades as a list (e.g., [9.5, 8.8])
final-grade:              # Entering a value here automatically archives the course
status: in-progress       # in-progress | mastered
tags:
  - study-guide
---
```