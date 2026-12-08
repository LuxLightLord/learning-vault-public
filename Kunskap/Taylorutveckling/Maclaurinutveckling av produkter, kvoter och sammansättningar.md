---
id: ed0205a6-4761-47ff-972c-58168f036045
kind: method
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Entydighet för Taylorpolynom]]'
  - '[[Räkneregler för ordo]]'
  - '[[Standardutvecklingar av elementära funktioner]]'
subjects:
  - TMA976
aliases:
  - Maclaurin expansion of composite functions
  - Utveckling av sammansatta funktioner
mastery:
  knows: inferred
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-25'
---
## Sammanfattning
Används för att utveckla funktioner byggda av kända standardutvecklingar. Produkt: multiplicera utvecklingarna och samla termer upp till grad $n$, resten blir $O(x^{n+1})$. Sammansättning $f(g(x))$ med $g(0)=0$: sätt in $y=g(x)=O(x)$ i utvecklingen av $f(y)$ och använd $O(y^p)=O(x^{p})$. Kvot $f/g$ med $g(0)\neq0$: ansätt okända koefficienter, multiplicera med $g$ och identifiera koefficienter via entydighetssatsen (t.ex. $\tan x=x+x^3/3+2x^5/15+O(x^7)$). Udda funktioner har bara udda potenser, jämna bara jämna.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- ELW-diverse Rep. kap. 16 fr. 12 · ELW3A 16.8 Ex. 11, 13, 14
- Tentor: 24 deluppgifter, 164 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-17: Lämnade svaret i funktioner (1+2sin²(x/2)+…) i stället för att sätta in u:s potensserie och få ett polynom i x.
- 2026-11-17: Teckenslarv vid hopsamling av termer: kvadrerar ett negativt y till negativt (y^2-term i e^y) och summerar korstermer med fel tecken (x^5 i tan x), trots rätt metod.
- 2026-11-17: Blandar ihop produktregeln med sammansättning: tror att y=sin x=O(x) "lyfter" resten i ln(1+y) en grad, och utvecklar därför ln(1+y) bara till y^3 när O(x^5) behövs (det krävs y^4, eftersom O(y^5)=O(x^5)).
- ~~2026-11-12: Trunkerar faktorerna för tidigt (tog $\sin x\approx x$ vid utveckling av $e^x\sin x$ till ordning 3) och tappar därmed termer av den sökta ordningen.~~ (löst 2026-11-17)
<!-- engine:end -->
