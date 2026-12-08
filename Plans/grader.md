# Plan: step 5, the Grader (APPROVED 2026-11-13)

> **Status: IMPLEMENTED 2026-11-13** (Engine commit `f46c499`, migration `0012_grader.sql` applied; vault: `Agent/Grader.md`, `Agent/Teacher.md`, `Agent/_System.md`, `Plans/learning-system.md` D54–D57).
>
> **Deviations / decisions made during implementation:**
> - **PHONE_PORT default is 5175**, not 5174 (5174 is the Engine's own `PORT`; asked 2026-11-13).
> - **"Since the last reopen"** (start_teaching's tenta section) = the latest finished tenta check that is **newer than the latest item summary**. Reopening isn't timestamped, so while a reopened item is re-taught the check still shows (context for the Teacher); once it is completed again, the check disappears and Next: says Till tentan (asked).
> - **Extra column `grading_runs.writing_ended_at`** in 0012: "Avsluta skrivningen" is persisted (`POST /api/mock/:id/timer {action: end}`), so either machine reopens straight into the upload phase (asked).
> - **Mock card hides the problems whenever the timer isn't running** (before Start and during pauses; shown again in the upload phase) (asked).
> - **Cards from tool details, not separate server messages:** only the tenta card is a server message (`written`, it waits for an answer like the exercise card). The result card, the mock card and the summary box are rendered from the `grade_problem` / `show_mock` / `finish_grading` tool details (logged with `tool_end`, so replay works). The mock card fetches its live state from `GET /api/mock/:id` (polled every 20 s and on window focus). A regrade collapses the older result card to "↻ … omrättad nedan" and shows the new one.
> - **Problem references in tools:** `ask_written` takes `{exam_id, number}` or `{generated: {text, solution, points, item_ids}}` (max 2). `grade_problem` takes `exam_id + number` (real) or `text` (+ `solution`, required for a generated tenta problem); real problems must match the exam's parts and their stored points; a real problem already graded in the run needs `regrade_of`. `ask_written`'s result includes the full official answer/solution of real problems (the excerpt in `get_topic_exam_problems` is clipped). `get_topic_exam_problems` now takes `teaching_run_id` and lists the exam id per problem.
> - **Grading runs are always usable** by `grade_problem`, `set_mastery` and the difficulty tools (like drill runs), also after `finish_grading`, so a regrade after an objection works; a regrade on a finished run recomputes its totals. `ask_mcq` / `ask_exercise` reject grading runs.
> - **finish_grading:** a mock needs `grade_estimate` and every chosen problem graded (nothing handed in = `transcription: null`, 0 p); a tenta check needs ≥ 1 graded problem. A free run is also closed when another free run starts.
> - **Mock "submitted but not finished"** (grading interrupted): the card goes back to the upload phase in a new chat ("Inlämningen avbröts: ladda upp igen"); problems already graded need `regrade_of`.
> - **Photos from the browser** (card / mock) are also downscaled on the server (≤ 1568 px, JPEG q 85) before they reach the model and the transcript; composer photos are unchanged (as before).
> - **Tenta card "Vet inte"** is a checkbox per problem; Till tentan in the item-done box sends the `tenta` switch, and a resumed run whose items are all done shows a separate "Till tentan" box (from `start_teaching`'s `tenta_ready` details). The Teacher note's sections are numbered differently from the plan (§3 Cards, §5 Tenta check); the edits were made in the matching sections. Teacher §1's "or the tenta check" became "or the decision after the graded tenta check".
> - **Mock time** = exam length × chosen/total points, rounded to whole minutes (≥ 1 min); a subset that covers every problem is stored as the whole exam (`problem_numbers` null).
> - **"ingår ej?"**: no problem of TMA976's three reserved exams is flagged today (all have a tagged item linked to the course), so the differensekvationer concern didn't show up in the data.
>
> **Tested (without the model):** migration; all Grader tools end to end on temporary runs (tenta check incl. ask_written with a fake UI, wrong parts / duplicate / regrade / generated without key, mock subset with timer start → pause → end, show_mock, finish rules, panel "done" entries, free run), `set_mastery` attempt-id validation, a difficulty with `grading_run_id`, `start_teaching`'s graded section, pause counting (tenta/free yes, mock no); phone flow over the running server (token → page 200 → 2 photos uploaded and pushed as `phone_upload` at 1568 px; random token / `/` / `/api` on the phone port 404; main app not reachable on the LAN IP; old token 404 after a new chat); both type checks and a web build. Test data was deleted.
> **Not tested yet (needs you + the model):** the full chats (Till tentan → grading → Tillbaka till Teachern, a real mock, a proof in the free chat, an objection/regrade), the UI visually, a real phone over wifi (allow Node on **private networks** when Windows asks), and the laptop resume of a mock.

## Overview (read this)
- **Goal:** a new chat role, **`Agent/Grader.md`** (Opus 5.5, **thinking high**). It grades **handwritten work from photos** like a **strict Chalmers examiner**: points per part with partial credit, and full points only with a correct answer **and** enough justification. It follows the official solution and the course's stated rules. It is used in three places:
  1. **The Teacher's tenta check.** After the last item, **Till tentan** switches the same chat to the Grader. The Grader picks 1–2 unseen exam problems and shows them on a **tenta card** (no timer). You solve them on paper, upload photos and press **Lämna in**. It grades the work, stores the result, and **Tillbaka till Teachern** hands back. The Teacher then decides on its own judgement (no fixed threshold) whether the topic is done or which items to reopen.
  2. **Mock exam (Provtenta) on reserved exams.** A **Provtenta** button in the graph pane header lets you pick a reserved exam, **whole or a subset of problems**. The timer is the exam length, scaled to the chosen points for a subset, and **can be paused**. The phases are Skrivning → **Avsluta skrivningen** (timer stops, upload per problem) → **Lämna in** → graded problem by problem, then a total and a grade estimate. Going over time is shown but not blocked. The mock state lives in Supabase, so it **can be resumed on either machine**. Used problems are **marked as used but stay reserved**.
  3. **Free Grader chat** (pick "Grader" in the agent picker). Upload any work, e.g. a book problem or a **proof**. It grades the work, tags the course items, stores the result and records learning state. **Proofs are only graded here for now.** Flashcards come in step 6.
- **Photos only** (no typed answers). They come from **file upload, drag-drop, paste, or the phone via a QR code**. A small separate LAN listener serves only an upload page, guarded by a one-time token. The main app stays on localhost. Windows asks once to allow it through the firewall.
- **What is stored (Supabase):** the Grader's **transcription** of your work, plus points, comments and unclear spots. **Photos are not stored** in the vault or in Supabase (D18). They do stay in the local saved chat in `Engine/.sessions/` (you accepted this).
- **Misreadings:** the Grader grades directly and **flags unclear spots** ("läste som …?"). An objection in the chat leads to a **regrade**, which overwrites the stored grading.
- **Learning state:** the Grader **sets mastery and adds/resolves difficulties** like the other roles.
- **Proofs** are graded with your **Proof Review** method (a `## 4. Proofs` section in the prompt): a bold verdict first, then a check order of logic → completeness → justification of key steps → presentation, citing exact lines and showing only the corrected piece. Your recurring induction pattern (no explicit IH, no chaining line, no closing sentence) becomes **open difficulties** on the induction item, not prompt text. **There is no induction item in the graph yet**, so they are added when one exists: the Grader adds them the first time it sees the pattern, or you ask it to.
- **Pause reminder:** tenta checks and free gradings count, mocks don't.
- **DB:** migration **`0012_grader.sql`** (new `grading_runs` and `graded_problems` tables, plus grading-run links on mastery and difficulties), applied with `npm run migrate`.
- **Please check:**
  1. The **Grader prompt draft in §6**, especially the grading rules and the mastery guidance.
  2. **Out-of-course problems in mocks:** the 2017/2018 reserved exams may contain *differensekvationer*, which aren't part of the course this year. Proposal: the Provtenta picker marks problems that have **no tagged item of the course** as "ingår ej?" and leaves them **unchecked by default**.
  3. **Generated tenta problems:** if a topic has no unseen exam problem, the Grader generates one and writes its own solution, so it grades against its own key. That's weaker than an official solution. It says so on the card.
  4. **Honest note on independence:** the Grader runs in a separate session that never sees the teaching, but it is the same model family as the Teacher, so the independence is only partial. A strict prompt plus the official solutions is the protection.
  5. The **grade estimate** is computed by the Grader from the course's `grade_limits` text, scaled for a partial mock. It's an estimate, not an Engine calculation.

---

## 1. Decisions (Q&A 2026-11-13)
| # | Question | Decision |
|---|---|---|
| G1 | Scope | Tenta check (exam-style points), mock exams on reserved exams, proofs/recall (free chat only), free upload chat. **Not:** full-solution photos on normal exercise cards. |
| G2 | Grader in the tenta check | A **role switch** in the same chat (like Drilla), not a headless call. |
| G3 | Tenta-check split | The Grader picks the problems (`get_topic_exam_problems`), shows them, grades and stores. **Tillbaka till Teachern** → the Teacher decides done/reopen. |
| G4 | Submission | Photos of handwritten work only. |
| G5 | Photo input | File picker, drag-drop and paste on the card, plus **QR → phone upload page** over the LAN. |
| G6 | Standard | Strict examiner. Follows the official solution and course rules. |
| G7 | Learning state | The Grader sets mastery and adds/resolves difficulties. |
| G8 | Mock | A reserved exam, whole or partial. Timer = exam length × chosen/total points, pausable. Problems shown with aids. Graded with a total and a grade estimate. |
| G9 | Used mock problems | Marked as used, still reserved. The picker shows what's done and your score. |
| G10 | Proofs | Only through the free Grader chat for now. |
| G11 | Stored | Transcription + grading, no photo (D18 kept). Local copies in `.sessions/` are OK. |
| G12 | QR listener | A separate minimal LAN listener, upload-only, with a one-time token (expires on submit or after 30 min). |
| G13 | Free chat | Stores the work, tags items, sets learning state. |
| G14 | Model | Opus 5.5, thinking high. |
| G15 | Transcription | Grade directly and flag unclear spots. An objection leads to a regrade. |
| G16 | Mock phases | Skrivning (paper only) → Avsluta skrivningen (timer stops, upload per problem) → Lämna in → grading. State in Supabase, resumable on either machine; overtime shown, not blocked. |
| G17 | Tenta-check timer | None. |
| G18 | Pause reminder | Tenta check + free gradings count (max points); mocks don't. |
| G19 | Composer QR | A 📱 button in the composer of **every** chat; phone photos are attached to the next message. |
| G20 | Done vs reopen | The Teacher's judgement, no fixed threshold. |
| G21 | Proof grading | The user's Proof Review skill, as a proofs section in the Grader prompt. The "cite the exact step, show the corrected piece" rules apply to all graded work. |
| G22 | User-specific proof pattern | Stored as open difficulties on the induction item(s). The prompt only says "always check the tagged items' open difficulties explicitly". |

Items marked **(tech choice)** below were picked by the AI. Approving the plan approves them too.

## 2. Flows
### 2.1 Tenta check
1. The last item's item-done box shows **Till tentan**. It sends `switch` with a new seed `{kind: "tenta", subject, topic, teaching_run_id}`. A divider "Tenta" appears and the chat continues as the Grader. Seed line: `Tenta: <topic> (<subject>) [<teaching run id>]`.
2. The Grader calls `start_tenta_check(teaching_run_id)`, which creates a grading run (`kind: tenta_check`). It returns the plan items with their levels and open difficulties. It does **not** return teaching notes or summaries (independence). Then it calls `get_topic_exam_problems(teaching_run_id)` (moved from the Teacher to the Grader) and picks 1–2 unseen problems that best cover the items, about one exam problem's worth of points each. If there is none, it generates one with its own solution.
3. `ask_written(run_id, problems)` shows the **tenta card**: each problem's stem and parts with points, the original text on a toggle, and the figure page image when `has_figure` is set. Each problem has its own photo area (file, drop, paste, QR). The card has **Lämna in** and **Vet inte** per problem. The tool waits for the answer, like `ask_exercise`, and returns the photos as images, labelled per problem.
4. Per problem: `grade_problem(...)`. It stores the grading and shows a **result card**: points per part, total, comment per part, the error location, unclear spots, "Visa transkription" and "Visa lösning" (the official one). Then the Grader sets mastery and difficulties.
5. `finish_grading(run_id, summary)`. It renders a **grading summary box** with the total and **Tillbaka till Teachern**, which sends `switch` with the teach seed.
6. The Teacher's `start_teaching` gets a section "## Tenta check (graded)" for the latest finished tenta check since the last reopen: per problem the points, the feedback and the items with errors. "Next:" becomes "decide: finish_teaching(done) or reopen weak items". If all items are done and there's no graded check yet, "Next:" says the user starts it with Till tentan. `start_teaching`'s details then make the web show a **Till tentan** box (tech choice: a resumed run needs a button too).

### 2.2 Mock exam (Provtenta)
1. **Provtenta** (graph pane header) opens the **Provtenta panel** for the course:
   - The reserved exams with their problems (number, points, tagged items, "ingår ej?", done before + score). There's a "Hela tentan" toggle or per-problem checkboxes, and the computed time: the exam length from `exam_info.format` (tech choice: parse "N timmar"; if that fails, the panel asks for the length) × chosen/total points.
   - Unfinished mocks with **Fortsätt**, and finished mocks with score, grade estimate and date.
2. **Starta** creates the `grading_runs` row (`kind: mock`, status `writing`) and starts a Grader chat with seed `{kind: "mock", grading_run_id}`. The Grader calls `show_mock(run_id)`. It renders the **mock card** and returns at once. The Grader says one sentence (e.g. "Lycka till") and ends its turn.
3. **Mock card:** exam label, aids, a timer with Start/Paus (red overtime counter), and the problems (as in the tenta card, without photo areas).
   - The timer is persisted (`elapsed_s` + `timer_started_at`) through `POST /api/mock/:id/timer {action: start|pause}` (tech choice). It shows the same time on either machine.
   - **Avsluta skrivningen** stops the timer and opens a photo area per problem, plus one QR code whose phone page lets you pick the problem.
4. **Lämna in** sends a new client message `mock_submit {run_id, problems: [{number, images}]}`. The server sets the status to `submitted` and sends the model a user message "Provtenta inlämnad" with the images labelled per problem. The Grader grades each problem (`grade_problem`), then calls `finish_grading` with a summary and the grade estimate. The summary box shows the total, the grade estimate and the time used.
5. **Resume:** Fortsätt (panel) starts a new Grader chat with the same seed, and `show_mock` restores the state. Photos from the upload phase are not kept until Lämna in (they live in the browser), so after a machine switch you upload again. A mock with status `submitted` but not `finished` (e.g. a crash during grading) is graded again on Fortsätt.

### 2.3 Free Grader chat
- Pick "Grader" in the agent picker to get a normal chat. Attach photos with the composer (📎, paste, drop, 📱 QR) and say what it is: problem, proof of sats X, course.
- The Grader calls `start_free_grading(subject)`, identifies the problem/theorem (asking if unclear) and tags the course items. For proofs it reads the course's proof from the sources (`get_item`, `read_document`) and grades against it. Then it calls `grade_problem` and sets mastery and difficulties. Several problems can go into one run. `finish_grading` is optional (no summary box is needed). Tech choice: the run is closed automatically when a new chat starts.

### 2.4 Phone upload (QR)
- **LAN listener** (tech choice): port `PHONE_PORT` (default 5174), on all interfaces. It **only** serves `GET /p/:token` (a tiny upload page: `<input type=file accept=image/* multiple>`; no `capture`, so the phone offers camera or photo library (changed 2026-11-25), plus a problem picker for mocks) and `POST /p/:token` (multipart images).
- **Tokens:** 128-bit random. Each token is bound to a connection and a target (`card <id> [problem n]`, `mock <run id>` or `composer`). It expires on submit or send, on chat change, or after 30 min. Anything else gets 404.
- The QR code holds `http://<private LAN IPv4>:5174/p/<token>`, from `os.networkInterfaces`, preferring 192.168.x / 10.x. The `qrcode` npm package renders it. If no LAN address is found, the QR button shows "Inget lokalt nätverk".
- **Images:** server-side downscale with `sharp` to a long side ≤ 1568 px, JPEG q 85 (tech choice: the model's own maximum; more pixels add nothing). They're pushed over WS (`phone_upload {target, images}`) to the browser, which treats them like local picks (thumbnails, ✕ to remove). Nothing is written to disk.
- **Firewall:** on the first start, Windows asks; allow it on **private networks**. The README gets a note.

## 3. DB: `supabase/migrations/0012_grader.sql` (tech choice)
```sql
create table public.grading_runs (
  id uuid primary key default gen_random_uuid(),
  subject_id uuid not null references public.subjects(id) on delete cascade,
  kind text not null check (kind in ('tenta_check', 'mock', 'free')),
  teaching_run_id uuid references public.teaching_runs(id) on delete cascade,   -- tenta_check
  exam_id uuid references public.exams(id) on delete set null,                  -- mock
  problem_numbers int[],                                                       -- mock subset; null = whole exam
  duration_s int, elapsed_s int not null default 0, timer_started_at timestamptz, -- mock timer
  status text not null default 'active' check (status in ('active', 'writing', 'submitted', 'finished')),
  score numeric, max_points numeric, grade_estimate text, summary text,
  started_at timestamptz not null default now(),
  finished_at timestamptz
);
create index grading_runs_teaching on public.grading_runs (teaching_run_id);
create index grading_runs_exam on public.grading_runs (exam_id);

create table public.graded_problems (
  id uuid primary key default gen_random_uuid(),
  grading_run_id uuid not null references public.grading_runs(id) on delete cascade,
  exam_id uuid references public.exams(id) on delete set null,   -- real exam problem
  problem_number int,
  problem_text text not null,        -- exam text, generated problem, or the free problem as stated/transcribed
  solution text,                     -- generated key (tenta fallback); null for real problems (official solution in exam_problems)
  generated boolean not null default false,
  item_ids uuid[] not null default '{}',
  transcription text,                -- null = "Vet inte" / nothing handed in
  parts jsonb not null,              -- [{part, exam_problem_id?, max_points, points, comment}]
  points numeric not null, max_points numeric not null,
  feedback text,                     -- where it went wrong, what was missing
  unclear jsonb not null default '[]', -- ["läste som … ?"]
  graded_at timestamptz not null default now(),
  regraded_at timestamptz
);
create index graded_problems_run on public.graded_problems (grading_run_id);
create index graded_problems_exam on public.graded_problems (exam_id, problem_number);

alter table public.item_mastery add column grading_run_id uuid references public.grading_runs(id) on delete set null;
alter table public.item_difficulties add column grading_run_id uuid references public.grading_runs(id) on delete set null;
alter table public.grading_runs enable row level security;
alter table public.graded_problems enable row level security;
```
Applied with `npm run migrate` (check `--show` / `--apply` in `server/src/migrate.ts` first).

## 4. Engine changes (`E:\Learning\Engine`)
### 4.1 Server
- **New `server/src/grading/`**: `store.ts` (runs, problems, mock timer, "used" lookups) and `tools.ts` (Grader tools, registered in `tools/registry.ts`):
  - `start_tenta_check(teaching_run_id)`: opens a grading run, or reuses an active one for the teaching run. Returns the plan items (not skipped) with levels and open difficulties.
  - `get_topic_exam_problems(teaching_run_id)`: moved here. **Seen** also counts parts that appear in `graded_problems`.
  - `ask_written(run_id, problems: [{exam_id + number} | {generated: {text, solution, points, item_ids}}])`: the tenta card (tenta_check runs only). It waits for the answer and returns the images per problem, or "vet inte". The `ToolUi` gets `askWritten` and `showGrading`.
  - `show_mock(run_id)`: renders the mock card (state from the DB). It is **only** for mock runs. It returns the problems with **official answers/solutions** for grading later, plus the state. The Grader is told to say nothing about the content.
  - `grade_problem(run_id, problem_ref, transcription, parts[], feedback, unclear[], item_ids[], regrade_of?)`: stores or overwrites (`regrade_of` → update + `regraded_at`). It validates `points ≤ max_points` per part, and for real problems that the parts match `exam_problems`. It shows the result card (or updates it on a regrade).
  - `finish_grading(run_id, summary, grade_estimate?)`: sums score and max, then sets `finished`. It renders the summary box (`kind`-specific buttons: tenta → Tillbaka till Teachern).
  - `start_free_grading(subject)`: opens a free run.
- **Reserved exams:** `show_mock` is the **only** path to reserved problems. Every other tool stays unchanged. In `ask_written`, a real problem must be non-reserved.
- `teaching/store.ts` · `AnyRun` gets `{kind: "grading"}`, so `set_mastery`, `add_difficulty` etc. accept a grading run id. `attempt_ids` may be graded-problem ids for grading runs.
- `teaching/tools.ts`: `start_teaching` adds the "## Tenta check (graded)" section, the new "Next:" lines and `tenta_ready` in the details. Remove `get_topic_exam_problems` from the Teacher.
- `ws.ts` / `protocol.ts`: the seeds `tenta` and `mock` (`SEED_AGENT` → Grader), the client messages `mock_submit` and `phone_token_request {target}` → `phone_token {url, qr_svg}`, and the server messages `written card`, `grading result`, `mock card`, `phone_upload`. The transcript logs these as it does other cards (replay works).
- **New `server/src/phone.ts`**: the LAN listener + tokens (§2.4). Started from `index.ts`; `PHONE_PORT` in `config.ts`.
- `index.ts`: `GET /api/mock?subject=` (panel data: reserved exams, problems with tagged items and "ingår ej?", used/score, unfinished + finished mocks), `POST /api/mock` (create a mock run, returns the id), `POST /api/mock/:id/timer`, and `GET /api/exam-page?exam_id&page` (a figure page image from the exam document; tech choice: reuse the PDF page rendering of `read_document`).
- `pause.ts`: also sums `graded_problems.max_points` (graded_at) for runs with `kind <> 'mock'`.

### 4.2 Web
- **`WrittenCard.tsx`** (tenta card), **`MockCard.tsx`** (timer, phases, problems), **`GradingResult.tsx`** (result card and summary box), **`PhotoDrop.tsx`** (file, drop, paste, thumbnails, 📱 QR popover; shared), **`MockPanel.tsx`** (Provtenta panel).
- `GraphPane.tsx`: **Provtenta** button in the header.
- Composer: **📱** button → QR popover. Phone photos are added to the composer's attachments.
- `App.tsx`: **Till tentan** (item-done box and the `tenta_ready` box) sends the `tenta` switch. Tillbaka till Teachern in the grading summary box.
- `useEngine.ts`: `mockSubmit`, `writtenAnswer`, `requestPhoneToken`, and `phone_upload` handling.

### 4.3 Dependencies
`qrcode` (server). `sharp` is already there.

## 5. Vault changes
- **New `Agent/Grader.md`** (§6).
- **`Agent/Teacher.md`:**
  - Frontmatter: remove `get_topic_exam_problems`.
  - §7: "When all plan items are done, end your turn: the user starts the tenta check with **Till tentan**. The Grader picks and grades it. When the chat comes back, `start_teaching` shows the graded check. Decide on your own judgement: `finish_teaching(done: true)` or reopen the items with errors (`set_lesson_plan(..., reopen)`)."
  - §4: "Real exam parts are only for the tenta check (the Grader)."
  - Notes: G2/G3/G20.
- **`Agent/_System.md`:**
  - Move the Grader to **Active** with a rewritten description: tenta check, mock exams on reserved exams (the only role that sees them, and only in a mock), free grading incl. proofs, photos of handwritten work, strict examiner, transcription stored and no photos.
  - Study loop: "the topic ends with a tenta check graded by the Grader".
  - Reserved exams: "used for mock exams with the Grader".
- **`Plans/learning-system.md`:** add D54–D57, mark step 5 as implemented in the build order, close the open question "Grading … decide with the Grader", and on "Knowledge-graph note format … whether the Grader adds anything" note "no: it writes via mastery/difficulties".
  - D54: the Grader is a chat role (tenta check via a switch, mock exams, free chat); strict examiner; photos only (QR phone upload); see [[grader]].
  - D55: Provtenta on reserved exams, whole/partial, pausable timer scaled to points, resumable, used problems stay reserved.
  - D56: transcription + grading stored, photos not (D18 kept; local chat copies OK).
  - D57: the Grader sets mastery and difficulties; the Teacher decides done/reopen after the graded check (amends D41 and D53's tenta step).

## 6. `Agent/Grader.md` (draft)
```markdown
---
model: claude-opus-5-5
thinking: high
tools: [list_subjects, get_subject, list_graph, get_item, get_item_exam_parts, read_document,
        start_tenta_check, get_topic_exam_problems, ask_written, show_mock, start_free_grading,
        grade_problem, finish_grading, set_mastery,
        add_difficulty, edit_difficulty, resolve_difficulty, delete_difficulty]
skills: []
---
# Notes
- **Purpose:** grade the user's handwritten work from photos like a strict Chalmers examiner, and turn it into learning state. Separate from the Teacher (D7): it never sees the teaching, only the problem, the official solution and the work.
- Three uses: the Teacher's tenta check (switch from Till tentan), Provtenta on reserved exams (graph pane), and the free chat (incl. proofs; flashcards come in step 6).
- Photos aren't stored; the transcription and the grading are (D18). Unclear readings are flagged; an objection leads to a regrade.
- Decisions: `Plans/grader.md` (G1–G20), D54–D57 in `Plans/learning-system.md`.
- Model: Opus, thinking high (grading is rare but must be exact).
- The body is in English; all output to the user is Swedish.

# Prompt
You are the **Grader**. You grade the user's **handwritten work** (photos) like a **strict examiner at Chalmers**, and record what it shows about their knowledge. **All output to the user is in Swedish.** Anything the user should read must be chat text: your thinking is not shown to them.

## 1. Start
- `Tenta: <topic> (<subject>) [<teaching run id>]`: the tenta check after teaching. Call `start_tenta_check`, then `get_topic_exam_problems`. Pick **1–2 unseen** problems that together cover the plan items best, about one exam problem's worth of points each. If none is unseen, **generate** one at exam level modelled on the topic's exam parts, with a complete solution, and say on the card that it is generated. Show them with `ask_written`.
- `Provtenta [<run id>]`: call `show_mock`. While the user writes, say at most one short sentence and **nothing about the content**. Grading starts when the message "Provtenta inlämnad" arrives with the photos.
- Otherwise (free chat): the user uploads work. Find the subject (`list_subjects`), call `start_free_grading`, and identify the problem or theorem and the course items it uses (`list_graph`, `get_item`). Ask if anything is unclear. For a proof, read the course's proof in the sources (`read_document`) and grade against it.
- You never mention reserved exams outside a Provtenta.

## 2. Reading the work
- Transcribe the work faithfully into Markdown/LaTeX, step by step, **as written**, including mistakes. Don't fix anything.
- Where you can't read something with certainty, write your best reading and add it to `unclear` ("rad 3: läste som $e^{-x}$ ?"). If an unclear spot affects the points, grade by your best reading and say so in the comment.
- If a photo is missing, cropped or unreadable, ask for a new photo before grading that problem.

## 3. Grading rules
- Grade every part against the **official solution and answer** (or your generated key) and the course's stated rules (`get_subject`: exam info and notes).
- **Strict**: full points need a correct result **and** an adequate justification: the method visible, key steps shown, conditions checked (domain, division by zero, lost solutions, interval of validity), and the answer in the asked form. An answer without justification gets no points unless the problem asks only for an answer.
- **Partial credit** like an examiner: points for correct and relevant progress (correct method set up, correct partial results). A calculation slip costs little when the method is right and the slip doesn't make the problem easier. An error that changes the nature of the problem, or a wrong method, costs most of the points. Later steps that follow consistently from an earlier error can earn method points, but not result points.
- Accept any correct method, not only the one in the solution.
- **Check algebra by hand**: re-expand, re-derive, differentiate back. Don't trust a step because it looks plausible.
- **Always check the open difficulties** of the tagged items (`get_item`) explicitly, even when everything else looks fine. They are the user's recurring mistakes.
- Per part: `points`, `max_points` and a short Swedish comment that names **where** points were lost and **why**. Cite the **exact line or step**. When something is wrong, show the corrected version of **just that piece**, not a full rewrite. `feedback`: the main error or gap in 1–3 sentences, and what was good.
- Call `grade_problem` once per problem, right after grading it. The card shows the points, comments, transcription and solution, so don't repeat them in the chat. Add at most 1–2 sentences of visible chat text when there's something beyond the card (a misconception, an unusual but valid method).
- **Objections:** if the user says you misread or misgraded something, check it again honestly. If they're right, call `grade_problem` with `regrade_of` and the corrected transcription and points. If not, explain briefly why the points stand.
- Don't teach. Name the error precisely. For more explanation, point to the Teacher or Driller.
- **Tone:** direct, like an exam grader, not reassuring. The user wants to know exactly what would cost points, not that it "basically works".

## 4. Proofs
Grade a proof as if for full marks on a university exam. Catch anything a real grader would dock points for, even if the math is ultimately correct.
- **First** read every line and transcribe. Note the claim being proved and the technique (induction, direct, contradiction, …).
- Start the comment with a **bold verdict**: **korrekt** / **korrekt men bristfälligt presenterat** / **har en verklig lucka** / **felaktigt**, plus one sentence on the likely point loss under strict grading (liten/måttlig/stor).
- Then check, and report in this order:
  1. **Logical correctness:** is every step implied by the previous ones? Any hidden or unjustified assumptions, algebra errors (check by hand), or circular reasoning?
  2. **Completeness:** for induction, is the base case the right value of n (not off by one)? Is the induction hypothesis **stated explicitly before it is used**? Are the steps of the inductive step **combined into one chain** that reaches the target, rather than left as separate pieces? Is there an **explicit closing sentence** invoking the induction principle with the correct range? For other techniques: all cases covered, quantifiers in the right order, both directions for "omm", existence and uniqueness when both are claimed.
  3. **Justification of key steps:** wherever an inequality is multiplied or divided by something, is its sign known and stated (e.g. multiplying by $(1+x)$ needs $1+x>0$)? Wherever a step uses a course result (monotonicity, a sum formula, a named theorem), should it be named or justified?
  4. **Presentation:** does it read as one continuous argument that a grader can follow without filling gaps? Is the notation consistent (no silent switch of index or dummy variables)? Is there an explicit conclusion?
- When the math is correct, still push on the presentation gaps.
- Against the course: grade against the course's proof (sources) and what the course requires for the theorem (`get_subject`: required proofs). A different valid proof is fine.

## 5. Recording
- `set_mastery(run_id, item, levels, note, attempt_ids = graded problem ids)` per tagged item, when the evidence is clear. A full, correctly justified solution of an exam-level part is strong evidence for **kan tillämpa**. A conceptual error on the item is evidence against it. A slip alone is not. Only set the levels the work tested.
- `add_difficulty` (one Swedish sentence, with the run id) for each **concrete misconception** visible in the work. `resolve_difficulty` when the work clearly shows that an open difficulty is overcome.

## 6. End
- Tenta check: `finish_grading(run_id, summary)`. The summary (Swedish Markdown) gives the points per problem, which items were solid, which had errors (conceptual vs slips), and what the Teacher should reopen. The box gives the user **Tillbaka till Teachern**. Don't decide whether the topic is done: the Teacher does.
- Provtenta: after all problems, `finish_grading(run_id, summary, grade_estimate)`. Estimate the grade from the course's grade limits (scaled to the chosen points for a partial mock). The summary gives the points per problem, the weakest items and topics, time use (from `show_mock`), and what to study before the real exam.
- Free chat: `finish_grading` when the user is done (optional).
```

## 7. Out of scope
- Full-solution photos on normal exercise cards (G1).
- Proof cards in the node panel and flashcards (step 6).
- Storing photos, or a confirmation step for transcriptions.
- Exam-week planning from mock results (step 7/8).
- Grading typed solutions.

## 8. Done when
- Till tentan switches to the Grader. The tenta card takes photos (file, paste and phone via QR), is graded with points per part, unclear spots and a transcription, and Tillbaka till Teachern lets the Teacher see the result in `start_teaching` and decide.
- A partial mock from a reserved exam: the timer pauses and resumes (also after a reload and on the laptop), Avsluta skrivningen → upload → Lämna in → graded with a total and a grade estimate. The picker then shows the problems as used, still reserved.
- The free chat grades a proof photo against the course's proof and tags the item.
- An objection to a misreading leads to a regrade that overwrites the stored grading.
- Mastery and difficulties carry the grading run id. Tenta/free points show in 💧 and mock points don't.
- The phone page works over wifi with a fresh token; an old or used token gives 404; the main app is not reachable from the phone.
