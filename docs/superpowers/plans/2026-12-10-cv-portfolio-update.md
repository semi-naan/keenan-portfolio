# CV Portfolio Update Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** Sync the portfolio content to `Semine_CV.pdf`, surface the CertiCode internship, and add a dedicated CV tab containing the CV in-page plus the PDF itself.

**Amendment (2026-12-10, user direction):** The CV tab shows the PDF directly only — the structured HTML duplication of CV content was removed as redundant. Task 1's "structured HTML" step is superseded by the embedded-PDF-only panel (download/open actions retained).

**Architecture:** Keep the existing single-page panel system (`index.html` + `styles.css` + `script.js`) and its blueprint design. Panel 04 becomes Experience & Education; a new panel `cv` (05) renders the CV as structured HTML and embeds/downloads `Semine_CV.pdf` copied into the repo root; Contact renumbers to 06.

**Tech Stack:** HTML, CSS, vanilla JavaScript (no dependencies, no build step).

**Spec:** User request in session (2026-12-10) + `C:\Users\Keenan\Documents\SchoolFolder\Semine_CV.pdf`.

## Global Constraints

- CV is the source of truth for name, role, experience, projects, skills, and education.
- Preserve existing design tokens, panel markup patterns (`bp-frame`, `edu-item`, `chips`, `project-card`), and accessibility wiring (tabs, `aria-controls`, command palette).
- Projects after sync: 4 total — mobile (2), web (1), desktop (1).
- HTML CV omits sensitive personal details (street address, date of birth, religion, civil status); the copied PDF is included verbatim at the user's explicit request.
- No new dependencies.

## Review Focus

- Hash deep-links (`#about` … `#contact`, new `#cv`) and arrow-key tab cycling still resolve to matching panels.
- Command palette counts/labels match the panels and project filters they trigger.
- Filter tab counts match actual `data-category` card counts.
- PDF embed degrades gracefully: download/open links work even where in-browser PDF rendering is unavailable.
- No stale pre-CV content remains (front-end-only framing, Spring Boot/PostgreSQL, Virtual Assistant Portfolio card, "5 Projects").

---

### Task 1: HTML content sync and CV panel

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: existing classes `bp-frame`, `edu-item`, `project-card`, `chips`, `panel-cta-row`.
- Produces: panel ids `about|projects|skills|education|cv|contact`; rail triggers `data-panel-trigger` matching each id; asset reference `Semine_CV.pdf`.

- [x] Update head meta/title and sidebar name to Keenan Maze Eubank Semine; role Full-Stack Developer.
- [x] Rewrite About copy/facts from CV (CertiCode intern, BSCS at University of Cebu); CTA count to 4 projects.
- [x] Replace project cards with the CV's four projects (roles/dates/descriptions), remove Virtual Assistant Portfolio card, fix filter counts (all 4 / mobile 2 / web 1 / desktop 1).
- [x] Replace Skills blocks with CV groups: Languages, Frameworks, Databases, Tools, Interests. Remove soft-skills block.
- [x] Panel 04: add CertiCode experience entry, then full education timeline (tertiary, SHS, JHS, primary).
- [x] Add panel 05 `cv`: contact summary, experience, projects, skills, education as structured HTML, download/open PDF actions, and `<iframe>` embed of `Semine_CV.pdf`.
- [x] Renumber Contact to 06 everywhere it appears (rail, panel header); add CV command-palette item and renumber palette ids.

### Task 2: CSS for new subsections and CV panel

**Files:**
- Modify: `styles.css`

**Interfaces:**
- Consumes: `.skill-block h3` heading pattern, `.edu-item` layout.
- Produces: `.subhead`, `.cv-section`, `.cv-points`, `.cv-pdf` classes used by Task 1 markup.

- [x] Add subsection heading style matching existing mono/accent headings.
- [x] Add CV section spacing, entry-list bullets, and responsive PDF frame (`width:100%`, viewport-relative height).

### Task 3: Panel maps in JavaScript

**Files:**
- Modify: `script.js`

**Interfaces:**
- Consumes: `data-panel` / `data-panel-trigger` values from Task 1.
- Produces: `PANEL_COORDS`/`PANEL_TITLES` with `cv: "05_cv"`, `contact: "06_contact"`, `education: "04_experience"`.

- [x] Add `cv` entries and renumber `contact` coord; rename education title to "Experience & Education".

### Task 4: PDF asset and README

**Files:**
- Create: `Semine_CV.pdf` (copy from `C:\Users\Keenan\Documents\SchoolFolder\Semine_CV.pdf`)
- Modify: `README.md`

**Interfaces:**
- Consumes: Task 1 references to `Semine_CV.pdf`.
- Produces: PDF present at repo root; README sections list includes Experience & Education and CV.

- [x] Copy the PDF into the repo root.
- [x] Update README description and sections list.

### Task 5: Verification

**Files:**
- Test: inline Python/Node checks (no test suite exists in this repo)

**Interfaces:**
- Consumes: Tasks 1–4 outputs.
- Produces: evidence that tab/filter/palette wiring is consistent and stale content is gone.

- [x] Run a Python check: 6 rail buttons ↔ 6 panels with matching ids; filter counts == card counts; CV panel, CertiCode, and CV skills present; stale strings absent; `Semine_CV.pdf` starts with `%PDF`.
- [x] Run `node --check script.js` (or equivalent syntax check if node is unavailable).
- [x] Serve locally / open `index.html` smoke check and confirm no broken references.
