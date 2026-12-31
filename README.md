# Productivity Workflow & Habit Architecture Guide

A zero-dependency, pure **HTML5** FAQ Accordion and Documentation Viewer designed to help you build sustainable daily routines, prioritize high-impact work, and run low-friction weekly reviews-using **no CSS and no JavaScript**.

---

## Project Overview

This project explores how far native, semantic HTML can go on its own. Instead of relying on JavaScript frameworks or external stylesheets, it uses built-in browser features to deliver an interactive, accessible, and fast-loading documentation experience in a single `index.html` file.

---

## Features & Native HTML Elements Used

- **Exclusive FAQ Accordions (`<details name="...">` & `<summary>`):** Collapsible sections grouped by `name` so opening one panel automatically closes its siblings.
- **Default Open States (`open`):** Key reference items load expanded on initial visit.
- **Table of Contents Navigation (`<nav>`, `<a href="#...">`):** Jump links paired with section `id` attributes and "Jump to Table of Contents" return links.
- **Interactive Checklists (`<input type="checkbox">` + `<label>`):** Clickable habit and review checklists without scripting.
- **Structured Glossaries (`<dl>`, `<dt>`, `<dd>`):** Clean definitions for core productivity terminology.
- **Accessible Matrices & Table (`<table>`, `<caption>`, `<thead>`, `<tbody>`, `<th scope="...">`):** Includes the 2 x 2 Eisenhower Matrix and a prioritization framework comparison table.
- **Keyboard Shortcuts & Templates (`<kbd>`, `<pre><code>`):** Formatted shortcut references and a copyable Markdown daily log template.
- **Callouts & Highlights (`<blockquote>`, `<mark>`):** Visual emphasis for key rules of thumb.
- **Native Progress Indicators (`<progress>` & `<meter>`):** Visual bars for weekly review completion and ideal calendar allocation ratios.
- **Machine-Readable Metadata (`<time>`):** Semantic "Last updated" timestamp in the footer.

---

## Guide Sections
1. **Core Principles & Habit Architecture** (`#principles`) - Systems vs. goals, the 4-part Habit Loop, the 2-Minute Rule, and a quick glossary.
2. **Daily Rituals & Routines** (`#daily-rituals`) - Interactive checklists for Morning Activation, Midday Reset, and Evening Shutdown.
3. **Task Prioritization Frameworks** (`#prioritization`) - The Eisenhower Matrix and a comparison of Ivy Lee, Eat the Frog, MoSCoW, and Rule of 3.
4. **Focus Environments & Digital Hygiene** (`#focus`) - Essential keyboard shortcuts, notification rules, and a copyable Daily Log template.
5. **Weekly Review & System Maintenance** (`#weekly-review`) - Three-phase review checklists (*Get Clear*, *Get Current*, *Get Creative*) alongside sample progress and allocation meters.

---

## How to Run Locally
