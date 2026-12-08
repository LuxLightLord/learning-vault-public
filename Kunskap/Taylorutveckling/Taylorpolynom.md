---
id: 38d4b26c-344f-43b7-8a61-a42bb726c1c8
kind: definition
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Högre ordningens derivator]]'
subjects:
  - TMA976
aliases:
  - Taylor polynomial
  - Maclaurinpolynom
  - Maclaurin polynomial
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-14'
---
## Sammanfattning
För en $m$ gånger deriverbar funktion $f$ och en punkt $x_0$ är Taylorpolynomet av grad $m$ kring $x_0$ $$p_m(x)=\sum_{k=0}^m \frac{f^{(k)}(x_0)}{k!}(x-x_0)^k.$$ Det uppfyller $p_m^{(k)}(x_0)=f^{(k)}(x_0)$ för $0\le k\le m$. Då $x_0=0$ kallas det Maclaurinpolynom.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 2, s. 27 · MB Övn. 2.5 (s. 46) · ELW3A 16.1 (efter Sats 16.1)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- ~~2026-11-12: Glömmer att dela derivatan med $k!$ när Taylorpolynomet sätts ihop (skrev $f''(x_0)(x-x_0)^2$ i stället för $\frac{f''(x_0)}{2}(x-x_0)^2$).~~ (löst 2026-11-14)
- ~~2026-11-12: Tog alla derivator av $e^{2x}$ i 0 som 1 (som för $e^x$) och fick därmed utvecklingen av $e^x$ i stället för $e^{2x}$.~~ (löst 2026-11-14)
- ~~2026-11-14: Skriver $x^k$ i stället för $(x-x_0)^k$ vid utveckling kring $x_0\neq0$ trots rätt koefficienter (ln x kring 1).~~ (löst 2026-11-14)
<!-- engine:end -->
