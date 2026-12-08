---
id: 7c37c87b-b6a6-4374-9b19-a43bf14ddd6f
kind: theorem
topic: '[[Funktionsföljder och likformig konvergens]]'
prerequisites:
  - '[[Derivering under integraltecknet]]'
  - '[[Gränsövergång i generaliserade integraler med integrerbar majorant]]'
subjects:
  - TMA976
aliases:
  - Differentiation under the integral sign for improper integrals
  - Derivering under integraltecknet med integrerbar majorant
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
Låt $F(a)=\int_0^\infty f(x,a)\,dx$ där $f$ och $\partial f/\partial a$ är kontinuerliga. Om det finns en integrerbar majorant $g$ med $|\partial f/\partial a(x,a)|\le g(x)$ för alla $a$ i ett intervall och $\int_0^\infty g(x)\,dx<\infty$, så är $F$ deriverbar där och $F'(a)=\int_0^\infty \frac{\partial f}{\partial a}(x,a)\,dx$. Beviset skriver differenskvoten med medelvärdessatsen och använder gränsövergång med integrerbar majorant. Används t.ex. för att beräkna $\int_0^\infty e^{-x}\frac{\sin ax}{x}\,dx=\arctan a$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- Tentor: 1 deluppgift, 4 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
