---
id: 82be58ef-5e80-4b93-af7e-90a17158b4b3
kind: method
topic: '[[Differentialekvationer]]'
prerequisites:
  - '[[Kedjeregeln]]'
  - '[[Partialbråksuppdelning]]'
  - '[[Separabel differentialekvation]]'
subjects:
  - TMA976
aliases:
  - Solving separable equations
  - Separation av variabler
mastery:
  knows: inferred
  understands: inferred
  applies: 'yes'
assessed: '2026-11-14'
---
## Sammanfattning
Sats: om $F,G$ är primitiva funktioner till $f,g$ med $F(x_0)=G(y_0)$ så finns ett öppet intervall $I_0\ni x_0$ och en $C^1$-funktion $y$ på $I_0$ med $F(x)=G(y(x))$, och då gäller $f(x)=g(y(x))y'(x)$ enligt kedjeregeln. Metod: välj primitiva funktioner så att $F(x_0)=G(y_0)$, lös $G(y)=F(x)$ för $y$, dvs. $y=G^{-1}(F(x))$ lokalt, och bestäm det maximala intervall där uttrycket är definierat.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 1 Thm 1.3, s. 6–11 · Föreläsning 3/11 s.2 Sats (MB Thm 1.3) · Kumlin dagbok Vecka 1
- Tentor: 28 deluppgifter, 158 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-10: Tappar minustecknet vid integration av $y^{-2}$ (skrev $\int y^{-2}dy=1/y$) och var därför säker på fel svar.
- 2026-11-14: Tror att det maximala lösningsintervallet inte kan vara hela ℝ och misstrodde därför en korrekt logistisk lösning (y' = 2y − y², y(0)=1).
<!-- engine:end -->
