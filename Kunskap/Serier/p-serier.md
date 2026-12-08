---
id: dfd003e4-f028-456d-986f-ea308748e78b
kind: theorem
topic: '[[Serier]]'
prerequisites:
  - '[[Integralkriteriet]]'
subjects:
  - TMA976
aliases:
  - p-series
  - Harmoniska serien
  - Zetafunktionen
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: untested
assessed: '2026-11-30'
---
## Sammanfattning
För $p>0$ är $\sum_{k=1}^\infty \frac{1}{k^p}$ konvergent om och endast om $p>1$; i synnerhet divergerar den harmoniska serien $\sum 1/k$. För $p>1$ gäller $\frac{1}{p-1}\le\sum_{k=1}^\infty k^{-p}\le\frac{p}{p-1}$, och för $p=1$ gäller $s_n-1\le\ln n\le s_{n-1}$. Följaktligen är $\lim_{p\to1^+}(p-1)\sum_{k=1}^\infty k^{-p}=1$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB Lemma 3.6, Kor. 3.7 (s. 53) · ELW-diverse Rep. kap. 18 fr. 10 · ELW 18.3 Sats 18.7 · Kumlin dagbok 5.1
- Tentor: 14 deluppgifter, 82 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-30: När termen skrivs som $n^{a}$ (inte $1/n^p$) ställer användaren upp villkoret $a<1$ i stället för $a<-1$ (t.ex. $\beta-4<1$ i stället för $4-\beta>1$).
<!-- engine:end -->
