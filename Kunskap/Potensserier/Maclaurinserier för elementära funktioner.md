---
id: 20b5b0ec-c4a9-4c69-bf90-5c0893c4b0b3
kind: theorem
topic: '[[Potensserier]]'
prerequisites:
  - '[[Reellt analytisk funktion]]'
  - '[[Standardutvecklingar av elementära funktioner]]'
  - '[[Taylors formel med Lagranges restterm]]'
  - '[[Termvis integration av potensserier]]'
subjects:
  - TMA976
aliases:
  - Maclaurin series of elementary functions
  - Taylorserie
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
Taylorserien till $f$ i $a$ är $\sum_k f^{(k)}(a)(x-a)^k/k!$; den har summan $f(x)$ precis då resttermen $R_{n+1}(x)\to0$. Därmed gäller $e^x=\sum x^k/k!$, $\sin x=\sum(-1)^kx^{2k+1}/(2k+1)!$, $\cos x=\sum(-1)^kx^{2k}/(2k)!$ för alla $x$; $\ln(1+x)=\sum_{k\ge1}(-1)^{k-1}x^k/k$ för $-1<x\le1$; $\arctan x=\sum(-1)^kx^{2k+1}/(2k+1)$ för $|x|\le1$; och binomialserien $(1+x)^p=\sum\binom pk x^k$ för $|x|<1$. En konvergent Taylorserie behöver inte ha summan $f$ (t.ex. $f(x)=e^{-1/x^2}$, $f(0)=0$).
## Källor
<!-- engine:start (genereras, ändra inte) -->
- ELW-diverse Rep. kap. 19 fr. 1 · ELW3A 19.1 Sats 19.1
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
