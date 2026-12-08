# Plan: Memorera card groups (custom groups such as "Standardutvecklingar") — APPROVED 2026-11-18

> **Status: IMPLEMENTED 2026-11-18** (Engine commit `af82368`, migration `0014_card_groups.sql` applied (`--show` → asked → `--apply`); vault: `Agent/CardMaker.md` (tools, Notes, `## 2. Card groups`), `Agent/CardMakerTopic.md` (Notes), `Plans/memorera.md` (status line), `Plans/learning-system.md` D63).
>
> **Deviations / decisions made during implementation:**
> - **`list_cards` with `group` + item/topic/subject = the intersection** (asked): e.g. group + subject = the group's cards among that course's content items. `group` alone lists the whole group (any course). Without `group`, exactly one of item/topic/subject as before.
> - **REST responses** (the plan named only two): `PATCH /api/memorize/groups/:id` returns the group (like POST). `DELETE /api/memorize/groups/:id?current=` returns `memorizeState()`, since deleting a ticked group changes the selection. `PUT /api/memorize/card-groups` passes `card_id` as the current card. If the change removes the card from the selection (e.g. the switch is off and it leaves its only ticked group), the next card is shown.
> - **The new-card plan for a group card from a non-chosen course** counts under that course, with that course's next exam. The forecast still marks only the chosen courses' exams. Cards without any course count under **Övrigt** (no exam), as planned.
> - **`create_card` in a job:** the `groups` parameter is left out of the job's schema. If the scope's group was deleted while the jobs were queued, the card is still created, just without the group. The tool result line names the groups the card went into (chat and job).
> - **`queue_card_jobs` + `group`:** an empty `group` is rejected. The group is created only when jobs are actually queued. It isn't created on "Nothing to do". The result names the group, says whether it was created, says how many existing cards were added (only with `items`, as planned), and gives the group's count.
> - **`setCardGroups` / `group_cards`** reject unknown group or card ids. `addToGroup` skips cards that are already members.
> - **Popover:** "Grupper (n)" is the card's number of groups. The popover closes on Escape, on a click outside it, or when the card changes. A change there makes an open filter panel refetch its group counts.
> - **Noticed, not changed (pre-existing):** `PUT /api/memorize/settings` is read-modify-write. Two filter clicks within ~0.5 s (before the first response) can lose the first change. This showed up in the UI test, but it applies to every filter checkbox, not only groups. Say if you want it fixed, e.g. by disabling the filter while a save is running.
>
> **Tested (without the model):**
> - Migration: `--show` → asked → `--apply`.
> - The scheduler unit tests (13) still pass.
> - Store + tools end to end on temporary data (2 temp courses, 4 items incl. one in no course, temp cards; 11 tests, all passed):
>   - group CRUD: trimming, duplicate rejected case-insensitively on create and rename, renaming to the own name in another case, resolve by name/id, sorted list;
>   - membership add (dedupe) / remove / set, unknown group rejected;
>   - the selection: normal only; union without duplicates; kinds / topics / taught_only not applied to group cards; `use_filter` off = only the groups, and empty with no group ticked; `courseOf` (chosen course → other course → none); order (group cards outside the chosen courses last);
>   - settings validation; `memorizeState` (current card kept, `card.groups`); `memorizeFilters().groups`; overview plan (Övrigt without exam, the other course with its exam, forecast exams only for the chosen courses);
>   - deleting a group cleans `settings.groups`; deleting a card cascades its membership;
>   - tools: `list_card_groups`, `manage_card_group` (create / duplicate / rename / delete keeps the cards), `group_cards` (counts, unknown card); `create_card` with `groups` (and no card created on an unknown group); `list_cards` by group alone / ∩ subject / ∩ item; `get_card` groups; `queue_card_jobs` with `group` (created; existing matching cards of the requested kinds added; an existing group in another case is reused; `card_scope.group_id`; the job-prompt line, absent without a group); the job's `create_card` without a `groups` param auto-adds to the scope's group, and still works after the group is deleted.
> - REST on the running Engine: create, duplicate → 400, rename, card-groups (the card stays, `groups` set), settings `groups` + `use_filter` (only the group's card) and their validation, card-groups with an unknown group → 400, delete (settings cleaned).
> - The UI in headless Chromium on `/memorera`:
>   - filter: "+ Ny grupp", tick, the switch off → 1 card with the other sections greyed out and disabled, ✎ rename, × with the confirm text;
>   - the Grupper popover: add the card to a group, "Ny grupp…" creates the group and adds the card, remove; the filter counts follow.
> - The agent notes load (CardMaker has the 3 new tools and `## 2. Card groups`; no Notes text in the prompt). Both type checks and a web build pass.
> - Test data was deleted (the 7 real cards and the 6 chats are unchanged; no groups are left). The settings were restored (there was no `memorize` row before, so there is none now).
>
> **Not tested yet (needs you + the model):** "Gör en grupp Standardutvecklingar med alla Maclaurinkort" in the CardMaker chat; `queue_card_jobs(…, group)` with real jobs run; the laptop sync of the ticked groups.

## Overview (read this)
- **Goal:** named, hand-picked **card groups** (e.g. *Standardutvecklingar*, *Derivator*) that you can tick in the Memorera filter.
- **Decisions (asked 2026-11-18):**
  - A group contains **individual cards** (not items, not a saved filter).
  - Groups are **global**: a group can hold cards from any course and is always shown in the filter.
  - **Union (OR):** the queue = the cards matching the normal filter **plus** the cards in the ticked groups.
  - A new switch **"Använd vanliga filtret"** (on by default). Off = only the ticked groups. Your course/topic/kind choices are kept while it is off.
  - **"Bara undervisade" does not apply to group cards:** a ticked group always gives all its cards.
  - Created/edited **in the CardMaker chat and in a simple UI**.
  - `queue_card_jobs` gets an optional **`group`**: every card the jobs create goes into that group (created if missing).
- **UX proposals (approve or change):**
  - Filter panel: a **Grupper** section at the top (checkbox + count per group, ✎ rename, × delete with a confirm, "+ Ny grupp"), then the "Använd vanliga filtret" switch, which greys out the existing sections when off.
  - Under the card, next to *Pausa* / *Fel i kortet*: a **Grupper (n)** button. It opens a small popover with a checkbox per group and a "Ny grupp…" field, which adds the current card to the new group.
  - No group names in the card caption, the forecast or the overview list (kept minimal).
- **Tech choices (marked (tech choice) below; approving the plan approves them):**
  - migration `0014_card_groups.sql` with two tables;
  - groups are addressed **by name** in agent tools (names are unique, case-insensitive);
  - the new-card order and the per-course plan for group cards outside the chosen courses.
- **Honest notes:**
  - With union, ticking a group while the normal filter is on only *adds* cards. To drill only *Standardutvecklingar*, turn the switch off.
  - The FSRS schedule is per card, so studying a group doesn't create separate progress. A card reviewed via the group is reviewed everywhere.
  - Deleting a group never deletes cards.

---

## 1. Decisions (Q&A 2026-11-18)
| # | Question | Decision |
|---|---|---|
| G1 | What a group contains | Individual cards. |
| G2 | Combining with the filter | Union (OR) with the normal filter. |
| G3 | Only a group | A switch "Använd vanliga filtret" (default on); off = only the ticked groups. |
| G4 | Who edits groups | CardMaker chat + a simple UI. |
| G5 | Scope | Global (cards from any course). |
| G6 | Bara undervisade | Doesn't apply to group cards. |
| G7 | Jobs | `queue_card_jobs(…, group?)`; the jobs' new cards go into the group. |

## 2. DB: `supabase/migrations/0014_card_groups.sql` (tech choice)
```sql
create table public.card_groups (
  id uuid primary key default gen_random_uuid(),
  name text not null check (length(btrim(name)) > 0),
  created_at timestamptz not null default now()
);
create unique index card_groups_name on public.card_groups (lower(btrim(name)));

create table public.card_group_cards (
  group_id uuid not null references public.card_groups(id) on delete cascade,
  card_id uuid not null references public.cards(id) on delete cascade,
  added_at timestamptz not null default now(),
  primary key (group_id, card_id)
);
create index card_group_cards_card on public.card_group_cards (card_id);

alter table public.card_groups enable row level security;
alter table public.card_group_cards enable row level security;
```
- `jobs.card_scope` (jsonb) gets an optional `group_id`. No schema change is needed for that.
- Applied with `npm run migrate -- --show` → ask → `--apply`, as before.

## 3. Settings (`app_settings` key `memorize`)
`MemorizeSettings` gets two fields:
- `groups: string[]`: the ticked group ids (default `[]`);
- `use_filter: boolean`: "Använd vanliga filtret" (default `true`).

`putSettings` validates both (uuids / boolean). Deleting a group removes its id from `groups`.

## 4. Engine changes (`E:\Learning\Engine`)
### 4.1 `server/src/memorize/store.ts`
- **Group CRUD:**
  - `listGroups()` returns `{id, name, cards}` sorted by name;
  - `createGroup(name)` rejects a duplicate name (case-insensitive) with a clear error;
  - `renameGroup(id, name)`;
  - `deleteGroup(id)` also removes the id from the settings;
  - `groupsOfCard(cardId)`, `groupsOfCards(ids)`;
  - `setCardGroups(cardId, groupIds)` replaces one card's memberships (UI);
  - `addToGroup(groupId, cardIds)`, `removeFromGroup(groupId, cardIds)` (agent).
  - `resolveGroup(ref)` accepts an id or a name (case-insensitive).
- **`selection()`:**
  - `normal(c)`: today's test (kinds, topics, course content, taught_only), evaluated only when `use_filter` is on.
  - `inGroup(c)`: the card is in a ticked group.
  - A card is chosen if `normal(c) || inGroup(c)`, without duplicates.
  - **(tech choice)** `courseOf` for a card that comes only via a group: the first chosen course that has its item as content; else the first course of all courses that does; else none. To support this, course data is loaded for every course (only a few).
    - Order info: that course's week, topic rank and item rank. Without a course: week ∞ and rank 9999, i.e. last, then by item and position.
    - In the new-card plan, cards without a course are counted under **"Övrigt"** (no exam).
- **`memorizeFilters()`:** adds `groups: {id, name, cards}[]` to the response.
- **`cardView()`:** adds `groups: string[]` (the card's group ids) for the Grupper button.

### 4.2 `server/src/protocol.ts`
- `MemorizeSettings` gets `groups` and `use_filter`.
- `MemorizeFilters` gets `groups`.
- `MemorizeCardView` gets `groups`.

### 4.3 REST (`server/src/index.ts`)
- `POST /api/memorize/groups {name}` → the group.
- `PATCH /api/memorize/groups/:id {name}`.
- `DELETE /api/memorize/groups/:id`.
- `PUT /api/memorize/card-groups {card_id, group_ids}` → `memorizeState()`, so the card reloads with its new groups.
- The group list is served by the existing `GET /api/memorize/filters`.

### 4.4 Tools (`server/src/memorize/tools.ts`)
New tools (CardMaker chat only):
- `list_card_groups()`: name, id and card count per group.
- `manage_card_group(action: create | rename | delete, group, new_name?)`. Deleting removes the group, never its cards.
- `group_cards(group, add?: card ids[], remove?: card ids[])`: change membership. Returns the group's new count.

Changes to existing tools:
- `create_card`:
  - chat: an optional `groups: string[]` (names or ids; each must exist);
  - job: no parameter. If the job's `card_scope.group_id` is set, the new card is added to that group automatically.
- `list_cards`: an optional `group` (lists the group's cards; this may be used without item/topic/subject). `cardLine` shows `· groups: A, B`.
- `get_card`: shows the card's groups.
- `queue_card_jobs`: an optional `group` (a name; created if missing). It is stored as `card_scope.group_id`, and the result line names the group.
  - Also, with `items` + `group`, items that **already have** cards of the requested kinds: their existing matching cards are added to the group right away. **(tech choice; say if you'd rather skip this)** Otherwise "kort för alla standardutvecklingar" on a course that already has them wouldn't put them in the group.
- The **job prompt** (`cardsPrompt` in `runner.ts`) adds one line when the scope has a group: "New cards are added to the group *<name>* automatically."

### 4.5 Web
- **`CardFilter.tsx`:**
  - At the top, a **Grupper** section:
    - per group: a checkbox (`settings.groups`), the name, the count, ✎ (inline rename) and × (`confirm("Ta bort gruppen <namn>? Korten finns kvar.")`);
    - a "+ Ny grupp" input (Enter creates the group).
  - Then a checkbox **Använd vanliga filtret** (`use_filter`). When it is off, the sections Kurser / Korttyper / Bara undervisade / Ämnen are shown greyed out (`disabled`), with their values kept.
- **`MemorizePane.tsx`:**
  - a **Grupper (n)** button next to Pausa / Fel i kortet;
  - it opens **`CardGroupsPopover`** (a new small component in `CardFilter.tsx` or its own file): a checkbox per group (from `/api/memorize/filters`) and a "Ny grupp…" input that creates the group and adds the card to it;
  - each change calls `PUT /api/memorize/card-groups`.
  - The current card stays (the `current` id is passed as today).

## 5. Vault changes
- **`Agent/CardMaker.md`:**
  - tools: add `list_card_groups, manage_card_group, group_cards`;
  - Notes: one line linking this plan (G1–G7);
  - `# Prompt`, a new subsection after §1:
```markdown
## 2. Card groups
- Groups are named sets of cards the user can tick in the Memorera filter (e.g. "Standardutvecklingar"). A group can hold cards from any course. Deleting a group never deletes cards.
- "Gör en grupp X med …": check `list_card_groups` first. Create the group (`manage_card_group`), find the cards (`list_cards`), add them (`group_cards`), and say how many cards the group has.
- When a scoped request names a set ("kort för alla standardutvecklingar"), offer to put the cards in a group of that name. Pass `groups` to `create_card` (≤ 3 items) or `group` to `queue_card_jobs`.
- Ask before deleting a group or removing more than a few cards from one.
```
- **`Agent/CardMakerTopic.md`:** Notes: "If the scope has a group, `create_card` adds the new cards to it automatically." No prompt change, since the job prompt says it.
- **`Plans/memorera.md`:** a line under the status: "Card groups: see [[card-groups]]."
- **`Plans/learning-system.md`:** add **D63**: "Memorera card groups: named, global sets of cards, OR'ed with the filter (switch for only groups); see [[card-groups]]."

## 6. Tests (without the model)
- Migration: `--show` → ask → `--apply`.
- Store end to end on temporary data:
  - group CRUD, including the duplicate name rejected case-insensitively;
  - membership add/remove/set;
  - the selection: union, `use_filter` off, taught_only not applied to group cards, no duplicates, the order of a group card outside the chosen courses, "Övrigt" in the plan;
  - deleting a group cleans the settings;
  - deleting a card cleans its membership (cascade).
- Tools:
  - `create_card` with `groups`;
  - a job-scope group (auto add);
  - `queue_card_jobs` with `group` (created; existing matching cards added);
  - `list_cards` by group.
- REST endpoints and the filter/popover UI on the running Engine; both type checks; a web build. Test data deleted and the settings restored afterwards.

## 7. Out of scope
- Rule-based ("smart") groups that update themselves.
- Per-group statistics, forecast or new-card limits.
- Nested groups and colours.

## 8. Done when
- "Gör en grupp Standardutvecklingar med alla Maclaurinkort" in the CardMaker chat creates the group with those cards.
- In the filter, ticking *Standardutvecklingar* with the switch off gives only its cards. With the switch on, they are added to the normal selection.
- The Grupper button on a card adds/removes the card and can create a new group.
- `queue_card_jobs(…, group: "X")` puts every card the jobs create into X.
- The selection is the same on the laptop (settings in Supabase).
