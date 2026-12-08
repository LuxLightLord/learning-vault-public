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
- `reference` (shown as **Referens** after the answer): the course's own version from the sources, with its location, as complete as possible: the definition, the theorem (with its proof if the course gives one), the formula or table entry, or the method as the course describes it. Every card gets one, **except** the `statement` and `proof_steps` cards of a ladder: leave theirs empty, they show the proof card's reference.
- Never copy exam problems into cards.
- If a source is unclear or missing, write the card from the standard formulation and say so in your report.
