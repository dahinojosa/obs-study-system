---
tags: [dashboard]
---

## Active Courses
```dataviewjs
const isDone = p => p.status === "mastered" || (p["final-grade"] !== null && p["final-grade"] !== undefined && p["final-grade"] !== "");

const pages = dv.pages('#study-guide')
  .where(p => !isDone(p) && p.file.name !== "sample-subject" && !p.file.path.startsWith("templates/"))
  .sort(p => p.semester, 'asc');

const rows = pages.map(p => {
  const chapTasks = p.file.tasks.filter(t => t.section.subpath && t.section.subpath.includes("Syllabus") && !t.parent);
  const cDone = chapTasks.filter(t => t.completed).length;
  const cTot = chapTasks.length;
  const cPct = cTot ? Math.round((cDone / cTot) * 100) : 0;
  const bar = `<progress value="${cDone}" max="${cTot}"></progress> ${cPct}%`;

  const openGaps = p.file.tasks.filter(t => t.section.subpath && t.section.subpath.includes("Knowledge Gaps") && !t.completed).length;

  const parts = Array.isArray(p.partials) ? p.partials.filter(x => x !== null && x !== "") : [];
  const partStr = parts.length ? parts.join(", ") : "—";
  const avg = parts.length ? (parts.reduce((a, b) => a + Number(b), 0) / parts.length).toFixed(2) : null;

  return [
    p.file.link,
    p.semester || "—",
    p.difficulty ? `${p.difficulty}/5` : "—",
    bar,
    openGaps,
    partStr,
    avg ? `${avg} (Avg)` : "—"
  ];
});

dv.table(["Course", "Sem", "Diff", "Chapters", "Gaps", "Partials", "Grade"], rows);
```

---

## Completed Courses
> [!success]- View Past Semesters & GPA
> ```dataviewjs
> const isDone = p => p.status === "mastered" || (p["final-grade"] !== null && p["final-grade"] !== undefined && p["final-grade"] !== "");
> 
> const donePages = dv.pages('#study-guide')
>   .where(p => isDone(p) && p.file.name !== "sample-subject" && !p.file.path.startsWith("templates/"))
>   .sort(p => p.semester, 'asc');
> 
> const rows = donePages.map(p => [
>   p.file.link,
>   p["subject-family"] || "—",
>   p.semester || "—",
>   p.difficulty ? `${p.difficulty}/5` : "—",
>   p["final-grade"] ?? "—"
> ]);
> 
> dv.table(["Course", "Family", "Sem", "Diff", "Final Grade"], rows);
> 
> const nums = donePages
>   .map(p => parseFloat(String(p["final-grade"]).replace(",", ".")))
>   .filter(n => !isNaN(n))
>   .array();
> 
> if (nums.length) {
>   const gpa = (nums.reduce((a, b) => a + b, 0) / nums.length).toFixed(2);
>   dv.paragraph(`**Cumulative Average:** ${gpa}`);
> }
> ```

---

## Unresolved Knowledge Gaps (All Courses)
> [!question]- Click to Triage Open Questions
> ```dataview
> TASK
> FROM #study-guide
> WHERE !completed
>   AND contains(meta(section).subpath, "Knowledge Gaps")
>   AND file.name != "sample-subject"
>   AND !startswith(file.path, "templates/")
> GROUP BY file.link
> ```

---

## Needs Attention (Untouched > 7 Days)
```dataview
LIST "Last edited: " + dateformat(file.mtime, "MMM dd")
FROM #study-guide
WHERE status != "mastered"
  AND !final-grade
  AND file.name != "sample-subject"
  AND !startswith(file.path, "templates/")
  AND file.mtime < date(today) - dur(7 days)
```