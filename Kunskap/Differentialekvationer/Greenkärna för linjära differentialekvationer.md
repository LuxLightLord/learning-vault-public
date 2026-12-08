---
id: 3b78a66a-9a43-4ae6-a59e-dad41dac107c
kind: theorem
topic: '[[Differentialekvationer]]'
prerequisites:
  - '[[Derivering under integraltecknet]]'
  - '[[Lösningsformel för andra ordningens linjära differentialekvationer]]'
subjects:
  - TMA976
aliases:
  - Green's function
  - Greenfunktion
  - Greenkärna
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
Låt $G$ vara lösningen till $P(D)y=y^{(n)}+a_{n-1}y^{(n-1)}+\dots+a_0y=0$ med $y(0)=\dots=y^{(n-2)}(0)=0$, $y^{(n-1)}(0)=1$. Då är $y_p(x)=\int_{x_0}^x G(x-t)f(t)\,dt$ en lösning till $P(D)y=f$ med $y_p(x_0)=\dots=y_p^{(n-1)}(x_0)=0$. Exempel: för $y''-y=f$ är $G(x)=\sinh x$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- Kumlin dagbok 2.1 Sats 2.1
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
