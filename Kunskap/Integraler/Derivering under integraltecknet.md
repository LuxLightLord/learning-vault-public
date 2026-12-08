---
id: 16422fcd-9e0d-468b-b30d-e078aa468d75
kind: theorem
topic: '[[Integraler]]'
prerequisites:
  - '[[Analysens huvudsats]]'
subjects:
  - TMA976
aliases:
  - Differentiation under the integral sign
  - Leibniz integralregel
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'no'
assessed: '2026-12-03'
---
## Sammanfattning
Om $h(x,t)$ och $h'_x(x,t)$ är kontinuerliga gäller $$\frac{d}{dx}\int_0^x h(x,t)\,dt=h(x,x)+\int_0^x h'_x(x,t)\,dt.$$ Beviset studerar differenskvoten för $I(x)=\int_0^xh(x,t)\,dt$ och delar upp den i en integral över $[0,x]$ och en över $[x,x+s]$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- Kumlin dagbok 2.1
- Tentor: 2 deluppgifter, 20 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-12-03: Deriverade (x^y−1)/ln x m.a.p. y till x^y − 1/ln x, alltså behölls den y-oberoende termen i stället för att den försvann (rätt: x^y·ln x/ln x = x^y).
- 2026-12-03: Motiverar derivering under integraltecknet med "integranden är likformigt kontinuerlig" i stället för att kontrollera att h och ∂h/∂y är kontinuerliga på en kompakt rektangel, och låter δ→0 inne i integralen utan att motivera bytet.
- ~~2026-12-02: Kör fast i integrationen efter deriveringen: når fram till $\int\frac{dt}{(y^2+t^2)(1+t^2)}$ via $t=\tan x$, men är osäker på hur man partialbråksuppdelar i $t^2$ och slutför med arctan.~~ (löst 2026-12-02)
<!-- engine:end -->
