# Step 2 — Quizzer: Implementation Plan (APPROVED 2026-11-09)

> **Status (2026-11-09): implemented and verified on the desktop (F1–F8 ✓).** Migration `0003_quizzer.sql` is written but must be applied by the user. Engine commits: leftover `# Prompt` commit, then B (migration), C (server), D (web), E (README). Vault: leftover edits committed first, then the Quizzer notes.
> Changes during implementation (all decided with the user unless marked tech):
> - The `ask_mcq` tool line is **not shown** in the chat; the card replaces it (its args contain the key, item and level).
> - The `finish_calibration` result is rendered as a visible **summary box** ("Kalibrering klar", like the import report box). The prompt tells the Quizzer not to repeat it.
> - `get_item` now lists **all difficulties** of the item (open + resolved, with ids and dates), so the agent can edit/resolve/delete them outside a calibration too.
> - Tech: the card id is the tool call id. A card whose tool call ends without a result (Stop, chat replaced, reconnect) is shown as "Avbruten (inget svar sparat)". "Fel i frågan" is available only before answering, and sends no option/confidence (`answer_index`/`confidence` null, `correct` null, `flagged` true).
> - Tech: `answer_ms` is measured on the server (card sent → answer received). The slider moves in steps of 10 also with the mouse; the first ←/→ press from the unset state starts at 50.
> - Tech: inferred rows get the note "härledd från <item>" and no attempt ids. `set_mastery`, `ask_mcq` and `finish_calibration` require an **active** run. `get_item_exam_parts` default limit is 5 (max 20), newest exams first, solution excerpt ≤ 500 characters. `start_calibration` also lists each item's depth (BFS from the topic's items) and whether it is content or prerequisite; the exam-part count is across all subjects.
> - Tech: `merge_items` keeps per level the tested row over an inferred one, otherwise the newer one.
> - The plan's text says "D24–D38" but its table has D24–D35; D24–D35 were added to [[learning-system]] as written in the table.
> - F3 finding: the Quizzer wrote its reply to a flag only in its thinking. `Agent/Quizzer.md` now says the reply to a flag (and anything the user should read) must be visible chat text.
> - Not changed: the "Knowledge-graph note format" open question in [[learning-system]] (`Lärt mig`/`Svårigheter` content) was not in the plan's list and is left as is.

Parent plan: [[learning-system]]. Previous step: [[extractor-implementation]].
Implementation must follow this document mechanically once approved.
Items marked **(tech choice)** were not discussed one by one. The AI chose them under the standing rule "AI writes the code, optimize for the best architecture". Approving this plan approves them too.

## Summary (read this carefully, skim the rest)

**What you get:** a **Quizzer** role in the web app's agent picker. You write e.g. "Kalibrera Taylorutveckling" (TMA976). The Quizzer maps what you already know about that topic, working **top-down** from the topic's items into their prerequisites. It asks multiple-choice questions on **cards**: 3–5 options, "Vet inte", a 0–100 % confidence slider and "Fel i frågan". It records per item which **levels** you've reached, notes misconceptions under `## Svårigheter`, and ends with a summary that says where the Teacher should start.

**Your vision (to be recorded in [[learning-system]]):** once the graph covers the course, the system moves you through it **topic by topic**: the Quizzer calibrates the topic, the Teacher teaches it, and this repeats until the exam. Step 2 only builds the calibration, started by you. The loop itself (the Planner picks the next topic, then hands off to the Quizzer and the Teacher) comes in steps 3–4.

**Key decisions (all made with you):**
| | |
|---|---|
| Purpose | Calibrate **before teaching** a topic, so no time is spent on what you already know, and the Teacher knows its starting level and which prerequisites to refresh. |
| Step 2 scope | **Standalone**: you start a calibration of one topic yourself. No loop, Planner or Teacher handoff yet. |
| Unit ("node") | A **topic**. Scope = the topic's items linked to the subject as `content`, plus prerequisites from any topic as far down as needed. Items from other courses in the same topic are left out. |
| Levels | Per item, **each level stored separately**: 1 **känner till** (can state it), 2 **förstår** (why / when it applies), 3 **kan tillämpa** (can use it on problems). Values: reached / not reached / untested. Proofs are **not** a level; they come with the flashcards (step 6, Lin_Alg-style). |
| Search | **Top-down** from the target, descending into prerequisites only where you don't know something. |
| Inference | When you show you know an item, its untested prerequisites get the same levels, marked **härledd** (inferred). A later tested answer always overrides an inferred level. |
| Questions per item | **The AI decides**, maximising data quality ("one more question beats being wrong"). |
| Who sets levels | **The Quizzer**, with a tool, plus a short note. The Engine logs every attempt as raw evidence. |
| Re-testing | The AI decides from the date, basis (tested/inferred) and evidence. |
| Questions | **Generated fresh**, grounded in the item's note, its sources and the past exam parts tagged with it. Every asked question is stored with its attempt. |
| Card | 3–5 options + **Vet inte** + a **confidence slider 0–100 %** that has no default (you must move it), then **Svara**. The item/level is **hidden until you've answered**. After answering: right/wrong + the correct option, and **"Varför?"** reveals a short explanation. **Fel i frågan** (optional comment) excludes the attempt. The chat input is locked while a card is open. |
| Vault output | Item frontmatter `mastery` (the 3 levels) + `assessed`. `## Svårigheter` becomes a **generated block**, rendered from Supabase. You change it by asking an agent: add / edit / resolve / delete. Resolved difficulties are shown ~~struck through~~ with their dates. `Lärt mig` stays for the Teacher. |
| End of run | The run is stored in Supabase with a **summary** (what you know, the frontier, a suggested start for the Teacher), which is shown in the chat. |
| Interruptions | Levels are saved item by item. A run left unfinished (chat closed) is **resumed** next time you calibrate the same topic. "Nu räcker det" ends it with a summary of what was covered. |
| Model | **Opus 5.5, thinking medium**. |

**Worth your attention:**
1. **The graph is still the test import** (53 items, 9 topics, 2 exams). A calibration on it will be thin and will miss prerequisites that just haven't been extracted yet. Taylorutveckling (8 items) and Differentialekvationer (15 items) are already usable for testing. The full TMA976 import (F10) is independent of this step: you can start it any night.
2. **Inference is transitive** (confirmed): knowing item X marks *all* untested prerequisites below X with the same levels as inferred. In practice, one good answer high up can mark a lot as inferred. The Quizzer is told to re-test inferred levels when it matters.
3. **`## Svårigheter` becomes generated** (your choice). Anything you type directly inside its engine block in Obsidian will be overwritten. Text you write *outside* the block, in the same section, is kept.
4. **Opus per question** means a few seconds' wait after each answer, and a 30-question run uses a noticeable part of your quota. The model is one frontmatter line, so it's easy to switch to Sonnet later.
5. **Uncommitted Engine changes** from the `# Notes`/`# Prompt` split (`README.md`, `server/src/vault/agents.ts`) are still in the working tree. I'll commit them first, as a separate commit, unless you say otherwise.

---

## Goal / done when
1. Pick **Quizzer** in the web app and write "Kalibrera Taylorutveckling". Question cards appear and the Quizzer works top-down.
2. Answer with options / Vet inte / the slider, try "Varför?" and "Fel i frågan".
3. At the end: a summary in the chat. In Obsidian, the item notes have `mastery` frontmatter and a `Svårigheter` block. In Supabase: the run, the attempts and the mastery rows.
4. Close the chat mid-run, start a new Quizzer chat with the same topic, and it continues.

## Prerequisites (user actions)
- [ ] Apply `supabase/migrations/0003_quizzer.sql` in the Supabase SQL editor (after it's written).

## A. Vault changes

### A1. `Agent/Quizzer.md` (first draft by the AI; you own and edit it)
Frontmatter:
```yaml
model: claude-opus-5-5
thinking: medium
tools: [list_subjects, get_subject, list_graph, get_item, get_item_exam_parts,
        start_calibration, ask_mcq, set_mastery, finish_calibration,
        add_difficulty, edit_difficulty, resolve_difficulty, delete_difficulty]
skills: []
```
`# Notes`: purpose (pre-teaching calibration, part of the planned topic loop), and the decisions above in short form.
`# Prompt` (English body, all output in Swedish) covers:
- **Start.** Find the subject and topic. Ask if ambiguous; only TMA976 exists now. Call `start_calibration`, which returns the scope and resumes an unfinished run.
- **Search.** Top-down: begin with the topic's highest items (those no other in-scope item builds on). Descend into prerequisites only where a level is not reached. Skip items whose levels are recent and well supported. Re-test old, thin or inferred evidence when it matters.
- **Levels.** Meaning of the 3 levels, with what a good question looks like for each, per item kind (definition / theorem / method). Level 3 questions are small computational variants of the tagged exam parts, with distractors built from typical mistakes.
- **Evidence.** Quality first: ask another question whenever the evidence is unclear (a low-confidence right answer, conflicting answers). Use the confidence values: a right answer with low confidence is weak evidence.
- **Questions.** Swedish, LaTeX math, exactly one correct option, plausible distractors, no hints in the wording. Read the item note (`Sammanfattning` is the user's) and use `get_item_exam_parts` for grounding.
- **Flags.** On "Fel i frågan", read the comment, acknowledge or briefly dispute it, and ask a new question. Flagged attempts don't count.
- **Recording.** Call `set_mastery` as soon as an item is done (levels + a short note). Add a difficulty for each concrete misconception (not for "didn't know it"). Resolve existing difficulties that the answers show are now overcome.
- **End.** On finishing, or when the user says stop: `finish_calibration` with a summary in Swedish: per item what you know, the frontier, prerequisites to refresh, and a suggested start for the Teacher.
- Keep chat text between cards short. No teaching, beyond the explanation stored with each card.

### A2. `Agent/_System.md`
- Quizzer moves to "Active", with a one-paragraph description.
- New section **"Study loop (planned)"**: topic by topic, Planner picks → Quizzer calibrates → Teacher teaches, repeated until the exam.
- The `Kunskap/` description gets the `mastery` frontmatter and the generated `Svårigheter` block.

### A3. Item note format (changes)
```markdown
---
id: …
kind: theorem
topic: "[[Taylorutveckling]]"
prerequisites: [...]
subjects: [TMA976]
aliases: [...]
mastery:
  knows: yes          # yes | inferred | no | untested
  understands: no
  applies: inferred
assessed: 2026-11-09  # latest date any level was set (omitted if all untested)
---
…
## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-09: Blandar ihop villkoren för rot- och kvotkriteriet.
- ~~2026-11-09: Tror att restermen alltid är positiv.~~ (löst 2026-11-20)
<!-- engine:end -->
```
- `mastery` and `assessed` are written on every render. Items that were never assessed get `untested` for all three levels **(tech choice: always present, so it's uniform for Obsidian/Dataview)**.
- The block is empty when there are no difficulties. Existing notes get the block inserted under their empty `## Svårigheter` heading on their next render.

## B. Supabase — `supabase/migrations/0003_quizzer.sql` **(tech choice: exact columns)**
All tables have RLS enabled with no public policies.
```
calibration_runs(id uuid pk, subject_id fk, topic_id fk, status text check in (active, finished),
                 summary text, started_at, finished_at)
                 -- at most one active run per (subject, topic): partial unique index
quiz_attempts(id uuid pk, run_id fk cascade, item_id fk cascade, level int check 1..3,
              question text, options jsonb  -- [string] 3–5
              , correct_index int, explanation text,
              answer_index int null      -- null = "Vet inte"
              , confidence int null check 0..100  -- null for "Vet inte"
              , correct bool null         -- null for "Vet inte"
              , flagged bool default false, flag_comment text,
              asked_at timestamptz, answered_at timestamptz, answer_ms int)
item_mastery(item_id fk cascade, level int check 1..3, reached bool,
             basis text check in (tested, inferred), note text,
             run_id fk set null, attempt_ids uuid[], assessed_at timestamptz,
             pk(item_id, level))          -- no row = untested
item_difficulties(id uuid pk, item_id fk cascade, text, run_id fk set null,
                  created_at, updated_at, resolved_at null)
```
- Only answered (or flagged) cards are stored. A card that is aborted is not **(tech choice)**.
- `answer_ms` (time from the card being shown to the answer) is logged as cheap extra evidence. It isn't used yet **(tech choice)**.

## C. Server (`server/src/`)

### C1. Interactive tool context (`tools/registry.ts`, `ws.ts`) **(tech choice)**
- `ToolContext` gets an optional `ui: { askMcq(card): Promise<McqAnswer>; showResult(id, result) }`, provided by the WebSocket `Connection` for chat sessions. Headless sessions have no `ui`, and `ask_mcq` then returns an error.
- A pending card is rejected when the user presses Stop (tool `signal`), or when the socket closes or the chat is replaced. The run stays `active` → resume.

### C2. Mastery + calibration (`mastery/store.ts`, `mastery/tools.ts`)
- `start_calibration(subject, topic)`:
  - creates a run, or returns the active one for (subject, topic);
  - returns the **scope tree**: the topic's `content` items for the subject and their transitive prerequisites. Per item: id, name, kind, topic, one-line summary, direct prerequisites, the 3 levels (reached / basis / date / note), open difficulties (with ids) and the number of tagged exam parts;
  - for a resumed run, also returns its attempts so far (item, level, right/wrong/vet inte, confidence, flagged).
- `get_item_exam_parts(item, limit?)`: the tagged exam parts. Per part: exam label, number/part, points, `stem_sv`, `text_sv`, `answer_sv`, and a short solution excerpt.
- `ask_mcq(run_id, item, level, question, options[3–5], correct_index, explanation)`:
  - validates the input, sends the card to the web app and waits;
  - stores the attempt, sends the result to the card;
  - returns to the model: the chosen option or "Vet inte", confidence, right/wrong, and the flag comment if any.
- `set_mastery(run_id, item, levels[{level, reached}], note, attempt_ids[])`:
  - writes `basis: tested`;
  - **inference**: for each level set to reached, every transitive prerequisite without a *tested* row for that level gets `reached, inferred` (same run, date). A tested row is never overwritten by inference. A tested "not reached" can overwrite an inferred "reached";
  - re-renders the affected item notes.
- `finish_calibration(run_id, summary)`: sets `finished`, stores the summary and returns it (the chat shows it).
- `add_difficulty(item, text, run_id?)`, `edit_difficulty(id, text)`, `resolve_difficulty(id)` (sets `resolved_at`), `delete_difficulty(id)`. Each re-renders the note.

### C3. Note rendering (`vault/knowledge.ts`)
- `renderItemNow` adds the `mastery` and `assessed` frontmatter and the `Svårigheter` block (open ones first, by date, then resolved ones struck through).

### C4. Graph tools (`graph/tools.ts`) **(tech choice)**
- `merge_items` also moves `item_mastery` (keeping the newer row per level; tested beats inferred), `item_difficulties` and `quiz_attempts` to the kept item.
- `delete_item` relies on the cascades.

### C5. Protocol (`protocol.ts`)
- Server → client: `mcq {id, question, options[]}` and `mcq_result {id, correct_index, explanation, item, level, flagged}`.
- Client → server: `mcq_answer {id, answer_index | null, confidence | null, flag?: {comment}}`.

## D. Web app
- **Card** (new assistant part kind `mcq`, `web/src/McqCard.tsx`), rendered in the chat with Markdown + KaTeX:
  - the question, then the options as buttons (3–5);
  - below them, a **confidence slider 0–100 %** with no initial value ("—" until moved), then **Svara** (enabled once an option is picked and the slider has been moved). **Vet inte** submits directly, without confidence;
  - **Fel i frågan** opens a small comment box + Skicka;
  - keys: `1`–`5` pick an option, `←`/`→` move the slider in steps of 10, `Enter` = Svara.
- **After answering:**
  - your choice is marked right/wrong and the correct option is highlighted;
  - the item and level are shown (e.g. "Rotkriteriet · förstår");
  - a **Varför?** toggle reveals the explanation;
  - after a flag, the card shows "Flaggad" plus the key and the explanation, so you can judge them **(tech choice)**;
  - the card stays in the chat history in this answered state.
- The chat input stays locked during the run, as it is today (Stop is still available).
- `useEngine.ts`: handles `mcq` / `mcq_result` and sends `mcq_answer`.

## E. Other changes
- `README.md` (Engine): migration 0003 and the Quizzer.
- [[learning-system]]: new decisions D24–D38 (below) and the study-loop vision. Mark the "Diagnostic quiz design" open question as decided, mastery as decided in the data-model line, and Step 2 as implemented, once done.
- `TODO.md`: add "Voice answers in the Quizzer (record thoughts by speaking)" next to "Voice mode?".

### Decisions to add to [[learning-system]]
| # | Decision |
|---|---|
| D24 | **Study loop vision**: topic by topic, Planner picks → Quizzer calibrates → Teacher teaches, until mastered/exam-ready. |
| D25 | Quizzer = pre-teaching calibration of one **topic** (the subject's content items + prerequisites as deep as needed). Step 2: started by the user. |
| D26 | Mastery = per item × level (känner till / förstår / kan tillämpa), each reached / not reached / untested, with basis tested/inferred. Global per item (D9). Proofs → flashcards (step 6). |
| D27 | Top-down search. Transitive inference to untested prerequisites, marked inferred; tested always overrides inferred. |
| D28 | The AI decides the number of questions and when to re-test, with quality first. |
| D29 | The Quizzer sets levels via a tool, with a note. The Engine logs every attempt. |
| D30 | Questions are generated fresh, grounded in the item note, its sources and tagged exam parts. All are stored. |
| D31 | MCQ card: 3–5 options, Vet inte, a confidence slider 0–100 with no default, Svara, Fel i frågan (+ comment). Item/level hidden until answered. Feedback = right/wrong + key, explanation on "Varför?". Input locked. |
| D32 | Vault: `mastery`/`assessed` frontmatter. `Svårigheter` = a generated block from `item_difficulties` (add/edit/resolve/delete via agent tools; resolved ones struck through). |
| D33 | A run is stored with a summary (the handoff to the Teacher). Levels are saved per item; an unfinished run is resumable. |
| D34 | Quizzer model: Opus 5.5, thinking medium. |
| D35 | Future: voice answers (record thoughts by speaking). |

## F. Verification (run together with you)
1. Picker shows Quizzer. "Kalibrera Taylorutveckling" → `start_calibration` shows the scope; the first card appears.
2. Card: the keys work; Svara stays disabled until an option is picked and the slider moved; Vet inte submits directly; the item/level is hidden before answering and shown after; Varför? works.
3. Fel i frågan with a comment → the Quizzer responds and asks a new question; the attempt is stored as `flagged`.
4. After a few items: Supabase `quiz_attempts` / `item_mastery` rows are correct. Inferred prerequisites are marked `inferred`. The Obsidian notes show `mastery` and the Svårigheter block.
5. Ask "ta bort/lös svårigheten om …" → the note updates; the resolved one is struck through.
6. Close the tab mid-run → new Quizzer chat with the same topic → it resumes (sees the earlier attempts).
7. "Nu räcker det" → summary in the chat; the run is `finished` with the summary.
8. Edit text outside the `Svårigheter` block in Obsidian → it survives the next render.

## Out of scope for Step 2
The study loop and the Planner/Teacher handoff, calibrating a single item or a week, mastery overviews in topic/subject notes, Obsidian graph colouring by level, voice answers, spaced repetition / decay, proofs, SymPy checking, laptop test.
