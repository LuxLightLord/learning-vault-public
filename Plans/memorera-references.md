# Plan: Referens on every Memorera card — APPROVED 2026-12-01

> **Status: IMPLEMENTED 2026-12-01** (Engine commit `5bb6150`; the unrelated uncommitted Engine changes (phone upload picker, LanguageTool words) were committed first, separately, as `e3a27d8` (asked). Vault: `Agent/_Cards.md`, `Agent/_CardsExample.md`, `Agent/CardMaker.md`, `Plans/memorera.md`.)
>
> **Deviations / decisions made during implementation:**
> - **`list_cards` marks ` · ref`** on cards with their own reference, and its description says so (asked). Without it, CardMaker couldn't see which cards lack a reference without calling `get_card` on each.
> - `ladderReference` returns `{reference, from}`. If several cards follow one card, it takes them in order of position, then creation time. `start_card_grading` (Grader) still uses `fullCard` without the borrowed reference, as the plan leaves the Grader unchanged.
> - In `_CardsExample`, the line about the long definition and formula cards was put after the formula cards' closing note, at the end of the prompt.
>
> **Tested (without the model):** server + web type checks; CardMaker, CardMakerTopic (with `_Cards`, `_CardsExample`) and Grader load; all cards checked by `ladderReference`: 13 proof cards have their own reference, all 13 statement and 13 proof_steps cards borrow from a proof card, and the 10 formula cards have none (they need the CardMaker request); `/api/memorize/state` shows the reference on a ladder statement card, also with only Satser selected and no groups (settings restored afterwards); `get_card` shows `## Reference (borrowed from the proof card [<id>] …)`; `list_cards` shows ` · ref` on the 13 proof cards.

## Overview (read this)
- **Goal:** the **Referens** expander (the course's own wording, shown after Visa svar) on every Memorera card, as in Lin_Alg ("Referens ur föreläsningsanteckningarna"). Today only the 13 `proof` cards have one. The other 36 cards (13 statement, 13 proof_steps, 10 formula) have none.
- **Ladder cards borrow (R2):** a `statement` / `proof_steps` card without its own reference shows the reference of its ladder's **proof card**. It is looked up when the card is shown, and nothing new is stored. All 26 existing ladder cards get a Referens at once. A fix to the proof card's reference shows on all three cards.
- **CardMaker writes `reference` for every other card (R3):** `definition`, `statement` (no required proof), `formula`, `method`. Ladder `statement` / `proof_steps` cards leave it empty (they borrow).
- **The 10 existing formula cards** (Standardutvecklingar 7, Komplexa exponentialfunktionen 3) get theirs **after the build, by you in the CardMaker chat** (R4), e.g. "Lägg till referens på formelkorten". A reference-only edit keeps the schedule.
- **Unchanged:** the button label stays **Referens** / **Dölj referens**. The Grader is unchanged (write cards are proofs, which have their own reference, and long definitions, which will get one).
- **Files:**
  - Engine: `server/src/memorize/store.ts`, `server/src/memorize/tools.ts`;
  - vault: `Agent/_Cards.md`, `Agent/_CardsExample.md`, `Agent/CardMaker.md`, this plan, and a link from `Plans/memorera.md`.
  - No migration and no web change.
- **Please check:** the new `_Cards` rule (§3.1) and the example reference (§3.2).

## 1. Decisions (Q&A 2026-12-01)
| #   | Question                     | Decision                                                                                              |
| --- | ---------------------------- | ----------------------------------------------------------------------------------------------------- |
| R1  | What should be visible       | The Referens text (course wording) on every card kind, as Lin_Alg. Not links to the source PDFs.      |
| R2  | Ladder statement/steps cards | Borrow the ladder's proof card's reference at read time; nothing stored.                              |
| R3  | Other kinds                  | CardMaker writes `reference` for definition, statement (no required proof), formula and method cards. |
| R4  | Existing formula cards       | You ask the CardMaker chat after the build; it uses `edit_card` with the schedule kept.               |

Items marked **(tech choice)** were picked by the AI. Approving the plan approves them too.

## 2. Engine (`E:\Learning\Engine`)
### 2.1 Borrowing (`server/src/memorize/store.ts`)
- **New helper `ladderReference(card)` (tech choice):** if the card has its own `reference`, it is used. Otherwise follow the ladder **downwards**: find the card with `after_id = card.id`, then the card after that, up to 2 steps. Return the first `reference` found, with that card's id, or null.
  - It queries the `cards` table directly, not `sel.all`, so the proof card is found even when the filter hides proof cards (e.g. only Satser).
  - Formula / definition cards have no card after them, so they stay without a reference until CardMaker gives them one.
- **`cardView`** sets `reference` from `ladderReference(c)` (own first, then borrowed). `MemorizeCardView.reference` keeps its type, so the web needs no change.

### 2.2 CardMaker tools (`server/src/memorize/tools.ts`)
- **`fullCard` / `get_card`:** when the card has no own reference but borrows one, show it as `## Reference (borrowed from the proof card [<id>]; edit that card to change it)`. This lets Fel i kortet on a statement card fix the right card.
- **`create_card` / `edit_card` `reference` description:** "The course's own version, with its location: the definition / theorem (+ proof) / formula / method text from the sources. Leave empty on ladder statement / proof_steps cards (they show the proof card's reference)."

## 3. Vault
### 3.1 `Agent/_Cards.md`
- In the `proof` bullet, keep the reference sentence as it is.
- New bullet after the `source` bullet:
```markdown
- `reference` (shown as **Referens** after the answer): the course's own version from the sources, with its location, as complete as possible: the definition, the theorem (with its proof if the course gives one), the formula or table entry, or the method as the course describes it. Every card gets one, **except** the `statement` and `proof_steps` cards of a ladder: leave theirs empty, they show the proof card's reference.
```

### 3.2 `Agent/_CardsExample.md`
- **Short definition example (Separabel differentialekvation):** add a `reference`. It comes from Lin_Alg's `docs/tma976/bevis_tentalista.md` §2 (the course notes, PB 8.3):
```
  reference: "Kumlins anteckningar, PB 8.3 — **Def.** En differentialekvation sägs vara **separabel** om den kan skrivas på formen $$g(y)\,y'=f(x)$$ (där $g$, $f$ antas vara kontinuerliga på intervallen $J$ respektive $I$).

Lösningsmetod: Låt $G$ vara en primitiv till $g$. Då är $\frac{d}{dx}\big(G(y(x))\big)=g(y(x))\,y'(x)=f(x)$, så om $F$ är en primitiv till $f$ gäller $G(y(x))=F(x)+C$. Ur denna ekvation kan man försöka lösa ut $y(x)$."
```
- **Long definition (Linjärt oberoende) and the formula cards:** no reference text exists for them in Lin_Alg, so none is invented. Add one line after the formula cards: "In the real calls, the long definition and the formula cards also get a `reference`: the course's own wording or table entry from the sources, with its location."
- **Ladder:** add after the ladder: "Cards A and B have no `reference`: they show card 3's."
- **Notes:** add a line: "Reference on every card except ladder statement/steps: `Plans/memorera-references.md`."

### 3.3 `Agent/CardMaker.md`
- In the **Fel i kortet** bullet, add: "A change to the reference only keeps the schedule (`reset_schedule: false`). A statement / proof_steps card in a ladder shows its proof card's reference; to fix that, edit the proof card."
- New bullet in §1: "**Add references** ("lägg till referens på …"): find the cards (`list_cards`) without a reference that should have one (§ card rules), read the sources, and set it with `edit_card` (`reset_schedule: false`). Up to ~15 cards directly in the chat."
  - (Tech choice: ~15, so the 10 formula cards fit in one chat request.)

### 3.4 Plans
- `Plans/memorera.md`: under the status block, add "**References on every card:** see [[memorera-references]]."
- This plan: mark it implemented with deviations when built.

## 4. Done when
- On `/memorera`, every existing statement and proof_steps card shows **Referens** after Visa svar, with the proof card's text. This also holds when the filter shows only Satser.
- `get_card` on a ladder statement card shows the borrowed reference and the proof card's id.
- The agent notes load (CardMaker, CardMakerTopic with `_Cards` and `_CardsExample`).
- Server and web type checks pass.
- **After the build (you):** "Lägg till referens på formelkorten" in the CardMaker chat gives the 10 formula cards a Referens, without resetting their schedule.

## 5. Out of scope
- Links to or a viewer for the source PDFs/photos.
- Changing the Grader or the hand-in flow.
- A migration or a stored copy of ladder references.
