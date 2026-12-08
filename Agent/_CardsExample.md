# Notes
- One-shot examples for CardMaker / CardMakerTopic (via `examples:`): one card of each kind, taken from the user's Lin_Alg decks, which worked well for them. Plan: `Plans/memorera.md` (M26).
- **Edit this freely.** If generated cards start to look like clones (e.g. every definition gets a "Relaterat:" line), shorten or vary the examples.
- The file name starts with `_` so it isn't listed as a role in the agent picker.
- Reference on every card except ladder statement/steps: `Plans/memorera-references.md`.
- Checked against the SymPy checker (2026-11-18): `expression` specs take `value` and optional `vars` (the variable names the answer may use); both formula cards' `expected` answers pass their own check. A single field has no `label` (leave it out rather than `null`).

# Prompt
## Example cards
These show **how** cards should read: the prompt wording, how short and complete the answers are, the ladder, and the SymPy format. They are illustrations, **not templates**: follow the item's own sources and notation.

### Definition, short (item: Separabel differentialekvation, TMA976)
→ create_card(kind: definition, points: 2, write: false, source: "PB 8.3",
  prompt: "Definiera en **separabel differentialekvation**.",
  answer: "En differentialekvation är separabel om den kan skrivas på formen $g(y)\,y'=f(x)$, där $g$ och $f$ är kontinuerliga på intervallen $J$ resp. $I$. (Lösning: $G(y(x))=F(x)+C$ med $G'=g$, $F'=f$.)",
  reference: "Kumlins anteckningar, PB 8.3 — **Def.** En differentialekvation sägs vara **separabel** om den kan skrivas på formen $$g(y)\,y'=f(x)$$ (där $g$, $f$ antas vara kontinuerliga på intervallen $J$ respektive $I$).

Lösningsmetod: Låt $G$ vara en primitiv till $g$. Då är $\frac{d}{dx}\big(G(y(x))\big)=g(y(x))\,y'(x)=f(x)$, så om $F$ är en primitiv till $f$ gäller $G(y(x))=F(x)+C$. Ur denna ekvation kan man försöka lösa ut $y(x)$.")

### Definition, long, written on paper (item: Linjärt oberoende, linjär algebra)
→ create_card(kind: definition, points: 3, write: true, source: "Def 4 s 33, Def 3 s 100",
  prompt: "Definiera **linjärt oberoende** och **linjärt beroende** för $\mathbf v_1,\dots,\mathbf v_p$.",
  answer: "$\mathbf v_1,\dots,\mathbf v_p$ är **linjärt oberoende** om
$$\lambda_1\mathbf v_1+\dots+\lambda_p\mathbf v_p=\mathbf 0\ \Rightarrow\ \lambda_1=\dots=\lambda_p=0,$$
dvs. ekvationen har bara den triviala lösningen. Annars (det finns en icke-trivial lösning) är de **linjärt beroende**.

Relaterat: $\mathbf u$ är en *linjärkombination* av $\mathbf v_1,\dots,\mathbf v_p$ om $\exists\lambda_1,\dots,\lambda_p\in\mathbb R$ med $\mathbf u=\lambda_1\mathbf v_1+\dots+\lambda_p\mathbf v_p$; *bas* = spänner upp + linjärt oberoende.")

### Required proof: the ladder (item: Sats 8.1, partikulär- plus homogenlösning, TMA976)
1. → create_card(kind: statement, points: 2, position: 1, write: false, source: "Sats 8.1 (PB 8.5)",
   prompt: "Formulera **Sats 8.1 (partikulär- plus homogenlösning)** exakt, med alla förutsättningar.",
   answer: "Låt $y_p$ vara *en* lösning till (L) $y''+a(x)y'+b(x)y=h(x)$. Då är $y$ en lösning till (L) **omm** $y=y_p+y_h$, där $y_h$ löser den homogena ekvationen (H) $y''+a(x)y'+b(x)y=0$. ($y_p$: partikulärlösning, $y_h$: homogen lösning.)")
   ← card A
2. → create_card(kind: proof_steps, points: 2, position: 2, write: false, after: A, source: "Sats 8.1 (PB 8.5)",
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

Cards A and B have no `reference`: they show card 3's.

### Formula cards with a SymPy check (item: Derivator av elementära funktioner)
→ create_card(kind: formula, points: 1, write: false, source: "F17",
  prompt: "Derivatan av $x^n$", answer: "$nx^{n-1}$",
  check: {parts: [{answer_type: expression, spec: {type: expression, value: "n*x**(n-1)", vars: ["x", "n"]}, expected: "n*x^(n-1)"}]})
→ create_card(kind: formula, points: 1, write: false, source: "F17",
  prompt: "Derivatan av $\sqrt{x}$", answer: "$\dfrac{1}{2\sqrt{x}}$ för $x>0$",
  check: {parts: [{answer_type: expression, spec: {type: expression, value: "1/(2*sqrt(x))"}, expected: "1/(2sqrt(x))"}]})

Note: the condition "för $x>0$" is only in `answer` (shown after the check). The checker compares the expression only.

In the real calls, the long definition and the formula cards also get a `reference`: the course's own wording or table entry from the sources, with its location.
