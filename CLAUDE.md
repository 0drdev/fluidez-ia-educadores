# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is not a software project — it's a small set of Spanish-language lesson notes for an "AI Fluency for Educators" course (Anthropic, hosted on Skilljar), meant to be pushed to GitHub as shareable documentation for other educators. There is no build, lint, or test tooling; the repository is just Markdown files.

`README.md` is the public-facing entry point (course overview, 4D quick-reference table, reading order, a "if you only take one thing" pointer for other teachers). Keep it in sync with the lesson files below — if terminology or structure changes in the lessons, update the README's summary/links to match.

## Structure and reading order

The files carry a numeric prefix (`01-`, `02-`, ...) precisely so the reading/edit order is visible straight from a file listing, no README lookup required:

1. `01-INTRODUCCION.md` — Course intro: overview of the 4D framework applied to teaching, plus an exercise for building a reusable "teaching context" document to share with an AI.
2. `02-REVISION_MARCO.md` — Review of the 4D framework itself: definitions of Delegation, Description, Discernment, and Diligence, each with their three sub-components.
3. `03-APLICANDO_IA_FLUENCY_TO_COURSE.md` — Applying the 4Ds to course/lesson design (identifying content, mapping the learning journey, writing learning objectives).
4. `04-CREACION_MATERIALES_APRENDIZAJE_IA.md` — Applying the 4Ds to creating learning materials (worksheets, exams, rubrics, labs), with a worked journalism/statistics example.

Each file ends with a "Siguiente lección" (what's next) section pointing to the next lesson, so cross-file continuity matters — changes to terminology or the exercise flow in one file usually need to be reflected in the next. If a new lesson file is ever added, give it the next number in sequence and update both this list and the README's.

## Content conventions

- **Language**: all content is in Spanish (es), informal/personal register ("vos"-friendly, first person: "lo que más rescato", "para no olvidar", "esto lo remarcan bastante"). Keep new content in Spanish unless the user asks otherwise.
- **These are personal notes taken while watching the course, not AI-generated summaries.** Avoid the tells of a generated summary: no emoji bullets (✅❌🎯✨), no rigid ❌-vs-✅ contrast blocks, no `---` horizontal-rule spam between every section, no ALL-CAPS section labels, no bold on every other phrase. Favor short prose asides, dashes for quick items, and the occasional personal aside in parentheses — the way someone actually jots down notes.
- **Core framework vocabulary** — use these exact Spanish terms consistently, they are the spine of every lesson:
  - **Delegación** (Delegation) → Problem Awareness, Platform Awareness, Task Delegation
  - **Descripción** (Description) → Product Description, Process Description, Performance Description
  - **Discernimiento** (Discernment) → Product/Process/Performance Discernment
  - **Diligencia** (Diligence) → Creation Diligence, Transparency Diligence, Deployment Diligence
- **Headings are loose, not templated.** Each lesson file uses its own natural section names (e.g. "Idea central del video", "Lo que más rescato", "Para no olvidar", "El tema de fondo") rather than a fixed heading skeleton repeated file to file — that repetition is itself a summary-generator tell. Every file does open with a title + video link, and closes with a short "Siguiente lección" pointer to what comes next; keep those two anchors, but don't force uniform headings in between.
- **Framing/tone**: the material consistently emphasizes that AI is a collaborator, not a replacement, and that the human educator remains responsible for pedagogical judgment and final outputs ("responsible human in the loop"). Preserve this framing when editing or extending content.
- Video lessons are linked near the top as `[title](youtube-url)`, right after the lesson heading.
