# Step 0 — Foundation: Implementation Plan (APPROVED)

> **Status (2026-11-03): implemented, verified on the desktop (G1–G4 ✓). G5 (laptop) postponed by the user.**
> Changes during implementation:
> - Sessions are stored in `Engine/.sessions/` (gitignored).
> - The system prompt uses the XML tags `<system_overview>`, `<role>` and `<user_profile>`.
> - Model lookup: a bare id is matched only among providers you're logged in to; `provider/id` also works.
> - The Engine doesn't load pi extensions, context files (AGENTS.md), prompt templates or global skills.
> - Server dev runs `node --watch --import tsx` instead of `tsx watch`, which hung under concurrently.

Parent plan: [[learning-system]]. Implementation must follow this document mechanically.
Items marked **(tech choice)** were not discussed individually. They were chosen by the AI because the user said "AI writes the code, optimize for the best architecture". Approving this plan approves them too.

## Goal / done when
1. `npm run dev` in `E:\Learning\Engine` starts everything and opens the browser.
2. You chat with the **Assistant** agent (loaded from the vault) with streaming replies, rendered Markdown + KaTeX math, image paste/upload, and visible tool activity.
3. You ask the Assistant to save a test record, and it lands in Supabase. On the laptop, the Assistant can list that record.
4. Edit `Agent/Assistant.md` in Obsidian on one machine. After the auto-push and a restart (pull) on the other machine, the Engine there uses the edited version.

## Prerequisites (user actions, guided by the agent)
- [x] Install GitHub CLI (`winget install GitHub.cli`), run `gh auth login`.
- [x] Create a new Supabase project in the dashboard and give the agent the **Project URL** and the **service-role key**, pasted into `Engine/.env` yourself (never in chat or git).
- [ ] Laptop (later): pi installed and logged in (`~/.pi/agent/auth.json`), Node 24, git, gh.

## A. Vault (`E:\Learning\Pi_AI` → GitHub `learning-vault`, private)
1. `.gitignore`: `.obsidian/workspace*.json`, `.obsidian/cache`, `.trash/`.
2. `git init`, initial commit, `gh repo create learning-vault --private --source . --push`.
3. New notes:
   - `Agent/_System.md`: overview of the whole system (purpose, the roles and how they work together, vault vs Supabase split). First draft written by the agent for the user to edit. Only roles that exist get described in detail; planned ones are listed briefly.
   - `Agent/Assistant.md`: test role. Frontmatter:
     ```yaml
     model: claude-opus-5-5      # current pi default; editable
     thinking: medium
     tools: [save_test_record, list_test_records]
     skills: []
     ```
     Body: short instructions for a general helper used to test the Engine.
4. Existing `Agent/teacher.md` stays untouched; it gets frontmatter in step 4 (Teacher).

## B. Engine repo (`E:\Learning\Engine` → GitHub `learning-engine`, private)
Structure (npm workspaces) **(tech choice)**:
```
Engine/
  package.json          # workspaces: server, web; script "dev"
  .env.example          # committed template
  .env                  # local only (gitignored)
  README.md             # setup for a new machine (desktop/laptop)
  supabase/migrations/  # SQL files, applied by hand in Supabase SQL editor
  server/               # Node + TypeScript
  web/                  # React + Vite + TypeScript
  sympy/                # Python/SymPy helper (empty placeholder + README)
```
`.env` keys: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `VAULT_PATH=E:\Learning\Pi_AI`, `PORT=5174`.

## C. Server (`server/`)
**(tech choices)**: Express + `ws` WebSocket (two-way: streaming out, prompts/abort in, later interactive quiz UI), `tsx watch` for dev, `gray-matter` for frontmatter, `@supabase/supabase-js`, `chokidar` for watching the vault, plain `git` via child_process.
Dependency: `@earendil-works/pi-coding-agent` (pinned to the installed 1.5.0).

Modules:
1. `config.ts`: loads and validates `.env`.
2. `vault/agents.ts`: reads `Agent/<Role>.md` (frontmatter + body), `Agent/_System.md` and `USER.md`. Builds the system prompt as `_System` + role body + USER.md, which **replaces** pi's default prompt. Errors (missing note, unknown tool or skill) are shown in the UI.
3. `vault/skills.ts`: resolves frontmatter `skills` names to `Skills/<name>/SKILL.md` via `skillsOverride`.
4. `tools/registry.ts`: custom tools by name. Built-in pi tool names (read, write, …) are also allowed in frontmatter, with `cwd` = vault.
5. `tools/test.ts`: `save_test_record(text)` and `list_test_records()` against the Supabase table `test_records`.
6. `agentSession.ts`: creates a pi session via the SDK from an agent definition. Uses the default `ModelRuntime` (your pi login) and persistent local sessions (D5: not synced).
7. `ws.ts`: protocol (client→server: `start {agent}`, `prompt {text, images}`, `abort`; server→client: text deltas, thinking (collapsed), tool start/end, errors, done).
8. `vault/sync.ts`:
   - On start: `git pull --rebase`. If it fails (conflict or offline), show a warning banner and continue.
   - Watch the vault: 60 s after the last change → `git add -A`, commit `auto-sync from <hostname> <ISO time>`, push.
   - On shutdown (Ctrl+C): flush pending changes.
   - If a push is rejected: pull --rebase, retry once, otherwise show a warning.

## D. Supabase
`supabase/migrations/0001_test_records.sql`: table `test_records (id uuid pk default gen_random_uuid(), text text not null, machine text, created_at timestamptz default now())`, with RLS enabled and no public policies (the server uses the service-role key).

## E. Web app (`web/`)
**(tech choices)**: React + Vite + TS, `react-markdown` + `remark-math` + `rehype-katex` (+ `remark-gfm`).
- Single chat page: message list (streaming, Markdown + KaTeX), input box (Enter sends, Shift+Enter newline), image paste/drag/upload with thumbnails, Stop button, "New chat" button.
- Tool activity shown as compact collapsible lines ("🔧 save_test_record …✓").
- Header: active agent name, vault sync status (synced / pending / warning).
- Vite dev server proxies `/ws` to the server. Bound to localhost only.

## F. Dev command
Root `npm run dev` runs server + web with `concurrently` **(tech choice)** and opens the browser.

## G. Verification (checklist, run together with user)
1. Chat works, with streaming and math such as `$\int_0^1 x^2\,dx$` rendering correctly.
2. A pasted image is described correctly by the Assistant.
3. "Save a test record: hello from desktop" → the row is visible in Supabase.
4. Edit `Assistant.md` → after ~1 min a commit appears on GitHub.
5. Laptop: clone both repos to the same paths, follow README, `npm run dev`. The Assistant lists the desktop record and uses the edited prompt.

## Out of scope for Foundation
Learning agents, real data model, SymPy logic, Canvas tools in the Engine, session list/resume UI, phone access.
