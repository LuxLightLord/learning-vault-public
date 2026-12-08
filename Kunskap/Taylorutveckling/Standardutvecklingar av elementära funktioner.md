---
id: 34a740b4-1378-48fe-8ded-aef6ca6c8a56
kind: theorem
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Entydighet för Taylorpolynom]]'
  - '[[Generaliserad binomialkoefficient]]'
  - '[[Geometrisk summa]]'
  - '[[Taylorpolynom]]'
subjects:
  - TMA976
aliases:
  - Standard Maclaurin expansions
  - Maclaurinutvecklingar
mastery:
  knows: 'yes'
  understands: inferred
  applies: 'yes'
assessed: '2026-11-30'
---
## Sammanfattning
Maclaurinpolynom av grad $m$: $e^x$: $\sum_{k=0}^m \frac{x^k}{k!}$; $\ln(1+x)$: $\sum_{k=1}^m\frac{(-1)^{k-1}x^k}{k}$; $\sin x$: $\sum_k \frac{(-1)^k x^{2k+1}}{(2k+1)!}$; $\arctan x$: $\sum_k\frac{(-1)^kx^{2k+1}}{2k+1}$; $(1+x)^\alpha$: $\sum_{k=0}^m\binom{\alpha}{k}x^k$ med $\binom{\alpha}{k}=\frac{\alpha(\alpha-1)\cdots(\alpha-k+1)}{k!}$. Funktionen $e^{-1/x}$ ($x>0$), $0$ ($x\le0$) är oändligt deriverbar med alla Maclaurinpolynom lika med noll.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 2 Ex. I.1–I.6 s. 29–33, Ex. II.1–2 s. 35–36 · MB kap. 2 Big O-calculus (s. 39) · ELW-diverse Rep. kap. 16 fr. 5, 6, 8, 10, 11 · ELW3A 16.2–16.7 Sats 16.6
- Tentor: 32 deluppgifter, 201 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-17: Vid substitution t=ax i en standardutveckling tappas faktorn a^k (skrev (2x)^4 som x^4 i cos 2x), så koefficienterna blir fel.
- 2026-11-17: Tappar nämnare och tecken i standardutvecklingar vid substitution (t^2/2 i e^t blev 4x^4 utan /2; −t^2/2 i ln(1+t) blev +).
<!-- engine:end -->
