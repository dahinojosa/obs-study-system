---
title: "{{title}}"
created: "{{date:YYYY-MM-DD}}"
subject-family: 
semester: 
difficulty: 
prerequisites: []
partials: []
final-grade: 
status: in-progress
tags:
  - study-guide
---

> [!important]- Course Rules: Blind Recall
> For every new chapter, write as much as possible in **1. Initial Knowledge** without lookups, as if writing a textbook for someone who has never researched the subject. You may check a syllabus or table of contents as a reminder. **No AI should be used at all.**

## Syllabus & Textbook Roadmap
```dataviewjs
const tasks = dv.current().file.tasks;

const chaps = tasks.filter(x => x.section.subpath && x.section.subpath.includes("Syllabus") && !x.parent);
const cDone = chaps.filter(x => x.completed).length;
const cTot = chaps.length;
const cPct = cTot ? Math.round((cDone / cTot) * 100) : 0;

const gaps = tasks.filter(x => x.section.subpath && x.section.subpath.includes("Knowledge Gaps"));
const gDone = gaps.filter(x => x.completed).length;
const gTot = gaps.length;
const gPct = gTot ? Math.round((gDone / gTot) * 100) : 0;

dv.paragraph(`**Chapters Completed:** <progress value="${cDone}" max="${cTot}"></progress> **${cPct}%** (${cDone}/${cTot})`);
dv.paragraph(`**Knowledge Gaps Resolved:** <progress value="${gDone}" max="${gTot}"></progress> **${gPct}%** (${gDone}/${gTot})`);
```

> [!abstract]- Paste Textbook TOC / Course Outline Here
> *Drop the raw textbook table of contents here on Day 1. Top-level checkboxes (`- [ ]`) drive the Chapter progress bar above; indented sub-bullets won't skew the chapter count.*
> - [ ] **Chapter 1:** 
>   - 1.1 
>   - 1.2 
> - [ ] **Chapter 2:** 
>   - 2.1 
>   - 2.2 

---

# Chapter 1: [Topic Name]

## 1. Initial Knowledge


## 2. Knowledge Gaps & Questions
- [ ] 

## 3. Research & Core Mechanics


> [!abstract]- Formal Definitions, Axioms & Theorems
> **Definition 1.1:** 

> [!example]- Worked Derivations & Canonical Problems
> **Problem:** 

> [!tip]- Visual Sandbox (Desmos)
> ```desmos-graph
> left=-10; right=10; top=10; bottom=-10;
> ---
> y=x^2|blue
> ```

## 4. Synthesis & Self-Test
- **Key Takeaways:** 
- **Self-Test Prompts:** 
  - Q: 
    - A: