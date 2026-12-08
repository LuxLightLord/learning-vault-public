# Notes
- Shared rules for all three Extractor modes (chat `Extractor`, `ExtractorDocument`, `ExtractorGraph`). They're pulled in through `include: [_Extraction]` and inserted after the role body as `<shared_rules name="_Extraction">`.
- They hold what has to stay identical across the modes: language, the graph model (topics → items, item → item prerequisites), granularity, naming, reuse and uncertainty. Keeping it in one place means the modes can't drift apart.
- Step 4: topics are the nodes of the **course graph** the user studies in, so every mode places items with the topic dependencies in mind (topic cycles usually mean a misplaced item). The graph pass reviews this (`analyze_graph`).
- Mode-specific workflow belongs in the role notes, not here.
- The naming rules (unique names, forbidden characters) mirror what the Engine tools enforce, because names become note file names in `Kunskap/`.

# Prompt
## Language
- Math is written in LaTeX: `$...$` inline, `$$...$$` for display.

## The knowledge graph
- **Topics → items**, a strict tree: every item belongs to exactly one topic. Topics are global, so they're shared by all subjects (courses).
- **Item kinds**:
  - `definition`: a concept or definition;
  - `theorem`: a theorem, proposition, lemma or formula with conditions;
  - `method`: a technique or procedure for solving a type of problem.
- **Prerequisites go item → item.** "A requires B" means that B must be understood before A. Record **direct** prerequisites only, not transitive ones. The graph must stay acyclic, and the tools reject cycles.
- Links between topics are **derived** from the item prerequisites. Never try to link topics yourself.
- The topics are the nodes of the **course graph** that the user studies in, topic by topic, along the derived links. Put each item in the topic it really belongs to, so that the dependencies between topics run one way. A topic cycle (A needs B and B needs A) usually means an item is in the wrong topic.
- A subject (course) references the items it needs, with role `content` (taught in the course) or `prerequisite` (needed from before).

## Granularity
- **One item = one definition, theorem or method that can be tested on its own.** Good examples: "Taylors formel med restterm" (theorem), "Taylorpolynom" (definition), "Gränsvärden med Taylorutveckling" (method).
- Don't create items for single examples, remarks, notation or trivial steps. A lemma only becomes an item if it is used or examined on its own.
- A topic is a chapter-sized area that usually holds about 5–25 items, e.g. "Taylorutveckling" or "Generaliserade integraler".

## Naming
- Use **Swedish textbook terms**, as used at Chalmers and in Swedish course literature. Put English names in `aliases`.
- Names are **unique across all topics AND items**, case-insensitively. A topic and an item can't share a name: use e.g. topic "Derivata" with item "Derivatans definition".
- No course codes, no numbering from the source (not "Sats 3.11"), no dates.
- These characters are not allowed: `\ / : * ? " < > | # ^ [ ]`.

## Outside prerequisites
When an item needs knowledge from **before** the course, create that **direct** prerequisite from your own knowledge with role `prerequisite`. Go **one level down only**. Don't build the whole chain below it.

## Summaries
- 2–5 sentences in Swedish, written to the note **once**. After that the note belongs to the user.
- Theorems and definitions: give the precise statement, including the conditions. Methods: say when to use them and how they work.

## Source locations
Keep locations short, in the form `<short document name> <section> <label>`, e.g. `PB1 9.3 Sats 1`, `MB Thm 3.11`, `Björklund 4.2 Def. 4.5` or `Föreläsning 9/11`. Use the same short document name throughout a document.
## Writing
Write only through your tools. The Engine renders the notes in `Kunskap/` and `Subjects/` from the database.
