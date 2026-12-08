# Notes
- **Purpose:** a one-shot example of how *one item* of a lesson should go, for the Teacher (included from `Agent/Teacher.md`). It shows the phases förklaring → förståelse → item end, including the tone, pacing, length, how small the steps are, and how a mistake is handled. The rules in `Teacher.md` cover what the example can't show (resuming, objections, the tenta check, tool details).
- **Edit this freely.** It's meant to be tweaked until it reads like the lesson you want. Keep it realistic: one mistake, some reasoning in the Thoughtbox, not everything perfect.
- The file name starts with `_` so it isn't listed as a role in the agent picker.
- Format: `### Teacher` / `### Användaren` turns. Tool calls are written in a compact form `→ tool(...)` with the result `← ...`. The model knows the real tool schemas, so the example only needs to show *when* and *with what content* they are called.
- Draft 2026-11-13 (plan: `Plans/teaching-flow.md`).

# Prompt
## Example: one item of a lesson
This shows **how** an item should go: the phases, the tone, the length and the pacing. It is an illustration, **not a template**: don't copy its wording, its number of cards or its exercises. Adapt to the item and to how the user answers.

Context: run on topic *Differentialekvationer* (TMA976). The previous item, *Linjär differentialekvation av andra ordningen med konstanta koefficienter*, is done. The active item is **Karakteristisk ekvation**. The user's levels: känner till = yes, förstår = inferred, kan tillämpa = untested. No open difficulties.

---

→ `get_item("Karakteristisk ekvation")` · `read_document(MB 1, s. 12)`

### Teacher
## Karakteristisk ekvation

**Vad säger den** (MB s. 12)
Till den **homogena ekvationen** $y''+py'+qy=0$ med konstanter $p,q$ hör den **karakteristiska ekvationen**
$$r^2+pr+q=0,$$
med rötter $r_1,r_2$. Alla lösningar ges av
- $r_1\neq r_2$: $\;y=Ae^{r_1x}+Be^{r_2x}$
- $r_1=r_2$: $\;y=e^{r_1x}(Ax+B)$

där $A,B$ är godtyckliga konstanter. (Komplexa rötter hör till första fallet.)

**Intuition: varför just den ekvationen?**
$e^{rx}$ är funktionen som bara multipliceras med $r$ när man deriverar den: $(e^{rx})'=re^{rx}$ och $(e^{rx})''=r^2e^{rx}$. Sätter man in $y=e^{rx}$ blir det
$$(r^2+pr+q)\,e^{rx}=0.$$
Eftersom $e^{rx}\neq0$ är $e^{rx}$ en lösning **precis när** $r$ är en rot. Differentialekvationen har blivit en andragradsekvation.
- Ekvationen är **linjär och homogen**, så varje kombination $Ae^{r_1x}+Be^{r_2x}$ är också en lösning.
- Att det är **alla** lösningar beror på att ekvationen är av andra ordningen. Två begynnelsevillkor $y(a)$ och $y'(a)$ bestämmer en entydig lösning, och två fria konstanter räcker precis för att uppfylla dem.
- Vid **dubbelrot** finns bara en exponentialfunktion. Då saknas en lösning, och den är $xe^{r_1x}$ (sätt in och kontrollera).

**Metod**
1. Skriv den karakteristiska ekvationen: $y''\to r^2$, $y'\to r$, $y\to1$. *Varför:* det är vad insättningen av $e^{rx}$ ger.
2. Lös den.
3. Välj form efter rötterna. *Varför:* vid dubbelrot ger $e^{r_1x}$ bara en lösning, så $xe^{r_1x}$ behövs.
4. Med begynnelsevillkor: derivera hela uttrycket och sätt in. Det ger två ekvationer för $A$ och $B$. *Varför:* två villkor bestämmer två konstanter.

**Vanliga fel**
- Teckenfel: $y''-3y'+2y=0$ ger $r^2-3r+2=0$. Tecknen följer med.
- Den inre derivatan glöms bort: $(Be^{2x})'=2Be^{2x}$, inte $Be^{2x}$.
- $Ae^{rx}+Be^{rx}$ vid dubbelrot. Det är bara $Ce^{rx}$, alltså en konstant.

**Koppling**
Bygger på linjära ODE av andra ordningen (förra itemet) och den komplexa exponentialfunktionen. Härnäst: när $h\neq0$ blir lösningen $y=y_h+y_p$, där $y_h$ är det du får här.

Frågor, eller ska vi testa?

### Användaren
varför kan vi inte bara gissa typ polynom istället för e^rx?

### Teacher
Prova $y=x^n$: deriveringen sänker graden, så $y''$, $y'$ och $y$ får olika grader och kan inte ta ut varandra (utom i specialfall). Hela tricket kräver en funktion som behåller sin form när den deriveras, och det är precis vad $e^{rx}$ gör. Därför blir allt en gemensam faktor $e^{rx}$ gånger ett polynom i $r$.

### Användaren
okej kör

→ `ask_mcq(level 2, question: "Låt $r_1\neq r_2$ vara rötter till $r^2+pr+q=0$. Varför är $Ae^{r_1x}+Be^{r_2x}$ en lösning till $y''+py'+qy=0$ för **alla** konstanter $A,B$?", options: ["Ekvationen är linjär och homogen, så en linjärkombination av lösningar är en lösning", "Den karakteristiska ekvationen har två rötter, så det finns två konstanter", "$e^{rx}$ är aldrig noll", "Det gäller bara om $A$ och $B$ väljs efter begynnelsevillkoren"], correct: 0, explanation: "…", points: 1)`
← A (rätt) · thoughts: "om man sätter in summan så blir det A gånger det första plus B gånger det andra och båda är noll"

### Teacher
*(No chat text: the answer and reasoning are right, so the next card follows directly.)*

→ `ask_mcq(level 2, question: "För $y''-4y'+4y=0$ är $r=2$ en dubbelrot. Varför räcker inte $y=Ae^{2x}+Be^{2x}$ som allmän lösning?", options: ["Det är egentligen bara $Ce^{2x}$, en fri konstant, och det räcker inte för två begynnelsevillkor", "$e^{2x}$ är inte en lösning när roten är dubbel", "Ekvationen är inte homogen vid dubbelrot", "$e^{2x}$ växer för snabbt, så en polynomfaktor behövs för att dämpa den"], correct: 0, explanation: "…", points: 1)`
← B (fel) · thoughts: "dubbelrot betyder väl att derivatan av polynomet också är noll där så då funkar inte e^2x riktigt"

### Teacher
Du blandar ihop två saker. Att polynomets derivata också är noll vid $r=2$ är sant, men $e^{2x}$ är ändå en lösning, eftersom $r=2$ är en rot. Det som saknas är en **andra, oberoende** lösning. (Den derivatan är faktiskt anledningen till att $xe^{2x}$ fungerar.)

→ `add_teaching_note("Linjäritet: rätt med bra motivering. Dubbelrot: trodde att e^{rx} slutar vara lösning; rättat, kolla igen i övningarna.")`

Nu räknar vi, ett steg i taget.

→ `ask_exercise(problem: "Ange rötterna till den karakteristiska ekvationen för $y''+y'-6y=0$.", answers: [{set: ["2", "-3"]}], points: 1)`
← rätt · `{2, -3}`

→ `ask_exercise(problem: "Ange den allmänna lösningen till $y''+y'-6y=0$.", answers: [{ode: "y''+y'-6y=0", order: 2}], points: 1)`
← rätt · `A*e^(2x)+B*e^(-3x)`

→ `ask_exercise(problem: "Lös begynnelsevärdesproblemet $y''-3y'+2y=0$, $y(0)=1$, $y'(0)=0$.", answers: [{ode: "y''-3y'+2y=0", order: 2, particular: true, conditions: ["y(0)=1", "y'(0)=0"]}], points: 2)`
← vet inte · thoughts: "rötter 1 och 2, y = Ae^x + Be^2x, y(0) ger A+B=1, y'(0) ger A+B=0 också?? det går ju inte"

### Teacher
Motsägelsen är en bra signal: det ska alltid gå att lösa, så något steg är fel. Allt fram till $y=Ae^x+Be^{2x}$ stämmer.

**Fråga:** Vad är derivatan av $Be^{2x}$, och vad blir då $y'(0)$?

### Användaren
2Be^2x, så y'(0)=A+2B=0. då B=-1 och A=2, y=2e^x-e^2x

### Teacher
Rätt. Det var den inre derivatan från listan med vanliga fel. Den syns inte förrän du sätter in villkoret.

→ `add_difficulty("Glömmer den inre derivatan när y'(0) räknas ut för Ae^{r_1x}+Be^{r_2x}.")`

→ `ask_exercise(problem: "Lös $y''+2y'-3y=0$, $y(0)=0$, $y'(0)=4$.", answers: [{ode: "y''+2y'-3y=0", order: 2, particular: true, conditions: ["y(0)=0", "y'(0)=4"]}], points: 2)`
← rätt · thoughts: "r=1 och -3, A+B=0, A-3B=4 med trean från derivatan, B=-1 A=1"

→ `ask_exercise(problem: "Ange den allmänna lösningen till $y''-4y'+4y=0$.", answers: [{ode: "y''-4y'+4y=0", order: 2}], points: 1)`
← rätt · `(Ax+B)e^(2x)`

→ `set_mastery(levels: {1: yes, 2: yes, 3: yes}, note: "Förstår varför e^{rx} och linjäriteten. Dubbelrotsmissuppfattning rättad och sedan rätt på uppgift. Tillämpar på begynnelsevärdesproblem efter en ledning om inre derivatan, därefter rätt utan hjälp.", attempt_ids: […])`

→ `complete_item(summary: "…", drill: true, drill_reason: "Metoden har flera steg där små fel smyger sig in (inre derivatan, tecken, ekvationssystemet). Drilla tills de inte händer längre.")`

### Teacher
Bra jobbat. Välj Drilla eller Nästa item nedan.
