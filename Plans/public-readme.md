# Public READMEs: plan (approved 2026-12-08)

## Overview (read this part carefully)

**Goal:** make the project presentable on GitHub for a summer internship application.

**What will be produced:**
1. **`learning-engine` (made public):** a new showcase `README.md` (English) with a screenshot, a feature summary,
   an architecture diagram, the key design ideas, an honest "How it was built" section (I designed and specified it;
   AI coding agents wrote the code under my direction), status/limitations and an MIT license.
   The current 31 KB operations README moves into `docs/` (split into `setup.md`, `features.md`, `internals.md`)
   with only light edits (links, a note for cloners).
2. **`learning-vault-public` (new public repo, fresh git history):** a one-time snapshot of the vault with
   `Agent/`, `Plans/`, `Kunskap/`, `Subjects/TMA976.md`, `AGENTS.md`, `.obsidian/` config, a short `README.md`
   linking to the Engine, and a `USER.md` **template**. **Excluded:** `Material/` (copyrighted textbook, lecture
   notes, exams, photos), your real `USER.md`, `Archive/`, `Good teacher.md`, `My notes.md`, pasted images.
   No license (all rights reserved).
3. The private `learning-vault` stays private and untouched (apart from this plan file).

**You need to do:** take 4 screenshots (list in §4), check the drafts, and flip the repos to public yourself.

**Things to be aware of (honest flags):**
- `Kunskap/` item notes contain your **mastery levels** (`mastery`/`assessed` frontmatter) and difficulties. That's
  mildly personal learning data; it will be public. (Alternative: strip those fields in the copy; say so if wanted.)
- `Plans/` link to `Archive/` notes with `[[wiki-links]]`; those will be dangling in the public copy.
- The Engine isn't easily runnable by others (needs pi + an Anthropic subscription, Supabase, Windows paths like
  `E:\Learning`). The README says so plainly instead of pretending it's a turnkey app.
- The Engine repo tracks `sympy/__pycache__/checker.cpython-314.pyc` (build artefact). Proposed: untrack it and add
  `__pycache__/` to `.gitignore` (§3.4). Say if you'd rather leave it.
- `server/src/teaching/drill.ts` has an **uncommitted change** in the Engine; it will not be touched or committed.
- Secret scan done: no keys/tokens found in the Engine's git history or in the copied vault folders; `.env` was
  never committed.

**Decisions made with you:** both repos public; showcase README in the Engine, short one in the vault; ops docs to
`docs/`; screenshots yes; English (with a note that UI/content is Swedish by design); explicit authorship framing;
cleaned vault copy as a one-time manual snapshot named `learning-vault-public`; USER.md template; MIT for the Engine,
no license for the vault; author line "Leo Bergenholtz" only (no program/contact).

**Decided at approval:** the executing agent **pushes** the Engine commit and creates the vault copy on GitHub as a
**private** repo (`gh repo create LuxLightLord/learning-vault-public --private --source . --push`). You make both
repos public yourself after review.

---

## 1. Facts used in the READMEs (verified 2026-12-08)

- Engine: ~18.5k lines TypeScript/TSX (`server/src`, `web/src`) + ~600 lines Python (SymPy checker + tests),
  15 SQL migrations, 115 tracked files, first commit 2026-11-03.
- Design log: decisions D1–D64 in `Plans/learning-system.md`, plus per-step implementation plans.
- Knowledge graph for TMA976: 176 notes in 19 topics; 137 course items + 20 prerequisites; ~60 past exams/solutions
  tagged per problem part.
- Stack: Node 24, TypeScript, Express + ws, pi SDK (`@earendil-works/pi-coding-agent`), React 19 + Vite,
  @xyflow/react + dagre, KaTeX, Supabase (Postgres), Python/SymPy, mupdf, sharp, ts-fsrs, Deepgram (STT),
  LanguageTool (local).

## 2. Engine `README.md` (full draft)

The executing agent writes this verbatim (fixing only facts that turn out wrong; report any such fix).

````markdown
# Learning Engine

An AI tutoring system that turns a university course into a knowledge graph, then calibrates, teaches, drills and
grades me through it, all the way to the exam. I built it for my own studies at Chalmers University of Technology
and use it daily for TMA976 (Mathematical Analysis, continuation).

![Course graph and Teacher chat](docs/images/course-graph.png)

> The UI and all learning content are in **Swedish** by design (lectures at Chalmers are in Swedish).
> Code, docs and agent instructions are in English.

## What it does

| Step | Role (AI agent) | What happens |
|---|---|---|
| Extract | **Extractor** | Reads the course's Canvas page, the official syllabus, PDFs (lecture notes, book chapters, ~60 past exams with solutions) and photos of lecture notes. Builds a knowledge graph of topics → items (definitions, theorems, methods) with item-level prerequisites, tags every past exam part with the items it tests, and ranks the most examined items (frequency × points). |
| Calibrate | **Quizzer** | Adaptive multiple-choice quiz, top-down from a topic into its prerequisites, to find my knowledge frontier. Records mastery per item on three levels (knows / understands / applies), tested or inferred. |
| Teach | **Teacher** | One topic at a time along a lesson plan I approve, grounded in the course's own notes and notation: explanation first, then MCQs and stepwise exercise cards. Answers are checked symbolically with **SymPy** (expressions, ODE solutions, limits, sets, intervals); only undecidable answers fall back to AI judgement. |
| Drill | **Driller** | Freshly generated exercises at a chosen difficulty (easy → exam level) for the items I pick. |
| Grade | **Grader** | Grades **handwritten solutions from photos** (uploaded from the phone via a QR code) like a strict examiner, with points per part. Runs timed **mock exams** on past exams that were reserved and hidden from all teaching agents. |
| Memorize | **CardMaker** | Flashcards generated from the knowledge graph (definitions, theorems, step-by-step proof ladders, formulas), scheduled with FSRS (parameters fitted on my review log) or SM-2. |

Also: a course graph view (topics laid out by dependency, with mastery, exam weight and open difficulties per node),
Swedish speech-to-text for thinking aloud while solving ("Thoughtbox", sent to the agent with the answer), local
spell-checking, a break reminder, and state shared between my desktop and laptop.

| | |
|---|---|
| ![Exercise card](docs/images/exercise-card.png) | ![Grader result](docs/images/grader-result.png) |
| ![Memorera](docs/images/memorera.png) | |

## Architecture

```mermaid
flowchart LR
  Browser["React web app<br/>(graph, chat, cards)"] <-- WebSocket --> Server
  Phone["Phone<br/>(QR photo upload)"] --> Server
  subgraph Server["Node/TypeScript server"]
    Sessions["pi SDK agent sessions<br/>(one per role)"] --> Tools["Custom tools"]
    Jobs["Background job queue<br/>(headless sessions)"] --> Tools
  end
  Tools --> Supabase[("Supabase / Postgres<br/>structure + learning data")]
  Tools --> Vault["Obsidian vault (git)<br/>prompts + knowledge notes"]
  Tools --> SymPy["Python SymPy<br/>answer checker"]
  Tools --> Canvas["Canvas LMS API"]
  Sessions --> Claude["Claude (Anthropic)"]
```

Key design ideas:

- **Agents are defined in Markdown, not code.** Each role is a note in the Obsidian vault
  ([learning-vault-public](https://github.com/LuxLightLord/learning-vault-public)): frontmatter sets model, thinking
  level and allowed tools; the body has a `# Notes` part (rationale, never sent to the model) and a `# Prompt` part.
  I can tune a prompt in Obsidian and the next chat uses it.
- **Agents change state only through tools.** Every answer, attempt and mastery change goes through a typed tool
  and is logged in Postgres; the agent never writes the database or the notes directly.
- **Split storage.** Supabase holds the structure and raw learning data (single source of truth for both machines);
  the vault holds human-readable notes, generated one-way from the database, with sections that stay mine.
- **Deterministic before AI.** SymPy checks answers when it can; AI judges only what it can't. Grading is a
  separate role from teaching to avoid self-grading bias, and some past exams are reserved, unseen, for a final
  unbiased check.
- **Long imports run as a queue** of fresh headless sessions (one per document, then a graph-merge pass) so no
  context is flooded; the queue pauses itself on rate limits.

## How it was built

I designed the system and wrote the specifications; the code was written by AI coding agents (Claude, running in
the [pi](https://github.com/earendil-works/pi) coding agent) under my direction. The workflow:

1. **Design**: every design question is decided by me and logged (64 decisions so far, with rationale, in
   [`Plans/learning-system.md`](https://github.com/LuxLightLord/learning-vault-public/blob/main/Plans/learning-system.md)).
2. **Plan**: an implementation plan per step, reviewed and approved by me before any code is written
   ([`Plans/`](https://github.com/LuxLightLord/learning-vault-public/tree/main/Plans)).
3. **Execute**: an agent with fresh context implements the approved plan mechanically; ambiguities go back to me
   as questions rather than guesses ([`AGENTS.md`](https://github.com/LuxLightLord/learning-vault-public/blob/main/AGENTS.md)).
4. **Verify**: I use it for real studying, and feedback becomes the next plan.

Built from 2026-11-03 onward: ~18.5k lines of TypeScript/TSX, ~600 lines of Python, 15 SQL migrations.
It replaces an earlier single-course Streamlit app of mine for linear algebra.

## Tech stack

Node 24 · TypeScript · Express + ws · pi SDK · React 19 + Vite · React Flow + dagre · KaTeX · Supabase (Postgres) ·
Python + SymPy · mupdf · sharp · ts-fsrs · Deepgram (speech-to-text) · LanguageTool (local).

## Repository layout

```
server/      Node/TypeScript server: agent sessions, tools, job queue, Canvas client, PDF processing, scheduler
web/         React UI: course graph, chat with Markdown + math, MCQ/exercise/exam/flashcard cards
sympy/       Python answer checker (JSON lines over stdin/stdout) + tests
supabase/    SQL migrations
docs/        setup, feature reference and internals
```

## Running it

This is a personal tool, not a packaged product: it needs [pi](https://github.com/earendil-works/pi) logged in to
an Anthropic account, a Supabase project, Python with SymPy and a clone of the vault, and it currently assumes my
Windows paths. See [docs/setup.md](docs/setup.md). Feature reference: [docs/features.md](docs/features.md);
internals (layout, agent definitions): [docs/internals.md](docs/internals.md).

## Status

In daily use by one user (me) for one course so far. Planned: a **Planner** role for self-study outside a course.
Tests cover the SymPy checker and the flashcard scheduler; the rest is verified by use.

## License

MIT © 2026 Leo Bergenholtz. See [LICENSE](LICENSE).
````

Notes for the executor:
- Check that the pi link is correct (from pi's own README / package.json `repository`); if no public URL exists, link
  the npm package page instead and report it.
- If the user provides fewer than 4 screenshots, drop the missing image cells (don't leave broken images).

## 3. Engine `docs/` split

Move the existing README sections **verbatim** (apart from the edits listed) into:

| File | Sections from the current README |
|---|---|
| `docs/setup.md` | intro paragraph, "Setup on a new machine", "Supabase", "What happens on start" |
| `docs/features.md` | "Extractor and the jobs panel", "Quizzer", "Course graph", "Teacher", "Röst", "Svensk stavningskontroll", "Drill", "Grader", "Memorera", "Pauspåminnelse", "Sparade chattar", "Graph review and reserved exams" |
| `docs/internals.md` | "Layout", "Agent definitions (in the vault)" |

Edits:
1. Each file gets an H1 (`# Setup`, `# Feature reference`, `# Internals`) and the old H2s stay H2.
2. `docs/setup.md`, step 2: add a note: "Others: clone
   [learning-vault-public](https://github.com/LuxLightLord/learning-vault-public) as the vault and fill in `USER.md`."
3. Mentions like ``Plans/x.md` in the vault`` stay as text (no link rewriting).
4. `sympy/README.md` stays where it is.
5. `.gitignore`: add `__pycache__/`; `git rm --cached sympy/__pycache__/checker.cpython-314.pyc`.
6. Add `LICENSE` (standard MIT text, "Copyright (c) 2026 Leo Bergenholtz").
7. Create `docs/images/` (screenshots added by the user, §4).

Commit: one commit "Showcase README, docs split, MIT license" containing only README.md, docs/, LICENSE,
.gitignore and the untracked pyc. **Do not** stage `server/src/teaching/drill.ts`.

## 4. Screenshots (user takes them)

Save as PNG in `E:\Learning\Engine\docs\images\`, roughly 1600 px wide, browser zoom so text is readable:

| File | What to show |
|---|---|
| `course-graph.png` | Main view: the TMA976 course graph (some nodes green/blue) with a node side panel open, and the chat on the right in a Teacher session. |
| `exercise-card.png` | An answered exercise card with the math preview and the SymPy result. |
| `grader-result.png` | A Grader result card (points per part + feedback). |
| `memorera.png` | Memorera with a card and the forecast/overview. |

## 5. `learning-vault-public` (one-time snapshot)

1. Create `E:\Learning\learning-vault-public\`, `git init -b main`.
2. Copy from `E:\Learning\Pi_AI`: `Agent/`, `Plans/` (including this file), `Kunskap/`, `Subjects/TMA976.md`,
   `AGENTS.md`, and `.obsidian/app.json, appearance.json, core-plugins.json, core-plugins-migration.json, graph.json`.
   Copy `.gitignore` too.
3. Nothing else (check with `git status` that no `Material/`, `USER.md`, `Archive/`, images or scratch notes exist).
4. Write `USER.md` (template):

   ```markdown
   ##### Longterm memory:
   - (Example) Background knowledge: has completed Linear Algebra and Analysis in one variable.
   - (Example) Wants all learning content and teaching in Swedish.

   ##### Shortterm memory:
   - (Example, remove after 2027-01-15) Exam in TMA976 on 2027-01-15.

   ##### Traits:
   - (Example) Interested in math and computers.
   ```

5. Write `README.md`:

   ````markdown
   # Learning Vault (public snapshot)

   The Obsidian vault behind [Learning Engine](https://github.com/LuxLightLord/learning-engine), my AI tutoring
   system. The Engine is the code; this vault is its human-readable "brain": the agent prompts, the design
   decisions and plans, and the knowledge graph the agents built for a real course.

   > Content is in **Swedish** by design (the course is taught in Swedish); plans and agent instructions are in English.
   > This is a snapshot of my private vault. Course material (books, lecture notes, past exams) and personal notes
   > are left out for copyright and privacy reasons, so some links point to files that aren't here.

   ## What's inside

   | Folder | Contents |
   |---|---|
   | [`Agent/`](Agent) | One note per AI role (Extractor, Quizzer, Teacher, Driller, Grader, CardMaker). Frontmatter = model, thinking level, tools; `# Notes` = rationale (never sent to the model); `# Prompt` = the instructions. Notes starting with `_` are shared rules and one-shot examples. |
   | [`Plans/`](Plans) | The design log ([`learning-system.md`](Plans/learning-system.md), decisions D1–D64 with rationale) and the implementation plan for each step. |
   | [`Kunskap/`](Kunskap) | The knowledge graph for TMA976 (Mathematical Analysis, continuation): 19 topics, ~160 items (definitions, theorems, methods) with prerequisites, sources and my mastery per item. Generated by the Engine; open the vault in Obsidian and use the graph view. |
   | [`Subjects/`](Subjects) | The course overview: exam format, required proofs, weekly plan and the most examined items across ~60 past exams. |
   | [`AGENTS.md`](AGENTS.md) | The rules my coding agents follow: investigate, ask instead of guessing, plan, get approval, then execute. |
   | `USER.md` | A template; the Engine adds it to every agent's context (my real one isn't published). |

   ## How it fits together

   The Engine reads `Agent/*.md` to build each agent, writes the knowledge notes one-way from its database, and
   syncs the vault between my machines with git. See the [Engine README](https://github.com/LuxLightLord/learning-engine)
   for the architecture and how it was built.

   © 2026 Leo Bergenholtz. All rights reserved.
   ````

6. `git add -A && git commit -m "Public snapshot of learning-vault"`.
7. `gh repo create LuxLightLord/learning-vault-public --private --source . --push`. Do not change visibility.
8. Engine: `git push` (the Engine commit from §3). Do not change the Engine repo's visibility.

## 6. Final check (executor)

- Render-check both READMEs (e.g. view on GitHub after the user pushes, or a Markdown preview): the mermaid diagram,
  tables and image paths.
- `git status` in both repos; `git -C E:/Learning/Engine diff --stat HEAD~1` shows only the intended files.
- Report: what was done, any fact corrected, and the remaining user steps (screenshots, push, visibility).
