---
id: 62401ce7-6b55-4ac2-b57a-06380cbaa084
kind: theorem
topic: '[[Numerisk ekvationslösning]]'
prerequisites:
  - '[[Cauchyföljder konvergerar]]'
  - '[[Kontraktion]]'
  - '[[Konvergens av rekursivt definierade talföljder]]'
subjects:
  - TMA976
aliases:
  - Fixed point theorem
  - Banachs fixpunktssats
  - Kontraktionsprincipen
mastery:
  knows: 'no'
  understands: 'no'
  applies: untested
assessed: '2026-11-30'
---
## Sammanfattning
Om $I=[a,b]$ och $f:I\to I$ är en kontraktion med konstant $k<1$ så har $f$ en entydig fixpunkt $\alpha\in I$, och för varje $x_0\in I$ konvergerar $x_{n+1}=f(x_n)$ mot $\alpha$. Felskattningar: $|x_{n+1}-\alpha|\le k|x_n-\alpha|$ och $|x_n-\alpha|\le\frac{1}{1-k}|x_{n+1}-x_n|$. Satsen gäller även för $I=\mathbb R$ och halvoändliga slutna intervall, men inte för öppna intervall (t.ex. $f(x)=x/2$ på $(0,1)$).
## Källor
<!-- engine:start (genereras, ändra inte) -->
- Kumlin dagbok 4.1 Sats 4.1
- Tentor: 12 deluppgifter, 38 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-12-01: Använder entydigheten för att dra slutsatsen att gränsvärdet är en fixpunkt (cirkelresonemang) i stället för kontinuitet hos f och slutenhet hos I.
<!-- engine:end -->
