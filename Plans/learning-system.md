# Learning System — Design Plan (D1–D8 + Step 0, D9–D23 + Step 1, D24–D35 + Step 2, D37–D51 + Step 4, D54–D57 + Step 5 and D58–D62 + Step 6 approved and implemented; D36 Planner moved to the end)

Implementation plans: step 0 [[foundation-implementation]] (done) · step 1 [[extractor-implementation]] (done, 2026-11-04) · step 2 [[quizzer-implementation]] (done, 2026-11-09) · step 4 [[teacher-implementation]] (implemented 2026-11-09; verification pending)

Subject-agnostic AI learning system: takes material (Canvas, photos of lecture notes, PDFs),
extracts what to learn, finds the user's knowledge frontier, plans a path to the goal,
teaches, and drills (exercises + flashcards). Successor to `E:\AI-Projects\Lin_Alg`
(Streamlit app), rebuilt from scratch.

## Decisions so far

| #   | Decision                                                                                                                                                                                                                                                                                                                                                                                                                             | Rationale                                                                                                                           |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Build a new, subject-agnostic system from scratch (not refactor Lin_Alg app).                                                                                                                                                                                                                                                                                                                                                        | User's choice; take more advantage of AI.                                                                                           |
| D2  | **pi is the brain**, embedded in a **web app** (via pi SDK, see D6) that runs **locally** while the computer is on.                                                                                                                                                                                                                                                                                                                  | Most study happens at the computer; uses Anthropic subscription via pi; web gives math rendering + uploads.                         |
| D3  | Must work from **both desktop and laptop** with the same context.                                                                                                                                                                                                                                                                                                                                                                    | User requirement.                                                                                                                   |
| D4  | Learning state lives in a **cloud database (Supabase or similar)**; single source of truth.                                                                                                                                                                                                                                                                                                                                          | Sync between machines; enables phone practice later.                                                                                |
| D5  | pi chat sessions are **not** synced; anything needed to "continue where I left off" is written to the learning state.                                                                                                                                                                                                                                                                                                                | Simpler; summaries give cleaner context than long transcripts; archiving can be added later. Confirmed by user.                     |
| D6  | Stack: **Node/TypeScript backend + pi SDK** (in-process), **JS frontend with KaTeX**, small **Python/SymPy helper** for math answer checking.                                                                                                                                                                                                                                                                                        | Tightest pi integration, custom tools in one language; SymPy for symbolic equivalence. User doesn't mind language (AI writes code). |
| D7  | Agent roles: **Quizzer** (adaptive MCQ to find knowledge borders), **Planner** (understands the goal; high-level path from current knowledge to goal), **Teacher** (explains/teaches incl. the "why" AND generates questions/exercises), **Extractor** (gathers material, distills to usable data without flooding others' context), **Grader** (checks full work/reasoning, not just final answer; feeds insights back to Teacher). | User's design. Grader separate from Teacher avoids self-grading bias.                                                               |
| D8  | **Obsidian vault (`E:\Learning\Pi_AI`) = the human-readable "pi brain"**: agent prompts/instructions, skills, plans, USER.md, AND a **knowledge graph** of what the user has learnt and struggles with (concept-level notes, linked). **Supabase = raw learning data** (problems, answers, attempts, flashcards, schedules, detailed results). **Code lives outside the vault** (not meant to be read as Markdown).                  | User's vision: read/edit what matters in Obsidian; no raw problem/answer data in the vault.                                         |

### Decisions for Step 1 (Extractor)

| #   | Decision | Rationale |
| --- | -------- | --------- |
| D9  | **Global concept pool**; a subject (= course) references the concepts it requires. | Courses build on each other (TMA970 → TMA976 → Flervariabel); mastery carries over. |
| D10 | **Two levels: topics → items**, strict tree (each item has exactly one parent topic; topics are global). Item kinds: `definition`, `theorem`, `method`. **Prerequisites are item → item**; topic links are **derived** from cross-topic item prerequisites. | User wants a tree where items build on each other, tied to a topic, with links between topics. Derived links = one source of truth. |
| D11 | **Split storage**: Supabase holds structure (ids, prerequisites, subject links, sources, problems); the vault holds prose. One note per topic and per item: `Kunskap/<Topic>/<Topic>.md`, `Kunskap/<Topic>/<Item>.md`. Frontmatter (English keys) + `Källor` are generated one-way by the Engine; `Sammanfattning` (2–5 sentences) is written once by the Extractor, then owned by the user; `Lärt mig` / `Svårigheter` are reserved for later roles. | Readable, linkable graph in Obsidian; structure stays queryable and consistent. |
| D12 | **Language: Swedish everywhere** (content, teaching). English sources are translated; exam problems keep the **original text alongside** the translation. | Match the lectures at Chalmers (also saved in USER.md). |
| D13 | **Goal evidence in scope**: course info (exam dates, format, grade limits, aids, required proofs), learning objectives from the official kursplan (web fetch on chalmers.se), weekly reference (week → items + recommended exercises as plain text; used as a reference/check, not as the exercise progression), past exams + solutions, lecture notes / book PDFs, photos of lecture notes. Stored in Supabase; generated overview note `Subjects/<CODE>.md` with a user section that's never touched. | AI makes better exercise progressions; the official lists show what to learn per week. |
| D14 | **Past exams: every problem part stored** (shared stem linked), with points, answer/solution and tagged items; a frequency × points view ranks the most examined items. | Strongest goal evidence; the frequency × points prioritisation already proved useful in the old Lin_Alg app. |
| D15 | **Outside prerequisites**: the Extractor creates the direct prerequisites below the course (one level, from its own knowledge), marked `prerequisite` instead of `content`. | The Quizzer needs the layer just below the course to find the frontier. |
| D16 | **Pipeline = hybrid**: chat with the Extractor to survey/plan; one **headless session per document** (or page range) in a background queue; a final **graph pass** merges duplicates, fills cross-document prerequisites and writes the report. Jobs get the current topic/item list for reuse. | Avoids context flooding; user keeps control of what gets imported. |
| D17 | **PDFs: text + page images** (images always for exams, as needed for notes/books). | Text extraction mangles math; exam problems are stored verbatim. |
| D18 | **Originals in the vault**: `Material/<CODE>/` holds extracted Canvas PDFs (incl. large books) and user uploads (photos downscaled). Photos of work for grading are never stored. | Reuses the vault sync; sources visible in Obsidian. Revisit if repo size becomes a problem. |
| D19 | **Jobs: Opus, one at a time.** The queue is paused on Engine start and started by the user (e.g. overnight). On a usage limit it **pauses; resume manually**. Notifications **in-app only** (jobs panel + toasts). | Quality first; the user controls usage. |
| D20 | **New material only on request** ("check for new material") or by uploading notes; Canvas files already imported are skipped unless changed. | Manual control. |
| D21 | **No approval gate**: results are written directly; the report flags uncertain items/translations; prose is fixed in Obsidian, structure via the Extractor chat. | Too much data to approve item by item. |
| D22 | **Extractor role notes**: `Agent/Extractor.md` (chat), `Agent/ExtractorDocument.md` (document job), `Agent/ExtractorGraph.md` (graph pass); shared rules in `Agent/_Extraction.md`, included via a new frontmatter key `include:`. | Per-mode tools/settings, one place for shared rules (no drift). |
| D23 | **`fetch_webpage` is open**: any https URL, GET only, available to any role via frontmatter. | Useful for any role to fact-check or look things up; small exfiltration risk accepted. |

### Decisions for Step 2 (Quizzer)

**Study loop vision (D24):** once the graph covers a course, the system moves the user through it topic by topic: the Planner picks the next topic, the Quizzer calibrates it, the Teacher teaches it, and this repeats until the exam. Step 2 only builds the calibration, started by the user; the loop comes in steps 3–4. *(Superseded in step 4 by D37: the user picks the next node in the course graph.)*

| # | Decision |
|---|---|
| D24 | **Study loop vision**: topic by topic, Planner picks → Quizzer calibrates → Teacher teaches, until mastered/exam-ready. *("Planner picks" superseded by D37: the user picks.)* |
| D25 | Quizzer = pre-teaching calibration of one **topic** (the subject's content items + prerequisites as deep as needed). Step 2: started by the user. |
| D26 | Mastery = per item × level (känner till / förstår / kan tillämpa), each reached / not reached / untested, with basis tested/inferred. Global per item (D9). Proofs → flashcards (step 6). |
| D27 | Top-down search. Transitive inference to untested prerequisites, marked inferred; tested always overrides inferred. |
| D28 | The AI decides the number of questions and when to re-test, with quality first. |
| D29 | The Quizzer sets levels via a tool, with a note. The Engine logs every attempt. |
| D30 | Questions are generated fresh, grounded in the item note, its sources and tagged exam parts. All are stored. |
| D31 | MCQ card: 3–5 options, Vet inte, a confidence slider 0–100 with no default, Svara, Fel i frågan (+ comment). Item/level hidden until answered. Feedback = right/wrong + key, explanation on "Varför?". Input locked. *(Fel i frågan removed by D50.)* |
| D32 | Vault: `mastery`/`assessed` frontmatter. `Svårigheter` = a generated block from `item_difficulties` (add/edit/resolve/delete via agent tools; resolved ones struck through). |
| D33 | A run is stored with a summary (the handoff to the Teacher). Levels are saved per item; an unfinished run is resumable. |
| D34 | Quizzer model: Opus 5.5, thinking medium. |
| D35 | Voice answers: done as the Thoughtbox, see [[voice-mode]]. |

### Decision on Step 3 (Planner), 2026-11-09

| # | Decision | Rationale |
|---|---|---|
| D36 | **The Planner moves to the end of the build order** (after step 7). It's meant for self-study outside school, where there's no course structure and it would build the graph/plan for the Quizzer and Teacher to follow. **Who picks the next topic in the study loop (D24) is decided in step 4 (Teacher).** | For a course, the graph (prerequisites) and the weekly plan already give the path and the pace. Lost for now: ranking by exam weight vs mastery, and revision planning before the exam; revisit with the Teacher's exam drilling or step 7. |

### Decisions for Step 4 (course graph + Teacher), 2026-11-09

| # | Decision |
|---|---|
| D37 | Study loop: the user picks the next node in the course graph (replaces "Planner picks" in D24). |
| D38 | Course graph view in the web app (split screen with the chat): nodes = course topics + a start layer of the course's outside-prerequisite topics; dependency-DAG layout; edges derived from item prerequisites; node shows status, mastery bar, week(s), exam weight and open difficulties. |
| D39 | Nodes aren't locked; available ones (all prerequisite topics done) are highlighted. Cycles are drawn with one dashed edge that doesn't count for availability. |
| D40 | Node side panel: items, summaries, Starta (calibrate if no finished calibration, else teach), Kalibrera om, Undervisa, Markera ej klar, Öppna i Obsidian. The calibration summary box gets "Fortsätt med Teachern". |
| D41 | A node is done when the Teacher marks it after a final mixed check; the user can undo. |
| D42 | Teacher: one topic per run, mixed adaptive style, a lesson plan approved by the user, reads the items' sources and follows the course notation. |
| D43 | Checks: MCQ cards + exercise cards (calculator-style input with preview, Ledtråd, Vet inte, confidence). SymPy checks expression, ODE, tuple/set, limit, interval; otherwise the Teacher judges. |
| D44 | Exercises: generated (modelled on exam parts) + real exam parts; all stored for reuse. |
| D45 | The Extractor's graph pass reserves exams for final validation: **about a third of the subject's exams, at most 3** (2 → 0, 3–5 → 1, 6–8 → 2, 9+ → 3; amended during implementation from "2–3"); reserved exams are hidden from the Quizzer and Teacher; the user can change this through the Extractor chat (`list_exams`, `set_exam_reserved`). |
| D46 | The Teacher sets mastery and difficulties like the Quizzer. `Lärt mig` belongs to the user. |
| D47 | Teaching runs: plan + progress + running notes + summaries in Supabase; resumable; a fresh pi session per item. |
| D48 | The graph pass always includes a structure review (cycles, misplaced items, too-wide topics; fix by moving/splitting, never by dropping true prerequisites); it can be run on its own from the Extractor chat with the same prompt. |
| D49 | Teacher model: Opus 5.5, thinking medium. Exam drilling is out of scope for step 4. |
| D50 | "Fel i frågan" is removed from the MCQ card (amends D31) and not on exercise cards; objections go through the chat after answering. Re-add if wrong keys turn out to be a problem. |
| D51 | Teacher cards have no confidence slider and exercise cards have no hints (Ledtråd); amends D43. The Quizzer keeps its slider. Neither was used in teaching. The hint columns are dropped (0007). |
| D52 | **Drill mode (Driller)**: drill items the user picks at a chosen difficulty (Lätt/Medium/Svår/Tenta) with freshly generated exercise and MCQ cards, in a new chat role; see [[drill-mode]]. |
| D53 | Teaching flow per item: förklaring → förståelse → optional drill (Teacher recommends, the user chooses, same chat, Lätt); the topic ends with 1–2 real unseen exam problems replacing the mixed final check; see [[teaching-flow]]. Amends D42 (mixed adaptive style → explanation first) and D41 (the final mixed check). |

### Decisions for Step 5 (Grader), 2026-11-13
| #   | Decision |
| --- | -------- |
| D54 | The **Grader** is a chat role used for the Teacher's tenta check (a role switch in the same chat via Till tentan), mock exams and a free grading chat. It grades like a strict examiner (points per part with partial credit, following the official solution and the course's rules). Photos of handwritten work only (file, drag-drop, paste, or the phone via a QR code on a LAN upload page). See [[grader]]. |
| D55 | **Provtenta** on the reserved exams: the whole exam or a subset of problems, a pausable timer scaled to the chosen points, resumable on either machine (state in Supabase). Used problems are marked as used but stay reserved. |
| D56 | The Grader's transcription of the work and the grading are stored; the photos are not (D18 kept; local copies in the saved chats in `Engine/.sessions/` are OK). |
| D57 | The Grader sets mastery and adds/resolves difficulties. After the graded tenta check, the Teacher decides on its own judgement whether the topic is done or which items to reopen. Amends D41 and the tenta step of D53. |

### Decisions for Step 6 (Memorera), 2026-11-18
| #   | Decision |
| --- | -------- |
| D58 | Memorera page `/memorera` (cards + its own chat), cards generated from the graph by CardMaker (job per topic + chat), filters instead of decks; see [[memorera]]. |
| D59 | Card kinds: definitions, theorem statements, the ladder for required proofs, formulas (SymPy where possible). |
| D60 | FSRS (ts-fsrs) with a full review log and automatic fitting (≥ 1000 reviews, kept only if better). Model **FSRS-7** (fractional elapsed days; chosen 2026-11-18 during implementation, the plan said FSRS-6), learning steps kept (`allowModelOverride: false`), reviews due at local midnight. |
| D61 | The Grader grades write-card hand-ins on request and proposes the grade; the user confirms. |
| D62 | Only hand-ins update mastery/difficulties; reviews only move the schedule. |
| D63 | Memorera card groups: named, global sets of cards, OR'ed with the filter (switch for only groups); see [[card-groups]]. |
| D64 | Memorera: SM-2 (Lin_Alg) and FSRS run in parallel on every review; a global switch picks the active one (default SM-2); see [[sm2-switch]]. |

## Build order (iterative, sequential "from the ground up")
Each step should be usable and checkable before the next; doesn't need to be perfect.

0. Foundation (see below)
1. Extractor (implemented, see [[extractor-implementation]])
2. Quizzer (implemented, see [[quizzer-implementation]])
3. ~~Planner~~ (moved to 8, D36)
4. Course graph + Teacher (implemented, see [[teacher-implementation]])
5. Grader (implemented, see [[grader]])
6. Flashcards + spaced repetition (implemented, see [[memorera]])
7. Session summaries + "continue"
8. Planner (self-study outside school; D36)

### Step 0 — Foundation scope (APPROVED)
Plumbing only, no learning features.

1. **Project skeleton** — new folder `E:\Learning\Engine`: Node/TS backend, JS frontend, (empty) Python/SymPy helper, git.
2. **Supabase** — project created, backend connects; minimal schema (e.g. `subjects`), tables added as each agent needs them. Credentials in local, uncommitted config on both desktop and laptop.
3. **pi embedded** — backend creates pi sessions via SDK using existing Anthropic login. Patterns for:
   - custom tools that read/write Supabase,
   - agent definitions (instructions + allowed tools + model per role).
4. **Web app shell** — local page to chat with a pi session: streaming, Markdown + KaTeX, image paste/upload, visible tool activity.
5. **One-command start** (e.g. `npm run dev`) on either machine.
6. **Vault integration** (added after approval) — agent definitions (prompts/skills) are loaded from the vault `E:\Learning\Pi_AI`; Engine does git pull of the vault on start and commit + push after vault writes / session end.

**Done when:** chat with Claude via pi in the web app on the desktop with rendered math, save a test record to Supabase, and see it from the laptop; an agent prompt edited in Obsidian on one machine is used by the Engine on the other.

## Reference from old app (Lin_Alg) worth reusing as ideas
- Exercise JSON: `problem`, `tips`, `answer`, `solution`, `check` (auto-grading: tuple/function/set/primitive, numeric equivalence).
- Flashcards: `prompt`, `answer`, `source`; SM-2 scheduler with exam dates, learn steps, prerequisite unlocking.
- Progress tracking per exercise (status, last answer).

## Open questions (to decide one at a time)
- [x] Tech stack → D6. Frontend: **React + Vite** (user had no preference; chosen for ecosystem + AI reliability).
- [x] Agent roles → D7.
- [x] Included additions:
  - **Spaced repetition / flashcards** for theorems, definitions, rules. Proven efficient for user, esp. with AI feedback: user photographs handwritten proof, AI grades it (Grader must accept photos of handwritten work).
  - **Session summaries** for "continue" on any machine.
  - **Goal evidence**: Extractor also gathers syllabus, learning objectives, past exams.
  - Generated-content verification: **not now**; add only if errors turn out to be a problem.
- [x] Coordinator/router, shared learner model, replanning: **needed implicitly, not as separate agents** (routing = backend logic, learner model = database, Planner re-plans when asked / when it sees fit).
- [x] Agent definitions: **one note per role in `Agent/`** (e.g. `Agent/Teacher.md`), frontmatter = settings (model, thinking, tools, skills), body = instructions. Skills in `Skills/<name>/SKILL.md`. Engine loads these via pi SDK (system prompt override, tool selection, skillsOverride).
- [x] Role instructions **replace** pi's default (coding) system prompt.
- [x] Every agent's context = **shared overview note `Agent/_System.md`** (explains the overall structure of the system and how the roles work together) + **its own role note** (its place in that structure) + **USER.md**. Not AGENTS.md (builder rules for coding agents).
- [x] Foundation test chat uses a simple test role **`Agent/Assistant.md`** (exercises the full vault-loading path) (removed 2026-11-10 together with the test-record tools and the `test_records` table, see [[remove-assistant]]).
- [x] Supabase: **new project** (separate from Lin_Alg).
- [x] GitHub: user has account; **install gh CLI**, agent creates private repos (vault + Engine) after user runs `gh auth login`.
- [~] Data model: **subjects, topics/items + prerequisites, sources, goal evidence, exam problems decided (D9–D15); mastery, quiz attempts, calibration runs, difficulties decided (D26–D33); teaching runs/notes, topic progress, exercises + attempts, reserved exams decided (D41–D47); grading runs + graded problems (D54–D57); cards + schedules + review log decided (D58–D62, `cards`, `card_reviews`)**; plans, sessions log still open (decide in their steps).
- [x] Diagnostic quiz design → D24–D35 (Quizzer, [[quizzer-implementation]]).
- [x] Teaching interaction → D42–D43, D47 (chat in the web UI next to the course graph; mixed adaptive: guided derivation + direct explanation of definitions/notation; MCQ + exercise cards; approved lesson plan; fresh session per item).
- [x] Grading (symbolic/numeric auto-check vs AI grading vs both): **final answers → both** (D43: SymPy first, the Teacher judges what SymPy can't decide). Full solutions / photos of handwritten work → the Grader (D54–D57): strict examiner grading from photos, transcription + points stored.
- [x] Spaced repetition algorithm (SM-2 vs FSRS) → D60: FSRS (FSRS-7 via ts-fsrs), automatic fitting; D64: SM-2 (Lin_Alg) and FSRS in parallel, a switch picks the active one (default SM-2).
- [x] Input pipeline → D16–D20.
- [x] Language of content → D12 (Swedish everywhere).
- [x] Code location: **`E:\Learning\Engine`** (sibling of the vault).
- [x] Vault sync: **git (private GitHub repo)**, handled **automatically by the Engine**: pull on start; commit + push **debounced (~1 min) after the last vault change, plus on Engine shutdown** (includes user's own Obsidian edits).
- [x] GitHub repo names: **`learning-vault`** (this vault) and **`learning-engine`** (code).
- [~] Knowledge-graph note format → D11 (structure, sections, ownership). `Svårigheter` → D32 (generated from Supabase). `Lärt mig` → **belongs to the user** (D46; maybe removed later if unused). The Grader adds nothing to the notes: it writes via mastery/difficulties (D57).
- [x] MVP scope → Build order (sequential, iterative).
