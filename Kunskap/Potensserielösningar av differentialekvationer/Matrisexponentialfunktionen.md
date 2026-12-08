---
id: 29ea5677-4da9-4b72-9e4b-40382a6a6aea
kind: definition
topic: '[[Potensserielösningar av differentialekvationer]]'
prerequisites:
  - '[[Diagonalisering av matriser]]'
  - '[[Exponentialfunktionen som potensserie]]'
subjects:
  - TMA976
aliases:
  - Matrix exponential
  - Matrisexponential
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
För en komplex $d\times d$-matris $Z$ definieras $e^Z=\sum_{k=0}^\infty Z^k/k!$, som konvergerar absolut elementvis eftersom $\|Z^k\|\le d^k\|Z\|^k$ med $\|Z\|=\max|Z_{ij}|$. Om $ZW=WZ$ gäller $e^{Z+W}=e^Ze^W$, och $\frac{d}{dt}e^{tZ}=Ze^{tZ}$. Om $Z=PDP^{-1}$ med $D=\mathrm{Diag}(\lambda_1,\dots,\lambda_d)$ är $e^Z=P\,\mathrm{Diag}(e^{\lambda_1},\dots,e^{\lambda_d})P^{-1}$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB Kap. 5 Thm 5.3
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
