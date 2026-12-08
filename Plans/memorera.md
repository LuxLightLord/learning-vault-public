# Plan: step 6, Memorera (flashcards + spaced repetition, Grader built in) — APPROVED 2026-11-18

> **Status: IMPLEMENTED 2026-11-18** (Engine commit `b322897`, migration `0013_memorize.sql` applied; vault: `Agent/_Cards.md`, `Agent/_CardsExample.md`, `Agent/CardMaker.md`, `Agent/CardMakerTopic.md`, `Agent/Grader.md` (§1 start line, §7, tools, Notes), `Agent/_System.md`, `Plans/learning-system.md` D58–D62). The uncommitted Engine work (chat scroll, SymPy preview order) was committed first, separately (`411d811`, asked).
>
> **Deviations / decisions made during implementation:**
> - **FSRS-7, not FSRS-6** (asked): ts-fsrs v6.0.0 and the binding both default to FSRS-7 (34 parameters, fractional elapsed days, fast + slow stability); both scheduler and fitting use FSRS-7.
> - **`allowModelOverride: false`** (asked): FSRS-7's model otherwise overrides the learning steps (a new card's Bra jumped to ~5 d, skipping the 1 h "recall twice" step). The **midnight rounding is kept** (asked); FSRS-7 still models the exact elapsed time.
> - **ts-fsrs v6 API:** `DefaultScheduler({version, desiredRetention, learningSteps, relearningSteps, enableFuzz, allowModelOverride, weights})`, `preview()` / `review()` (there is no `repeat`). Two schedulers: steps `['1m']`, and `['1m','1h']` for cards another card builds on. Dates are stored as ISO strings in `cards.fsrs` and turned back into `Date`s before scheduling.
> - **Hard on a new card (ts-fsrs v6):** it stays in learning, 1.5 min with `['1m']` and 30.5 min with `['1m','1h']` (the mean of the two steps). **Bra on a new card** with the single `1m` step graduates at once (as in Anki/Lin_Alg). For a ladder-opening card, the first Bra is the 1 h step and the second Bra graduates.
> - **Comparing old vs new parameters:** `evaluateWithTimeSeriesSplits` scores the training procedure and takes no parameter set, so it can't compare two sets. Both sets are scored with `FSRSBinding(params).evaluate(log)` (log loss) and the lower one is kept, as Anki does. Training items: one per review after a card's first, with the history so far (a schedule reset starts a new sequence); deltaT in fractional days; `cardIds` passed (windowed training).
> - **`@open-spaced-repetition/binding` 0.6.1 on Windows:** loads the native `win32-x64-msvc` build; fitting 1400 fake reviews took ~0.5 s.
> - **`grade_card` takes `card_id` too:** grading runs have no card column, so the tool can't otherwise know which card is graded. The proposed rating isn't a DB column: it is in the tool details (the card pane reads it), and the chosen rating goes into `card_reviews` with `graded_problem_id`. A card grading run is marked finished on each `grade_card` (regrades still work, like other grading runs).
> - **New-card order** (asked, as proposed): week first (items without a week last); within a week the topics take turns (by their place in the course graph, start layer first, then topological, ties by name); within a topic the items in prerequisite order (then by name); each item's cards by position.
> - **Filter kinds** are stored as the four groups (`definition`, `statement`, `proof` = proof_steps + proof, `formula` = formula + method). Default courses: all courses. A card counts for the first chosen course that has its item as **content** (start-layer cards made on explicit request don't show in the filter, as §5.1 says).
> - **`recent`** (every third slot for learning cards) is derived from the last two reviews in `card_reviews` (any card, either machine) instead of session memory. The new-card limit counts cards introduced today across **all** cards (as Lin_Alg).
> - **Learn-ahead** (20 min) skips cards in the 1 h second step (Lin_Alg's `stepped`); a review is never pulled ahead.
> - **`POST /api/memorize/pause`**: `{card_id}` pauses until midnight; `{all: false}` = Ta tillbaka pausade kort (ends every pause). Settings validation: new per day 0–500, retention 0.70–0.97 (no UI for retention yet).
> - **Memorera tab agent:** own storage keys (`engine.chat.memorera`, `engine.agent.memorera`, default CardMaker). The hand-in (Grader) and Fel i kortet seeds don't change the tab's default role. The hand-in's user bubble is built client-side with the same text as the server's first prompt. The hand-in state is kept in `sessionStorage` (`engine.memorize.handin`), so a reload of a finished grading still shows the proposal. A turn that ends without `grade_card` = "Rättningen avbröts" (all four buttons unlocked).
> - **Job re-run** (Försök igen on a failed card job) deletes only that job's **never-reviewed** cards before running again. A card batch finishes (done / failed) when none of its jobs is queued or running; its report is the jobs' reports joined; toast "Kort klara: <kurs>".
> - **`create_card` in a job** only accepts items of the job's topic and the scope's items/kinds. `check` + `write` together is rejected. `after` may not form a cycle.
> - **Example cards (`_CardsExample`):** `vars` isn't required for $n$ (the checker treats unknown symbols as symbols), but kept as in the draft (it documents the allowed variables). `label: null` was dropped (leave `label` out for a single field), and `write: false` was added to the ladder's first two cards.
> - **Pause reminder:** the earliest review of each card within the last hour counts its points (then filtered by the last pause); `graded_problems` of `card` runs are excluded.
> - The SymPy-check UI reuses the exercise card's `AnswerField` (exported). The forecast is a plain SVG; the main header gets a **Memorera** link (`target=_blank`).
>
> **Tested (without the model):** migration (`--show` → asked → `--apply`); the scheduler unit tests `server/src/memorize/test.ts` (13: local midnight incl. DST, Bra/Igen/Svårt on new cards, recall twice, relearning, ladder unlocking, daily limit, next_card mixing incl. every third slot, learn-ahead, pauses, describe_wait, intro_days, new-card order); the tools and store end to end on a temporary course (queue_card_jobs plain + scoped + the job prompt; create_card job-scope checks, SymPy validation reject/accept, write+check reject, ladder cycle reject; list/get; filters incl. bara undervisade and kinds; check; reviews incl. recall twice, midnight due date, unlocking, overridden auto_result; the daily limit; pause/unpause; the current card kept; overview + filters; edit keep/reset; delete unlinking; start_card_grading with earlier gradings, grade_card + regrade + duplicate reject; a review with graded_problem_id; 💧 counts card points once and not the card grading); the optimizer on a fake log of 1400 reviews (fit, compare, keep / keep old, failure → ok:false with the old parameters, storage round trip, scheduling with fitted weights); the agent notes load (tools, `_Cards` include, `_CardsExample`); the REST endpoints and `/memorera` on the running Engine; both type checks and a web build. Test data was deleted and the settings restored.
> **Not tested yet (needs you + the model):** see the hand-test list in the chat summary of 2026-11-18 (card generation jobs, the CardMaker chat, a real review session in the UI, a proof hand-in with the phone, Fel i kortet, an objection/regrade, the laptop sync of the filter).
>
> **Card groups:** see [[card-groups]].
>
> **References on every card:** see [[memorera-references]].

## Overview (read this)
- **Goal:** Lin_Alg's Memorera mode in the Engine, with cards **generated from the knowledge graph** and the **Grader built in** for handwritten proofs.
- **Own page `/memorera`**, opened in a **new tab** from a header link in the main app. Layout: the **card pane** (where the course graph usually is) plus its **own chat** next to it. That tab has its own chat, separate from the main tab's chat.
- **Cards** are generated per item by a new role, **CardMaker**:
  - the **course content items** only, not the start-layer prerequisites;
  - **definitions:** 1 card;
  - **theorems:** a statement card;
  - **required proofs** (Bevis som krävs): the Lin_Alg ladder **formulering → bevisets steg → hela beviset skrivet på papper**, where each card unlocks the next;
  - **methods/formulas:** recall cards. A card with an expression answer (e.g. a Maclaurin expansion) is **typed and checked by SymPy** ("Jag hade rätt" available). Others use Visa svar + self-grading.
  - CardMaker is a **headless job** (one per topic, in the existing job queue) **and a chat**. In the chat you ask "Skapa kort för TMA976" (it queues the jobs), a **scoped request** such as "bara bevisen som krävs" or "kort för alla standardutvecklingar", or edit and delete cards. Small requests (up to ~3 items) are done directly in the chat. Larger ones become jobs that cover only the chosen items/kinds (M27).
- **Choosing cards:** there are no fixed decks. Instead you use **filters**: course × topics × card kind (Definitioner / Satser / Bevis / Formler & metoder), plus **"bara undervisade"** (the Teacher has completed the item). The selection is saved in Supabase, so it is the same on both machines.
- **Grader built in, optional:** only on **write-on-paper cards** (whole proofs, long definitions). The card has a photo area (file, paste, drop, 📱 QR) and **Lämna in för rättning**. You can hand in **before or after Visa svar**.
  - A hand-in starts a **fresh Grader chat** in the page's chat pane.
  - The Grader sees the card, the course proof, the item's open difficulties and **your earlier gradings of the card**.
  - It grades strictly (transcription, verdict, comments) and **proposes** Igen/Svårt/Bra/Lätt. The proposal is highlighted on the card and **you press the grade**.
  - The grade buttons are **locked until the verdict** (~1–2 min).
  - You can object in the chat (regrade).
- **Scheduler: FSRS** (`ts-fsrs`), not Lin_Alg's SM-2.
  - It uses default parameters at first. Every review is logged.
  - **Automatic fitting** (`@open-spaced-repetition/binding`): first at 1000 reviews, then every +1000 or monthly. New parameters are kept **only if they predict your log better**.
  - Grades map 1:1 (Igen/Svårt/Bra/Lätt = 1–4). Review cards fall due at **midnight**, as in Lin_Alg.
- **Kept from Lin_Alg:**
  - new cards per day;
  - ladder unlocking, and a card that unlocks another must be recalled twice (1 h apart);
  - mixing (reviews and new cards alternate, a learning card every 3rd slot);
  - Pausa kortet till imorgon;
  - a forecast chart with the exam marked;
  - the new-card plan vs the exam;
  - an overview list;
  - "Jag hade rätt";
  - keys (Space, 1–4, Enter);
  - 💧 points.
- **Dropped:** Ledtråd and I huvudet. Old Lin_Alg decks and progress are **not imported**.
- **Fel i kortet** (a button on every card) starts a CardMaker chat about that card. It edits the card, keeping the schedule for wording fixes and resetting it when the content changes, or it replaces the card.
- **Learning state:** only **Grader hand-ins** set mastery and difficulties. Plain reviews only move the schedule.
- **DB:** migration **`0013_memorize.sql`**: `cards`, `card_reviews`, card jobs in the existing job tables, card links on the Grader's tables. Applied with `npm run migrate -- --apply`.
- **Please check:**
  1. The **card rules** in §6.1 (`Agent/_Cards.md`): what each card kind asks, the ladder, when a card is "write", and when SymPy is used. Also the **example cards** in §6.5 (`Agent/_CardsExample.md`), which are taken from Lin_Alg: Sats 8.1 as a full ladder, a short and a long definition, and two derivative formula cards.
  2. **Default values:**
     - points per card (definition/statement/steps/method 2, whole proof 6, long definition written 3, formula 1). They count for 💧 together with exercise points, against the same limit (M25);
     - 10 new cards/day;
     - desired retention 0.90;
     - learning steps 1 min (prerequisite cards 1 min → 1 h), relearning 1 min.
  3. **New-card order:** the item's course week (Veckoplan), then the topic's place in the course graph, then the ladder order. Topics are interleaved as Lin_Alg interleaved decks.
  4. **The forecast chart** stacks the bars by **card kind** (with one course, a stack by course would be a single colour).
  5. **Mastery from hand-ins** (Grader §7): correct statement → *känner till*; correct whole proof → *förstår*; an error in the statement → *känner till* not reached. Proofs are still not a level of their own (D26).
  6. **Honest notes:**
     - FSRS has **no notion of the exam date**. Like Lin_Alg after its last change, cards that sit well may fall due after the exam.
     - The fitting package is a **public beta** (`binding` 0.6). If it fails on Windows, the Engine keeps the defaults and shows the error on the page; nothing breaks.
     - Generating cards for all of TMA976 is roughly **one Opus job per topic (~10)**. You start the queue yourself, as with imports.
  7. The Engine repo has **uncommitted work** (`sympy/checker.py`, `App.tsx`, `styles.css`). Commit it before this is built.

---

## 1. Decisions (Q&A 2026-11-17)
| # | Question | Decision |
|---|---|---|
| M1 | Card source | Generated from the knowledge graph by an agent; no import of Lin_Alg decks. |
| M2 | Which cards get the Grader | Only full write-on-paper cards (whole proofs, long definitions); optional, at the user's choice (e.g. the first time, or to check for forgotten pieces). |
| M3 | Grade after a hand-in | The Grader proposes, the user confirms (any of the four buttons). |
| M4 | UI | Own page; a hand-in opens a Grader chat beside the cards. |
| M5 | Where | A separate route `/memorera` with its own split (cards + chat). |
| M6 | Generation | The whole course, with the cards you study chosen by filters. An agent can create extra cards on request ("alla standardutvecklingar"). |
| M7 | "Decks" | Filters: course × topic × card kind (+ "bara undervisade"). |
| M8 | "Seen" | Item completed in teaching (plan status `done` in a teaching run of the course, or its topic marked done). |
| M9 | Cards per item | Lin_Alg ladder for required proofs only. Theorems: statement. Definitions: 1 card. Methods/formulas: recall card(s). |
| M10 | Typed formulas | Yes: typed + SymPy where the answer is a checkable expression. |
| M11 | Scheduler | FSRS (ts-fsrs), default parameters, full review log. |
| M12 | Fitting | Automatic: first at 1000 reviews, then every +1000 or monthly; kept only if better. |
| M13 | Lin_Alg features kept | New cards/day, ladder unlocking + recall twice, mixing, Pausa till imorgon, forecast + exam, new-card plan, overview, Jag hade rätt, keys, 💧. **Not:** Ledtråd, I huvudet. |
| M14 | Card agent | New role **CardMaker** (job + chat). |
| M15 | Start of generation | You ask the CardMaker chat; it queues one job per topic. |
| M16 | Chat on a hand-in | A fresh Grader chat per hand-in. |
| M17 | Learning state | Only Grader hand-ins set mastery/difficulties. |
| M18 | Fixing a card | **Fel i kortet** → a CardMaker chat about that card. |
| M19 | While grading | The card waits; grade buttons locked until the verdict. |
| M20 | When to hand in | Before or after Visa svar. |
| M21 | Prerequisite items | Course content items only (start layer only on explicit request). |
| M22 | Earlier gradings | The Grader sees the card's earlier gradings. |
| M23 | Navigation | Header link in the main app, opens a new tab. |
| M24 | Points per card (2026-11-18) | Definition/statement/steps/method 2, whole proof 6, long written definition 3, formula 1. |
| M25 | 💧 | Card points count against the same limit as exercises, without a factor. |
| M27 | Scoped generation (2026-11-18) | Requests for a subset (e.g. only required proofs, standard expansions) are possible: up to ~3 items directly in the chat, more as jobs that cover only the chosen items/kinds. |
| M26 | Examples | A one-shot example note `Agent/_CardsExample.md` with Lin_Alg cards rewritten in the new format (§6.5), via `examples:` in both CardMaker notes. |

Items marked **(tech choice)** below were picked by the AI. Approving the plan approves them too.

## 2. Flows
### 2.1 Generating cards
1. In the `/memorera` chat (CardMaker is the page's default role) or in the main app's picker, write e.g. "Skapa kort för TMA976". CardMaker calls `queue_card_jobs(subject, topics?, items?, kinds?)`. It creates a **card batch** (an `imports` row with `kind = 'cards'`) and one job of kind `cards` per affected topic. Without a scope, a job covers the topic's course content items **without cards**. With `items` / `kinds`, it covers only those items and only those card kinds, e.g. `kinds: [statement, proof_steps, proof]` + the required-proof items = only the proof ladders. The scope is stored on the job (`jobs.card_scope`) and is part of the job prompt. It answers with the number of jobs and reminds you to press Start in the jobs panel.
2. Each job is a headless session of **`Agent/CardMakerTopic.md`**. Its prompt has:
   - the topic;
   - its course content items (kind, summary, sources, proof required);
   - the course's required-proofs list;
   - existing cards of those items (to skip/not duplicate).
   
   The job reads the sources (`read_document`), writes cards with `create_card` and ends with `finish_job` (a short report: cards per item, uncertainties). The jobs panel shows the batch like an import ("Kort: \<topic>").
1. **Scoped requests** ("bara bevisen som krävs", "kort för alla standardutvecklingar"):
   - CardMaker (chat) finds the item(s) (`list_graph`, `get_item`, `get_subject` for the required proofs).
   - **Up to ~3 items:** it reads the sources and creates the cards directly in the chat.
   - **More:** it calls `queue_card_jobs` with `items` (and `kinds` when only some card kinds are wanted) and says how many jobs were queued.
   - Either way, every card belongs to an item, so the filters work.
2. **SymPy validation (tech choice):** `create_card` / `edit_card` with a check spec runs the checker with the card's own expected answer and rejects the card unless it comes out `correct`.

### 2.2 Reviewing (no AI)
1. **Header:**
   - counts: Att repetera nu · Nya kvar idag · Inlärda x/y;
   - **Filter** (course, topics, kinds, bara undervisade);
   - **Nya kort per dag**;
   - **Ta tillbaka pausade kort (n)**;
   - a note on the FSRS parameters ("standard" / "anpassade \<datum>, \<n> repetitioner").
1. **The card** shows a caption (`<topic> · <item> · <source> · nytt kort`) and the prompt. Then, by card kind:
   - **Self-graded:** **Visa svar** (Space) → the answer, the **Referens** expander (course version, if any) → Igen/Svårt/Bra/Lätt with the wait per button (as Lin_Alg: "Bra · 3 d"), keys 1–4.
   - **SymPy:** the answer field(s) with the calculator-style preview (from the exercise card) → **Kontrollera** (Enter) / **Vet inte**.
     - Correct → "Rätt!" + answer + Svårt/Bra/Lätt.
     - Wrong → "Fel — du skrev …" + answer + Igen + **Jag hade rätt**.
     - Undecided (SymPy timeout) → treated like self-graded (all four).
   - **Write-on-paper:** the caption "Skriv svaret för hand på papper som på tentan." + **Visa svar** + the photo area + **Lämna in för rättning** (§2.3).
3. **Under the card:**
   - **Pausa kortet till imorgon** (the schedule is unchanged);
   - **Fel i kortet** (§2.4).
4. **Done state:** "Klart för nu! 🎉", plus next card in …, n locked cards waiting for their ladder step, "höj Nya kort per dag", and n paused.
5. **Översikt** (expander):
   - the forecast chart (7/14/30 days, stacked by card kind, the exams of the chosen courses marked);
   - the new-card plan per course ("alla introducerade \<dag>" vs the next exam, ⚠️ if after);
   - the list of cards with status (new / locked / due in … · stabilitet … · svårighet …).
6. **Choosing the next card:** the server picks it (`next_card`, ported from Lin_Alg). The card stays until it is graded, and a reload keeps it (the current card id is kept in `sessionStorage`; tech choice).

### 2.3 Hand-in (Grader)
1. On a write card, add photos (file / paste / drop / 📱 QR, as on the tenta card), then press **Lämna in för rättning**. The client sends `card_submit {card_id, images}`.
2. The server starts a **new Grader chat** in this tab with seed `{kind: "card", card_id}` and the photos (as `mock_submit` does). Its first prompt is `Kort: <item> – <prompt excerpt> [<card id>]`, followed by the photos.
3. The card shows the answer and reference, plus "Rättas…". The grade buttons are locked.
4. **The Grader:**
   - calls `start_card_grading(card_id)`, which opens a grading run of kind `card` and returns the card, the reference, the item(s) with open difficulties, and the earlier gradings of the card;
   - reads the course proof (`read_document`) where needed;
   - grades (Grader §2, §4, §7) and calls `grade_card(run_id, transcription, points, comment, unclear, proposed_rating)`. This stores a `graded_problems` row (`card_id` set; tech choice: reuses the Grader's table) and shows the result card in the chat;
   - sets mastery and difficulties.
5. **The card pane** picks up the result (from the `grade_card` tool details in this tab's chat). It shows the verdict line and the points estimate, **highlights the proposed grade** and unlocks the buttons. The full comments and transcription are in the chat.
6. **Your grade** is stored in `card_reviews` with `graded_problem_id`.
7. **An objection** in the chat leads to a regrade (`grade_card` with `regrade_of`) and updates the proposal, as long as the card isn't graded yet.
8. **Interrupted grading** (Stop / error / a new chat): the card shows "Rättningen avbröts", and the buttons unlock without a proposal.

### 2.4 Fel i kortet
The button starts a new CardMaker chat in the pane with seed `{kind: "card_fix", card_id}` and the first prompt `Fel i kortet [<card id>]`. CardMaker shows the card (`get_card`) and asks what's wrong. It then calls `edit_card` (with `reset_schedule: true` when the content changed, false for wording) or `delete_card` + `create_card`. The card pane reloads the card after the turn.

## 3. Scheduling (tech choice, ported from `spaced_repetition.py` onto ts-fsrs)
- **State per card:**
  - the ts-fsrs `Card` (due, stability, difficulty, reps, lapses, state, learning step, last review) in `cards.fsrs` (null = new);
  - `introduced_at`;
  - `paused_until`.
- **FSRS:**
  - `request_retention` from the settings (0.90);
  - fuzz on;
  - `learning_steps: ['1m']`, **`['1m', '1h']` for a card that another card unlocks** (Lin_Alg's "recall twice"), `relearning_steps: ['1m']`;
  - after scheduling, a **review-state due date is moved to local midnight (Europe/Stockholm) of its day**, as in Lin_Alg.
  - The implementer checks how ts-fsrs v6 treats Hard on a new card and documents it in the deviations.
- **Unlocking:** a card with `after_id` is introduced only when that card has left the learning state (`state = Review`).
- **next_card** = Lin_Alg's `next_card`:
  - due learning cards in every 3rd slot;
  - reviews and new cards alternate strictly while both remain;
  - then the learn-ahead window (20 min) for missed cards;
  - paused cards are skipped.
- **New-card limit:** cards introduced today (`introduced_at` ≥ midnight) count against **Nya kort per dag**.
- **Settings** go in `app_settings` key `memorize`: `{courses, topics|null, kinds, taught_only, new_per_day, retention}` (synced between machines).
- **Fitting** (`server/src/memorize/optimize.ts`):
  - It runs on Engine start and then every 24 h. It fits when `reviews ≥ 1000` and (no fit yet, or ≥ 1000 new reviews since the last fit, or ≥ 30 days since it and ≥ 100 new reviews).
  - It converts `card_reviews` to FSRS items and runs `computeParameters` (model **FSRS-6**, to match ts-fsrs). It compares old and new parameters with `evaluateWithTimeSeriesSplits` and keeps the better ones.
  - It writes `app_settings` key `fsrs`: `{params, fitted_at, reviews_at_fit, last_result}`.
  - Errors are stored in `last_result` and shown on the page.
  - Already scheduled due dates aren't recomputed; they change on the next review.

## 4. DB: `supabase/migrations/0013_memorize.sql` (tech choice)
```sql
create table public.cards (
  id uuid primary key default gen_random_uuid(),
  item_id uuid not null references public.items(id) on delete cascade,
  kind text not null check (kind in ('definition', 'statement', 'proof_steps', 'proof', 'formula', 'method')),
  prompt text not null,                 -- Markdown + LaTeX
  answer text not null,                 -- shown after Visa svar / the check
  reference text,                       -- the course's version (proofs: the course proof), "Referens" expander
  source text,                          -- e.g. "PB1 Kap 8.6 Sats 2"
  check_spec jsonb,                     -- {parts: [{label, answer_type, spec, expected}]} for SymPy; null = self-graded
  write boolean not null default false, -- write on paper; hand-in possible
  after_id uuid references public.cards(id) on delete set null,  -- ladder: introduced after this card is learned
  position int not null default 0,      -- order within the item
  points numeric not null check (points > 0),
  job_id uuid references public.jobs(id) on delete set null,
  fsrs jsonb,                           -- ts-fsrs Card; null = new
  introduced_at timestamptz,
  paused_until timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index cards_item on public.cards (item_id);

create table public.card_reviews (
  id uuid primary key default gen_random_uuid(),
  card_id uuid not null references public.cards(id) on delete cascade,
  rating int not null check (rating between 1 and 4),
  fsrs_before jsonb,                    -- for the optimizer / undo
  reviewed_at timestamptz not null default now(),
  answer text,                          -- typed answer (SymPy cards)
  auto_result text check (auto_result in ('correct', 'incorrect', 'undecided', 'overridden')),
  graded_problem_id uuid references public.graded_problems(id) on delete set null
);
create index card_reviews_card on public.card_reviews (card_id, reviewed_at);
create index card_reviews_time on public.card_reviews (reviewed_at);

-- card jobs in the existing queue
alter table public.imports add column kind text not null default 'extract' check (kind in ('extract', 'cards'));
alter table public.jobs drop constraint jobs_kind_check;
alter table public.jobs add constraint jobs_kind_check check (kind in ('document', 'graph', 'cards'));
alter table public.jobs add column topic_id uuid references public.topics(id) on delete cascade;
alter table public.jobs add column card_scope jsonb;   -- {items: uuid[] | null, kinds: text[] | null}; null = all items without cards

-- Grader hand-ins of cards
alter table public.grading_runs drop constraint grading_runs_kind_check;
alter table public.grading_runs add constraint grading_runs_kind_check check (kind in ('tenta_check', 'mock', 'free', 'card'));
alter table public.graded_problems add column card_id uuid references public.cards(id) on delete set null;

alter table public.cards enable row level security;
alter table public.card_reviews enable row level security;
```
The implementer checks the real constraint names first (`--show`). A card's `subject_id` isn't stored: a card belongs to an item, and items are linked to courses through `subject_items` (D9).

## 5. Engine changes (`E:\Learning\Engine`)
### 5.1 Server
- **New `server/src/memorize/`:**
  - `store.ts`: cards CRUD, filter query (course content items × topics × kinds × taught), state updates, reviews, overview/forecast data;
  - `scheduler.ts`: ts-fsrs wrapper, midnight rounding, unlock, `next_card`, new-card plan;
  - `optimize.ts`: §3;
  - `tools.ts`: the tools below.
- **CardMaker tools:**
  - `list_cards(item | topic | subject)`, `get_card(card_id)`;
  - `create_card(item_id, kind, prompt, answer, reference?, source?, check?, write, after?, position, points)`;
  - `edit_card(card_id, …, reset_schedule)`, `delete_card(card_id)`;
  - `queue_card_jobs(subject, topics?, items?, kinds?)`: one job per affected topic; `items` / `kinds` are stored as the job's `card_scope`.
  - The job role also uses `finish_job`, and both use `read_document`, `get_item`, `list_graph` and `get_subject`.
- **Grader tools:** `start_card_grading(card_id)` and `grade_card(run_id, transcription, points, comment, unclear, proposed_rating, regrade_of?)`. `set_mastery` and the difficulty tools already accept grading runs.
- **REST** (`index.ts`):
  - `GET /api/memorize/state` (settings, counts, next card, FSRS note);
  - `POST /api/memorize/review {card_id, rating, answer?, auto_result?, graded_problem_id?}` (returns the next state);
  - `POST /api/memorize/check {card_id, answers}` (SymPy);
  - `POST /api/memorize/pause {card_id | all: false}`;
  - `PUT /api/memorize/settings`;
  - `GET /api/memorize/overview?horizon=`;
  - `GET /api/memorize/filters` (courses, topics, kinds with counts).
  - The button waits ("1 min", "3 d") come with the card (ts-fsrs `repeat` preview).
- **Jobs:** `runner.ts` handles kind `cards` (`loadAgent("CardMakerTopic")` and a `cardsPrompt(subject, topic)`). A cards batch finishes when its jobs are done; it has no graph pass, and its report is the job reports joined. The jobs panel title is `Kort: <topic>`.
- **ws.ts / protocol.ts:**
  - the seeds `card` (→ Grader) and `card_fix` (→ CardMaker);
  - the client message `card_submit {card_id, images}` (photos downscaled like the mock's);
  - the phone target `{kind: "memorize_card", card_id}`.
- **pause.ts:** card reviews count `cards.points`, **once per card within the window** (Lin_Alg's dedupe). `graded_problems` of `kind = 'card'` runs are left out (the review already counts).
- **Dependencies:** `ts-fsrs`, `@open-spaced-repetition/binding` (server).

### 5.2 Web
- **Route:** `main.tsx` renders `App` with `page="memorera"` when `location.pathname === "/memorera"`. In that mode:
  - the graph pane is replaced by **`MemorizePane.tsx`**;
  - the chat id is kept under its own storage key (`engine.chat.memorera`), so the two tabs don't share a chat;
  - a new chat defaults to **CardMaker**.
- **Main header:** a **Memorera** link (`target="_blank"`).
- **New components:**
  - `MemorizePane.tsx` (header, filters, card, done state, Översikt);
  - `MemorizeCard.tsx` (the three card modes, grade buttons with waits, keys; reuses `PhotoDrop` and the exercise card's answer input + preview, extracted to a shared `AnswerInput` if needed);
  - `ForecastChart.tsx` (a plain SVG stacked bar chart, no chart library);
  - `CardFilter.tsx`.
- **Grader result on the card:** `MemorizePane` watches this tab's chat items for the `grade_card` tool details with its card id, and for the end of the turn (interrupted → unlock).
- `useEngine.ts`: `cardSubmit`, the `card` / `card_fix` seeds, and `phone_upload` for the card target.

## 6. Vault changes
- **New `Agent/_Cards.md`** (shared card rules, §6.1), included by both CardMaker notes.
- **New `Agent/CardMaker.md`** (chat, §6.2) and **`Agent/CardMakerTopic.md`** (job, `chat: false`, §6.3).
- **New `Agent/_CardsExample.md`** (example cards from Lin_Alg, §6.5), included by both CardMaker notes via `examples: [_CardsExample]`.
- **`Agent/Grader.md`:**
  - add `start_card_grading, grade_card` to the tools;
  - in §1, add the `Kort:` start line;
  - add a new §7 (§6.4 below);
  - Notes: M2/M3/M16/M22.
- **`Agent/_System.md`:**
  - add CardMaker to Active;
  - Grader: "and hand-ins of Memorera cards";
  - Where things live: "cards and review logs" in Supabase;
  - Study loop: add a sentence on Memorera (`/memorera`, FSRS, filters).
- **`Plans/learning-system.md`:**
  - D58–D62 (below);
  - mark step 6 as implemented in the build order;
  - close "Spaced repetition algorithm (SM-2 vs FSRS)" → D60;
  - data model: cards + schedules decided.
  
  The decisions:
  - D58: Memorera page `/memorera` (cards + its own chat), cards generated from the graph by CardMaker (job per topic + chat), filters instead of decks; see [[memorera]].
  - D59: Card kinds: definitions, theorem statements, the ladder for required proofs, formulas (SymPy where possible).
  - D60: FSRS (ts-fsrs) with a full review log and automatic fitting (≥ 1000 reviews, kept only if better).
  - D61: The Grader grades write-card hand-ins on request and proposes the grade; the user confirms.
  - D62: Only hand-ins update mastery/difficulties; reviews only move the schedule.

### 6.1 `Agent/_Cards.md` (draft)
```markdown
# Notes
- Shared card rules for CardMaker (chat) and CardMakerTopic (job), included via `include: [_Cards]`. Plan: `Plans/memorera.md` (M9, M10).
- The ladder follows the user's Lin_Alg decks, which worked well for them. Points per card: M24 (2026-11-18).
- The rules say *what* to make; the example note `_CardsExample` shows *how* the cards should read.

# Prompt
## Cards
- Every card belongs to one **course content item** and is in **Swedish**, in the course's notation (read the item's sources). Math in LaTeX.
- A card asks **one thing** that can be recalled without the book. The answer is short and complete: exactly what a grader expects, with all conditions.
- Card kinds and what to make per item:
  - `definition` item → **1 `definition` card** ("Definiera …"). If the definition is long (several conditions, or something written out in full on the exam), set `write: true` and 3 points. Otherwise 2.
  - `theorem` item **without** a required proof → **1 `statement` card** ("Formulera … exakt, med alla förutsättningar.", 2).
  - `theorem` item **with a required proof** (the course's required-proofs list / `proof required`) → the ladder, linked with `after`:
    1. `statement` (2): "Formulera … exakt, med alla förutsättningar."
    2. `proof_steps` (2, after 1): "Hur går beviset av … till? Ange kärnidén och nyckelstegen." Answer: **Kärnidé:** one sentence, then numbered key steps.
    3. `proof` (6, after 2, `write: true`): "Formulera och bevisa …". Answer: the statement + "**Bevis i steg:**" with the same numbered steps. `reference`: the course's own proof from the sources, as complete as possible, with its location.
  - `method` item → 1–n `formula` or `method` cards for what must be **memorized** (formulas, standard expansions, the steps of a method), 1 per formula card and 2 per method card. Split a list (e.g. standard expansions) into one card per entry. Don't make cards for skills that need practice rather than recall (those belong to the Driller).
- **SymPy check** (`check`): only when the answer is one expression (or a few labelled ones) that the checker can compare, e.g. an expansion to a given order or a derivative. Give `expected` in calculator syntax. If the answer has prose, conditions or a remainder term the checker can't judge, leave `check` empty (self-graded) and put the full answer in `answer`.
- `source`: the course reference (e.g. "PB1 Sats 9.3", "MB Thm 3.10").
- Never copy exam problems into cards.
- If a source is unclear or missing, write the card from the standard formulation and say so in your report.
```

### 6.2 `Agent/CardMaker.md` (draft)
```markdown
---
model: claude-opus-5-5
thinking: medium
include: [_Cards]
examples: [_CardsExample]
tools: [list_subjects, get_subject, list_graph, get_item, read_document,
        list_cards, get_card, create_card, edit_card, delete_card, queue_card_jobs]
skills: []
---
# Notes
- **Purpose:** create and maintain Memorera cards. Chat role; the page `/memorera` uses it by default. Bulk generation runs as jobs (`CardMakerTopic`). Plan: `Plans/memorera.md`.
- Started by the user ("Skapa kort för TMA976", "kort för alla standardutvecklingar") or by **Fel i kortet** (`Fel i kortet [<card id>]`).
- Model: Opus, thinking medium. Body in English; all output to the user is Swedish.

# Prompt
You are the **CardMaker**. You create and fix the user's Memorera flashcards. **All output to the user is in Swedish.**

## 1. Requests
- **Generate for a course** ("Skapa kort för <kurs>"): call `queue_card_jobs(subject)`. It queues one job per topic whose course items lack cards. Say how many jobs were queued and that they start when the user presses Start in the jobs panel. For "again for topic X", pass the topics.
- **Scoped requests** ("bara bevisen som krävs", "kort för alla standardutvecklingar"): find the item(s) (`list_graph`, `get_item`; the required proofs are in `get_subject`). Check the existing cards (`list_cards`) so you don't duplicate.
  - **Up to about 3 items:** read the sources and create the cards yourself. Show a short list of what you created.
  - **More items:** call `queue_card_jobs(subject, items, kinds?)`. Pass `kinds` when only some card kinds are wanted, e.g. `[statement, proof_steps, proof]` for only the proof ladders. Say how many jobs were queued and that they start with Start in the jobs panel.
- **Fel i kortet [<card id>]**: call `get_card`, show the card briefly, and ask what is wrong (unless the user already said). Fix it with `edit_card`. Use `reset_schedule: true` when the content of the answer changed (the user learned something else). Use false for wording, typos or formatting. Replace or delete when the card is wrong in kind.
- Ask before deleting more than one card.
```

### 6.3 `Agent/CardMakerTopic.md` (draft)
```markdown
---
model: claude-opus-5-5
thinking: medium
chat: false
include: [_Cards]
examples: [_CardsExample]
tools: [get_subject, get_item, read_document, list_cards, create_card, finish_job]
skills: []
---
# Notes
- Headless job role: one session per topic of a card batch (`queue_card_jobs`). The job prompt lists the topic's course content items, their sources and existing cards.
- Nobody can answer questions, so uncertainties go into the report. The job always ends with `finish_job`.

# Prompt
You are the **CardMaker** running as a background job for one topic. Create the Memorera cards for the listed course items by the card rules.
1. For each item in scope (the job prompt says which items and card kinds; by default the items without cards): read its sources (`read_document`, the listed locations). For required proofs, read the proof itself.
2. Create the cards (`create_card`), only of the kinds in scope, with the ladder in order (statement, steps, proof). If the scope asks for a ladder step whose earlier step already exists, link `after` to the existing card.
3. End with `finish_job`, with a short report: cards per item, and anything uncertain (missing proof in the sources, unclear notation).
```

### 6.4 Grader: new §7 (draft) + §1 start line
- **§1** gets a new start line: "`Kort: <item> – <prompt> [<card id>]` with photos: a Memorera hand-in, see §7."
- **§7:**
```markdown
## 7. Memorera hand-ins
- Call `start_card_grading(card_id)`. It returns the card (prompt, answer, reference), the item(s) with open difficulties, and **earlier gradings of this card**.
- Grade the photo against the card's answer, the reference and the course proof (`read_document` when the reference is incomplete). Use §2 (transcription) and §4 (proofs). A different valid proof is fine.
- Earlier gradings: if a gap from an earlier hand-in is back, say so ("samma lucka som förra gången: …"). If it is now fixed, say that too.
- Call `grade_card` with the transcription, an estimate of the points (out of the card's points), a comment (verdict first, as in §4) and a **proposed rating**:
  - **Igen**: substantial errors or gaps;
  - **Svårt**: largely right but several flaws;
  - **Bra**: complete, at most cosmetic flaws;
  - **Lätt**: flawless and confident.
- The user presses the rating. Don't ask them to.
- Mastery (§5): a correct statement is evidence for **känner till**, a correct whole proof for **förstår**, and an error in the statement is evidence against **känner till**. Add difficulties for concrete misconceptions as usual.
- Keep the chat text to at most 1–2 sentences beyond the card.
```

### 6.5 `Agent/_CardsExample.md` (draft)
From the Lin_Alg decks (`memorize/bevis_tma976.json`, `bevis_linalg.json`, `derivator.json`), rewritten in the `create_card` format with the new points. The `reference` of the proof card is the course proof from `docs/tma976/bevis_tentalista.md` §4. Dropped: Lin_Alg's `ref`/`course` fields, its `hint`, and the "⚠️ Tentalistan …" line of `bl.linober`.
````markdown
# Notes
- One-shot examples for CardMaker / CardMakerTopic (via `examples:`): one card of each kind, taken from the user's Lin_Alg decks, which worked well for them. Plan: `Plans/memorera.md` (M26).
- **Edit this freely.** If generated cards start to look like clones (e.g. every definition gets a "Relaterat:" line), shorten or vary the examples.
- The file name starts with `_` so it isn't listed as a role in the agent picker.

# Prompt
## Example cards
These show **how** cards should read: the prompt wording, how short and complete the answers are, the ladder, and the SymPy format. They are illustrations, **not templates**: follow the item's own sources and notation.

### Definition, short (item: Separabel differentialekvation, TMA976)
→ create_card(kind: definition, points: 2, write: false, source: "PB 8.3",
  prompt: "Definiera en **separabel differentialekvation**.",
  answer: "En differentialekvation är separabel om den kan skrivas på formen $g(y)\,y'=f(x)$, där $g$ och $f$ är kontinuerliga på intervallen $J$ resp. $I$. (Lösning: $G(y(x))=F(x)+C$ med $G'=g$, $F'=f$.)")

### Definition, long, written on paper (item: Linjärt oberoende, linjär algebra)
→ create_card(kind: definition, points: 3, write: true, source: "Def 4 s 33, Def 3 s 100",
  prompt: "Definiera **linjärt oberoende** och **linjärt beroende** för $\mathbf v_1,\dots,\mathbf v_p$.",
  answer: "$\mathbf v_1,\dots,\mathbf v_p$ är **linjärt oberoende** om
$$\lambda_1\mathbf v_1+\dots+\lambda_p\mathbf v_p=\mathbf 0\ \Rightarrow\ \lambda_1=\dots=\lambda_p=0,$$
dvs. ekvationen har bara den triviala lösningen. Annars (det finns en icke-trivial lösning) är de **linjärt beroende**.

Relaterat: $\mathbf u$ är en *linjärkombination* av $\mathbf v_1,\dots,\mathbf v_p$ om $\exists\lambda_1,\dots,\lambda_p\in\mathbb R$ med $\mathbf u=\lambda_1\mathbf v_1+\dots+\lambda_p\mathbf v_p$; *bas* = spänner upp + linjärt oberoende.")

### Required proof: the ladder (item: Sats 8.1, partikulär- plus homogenlösning, TMA976)
1. → create_card(kind: statement, points: 2, position: 1, source: "Sats 8.1 (PB 8.5)",
   prompt: "Formulera **Sats 8.1 (partikulär- plus homogenlösning)** exakt, med alla förutsättningar.",
   answer: "Låt $y_p$ vara *en* lösning till (L) $y''+a(x)y'+b(x)y=h(x)$. Då är $y$ en lösning till (L) **omm** $y=y_p+y_h$, där $y_h$ löser den homogena ekvationen (H) $y''+a(x)y'+b(x)y=0$. ($y_p$: partikulärlösning, $y_h$: homogen lösning.)")
   ← card A
2. → create_card(kind: proof_steps, points: 2, position: 2, after: A, source: "Sats 8.1 (PB 8.5)",
   prompt: "Hur går beviset av **Sats 8.1 (partikulär- plus homogenlösning)** till? Ange kärnidén och nyckelstegen.",
   answer: "**Kärnidé:** $\mathcal L(y)=y''+ay'+by$ är linjär, så $\mathcal L(y\pm y_p)=\mathcal L(y)\pm\mathcal L(y_p)$.

1. $(\Rightarrow)$ Antag $y$ löser (L) och låt $y_h=y-y_p$.
2. $\mathcal L(y_h)=\mathcal L(y)-\mathcal L(y_p)=h(x)-h(x)=0$ ($\mathcal L$ linjär), alltså löser $y_h$ (H).
3. $(\Leftarrow)$ Antag $y_h$ löser (H) och låt $y=y_p+y_h$.
4. $\mathcal L(y)=\mathcal L(y_p)+\mathcal L(y_h)=h(x)+0=h(x)$, dvs. $y$ löser (L). $\square$")
   ← card B
3. → create_card(kind: proof, points: 6, position: 3, after: B, write: true, source: "Sats 8.1 (PB 8.5)",
   prompt: "Formulera och bevisa **Sats 8.1 (partikulär- plus homogenlösning)**.",
   answer: "<the statement of card A>

**Bevis i steg:**

<the numbered steps of card B>",
   reference: "Kumlins anteckningar, PB 8.5 — **Sats 8.1:** Låt $y_p$ vara *en* lösning till (L). Då är $y$ en lösning till (L) **omm** $y=y_p+y_h$, där $y_h$ löser (H).

**Bevis:** $(\Rightarrow)$ Antag $y$ löser (L). Låt $y_h=y-y_p$. Då är $$\mathcal L(y_h)=\{\mathcal L\text{ är linjär}\}=\mathcal L(y)-\mathcal L(y_p)=h(x)-h(x)=0,$$ alltså $y_h$ löser (H).
$(\Leftarrow)$ Antag $y_h$ löser (H) och låt $y=y_p+y_h$. $$\mathcal L(y)=\{\text{linjär}\}=\mathcal L(y_p)+\mathcal L(y_h)=h(x)+0=h(x),$$ dvs. $y$ löser (L). $\square$")

(In the real call, write out the statement and the steps in full; the placeholders only save space here.)

### Formula cards with a SymPy check (item: Derivator av elementära funktioner)
→ create_card(kind: formula, points: 1, source: "F17",
  prompt: "Derivatan av $x^n$", answer: "$nx^{n-1}$",
  check: {parts: [{label: null, answer_type: expression, spec: {type: expression, value: "n*x**(n-1)", vars: ["x", "n"]}, expected: "n*x^(n-1)"}]})
→ create_card(kind: formula, points: 1, source: "F17",
  prompt: "Derivatan av $\sqrt{x}$", answer: "$\dfrac{1}{2\sqrt{x}}$ för $x>0$",
  check: {parts: [{label: null, answer_type: expression, spec: {type: expression, value: "1/(2*sqrt(x))"}, expected: "1/(2sqrt(x))"}]})

Note: the condition "för $x>0$" is only in `answer` (shown after the check). The checker compares the expression only.
````
The implementer checks the exact `expression` spec fields against `sympy/checker.py` (e.g. whether `vars` is needed for the parameter $n$) and adjusts the example to match.

## 7. Out of scope
- Importing the Lin_Alg decks or progress.
- Ledtråd, I huvudet.
- Memorera on the phone (the app is localhost only; the phone only uploads photos).
- Cards for start-layer prerequisites (only on explicit request in the CardMaker chat).
- Exam-aware scheduling (cramming before the exam).
- Mastery/difficulty updates from plain reviews.

## 8. Done when
- "Skapa kort för TMA976" in the CardMaker chat queues one job per topic. After Start, every course content item has cards, required proofs have the 3-step ladder, and formula cards with `check` pass their own SymPy validation.
- "Bara bevisen som krävs i TMA976" queues jobs that create only the proof ladders of the required-proof items. A request for 1–3 items is done directly in the chat.
- `/memorera` opens in a new tab from the header.
  - The filters (course/topic/kind/bara undervisade) change the queue, and the selection is the same on the laptop.
  - New cards respect the daily limit and the ladder unlocking.
  - A ladder-opening card comes back after 1 h before it graduates.
  - Reviews fall due at midnight. Pausa till imorgon works.
- A SymPy card: correct → Svårt/Bra/Lätt; wrong → Igen + Jag hade rätt.
- A proof card: photos (also via 📱) → Lämna in.
  - A fresh Grader chat grades it with the earlier gradings in view.
  - The proposed rating is highlighted, and the buttons are locked until then.
  - The rating is stored with the graded problem.
  - An objection leads to a regrade that updates the proposal.
  - Mastery/difficulties carry the run id.
- Fel i kortet → CardMaker edits the card. The schedule is kept for a wording fix and reset for a content change.
- Översikt shows the forecast with the exam, the new-card plan and the card list.
- 💧 counts reviewed cards once per hour window.
- The fitting job: with a fake log of ≥ 1000 reviews (test), it runs, compares and stores the parameters. A failure shows on the page without breaking reviews.
