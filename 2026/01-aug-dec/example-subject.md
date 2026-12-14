---
title: "Classical Mechanics"
created: "2026-08-18"
subject-family: physics
semester: 3
difficulty: 4
prerequisites:
  - "[[calculo-diferencial]]"
  - "[[estatica-y-dinamica]]"
partials:
  - 9.5
  - 9.0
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
> - [x] **Chapter 1: Calculus of Variations & The Principle of Least Action**
>   - 1.1 Functionals and the Euler-Lagrange Equation
>   - 1.2 The Brachistochrone Problem
>   - 1.3 Hamilton's Principle
> - [ ] **Chapter 2: Lagrangian Mechanics & Symmetries**
>   - 2.1 Generalized Coordinates and Constraints
>   - 2.2 Cyclic Coordinates and Noether's Theorem

---

# Chapter 1: Calculus of Variations & The Principle of Least Action

## 1. Initial Knowledge
In standard calculus, a function $f(x)$ takes a number $x$ and outputs a number. In the calculus of variations, we deal with **functionals**, written $J[y]$, which take an entire function $y(x)$ and output a single scalar number—usually via a definite integral:

$$J[y] = \int_{x_1}^{x_2} F(x, y, y') \, dx$$

To find the specific path $y(x)$ that extremizes $J[y]$ between two fixed endpoints $y(x_1) = y_1$ and $y(x_2) = y_2$, we perturb the true path by adding a small arbitrary variation $\epsilon \eta(x)$ where $\eta(x_1) = \eta(x_2) = 0$. Setting $\left.\frac{dJ}{d\epsilon}\right|_{\epsilon=0} = 0$ and integrating the $\frac{\partial F}{\partial y'} \eta'(x)$ term by parts yields the **Euler-Lagrange equation**:

$$\frac{\partial F}{\partial y} - \frac{d}{dx}\left(\frac{\partial F}{\partial y'}\right) = 0$$

When applied to physics, we define the Lagrangian $\mathcal{L} = T - V$ (kinetic minus potential energy) and integrate over time to get the **Action**, $S = \int_{t_1}^{t_2} \mathcal{L}(q, \dot{q}, t) \, dt$. Nature chooses the trajectory that makes $\delta S = 0$.

## 2. Knowledge Gaps & Questions
- [x] How do you shortcut the Euler-Lagrange equation when $F$ does not explicitly depend on $x$?
- [x] Why does the Brachistochrone curve turn out to be a cycloid rather than a parabola?
- [ ] How do Lagrange multipliers enter the action functional when constraints are non-holonomic?

## 3. Research & Core Mechanics

### Conceptual Foundations
* **Beltrami Identity:** When $\frac{\partial F}{\partial x} = 0$, the Euler-Lagrange equation simplifies directly to a first integral, eliminating the second derivative entirely.
* **Hamilton's Principle:** Unlike Newtonian mechanics (which uses local vector forces $\mathbf{F} = m\mathbf{a}$), Lagrangian mechanics uses scalar energy functions invariant under arbitrary coordinate transformations.

> [!abstract]- Formal Definitions, Axioms & Theorems
> **Theorem 1.1 (Beltrami Identity):** If $F(y, y')$ has no explicit dependence on the independent variable $x$, then any extremal satisfies:
> $$F - y'\frac{\partial F}{\partial y'} = C$$
> where $C$ is a constant determined by boundary conditions.

> [!example]- Worked Derivations & Canonical Problems
> **Problem:** Find the curve of fastest descent (Brachistochrone) between $(0,0)$ and $(x_2, y_2)$ under uniform gravity $g$ (taking $+y$ downward).
> **Setup & Assumptions:** Frictionless bead starting from rest, $v = \sqrt{2gy}$. Time functional:
> $$T[y] = \int_0^{x_2} \frac{\sqrt{1 + (y')^2}}{\sqrt{2gy}} \, dx$$
> **Step-by-step:**
> 1. Since the integrand $F(y, y')$ is independent of $x$, apply the Beltrami Identity:
>    $$\frac{\sqrt{1 + (y')^2}}{\sqrt{y}} - y' \frac{y'}{\sqrt{y}\sqrt{1 + (y')^2}} = C \implies \frac{1}{\sqrt{y(1 + (y')^2)}} = C$$
> 2. Let $2R = 1/C^2$ and solve for $y'$:
>    $$y\left(1 + (y')^2\right) = 2R \implies \frac{dy}{dx} = \sqrt{\frac{2R - y}{y}}$$
> 3. Substitute $y = R(1 - \cos\theta)$ to separate variables and integrate:
>    $$x(\theta) = R(\theta - \sin\theta), \quad y(\theta) = R(1 - \cos\theta)$$

> [!tip]- Visual Sandbox (Desmos)
> ```desmos-graph
> left=-1; right=14; top=1; bottom=-6;
> ---
> R=2
> (R*(t - sin(t)), -R*(1 - cos(t)))|blue
> ```

## 4. Synthesis & Self-Test
- **Key Takeaways:** Use Euler-Lagrange directly when $x$ (or $t$) appears explicitly in the integrand; immediately drop to the Beltrami Identity whenever the integrand is cyclic in the independent variable (which also corresponds to conservation of energy when $\mathcal{L}$ has no explicit $t$).
- **Self-Test Prompts:**
  - Q: What boundary condition must the variation $\eta(x)$ satisfy when deriving the standard Euler-Lagrange equation?
    - A: $\eta(x_1) = \eta(x_2) = 0$ so the boundary term $\left[\frac{\partial F}{\partial y'}\eta(x)\right]_{x_1}^{x_2}$ vanishes during integration by parts.

---

# Chapter 2: Lagrangian Mechanics & Symmetries

## 1. Initial Knowledge
When a system has $N$ particles and $k$ holonomic constraint equations of the form $f_i(\mathbf{r}_1, \dots, \mathbf{r}_N, t) = 0$, the system only has $s = 3N - k$ true degrees of freedom. Choosing $s$ independent **generalized coordinates** $q_1, \dots, q_s$ automatically satisfies the constraints without needing to solve for unknown constraint forces.

## 2. Knowledge Gaps & Questions
- [ ] Derive the generalized momentum conjugate to $q_j$ and prove conservation when $\frac{\partial \mathcal{L}}{\partial q_j} = 0$.