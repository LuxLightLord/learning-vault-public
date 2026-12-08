# Plan: new teaching flow (förklara → förstå → drilla → tenta) — APPROVED 2026-11-13

## Overview (read this)
- **Goal:** each item gets a clear, fixed order of phases instead of today's Socratic-first teaching:
  1. **Förklaring:** the Teacher first gives you everything you need for the item in one structured message: the statement in the course notation with a source, intuition (what it means and why it holds), the method steps with the *why* of each step, typical mistakes (including your open difficulties), and the connection to prerequisites and earlier items. **No worked example.** It ends with "Frågor, eller ska vi testa?" and **waits** while answering your questions.
  2. **Förståelse:** MCQ cards (the Thoughtbox as today, optional), plus exercises that **build up in small steps** so that you work out the method yourself. This tests the *what* and the *why*, not recall.
  3. **Drill (only when needed):** at the end of an item, the Teacher recommends drilling or not (usually yes for calculation techniques). The item-done box always has **"Drilla \<item>"** and **"Nästa item"**, with the recommended one highlighted and one sentence explaining why. Drilla switches **the same chat** to the Driller at **Lätt**. You step up the levels yourself and press **"Tillbaka till Teachern"** when you trust your math. There is no target or requirement.
  4. **Tenta (per topic):** **1–2 real, unseen, non-reserved exam problems** that cover the topic **replace the final mixed check**. Real exam parts are **no longer used during the items** (only as models), so they stay unseen for this check. If the topic has no exam problems, a generated exam-level problem is used.
- **Unchanged:** calibration (Quizzer) before teaching, lesson plan approval, a fresh session per item, mastery/difficulty recording, reopening weak items after a failed final check, the Driller's behaviour, no phase indicator in the UI.
- **Behaviour change to notice:** today the next item starts **automatically** after `complete_item`. Now it waits for your button press (Nästa item / Drilla).
- **Engine work:** `complete_item` gets a drill recommendation; a new item-done box with two buttons; switching roles inside one chat (Teacher ⇄ Driller); a "Tillbaka till Teachern" button in the drill bar; drill runs linked to the teaching run (**migration `0011_teaching_drill.sql`**, applied with `npm run migrate`); a new tool `get_topic_exam_problems`.
- **Teacher prompt = example + short rules** (T15–T19): the *how* of an item is shown by a one-shot example, **`Agent/_TeacherExample.md` (drafted; please read it and tweak it in Obsidian)**. It is a full transcript of the item *Karakteristisk ekvation*: explanation → a question → two MCQs (one wrong, with a comment) → stepwise exercises with one mistake and a guiding question → mastery → `complete_item` with a drill recommendation. `Agent/Teacher.md` keeps only short rules for what the example can't show (start/resume, the phases in one line each, objections, recording, the tenta check, tool details). It is included through a new frontmatter key `examples:` and wrapped as `<example>`.
- **Vault work:** the example note (drafted), a shorter `Agent/Teacher.md` (outline in §4.1), small edits to `Agent/Driller.md`, `Agent/_System.md` and `Plans/learning-system.md` (D53).
- **Please check:**
  1. `Agent/_TeacherExample.md`. This is now the core of the change. Edit anything that doesn't read like the lesson you want.
  2. **Mastery from the Driller:** drill results in teaching count exactly like a normal drill (Medium+ → level 3).
  3. A drill linked to teaching **doesn't** end the item. The item is already done when you press Drilla.
  4. **Honest note:** an explanation you have just read feels clearer than it is (the fluency illusion). Phase 2 is the protection, so the prompt tells the Teacher to test *why* and *what if* rather than restating the explanation. Also, with no target for the drill, "feeling sure" decides when you stop. You chose that knowingly, and a guide can be added later.
  5. **Copying risk:** with one example, the model tends to copy its length, number of cards and phrasing. The example says it is an illustration, not a template. If lessons start to look like clones of it, add a second, short example of another kind (a theorem).
  6. **Found while drafting:** the `ode` answer type couldn't check initial conditions, so a wrong particular solution could pass. It gets an optional `conditions` field (§3.4, T20). Then the feedback names the failing condition, e.g. "uppfyller inte $y'(0)=0$".

---

## 1. Decisions (Q&A 2026-11-13)
| # | Question | Decision |
|---|---|---|
| T1 | Unit of the phases | Per item: förklaring → förståelse → (drill). Tenta per topic. |
| T2 | Drill mechanism | Hand off to the Driller, only for items that need it (generally calculations). |
| T3 | Who decides drill | The Teacher, at the end of each item. |
| T4 | Drill exit | You decide; you step through the levels yourself. No target. |
| T5 | Explanation content | Statement/definition, intuition and why, method steps with the why, typical mistakes, connection to prerequisites. No worked example. |
| T6 | First example | None. Exercises build up in small steps so you work it out yourself. |
| T7 | Thoughtbox on MCQ | As today (optional, no extra prompt). |
| T8 | Final check | 1–2 real unseen exam problems replace the mixed check; generated if none. Real exam parts aren't used during the items. |
| T9 | Calibration | Keep as today. |
| T10 | After the explanation | The Teacher waits for questions / "kör". |
| T11 | Item-done box | Both buttons always, the recommended one highlighted with a reason. |
| T12 | Drill start level | Lätt. |
| T13 | Where the drill runs | In the same chat (role switch with a divider). |
| T14 | Phase indicator | Not now. |
| T15 | Teacher prompt style | A one-shot example + short rules for what the example can't show. |
| T16 | Example scope | One full item through all phases. |
| T17 | Example item | Karakteristisk ekvation (linear 2nd-order ODE, constant coefficients). |
| T18 | Authoring | The AI drafts it, the user tweaks it. |
| T20 | Initial conditions | Add `conditions` to the `ode` answer type (feedback names the failing condition). |
| T19 | Location / test | Own note `Agent/_TeacherExample.md`, included; just switch and compare by feel (git keeps the old prompt). |

Items marked **(tech choice)** below were picked by the AI. Approving the plan approves them too.

## 2. Flow in detail
1. Starta → calibration if needed → the Teacher proposes a lesson plan → you approve it (as today).
2. Per item, in a fresh Teacher session:
   - **Förklaring** (one message, sources read first) → "Frågor, eller ska vi testa?" → Q&A until you say go.
   - **Förståelse:** MCQ cards (levels 1–2) and stepwise exercise cards (level 3 evidence), one at a time, adaptive. Guided derivation lives here: when you are stuck, the next card or question is a smaller step.
   - `set_mastery`, then `complete_item(run_id, item, summary, drill, drill_reason)`.
   - The turn ends. The **item-done box** shows "✓ \<item> klar", the reason, and [Drilla \<item>] [Nästa item] (or [Till tentan] after the last item), with the recommended one highlighted.
1. **Drilla:** a divider "Drill: \<item> · Lätt" appears; the chat continues as the Driller (`start_drill` with `teaching_run_id`). The drill bar shows the level selector, Nästa uppgift and **Tillbaka till Teachern**.
2. **Tillbaka till Teachern** / **Nästa item:** a divider with the next item; a fresh Teacher session starts the next item. `start_teaching` lists the drills linked to the run (item, number of cards per level, right/wrong), so the Teacher knows how the drill went.
3. After the last item: **Tenta.** The Teacher calls `get_topic_exam_problems`, picks 1–2 unseen problems that together cover the topic best (or generates one), and asks their parts as exercise cards with `exam_problem_id`. If it goes well: `finish_teaching(done: true)`. If not: reopen the weak items (as today).

## 3. Engine changes (`E:\Learning\Engine`)
### 3.1 DB — `supabase/migrations/0011_teaching_drill.sql` (tech choice)
```sql
alter table public.drill_runs
  add column teaching_run_id uuid references public.teaching_runs(id) on delete set null;
create index drill_runs_teaching_run on public.drill_runs (teaching_run_id);
```
Apply with `npm run migrate -- --apply` (check the runner's exact flags first).

### 3.2 Server
- `teaching/tools.ts` · **complete_item**: new required params `drill: boolean` ("recommend drilling this item") and `drill_reason: string` (one Swedish sentence). It **no longer calls `requestFreshSession`**. It returns details `{ run_id, subject, topic, item_id, item, drill, drill_reason, next_label }` for the item-done box. Result text: "… End your turn now with at most one short sentence; the user chooses Drilla or Nästa item."
- **start_teaching**: a new section "## Drills in this run" (per linked drill run: item(s), cards per difficulty, right/partial/wrong). Remove "real exam part" wording from "Next:"; when all items are done: "Next: the final exam check (get_topic_exam_problems)."
- **New tool `get_topic_exam_problems(run_id)`** (in `teaching/tools.ts`, Teacher only): the non-reserved exam problems that have ≥1 part tagged with an item of the run's plan (not skipped). Grouped per problem: exam label, problem number, stem, all parts (exam part id, part, points, text, tagged items, answer, short solution excerpt), total points, and **seen** = whether any part already has an exercise attempt (any run). Unseen first, then by how many plan items they cover.
- `teaching/drill.ts` · **start_drill**: optional `teaching_run_id`; stored on the drill run. When given, each item block also shows the teaching run's item summary for that item (what was just taught).
- `teaching/store.ts`: `createDrillRun(..., teachingRunId?)`, `drillsOfTeachingRun(runId)` with attempt counts.
- `ws.ts`:
  - `SessionSeed` drill gets optional `teaching_run_id`; seed prompt: `Drilla <item> [id] (<subject>) · nivå: Lätt · efter undervisning [<run id>]` (the Driller passes the run id on).
  - New client message **`switch`** `{ seed }`: within the current chat (keepChat), sends `context_reset` with a label and starts the seed's role. Used by Drilla (`kind: drill`), Nästa item and Tillbaka till Teachern (`kind: teach`). Allowed only when idle.
  - Remove the `freshSession` / `requestFreshSession` auto-continue path (and from `tools/registry.ts`) (tech choice: the buttons replace it).
- `vault/agents.ts` (tech choice): a new frontmatter key **`examples:`** (list of `Agent/<name>.md`), loaded like `include:` (only the `# Prompt` part) but wrapped as `<example name="…">…</example>` and placed after the role body and includes.
- `protocol.ts`: the `switch` message; the `teaching_run_id` on the drill seed.

### 3.3 Web
- **Item-done box** (rendered from the `complete_item` tool_end details, like the summary boxes): "✓ \<item> klar", `drill_reason`, buttons [Drilla \<item>] and [Nästa item: \<next_label>] / [Till tentan]. The recommended button is primary, the other secondary. Buttons are active only on the **latest** box and when idle (a reopened chat keeps working).
- **Drill bar**: the drill is found from the last `start_drill` **after the last context_reset** (so it disappears when going back to the Teacher). When the drill has a `teaching_run_id`, the bar also has **Tillbaka till Teachern**.
- `useEngine.ts`: `switchTo(seed)`.
- The divider (`context_reset`) is shown as today, with labels "Drill: \<item> · Lätt" / "\<next item>" / "Tenta".

### 3.4 SymPy checker: initial conditions for `ode` (T20)
- `sympy/checker.py` · `check_ode`: optional `spec.conditions`, a list of strings `y(a)=b`, `y'(a)=b`, `y''(a)=b` (the function name from `function`; the point and value parsed as expressions). They are checked **after** the substitution check passes: differentiate the answer k times, substitute `var = a`, and compare with `b` (symbolic, then numeric as in `compare`). The first failing condition → `incorrect`, note `"uppfyller ekvationen men inte y'(0)=0"`. All hold → `correct`, note `"uppfyller ekvationen och villkoren"`. Undecidable → `undecided`.
- Conditions only make sense with `particular: true`. Validation (`validateSpec`/the Python spec check): conditions without `particular` → an error for the model; a condition that doesn't parse → an error.
- `server/src/sympy/checker.ts`: `conditions?: string[]` on the ode spec. `teaching/tools.ts` `specSchema`: `conditions` (description: "ode: initial conditions like y(0)=1, y'(0)=0; use with particular: true"). `buildSpec` passes it on.
- Tests: add cases to the checker's existing tests (if any; otherwise a short script): `2e^x - e^(2x)` correct for `y''-3y'+2y=0, y(0)=1, y'(0)=0`; `e^x` incorrect (fails `y'(0)=0`); `-e^x+2e^(2x)` incorrect.
- Also update the Driller's card-rule line (it lists the answer types) and the Quizzer is unaffected (MCQ only).

## 4. Vault changes
### 4.1 `Agent/Teacher.md` — example + short rules
Frontmatter: add `get_topic_exam_problems` to `tools`, and `examples: [_TeacherExample]`.

The prompt keeps **only what the example can't show**. Outline (the implementer writes it from today's text, shortened):
- **Intro + goal** (as today, 3–4 lines): transferable understanding; Swedish; thinking isn't shown.
- **The phases** (one line each, then "see the example for how this looks"):
  - *Förklaring:* read the item and its sources first; one structured message with the headings Vad säger den / Intuition / Metod (methods only) / Vanliga fel / Koppling; compact, no worked example; end with "Frågor, eller ska vi testa?" and wait.
  - *Förståelse:* MCQs that test the why and the when (not wording from the explanation); exercises that build up in small steps; when stuck, a smaller step or one guiding question, and a full explanation only after two tries or "vet inte".
  - *Item end:* `set_mastery` → decide on drill (usually yes for calculation techniques with many steps, usually no for definitions/theorems) → `complete_item(..., drill, drill_reason)` → at most one sentence. You never start the next item.
- **Start / resume** (today's §2, unchanged apart from: the user moves between items with buttons).
- **Card rules** (today's §4, kept since they are mechanics): MCQ rules, the answer types, the needs_judgement rule, Thoughts, comments as visible text, objections. Edits: real exam parts only in the tenta check; **new line in the ode bullet:** "`conditions` (e.g. `["y(0)=1", "y'(0)=0"]`) for initial-value problems, together with `particular: true`."
- **Recording** (today's §5, unchanged).
- **Tenta check** (new §7): when all plan items are done, call `get_topic_exam_problems(run_id)`. Pick 1–2 unseen problems that together cover the topic best (about one exam problem's worth of points each). Ask each part as an exercise card with its `exam_problem_id`, keeping the original text. If there is no unseen problem, generate one at exam level and say so. Use the run's drills when judging weak items. Then as today: done → `finish_teaching(done: true)`; weak → reopen with `set_lesson_plan(..., reopen)`; stop → `finish_teaching(done: false)`.
- **Removed:** today's §3 (teaching an item, now phases + example) and the "mixed, adaptive / derive first" wording.

Notes part: update the decisions list (phases, example-driven prompt, D53). Reword "Exam drilling is out of scope" to "exam-week drilling is out of scope".

### 4.1b `Agent/_TeacherExample.md` — drafted
Already written (draft 2026-11-13); the user tweaks it in Obsidian. The `_` prefix keeps it out of the agent picker.

### 4.2 `Agent/Driller.md`
- §1 Start, add: "When the start line ends with `efter undervisning [<run id>]`, pass it as `teaching_run_id` to `start_drill`. The item was just taught: its teaching summary is in the item block. The user steps up the levels and goes back to the Teacher with a button: don't suggest stopping or going back."
- Notes: drills can be started from the Teacher's item-done box (same chat).

### 4.3 `Agent/_System.md`
- **Study loop:** "… then the Teacher teaches it item by item: an explanation, an understanding check and, for calculation techniques, an optional drill with the Driller in the same chat. The topic ends with a tenta check on real, unseen exam problems; the Teacher marks the node done when it goes well."
- **Roles · Teacher:** rewrite in the same terms (explanation first, then MCQ/stepwise exercises, drill recommendation, tenta check).
- **Roles · Driller:** add "also started from the Teacher after an item".

### 4.4 `Plans/learning-system.md`
- Add **D53**: "Teaching flow per item: förklaring → förståelse → optional drill (Teacher recommends, the user chooses, same chat, Lätt); the topic ends with 1–2 real unseen exam problems replacing the mixed final check; see [[teaching-flow]]." Note that it amends D42 (mixed adaptive style → explanation first) and D41 (the final mixed check).
- `My notes.md`: tick "Teacher gives an explanation of everything first?" (ask the user first; it's their note).

## 5. Out of scope
- A phase indicator in the UI (T14).
- Optimising the explanation format (e.g. a separate lesson card or document).
- A drill target or progress guide (T4).
- Distilling `Good teacher.md` into a prompt example (a separate task; it fits phase 2's style well).

## 6. Done when
- An item runs explanation → wait → MCQ + stepwise exercises with no real exam parts → item-done box with the recommendation.
- Drilla switches the same chat to the Driller at Lätt with a divider; Tillbaka till Teachern starts the next item; a reloaded chat keeps its working buttons and drill bar.
- `start_teaching` shows the linked drills.
- After the last item, the Teacher asks 1–2 unseen real exam problems (or a generated one) and finishes or reopens.
- The drill runs have `teaching_run_id` set in Supabase.
