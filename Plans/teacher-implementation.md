# Step 4 — Course graph + Teacher: Implementation Plan (APPROVED 2026-11-09)

> **Status (2026-11-09): implemented; verification (H) pending.** Migration `0004_teacher.sql` is written but **not applied** yet: apply it before verification. Engine commits: A migration → B SymPy helper → C server → D sessions/protocol → E web graph + panel → F exercise card + boxes + divider (+ Fel i frågan removal) → G README → a follow-up `set_lesson_plan` reopen commit. Vault: the agent notes and [[learning-system]] in one commit.
> **Changes decided with the user during implementation:**
> - **Reserved exams: about a third of the exams, at most 3** (2 → 0, 3–5 → 1, 6–8 → 2, 9+ → 3), instead of always 2–3. Reason: only 2 TMA976 exams exist so far, and reserving both would leave the Teacher no real exam parts. D45 is recorded with this rule.
> - New read-only tool **`list_exams`** (Extractor + ExtractorGraph only; not given to the Quizzer/Teacher, so reserved exams stay invisible to them). Needed to choose/change reservations.
> - **`create_topic` added to ExtractorGraph**, so the structure review can split a too-wide topic.
> - **`set_lesson_plan` gets an optional `reopen` list** (done items back to pending), so the Teacher can go back to weak items after a failed final check.
> **Tech choices / deviations made during implementation:**
> - `quiz_attempts.teaching_run_id` is `on delete cascade` (like `run_id`), not `set null`: `set null` would violate the "exactly one run" check.
> - Cycle-breaking: topic edges are added heaviest first, and an edge that would close a cycle is marked `broken` (so the weakest edge of a cycle is dashed). Same intent as "DFS on the edge order", deterministic.
> - Node items = the topic's content items (course layer) or its linked items (start layer). Exam points = sum over **distinct** tagged exam parts (a part tagged with two items of the topic counts once). `available` is false for done nodes (they're shown as done instead).
> - `graph_changed` is emitted after every note render (covers mastery, difficulty and graph writes) and after run/progress/reservation writes, debounced 300 ms; `subject` is optional and the web app always refetches.
> - Protocol additions beyond the plan's list: `started.auto_prompt` (the system line), `tool_end.details` (subject/topic/outcome for the summary boxes), `CourseGraph.vault` (the Obsidian link uses the vault folder name) and `GET /api/subjects` (the subject selector).
> - `get_item` now shows each source's document id (the Teacher reads the pages with `read_document`); `get_item_exam_parts` shows each part's id (for `exam_problem_id`). `set_mastery` accepts exercise attempt ids too. `set_lesson_plan`: planned items left out become `skipped`; the first item not done becomes `active` automatically. `complete_item` on an item not in the plan appends it as done.
> - Fresh session: not started when the turn was stopped with Stop (the next message continues in the same session).
> - The "Fel i frågan" removal (protocol + server + card) is in commit F together with the web, and the exercise-card WS plumbing is in C, so every commit typechecks.
> - SymPy helper: interpreter from `PYTHON` in `.env` (default `python`). ODE constants may have any names and are checked for independence numerically. Expressions: symbolic simplify; otherwise numeric sampling: different → incorrect, numerically equal but not proven → undecided (the Teacher judges). Single-letter SymPy names (S, N, O, Q) are free for the user. Calculator parsing reads `sin x cos x` as `sin(x·cos x)`: the live preview shows it, and the README says to use parentheses.
> - `merge_items` also moves exercises, teaching notes and lesson-plan entries.
> - `_Extraction.md` got a shared rule: topics are the nodes of the course graph, so items go in the topic they belong to (topic cycles usually mean a misplaced item).
> - The plan's section F says D37–D49; D50 (its table) was added too.

Parent plan: [[learning-system]]. Previous step: [[quizzer-implementation]]. Step 3 (Planner) was moved to the end (D36).
Implementation must follow this document mechanically once approved.
Items marked **(tech choice)** were not discussed one by one. The AI chose them under the standing rule "AI writes the code, optimize for the best architecture". Approving this plan approves them too.

## Summary (read this carefully, skim the rest)

**What you get:**
- The web app becomes a **split screen**: the **course graph** on the left, the chat on the right.
- The graph shows the course's topics as nodes, laid out by dependencies, from the course's prerequisites (a start layer) to the end.
- You click a node, look at its side panel and press **Starta**:
  - with no calibration yet, the **Quizzer** calibrates the topic. Its summary box gets a **"Fortsätt med Teachern"** button;
  - with a calibration, the **Teacher** starts directly.
- The Teacher:
  - proposes a **lesson plan** for you to approve;
  - teaches item by item (adaptive: it guides you to derive the *why*, and explains definitions/notation directly), grounded in the course material's pages;
  - checks with **MCQ cards** and **exercise cards**, whose answers are checked by **SymPy**;
  - ends with a **final mixed check**, then marks the node **done**.

**Key decisions (all made with you):**
|  |  |
|---|---|
| Study loop | **You** pick the next node; when several are available, you choose. This replaces "the Planner picks" (D24/D36). |
| Graph | Nodes = topics of the course (content items), plus the topics of the course's **outside prerequisites as a start layer**. **Dependency DAG** layout. Edges are derived from item prerequisites. |
| Node shows | Status (not started / calibrated / teaching in progress / done), a mastery bar (3 levels), lecture week(s), exam weight (points), number of open difficulties. |
| Locking | None. **Available** nodes (all prerequisite topics done) are highlighted, but any node can be started. |
| Cycles | Drawn, with one edge **dashed** for the layout; the dashed edge doesn't block availability. The cause is fixed at the source by the **graph review** (below). |
| Click | **Side panel**: items (levels, difficulties), the latest calibration and teaching summaries, and buttons: **Starta**, **Kalibrera om**, **Undervisa**, **Markera ej klar**, **Öppna i Obsidian**. |
| Done | The **Teacher** marks a node done after a **final mixed check** (MCQ + exercises, including a real exam part if one exists). You can undo it with "Markera ej klar". |
| Teaching | One topic per run. Style: **mixed, adaptive**. A lesson plan is **proposed and approved by you**. It reads the item's **sources** (lecture notes/book pages) to follow the course's notation and cites them. |
| Checks | **MCQ cards** (the Quizzer's card) and **exercise cards**. |
| Exercise card | Problem; answer field (**calculator-style** text, e.g. `x^2/2 + sqrt(x)`, with a **live rendered preview**); **Ledtråd** (hints one at a time); **Vet inte**; **confidence slider** (no default); Svara. After answering: right/wrong, the answer, **Visa lösning**. No "Fel i frågan", no dispute and no retry for now (added only if needed); you object in the chat. The chat input is locked while a card is open. |
| Fel i frågan | **Removed from the MCQ card too** (Quizzer and Teacher), for now. You object in the chat after answering. |
| Checking | **SymPy** checks: number/expression, ODE solution (substitution + number of constants), tuple/list/set, limit (incl. ±∞ and "existerar ej"), interval/convergence set. Anything SymPy can't decide → the **Teacher judges** (AI fallback). |
| Exercises | **Generated**, modelled on tagged exam parts, plus **real exam parts** where they exist. Stored for reuse (flashcards/spaced repetition later). |
| Reserved exams | The **Extractor's graph pass** picks **2–3 exams per course** to save for final validation (e.g. by the current examiner), and gives the reason in its report. Neither the Quizzer nor the Teacher ever sees them. You can change the choice through the Extractor chat. |
| Mastery | The Teacher sets levels (`set_mastery`, tested) and adds/resolves difficulties, like the Quizzer. |
| `Lärt mig` | **Left to you.** The Teacher doesn't write it (maybe remove it later if unused). |
| Continuity | The run stores the approved plan, per-item progress and **short running notes** (so an abrupt close loses nothing). A **summary** is written per finished item and when you stop. Resume = "Starta" on the node, on either machine. |
| Context size | A **fresh pi session per item**: when an item is done, the chat continues in a new Teacher session seeded from the run (visible divider). Can be tweaked later. |
| Graph review | The **graph pass** (ExtractorGraph) always also **reviews the structure**: topic cycles, misplaced items, too-wide topics. A new analysis tool supports it. It fixes things by moving/splitting items, **never by dropping true prerequisites**. The same pass can be run on its own from the Extractor chat ("Granska grafen"), with the same prompt and no conditional instructions. |
| Model | Teacher: **Opus 5.5, thinking medium**. |
| Not in step 4 | Exam mode/drilling, mock exams on reserved exams, Grader (photos of full solutions), voice answers, Planner. |

**Worth your attention:**
1. **This is a big step**: a graph view, a new agent, exercise cards, a Python helper, graph review and exam reservation. Implementation is split into commits A–H so each part can be checked.
2. **The graph is still the partial import.** The course graph will look sparse, and it may contain topic cycles until you run "Granska grafen" (part of verification). The full TMA976 import still makes everything better.
3. **SymPy needs Python + `sympy` on both machines** (installed on the desktop: Python 3.14.6, SymPy 1.14). The laptop needs `pip install sympy`.
4. **"Fel i frågan" is removed everywhere** (exercise and MCQ cards; your choice, trusting Opus). A wrong key is then only visible to the AI if you say so in the chat after answering. The DB columns `flagged`/`flag_comment` stay for the old attempts **(tech choice)**.
5. **"Undervisa" vs "Starta"**: Starta calibrates first if there's no finished calibration; **Undervisa** goes straight to the Teacher even without one. The Teacher then works from whatever mastery data exists, and its prompt tells it to probe your starting point with a few checks. That's my reading of the side panel you approved. Say if you want Undervisa removed.
6. **Reserved exams are still counted** in "Mest examinerat" and in the node's exam weight (statistics only, no problem text) **(tech choice)**. An exam whose parts have already been used as exercises is never reserved afterwards.
7. **D24 in [[learning-system]]** ("the Planner picks") is superseded by D37 (you pick).
8. **`Agent/teacher.md` is renamed to `Agent/Teacher.md`.** Your draft text is kept in its `# Notes`, and its ideas go into the new `# Prompt`, which the AI drafts and you own.

---

## Goal / done when
1. The app shows the TMA976 graph (start layer + course topics) next to the chat, with status, mastery bar, week, points and difficulties on each node; available nodes are highlighted.
2. Click a node → side panel → **Starta** on an uncalibrated topic → Quizzer → summary box → **Fortsätt med Teachern** → the Teacher proposes a lesson plan.
3. The Teacher teaches an item with MCQ and exercise cards; SymPy checks an expression and an ODE answer; an undecidable answer is judged by the Teacher; mastery updates live in the graph.
4. When an item is done, the chat continues in a fresh session (divider); close the tab mid-item, press Starta → it resumes from the notes.
5. The final check passes → the node turns done → nodes depending on it become available.
6. "Granska grafen" in the Extractor chat → a standalone graph pass reports and fixes cycles, and reserves 2–3 exams with reasons. `get_item_exam_parts` no longer returns their parts.

## Prerequisites (user actions)
- [ ] Apply `supabase/migrations/0004_teacher.sql` in the Supabase SQL editor (after it's written).
- [ ] Laptop (later): `pip install sympy` (Python ≥ 3.10 on PATH).

## Decisions to add to [[learning-system]]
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
| D45 | The Extractor's graph pass reserves 2–3 exams per course for final validation; reserved exams are hidden from the Quizzer and Teacher; the user can change this through the Extractor chat. |
| D46 | The Teacher sets mastery and difficulties like the Quizzer. `Lärt mig` belongs to the user. |
| D47 | Teaching runs: plan + progress + running notes + summaries in Supabase; resumable; a fresh pi session per item. |
| D48 | The graph pass always includes a structure review (cycles, misplaced items, too-wide topics; fix by moving/splitting, never by dropping true prerequisites); it can be run on its own from the Extractor chat with the same prompt. |
| D49 | Teacher model: Opus 5.5, thinking medium. Exam drilling is out of scope for step 4. |
| D50 | "Fel i frågan" is removed from the MCQ card (amends D31) and not on exercise cards; objections go through the chat after answering. Re-add if wrong keys turn out to be a problem. |

## A. Vault changes

### A1. `Agent/Teacher.md` (renamed from `teacher.md`; first draft by the AI, you own it)
Frontmatter:
```yaml
model: claude-opus-5-5
thinking: medium
tools: [list_subjects, get_subject, list_graph, get_item, get_item_exam_parts, read_document,
        start_teaching, set_lesson_plan, add_teaching_note, complete_item, finish_teaching,
        ask_mcq, ask_exercise, judge_exercise, set_mastery,
        add_difficulty, edit_difficulty, resolve_difficulty, delete_difficulty]
skills: []
```
`# Notes`: your original draft text (understanding = transferable knowledge and the *why*), the decisions above in short form, and the note that exam drilling is out of scope for now.
`# Prompt` (English body, all output in Swedish) covers:
- **Goal**: transferable understanding. You should be able to explain and justify *why*, not just recite.
- **Start**: `start_teaching` (resumes an active run). On a new run, propose a lesson plan (the items in order: prerequisites to refresh first, from the calibration's frontier, then the topic's items in prerequisite order, skipping items already at "kan tillämpa"), and wait for your approval or changes. Then `set_lesson_plan`. With no calibration ("Undervisa"), probe the starting point with a few checks first.
- **Per item**:
  - read the item (`get_item`) and its sources (`read_document` on the pages), follow the course's notation, and cite the source (e.g. "MB s. 34");
  - **mixed, adaptive** teaching: guide you to derive ideas, hypotheses and the reasons behind steps with questions; explain definitions and notation directly; explain whenever you're stuck;
  - then check with MCQ cards and exercise cards: understanding first, then application, including a real exam part where one exists.
- **Exercises**: `ask_exercise` with a machine-checkable answer spec whenever possible (the types below), 1–3 hints in increasing strength, and a full solution in Swedish. Use `type: text` only when no other type fits. When the tool returns `needs_judgement`, judge strictly with `judge_exercise`.
- **Recording**:
  - `set_mastery` when the evidence is clear;
  - difficulties as in the Quizzer;
  - `add_teaching_note` **often**: short notes on what was covered, what worked, and open questions. They are the record if the chat closes abruptly.
- **Item end**: `complete_item(run_id, item, summary)`. A new session takes over afterwards, so the summary must hold everything the next item needs.
- **Topic end**: when all plan items are done, give a **final mixed check** across the topic's items (MCQ + exercises, including a real exam part if one exists). If it goes well: `finish_teaching(done: true, summary)`. Otherwise go back to the weak items (update the plan). If you say stop: `finish_teaching(done: false, summary)`.
- Never use reserved exams (the tools already hide them), and never mention them.
- No exam drilling mode; teach for understanding.

### A2. `Agent/ExtractorGraph.md` + `Agent/_Extraction.md`
- The graph pass is one **unconditional** procedure:
  1. merge duplicates;
  2. fill cross-document prerequisites;
  3. **review the structure** with `analyze_graph`: resolve topic cycles and other problems by moving items to the right topic or splitting a too-wide topic; never remove a true prerequisite just to break a cycle; report anything left;
  4. **reserve exams**: if the subject has fewer than 2 reserved exams, or new exams arrived, choose 2–3 that best fit validation (current examiner, newest format, with solutions) using `set_exam_reserved`. Never change a reservation set by the user. Never reserve an exam whose parts have been used as exercises (the tool refuses);
  5. write the report, including the reserved exams and the reasons.
- The start message for a standalone run says "no new documents in this run"; no other special instructions.
- Tools added: `analyze_graph`, `set_exam_reserved`.

### A3. `Agent/Extractor.md`
- New: "Granska grafen" → `queue_graph_review(subject)`. Changing reserved exams on request → `set_exam_reserved` (recorded as set by the user).

### A4. `Agent/_System.md`
- Teacher moves to "Active". The study loop: you pick nodes in the course graph; Starta = Quizzer (if needed) → Teacher.
- `Lärt mig` belongs to the user. Reserved exams are explained (never shown to the Quizzer/Teacher).

### A5. `Agent/Quizzer.md`
- Section 6 (Flags) is replaced: if the user objects to a question in the chat, reply briefly (acknowledge or dispute with the reason), don't count that attempt as evidence (say so in the `set_mastery` note), and ask a new question.
- `start_calibration` now also accepts a start-layer topic (scope = the topic's items linked to the subject, content **or** prerequisite). The Quizzer doesn't announce the handoff (the "Fortsätt med Teachern" button is in the summary box). Notes: remove "Planner picks".

## B. Supabase — `supabase/migrations/0004_teacher.sql` **(tech choice: exact columns)**
All new tables have RLS enabled with no public policies.
```
exams: + reserved bool default false, reserved_by text check in (extractor, user) null,
         reserved_reason text

teaching_runs(id uuid pk, subject_id fk, topic_id fk, status text check in (active, finished),
              plan jsonb      -- [{item_id, status: pending|active|done|skipped}]
              , outcome text check in (done, stopped) null,
              summary text, started_at, updated_at, finished_at)
              -- at most one active run per (subject, topic): partial unique index
teaching_notes(id uuid pk, run_id fk cascade, item_id fk null, kind text check in (note, item_summary),
               text, created_at)
topic_progress(subject_id fk cascade, topic_id fk cascade, done bool, done_at, run_id fk set null,
               pk(subject_id, topic_id))
exercises(id uuid pk, item_id fk cascade, teaching_run_id fk set null, exam_problem_id fk null,
          problem text, hints jsonb  -- [string]
          , answer_spec jsonb, answer_display text, solution text, created_at)
exercise_attempts(id uuid pk, exercise_id fk cascade, teaching_run_id fk set null,
                  answer text null    -- null = Vet inte
                  , confidence int null check 0..100, hints_used int,
                  correct bool null, checked_by text check in (sympy, ai) null, check_note text,
                  asked_at, answered_at, answer_ms int)
quiz_attempts: run_id nullable; + teaching_run_id fk set null; check: exactly one of them set
item_mastery / item_difficulties: + teaching_run_id fk set null
```

## C. SymPy helper (`sympy/`) **(tech choice: design)**
- `sympy/checker.py`: a long-lived process, JSON lines over stdin/stdout, started lazily by the server and restarted on a crash. Requests:
  - `preview(type, text)` → LaTeX, or a parse error (for the live preview);
  - `check(spec, answer)` → `{result: correct | incorrect | undecided, note}`.
- Input: calculator-style (`^`, implicit multiplication, `sqrt`, `e^x`/`exp`, `ln`/`log`, `pi`, `oo`, `C1, C2…`). The parser is `sympy.parsing.sympy_parser` with transformations.
- Answer spec types:
  - `expression {value, vars?, tolerance?}`: `simplify(a−b)==0`, else numeric sampling at random points (undecided if they disagree with the symbolic result, or on failure); `tolerance` for decimal answers.
  - `ode {equation, function, var, order}`: substitute the answer into the ODE and simplify to 0; the number of free constants must equal `order`. A particular solution (no constants) is accepted when the spec says `particular: true`.
  - `tuple {values, ordered: true}` / `set {values}`: element-wise `expression` checks (unordered matching for sets).
  - `limit {value}`: `value` can be `oo`, `-oo` or `dne`. The card shows an **"Existerar ej"** chip that fills in `dne`.
  - `interval {value}` (e.g. `[-1, 1)`, unions with `U`): compared as SymPy sets.
  - `text {key}`: always `undecided` → AI.
- Timeout 5 s per check → `undecided`.

## D. Server (`server/src/`)

### D1. Teaching tools (`teaching/store.ts`, `teaching/tools.ts`)
- `start_teaching(subject, topic)`:
  - creates or resumes the active run;
  - returns: the scope (as in `start_calibration`); the latest finished calibration's summary + date; open difficulties; the plan with statuses; all item summaries; the notes since the last item summary; and the previous finished run's summary for the topic, if any.
- `set_lesson_plan(run_id, items[])`: replaces the plan; done items stay done.
- `add_teaching_note(run_id, text, item?)`.
- `complete_item(run_id, item, summary)`: marks the item done, stores the summary, and **requests a fresh session** (D3).
- `finish_teaching(run_id, done, summary)`: finishes the run; `done` → `topic_progress.done = true`. Shown as a summary box ("Lektion klar" / "Lektion pausad").
- `ask_exercise(run_id, item, problem, hints[], answer_spec, answer_display, solution, exam_problem_id?)`:
  - validates the spec (a quick check with SymPy that the key itself parses) and stores the exercise;
  - sends the card and waits;
  - on an answer: SymPy check → stores the attempt → card result. On `undecided`, it returns `needs_judgement` with the attempt id; the card shows "Rättas…" until `judge_exercise(attempt_id, correct, note)`.
- `ask_mcq` / `set_mastery` / difficulty tools accept a **teaching run id** as well as a calibration run id **(tech choice: one `run_id` param, the server looks up which kind)**.
- `get_item_exam_parts` and `start_calibration`/`start_teaching` exam-part counts exclude reserved exams.

### D2. Graph tools (`graph/`)
- `analyze_graph(subject)`: topic cycles (with the item edges that cause them), items whose prerequisites are mostly in another topic, very large topics, and course items with no links at all. Returned as a checklist.
- `set_exam_reserved(exam, reserved, reason)`: in a job, `reserved_by: extractor` and rows set by the user are refused; in the chat, `reserved_by: user`. Reserving an exam with exercises that have been used is refused.
- `queue_graph_review(subject)`: an import with only a graph job.
- `start_calibration`: a start-layer topic is allowed (items linked to the subject with either role).

### D3. Sessions (`ws.ts`, `agentSession.ts`, `protocol.ts`) **(tech choice)**
- `start` gets an optional `seed {kind: calibrate | teach, subject, topic}`. The server then sends an automatic first prompt ("Kalibrera/Undervisa <topic> (<subject>)"), shown as a small system line.
- Fresh session per item: after `complete_item`, when the turn ends, the server replaces the session with a new Teacher session seeded with the run, and sends `context_reset {label}`. The chat shows a divider ("Nytt sammanhang: <next item>"). Earlier messages stay visible but are no longer in context.
- New messages:
  - `exercise` / `exercise_result` / `exercise_answer {id, answer|null, confidence|null, hints_used}`;
  - `preview_request {id, type, text}` → `preview {id, latex | error}`;
  - `graph_changed {subject}` (pushed after mastery/progress/difficulty/graph writes).

### D4. Course graph API (`graph/course.ts`)
- `GET /api/course-graph?subject=CODE` → nodes and edges:
  - nodes: topics with content items for the subject, plus start-layer topics, i.e. topics with only prerequisite-role items for the subject (`layer: start`);
  - per node: items (id, name, kind, levels), status, mastery shares per level, weeks, exam points (all exams), open difficulties, latest calibration (date, summary), latest/active teaching run (status, summary), done;
  - edges: topic A → B when an item of B has a prerequisite in A (both in the graph), with the number of item links;
  - `available` per node: all prerequisite nodes done, ignoring cycle-breaking edges;
  - cycle-breaking edges: chosen by DFS on the edge order (lowest weight first) and marked `broken`.
- `POST /api/topic-progress {subject, topic, done:false}` for "Markera ej klar".
- Status: `done` if `topic_progress.done`, else `in_progress` with an active teaching run, else `calibrated` with a finished calibration, else `not_started`.

## E. Web app

### E1. Layout
- Split screen: the graph pane (left, resizable, collapsible), the chat (right). A subject selector in the graph pane (only TMA976 now). The agent picker stays.

### E2. Graph (`web/src/CourseGraph.tsx`) **(tech choice: `@xyflow/react` + `@dagrejs/dagre`)**
- Top → bottom DAG; the start layer in the first row (greyed, at its right end). Pan/zoom.
- Node card:
  - topic name and a status colour; available nodes get a highlighted border;
  - a three-segment mastery bar (känner till / förstår / kan tillämpa: the share of items reached, tested + inferred);
  - week(s), e.g. "v.2", exam points, e.g. "17 p", and "⚠ 2" for difficulties.
- Broken edges dashed. Live refresh on `graph_changed`.

### E3. Side panel (`web/src/NodePanel.tsx`)
- The items with three level dots each, and open difficulties.
- The latest calibration summary and the teaching summary (Markdown, collapsed).
- Buttons:
  - **Starta**: a calibration or a teaching run (see D40); resumes an active run;
  - **Kalibrera om**: the Quizzer;
  - **Undervisa**: the Teacher;
  - **Markera ej klar**: only when the node is done;
  - **Öppna i Obsidian**: `obsidian://open?vault=Pi_AI&file=Kunskap/<Topic>/<Topic>`.
- Starting replaces the current chat (confirm if a turn is running).

### E4. Exercise card (`web/src/ExerciseCard.tsx`)
- The problem (Markdown + KaTeX).
- The answer field with a debounced live preview (server/SymPy) and an "Existerar ej" chip for limits.
- **Ledtråd** (reveals the next hint and counts it), **Vet inte**, the confidence slider (as in `McqCard`), **Svara** (needs an answer that parses + a moved slider). Keys: `Enter` = Svara, `←`/`→` = slider.
- After answering: right/wrong (or "Rättas…"), the answer, how it was checked (SymPy/AI), **Visa lösning**.

### E5. Other
- The calibration summary box gets **Fortsätt med Teachern** (seeded teach start).
- `McqCard`: **Fel i frågan** is removed (the button, the comment box, the "Flaggad" state). The protocol's `flag` field and the server's flag handling are removed **(tech choice; DB columns kept)**.
- The teaching summary box ("Lektion klar" / "Lektion pausad").
- The context-reset divider.

## F. Other changes
- `README.md` (Engine): migration 0004, Python + `pip install sympy`, the graph view, the Teacher, "Granska grafen".
- [[learning-system]]: D37–D49 (above). Step 4 marked implemented when done; "Teaching interaction" open question → decided. `Lärt mig` part of the knowledge-graph open question → belongs to the user.
- `_System.md`/`Kunskap` description: `Lärt mig` belongs to the user.

## G. Commit order (Engine)
A migration → B SymPy helper → C server teaching + graph tools + course graph API → D sessions/protocol → E web graph + panel → F web exercise card + boxes + divider → G README. Vault: the agent notes and [[learning-system]] in one commit after the code.

## H. Verification (run together with you)
1. Run "Granska grafen" for TMA976 → the report lists the cycles fixed and the 2–3 reserved exams with reasons; `get_item_exam_parts` skips them.
2. The graph renders: the start layer, edges, node info; available nodes are highlighted; dashed edges only if a cycle remains.
3. Starta on an uncalibrated node → Quizzer → the summary box → Fortsätt med Teachern → the lesson plan → approve.
4. Exercises: an expression, an ODE general solution in a different form, a set, a limit "Existerar ej", an interval; the preview works; one `text` answer → the Teacher judges; Ledtråd/Vet inte are logged.
5. An item completes → a divider and a fresh session that knows the previous item's summary.
6. Close the tab mid-item → Starta → it resumes from the notes.
7. The final check → the node turns done, dependants are highlighted; Markera ej klar undoes it.
8. The graph updates live while mastery changes.

## Out of scope for Step 4
Exam mode / drilling, mock exams on reserved exams, Grader and photo answers, voice answers, Fel i frågan (any card) / dispute / retry on exercise cards, Planner, a weekly-plan-based next-topic suggestion, laptop test.
