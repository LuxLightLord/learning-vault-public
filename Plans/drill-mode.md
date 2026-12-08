# Plan: drill mode (Driller) — APPROVED 2026-11-13

## Overview (read this)
- **Goal:** drill the items you choose at a level you choose. Pick one or more items and a difficulty (**Lätt / Medium / Svår / Tenta**). A card is generated, you answer it, you get feedback, and a **Nästa uppgift** button gives you the next card.
- **New chat role `Agent/Driller.md`** (Opus 5.5, thinking medium). It runs in the normal chat, so it can **ask you a follow-up question when you make a small mistake**, and you can write to it (ask why, object to a key).
- **Cards:** mostly **exercise cards** (the existing ones: 1–6 answer parts, SymPy check, AI judging, Thoughtbox). It may use **MCQ cards** for conceptual checks. **Every card is newly generated.** Your recent attempts and difficulties on the items are only used to aim at weak spots and to avoid repeats. **Real exam parts are never asked**, not even at Tenta. They are only used as models.
- **Difficulties (please check the wording):**
  - **Lätt:** one or two steps, a direct use of the item, simple numbers.
  - **Medium:** a standard textbook exercise with a few steps.
  - **Svår:** several steps or a non-routine twist. It may combine the item with its prerequisites.
  - **Tenta:** generated at exam level, modelled on the item's past exam parts (style, scope, points).
- **Several items:** the agent decides. Most cards practise one item and it weighs the selection towards weak items. It combines items when that's natural, more often at Svår/Tenta.
- **After a card:**
  - **Right:** no comment, or one sentence if your thoughts show a lucky guess.
  - **Small mistake:** **one short follow-up question** to check whether it was a slip or a gap.
  - **Clear miss / Vet inte:** a short explanation of the key idea, optionally followed by a question.
  - Then it ends its turn.
- **Nästa uppgift bar** (under the chat, in drill chats): it has a **difficulty selector** and the **Nästa uppgift** button. The button works **whenever the agent is idle**. Pressing it skips an open follow-up question. Changing the level applies from the next card. The items stay fixed; start a new drill to change them.
- **Starting a drill (3 ways):**
  1. **Node side panel:** a checkbox on each item (none checked at the start), a difficulty selector and **Drilla** (enabled when at least 1 item is checked).
  2. **Drill panel:** a **Drilla** button in the graph pane header. It lists all the course's items grouped by topic (start layer included), with checkboxes, "markera alla" per topic, level dots, difficulty and **Starta drill**.
  3. **Picking "Driller" in the agent picker** opens that drill panel (it expands the graph pane if it's collapsed). The chat starts only when you press Starta drill.
  - The difficulty selector **remembers the last level you used** (Medium the first time).
- **Learning state:** the Driller **sets mastery and adds/resolves difficulties** like the Teacher. Attempts are stored and count for the pause reminder (points per card as today).
- **A drill is a light "run":** it stores the items, the start level and the time, and links its cards/attempts. There is **no end summary and no resume**. Every drill starts fresh.
- **Speed:** with Opus medium, a new card may take ~20–60 s (accepted; no prefetching in this plan).
- **DB:** new migration **`0010_drill.sql`**, which **you apply by hand** in the Supabase SQL editor.
- **Things to check when approving:**
  1. The difficulty definitions above, and the Driller prompt in §6, especially its guidance on mastery levels: Lätt mostly counts as evidence for levels 1–2, and level 3 needs Medium or harder.
  2. "Real exam parts are never asked in drills" is my reading of "Tenta = generated only", extended to all levels. They stay for the Teacher's checks (and for the reserved exams).
  3. The Engine repo has **uncommitted work** (exercise-multi-answer). Commit it first. This plan touches the same files (`teaching/tools.ts`, `ws.ts`, `useEngine.ts`). The approved-but-unimplemented [[chat-persistence]] plan also touches `ws.ts`/`useEngine.ts`. Whichever is built second must merge with the first; I suggest building drill mode first.
  4. A long drill keeps one pi session, so its context grows with each card. That's fine for dozens of cards. If it gets slow, a fresh session every N cards can be added later.

---

## Decisions (Q&A 2026-11-13)
| # | Question | Decision |
|---|---|---|
| R1 | What is "type"? | The item(s) to drill. The card format is chosen by the agent. |
| R2 | How does it run? | In the chat, as a new agent role, so it can probe small mistakes. |
| R3 | Selectable items | Any item of the course (course + start layer). |
| R4 | Where to pick | Both the node side panel and a cross-topic drill panel. |
| R5 | Tenta | Generated only, modelled on exam parts. |
| R6 | Several items | The agent decides: mostly one per card, combining when natural. |
| R7 | Learning state | Sets mastery and adds/resolves difficulties. |
| R8 | Card types | Exercise and MCQ cards. |
| R9 | Nästa uppgift | Shown whenever the agent is idle; it skips an open follow-up. |
| R10 | Change level mid-drill | Yes, with a difficulty selector next to the button. The items stay fixed. |
| R11 | Model | Opus 5.5, thinking medium. |
| R12 | Waiting for a card | Accepted; no prefetch. |
| R13 | Run | A light run with no summary and no resume. |
| R14 | Reuse | Always new cards; the history is only input. |
| R15 | Drill panel location | A Drilla button in the graph pane header opens a side panel. |
| R16 | Node panel quick start | Item checkboxes (none checked), a difficulty selector and Drilla. |
| R17 | Name | Driller |
| R18 | Picker → Driller | Opens the drill panel first, then the chat starts. |
| R19 | After a card | Probe small mistakes, otherwise brief. |
| R20 | Default level | The last used level, Medium the first time. |

Items marked **(tech choice)** were picked by the AI. Approving the plan approves them too.

## Details

### 1. Migration `E:\Learning\Engine\supabase\migrations\0010_drill.sql`
```sql
-- Drill mode: light drill runs; drill links + difficulty on exercises/attempts/mastery/difficulties.
-- Apply by hand in the Supabase SQL editor (after 0009).
create table public.drill_runs (
  id uuid primary key default gen_random_uuid(),
  subject_id uuid not null references public.subjects(id) on delete cascade,
  item_ids uuid[] not null,
  difficulty text not null check (difficulty in ('easy', 'medium', 'hard', 'exam')),  -- start level
  started_at timestamptz not null default now()
);
alter table public.drill_runs enable row level security;

alter table public.exercises
  add column drill_run_id uuid references public.drill_runs(id) on delete set null,
  add column difficulty text check (difficulty in ('easy', 'medium', 'hard', 'exam'));
alter table public.exercise_attempts
  add column drill_run_id uuid references public.drill_runs(id) on delete set null;

alter table public.quiz_attempts
  add column drill_run_id uuid references public.drill_runs(id) on delete cascade,
  add column difficulty text check (difficulty in ('easy', 'medium', 'hard', 'exam'));
alter table public.quiz_attempts drop constraint quiz_attempts_one_run;
alter table public.quiz_attempts
  add constraint quiz_attempts_one_run check (num_nonnulls(run_id, teaching_run_id, drill_run_id) = 1);
create index quiz_attempts_drill_run on public.quiz_attempts (drill_run_id);
create index exercise_attempts_drill_run on public.exercise_attempts (drill_run_id);

alter table public.item_mastery add column drill_run_id uuid references public.drill_runs(id) on delete set null;
alter table public.item_difficulties add column drill_run_id uuid references public.drill_runs(id) on delete set null;
```
- **(tech choice)** The DB keys are `easy/medium/hard/exam`. The UI and the prompt use **Lätt/Medium/Svår/Tenta**.
- **(tech choice)** The difficulty is stored **per card** (`exercises.difficulty`, `quiz_attempts.difficulty`), because it can change during a drill. `drill_runs.difficulty` is only the start level.

### 2. Server: runs
- **`teaching/store.ts`:**
  - Extend the run union used by `getAnyActiveRun` / `getAnyRun` / `runColumns` with drill runs. `runColumns` returns `{run_id, teaching_run_id, drill_run_id}`.
  - A drill run is always "active" (it has no status).
  - Add `createDrillRun(subjectId, itemIds, difficulty)` and `getDrillRun(id)`.
- **Mastery tools (`ask_mcq`, `set_mastery`, `add_difficulty`, …):**
  - They accept a drill run id through `getAnyActiveRun`.
  - `ask_mcq` gets an optional `difficulty` (`Lätt|Medium|Svår|Tenta`). It is **required for drill runs** and rejected for the other runs. It's stored in `quiz_attempts.difficulty`.
- **`ask_exercise`:**
  - Use `getAnyActiveRun` instead of `getActiveTeachingRun`, but reject calibration runs.
  - Same `difficulty` rule as `ask_mcq`.
  - For drill runs, `exam_problem_id` is **rejected** ("drills never use real exam parts").
  - Insert `drill_run_id` (exercise and attempt) or `teaching_run_id`.
- **New tool `start_drill(subject, items[], difficulty)`:**
  - It resolves the items (ids or names; they must belong to the subject's graph, start layer included) and creates the drill run.
  - It returns:
    - the run id and the difficulty;
    - per item: the name, kind, topic, summary (from the note), levels 1–3, open difficulties (with ids), the number of exam parts, and the **last 10 attempts on that item across all runs** (date, card type, difficulty if any, the problem/question clipped to ~150 chars, the result);
    - the item's direct prerequisites (names + levels), for Svår.
  - `details: { run_id, subject, difficulty, items: [names] }` tells the web app that a drill has started.

### 3. Server: protocol and `ws.ts`
- `SessionSeed` becomes a union. A new variant `{ kind: "drill"; subject; items: string[] (item ids); difficulty: DrillDifficulty }` is added, with `DrillDifficulty = "easy" | "medium" | "hard" | "exam"`.
- `SEED_AGENT.drill = "Driller"`. The seed prompt is `Drilla <item names, comma-separated> (<subject>) · nivå: <Lätt|Medium|Svår|Tenta>`, with the item ids in brackets after the names so the agent can pass them to `start_drill` unambiguously **(tech choice)**. Example: `Drilla Integrerande faktor [uuid], … (TMA976) · nivå: Medium`. The server resolves the names from the ids.
- **New client message** `{ type: "drill_next"; difficulty: DrillDifficulty }`:
  - It is only valid when the current chat's agent is Driller and no turn is running.
  - The server sends the prompt `Nästa uppgift · nivå: <Svenska>` (shown as a small system line, like the auto prompt) **(tech choice: the server composes the text so the wording is always the same)**.

### 4. Web
- **`DrillPicker` component** (shared by both entry points):
  - The item list with checkboxes and level dots, grouped by topic, plus a "markera alla" toggle per topic.
  - A segmented difficulty selector (Lätt / Medium / Svår / Tenta).
  - The start button.
  - The last level is stored in `localStorage` (`engine.drillDifficulty`, default `medium`).
- **`NodePanel`:**
  - Checkboxes on the item rows (none checked when the panel opens or the node changes).
  - Below the list: the difficulty selector and **Drilla**, which is disabled until at least 1 item is checked. It starts the seed `{kind: "drill", subject, items, difficulty}` and asks for confirmation if a turn is running, as Starta does.
- **`GraphPane`:**
  - A **Drilla** button in `graph-head`. It opens a `DrillPanel` in the side-panel slot (it replaces the node panel while open; selecting a node closes it).
  - The panel lists all graph nodes (topics) in graph order, with the start layer first, and **Starta drill**.
- **Agent picker:**
  - Choosing "Driller" does **not** start a chat. It opens the drill panel and expands the graph pane if it's collapsed. The picker then shows the current agent again.
  - The remembered "wanted agent" is never set to Driller, so a reload doesn't start an empty Driller chat **(tech choice)**.
- **Drill bar** (in the chat footer, above the composer):
  - It's shown when the current chat's agent is Driller and a `start_drill` tool call has ended OK in this chat.
  - It holds the difficulty selector (initialised from the `start_drill` details, then the user's choice, which also updates `engine.drillDifficulty`) and **Nästa uppgift**.
  - The button is disabled while a turn is running or while disconnected. Pressing it sends `drill_next`.
  - The bar shows the drilled item names in small muted text.

### 5. Vault
- New `Agent/Driller.md` (§6).
- `Agent/_System.md`:
  - Add Driller under **Active** roles: "**Driller**: drills items the user picks at a chosen difficulty (Lätt/Medium/Svår/Tenta) with freshly generated exercise and MCQ cards; probes small mistakes with a follow-up question; records mastery and difficulties."
  - Add one sentence to the Study loop section: drills can be started from the graph at any time.
- `Plans/learning-system.md`:
  - Add a row: **D52 — Drill mode (Driller)**, see [[drill-mode]].

### 6. `Agent/Driller.md` (draft, please review)
```markdown
---
model: claude-opus-5-5
thinking: medium
tools: [get_item, get_item_exam_parts, read_document, start_drill,
        ask_mcq, ask_exercise, judge_exercise, set_mastery,
        add_difficulty, edit_difficulty, resolve_difficulty, delete_difficulty]
skills: []
---
# Notes
- **Purpose:** drill the items the user picks, at the difficulty they pick, with freshly generated cards; probe small mistakes with a follow-up question. Plan: `Plans/drill-mode.md`.
- Started from the course graph (node panel or drill panel) with a seeded prompt; "Nästa uppgift" (with the current level) is sent by the app's button.
- Never asks real exam parts (models only). No summary, no resume.
- Model: Opus, thinking medium. Body in English; all output to the user is Swedish.

# Prompt
You are the **Driller**. You drill the items the user picked, at the difficulty they picked, one card at a time. **All output to the user is in Swedish.** Anything the user should read must be chat text: your thinking is not shown to them.

## 1. Start
- The app starts the chat with "Drilla <items> (<subject>) · nivå: <level>". Call `start_drill(subject, items, difficulty)` with the item ids from that line. It returns the run id, the items with summaries, levels, open difficulties, exam-part counts, recent attempts, and their prerequisites.
- Then ask the first card right away, without any introduction.

## 2. Difficulty
- **Lätt**: one or two steps, a direct use of the item, simple numbers.
- **Medium**: a standard textbook exercise with a few steps.
- **Svår**: several steps or a non-routine twist; may combine the item with its prerequisites.
- **Tenta**: exam level. Model it on the item's past exam parts (`get_item_exam_parts`: style, scope, typical traps, points). Never ask a real exam part itself; always write a new one.
- The level in the latest "Nästa uppgift · nivå: …" line applies. Pass it as `difficulty` on every card.

## 3. Choosing the next card
- One card per turn. Mostly one item per card. Weigh the choice towards items with low levels, open difficulties or recent mistakes. Combine items when it's natural, more often at Svår and Tenta.
- Every card is new: vary the setting, numbers and the angle. Don't repeat a problem from the recent attempts or from this chat.
- **Exercise cards** (`ask_exercise`) are the default. Use **MCQ cards** (`ask_mcq`) for conceptual checks (a definition, a theorem's conditions, why a step works), mostly at Lätt and Medium.
- Follow the course's notation. Read a source with `read_document` when you are unsure of it.
- Card rules as for the Teacher:
  - Exercise cards: machine-checkable `answer_spec` whenever possible (`expression`, `ode`, `tuple`, `set`, `limit`, `interval`; `text` only when nothing else fits), calculator-style keys, a full Swedish solution, 1–6 parts with labels when there are 2+, and the problem says what form the answer should have.
  - MCQ: 3–5 plausible options, exactly one correct, an explanation of 2–4 sentences.
  - `points` = what the card would be worth on the course exam.
- Check your key before asking. A wrong key wastes the user's time and corrupts the record.
- When parts are **needs_judgement**, judge them **strictly** and call `judge_exercise` for all of them in one call, right away, before writing anything else.

## 4. After a card
The card already shows the result, the key and the solution/explanation. Don't repeat them. Then:
- **Right**: say nothing, or one sentence if the thoughts show a lucky guess or a wrong reason (then ask one short question about it).
- **Small mistake** (a part wrong, a sign, a constant, a slip in one step): ask **one** short follow-up question that tells a slip from a gap (e.g. "Varför blir tecknet negativt här?").
- **Clear miss or Vet inte**: explain the key idea in 2–4 sentences, beyond what the solution shows. You may end with one short question.
- **Thoughts**: use them as evidence, as the Teacher does. A right answer with wrong reasoning is weak evidence, and a wrong answer with mostly sound reasoning shows the failing step. They are a speech transcript: ignore filler words and transcription errors.
- Then **end your turn**. The user answers your question in the chat, or presses "Nästa uppgift". If "Nästa uppgift" comes while your question is open, drop the question and give the next card. If the follow-up showed a gap, you may aim the next card at it.
- If the user objects to a card, reply briefly: acknowledge it or dispute it with the reason. If the key was wrong, the attempt doesn't count.

## 5. Recording
- `set_mastery(run_id, item, levels, note, attempt_ids)` when the evidence for an item is clear, typically after 2–3 cards on it. Record only the levels the cards tested:
  - MCQ conceptual cards → levels 1–2;
  - exercises at **Medium or harder** → level 3 (kan tillämpa);
  - Lätt exercises → mostly evidence for level 2.
  - Set a level to not reached when the user repeatedly fails it.
  - Write a short Swedish note and say which difficulty the evidence comes from.
- `add_difficulty` (one Swedish sentence, with the run id) for each **concrete misconception** a mistake or follow-up reveals, not for a plain slip. `resolve_difficulty` when the user has clearly overcome an open one. Edit/delete only when the user asks; confirm deletions first.
```

### 7. README
- Add a short **Drill (Driller)** section: how to start a drill, the levels, the Nästa uppgift bar, and migration 0010.

## Implementation order
A. Migration `0010_drill.sql`. The user applies it before testing.
B. Server: the run union + `start_drill` + `difficulty`/drill handling in `ask_mcq`/`ask_exercise`/`set_mastery`/difficulty tools, registered in `tools/registry.ts`.
C. Protocol + `ws.ts`: the drill seed and `drill_next`.
D. Web: `DrillPicker`, NodePanel checkboxes + Drilla, GraphPane Drilla button + DrillPanel, agent picker → drill panel, Drill bar.
E. Vault: `Agent/Driller.md`, `_System.md`, `learning-system.md` (D52).
F. README. Typecheck (`npm run build` / `tsc`) both packages.

## Verification (user, after applying 0010)
1. Node panel: check 2 items, pick Medium, press Drilla. A Driller chat starts with the system line "Drilla … · nivå: Medium", and a card appears without any introduction.
2. Answer a card slightly wrong. A follow-up question should appear and the agent waits. Press Nästa uppgift: the next card comes, and the question is dropped.
3. Switch to Tenta in the drill bar and press Nästa uppgift. The card is exam-like and is not a real exam part. In Supabase: `exercises.difficulty = 'exam'`, `drill_run_id` set, `exam_problem_id` null.
4. Drill panel: pick items from 2 topics and start a drill. Agent picker → Driller opens the panel and doesn't start a chat. A reload doesn't start a Driller chat.
5. After a few cards: mastery/difficulties change in the graph (live refresh), and the pause badge counts the points.
6. The Teacher and the Quizzer still work (ask_exercise/ask_mcq in teaching/calibration runs, and `exam_problem_id` in teaching).

## Not in this plan
- Prefetching the next card.
- Resuming a drill and drill summaries.
- Reusing stored exercises (spaced repetition belongs to step 6).
- Changing the items during a drill.
- Automatic level adaptation.
- A fresh session every N cards.
