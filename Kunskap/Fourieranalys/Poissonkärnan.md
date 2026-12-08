---
id: b0441cec-4d02-4e82-b897-c424668a0663
kind: definition
topic: '[[Fourieranalys]]'
prerequisites:
  - '[[Geometrisk serie]]'
  - '[[Komplexa exponentialfunktionen]]'
subjects:
  - TMA976
aliases:
  - Poisson kernel
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
För $0\le r<1$ är $P_r(x)=\sum_{k=-\infty}^\infty r^{|k|}e^{2\pi ikx}=\frac{1-r^2}{|1-re^{2\pi ix}|^2}$ (geometrisk summering, likformig konvergens). Den uppfyller (i) $P_r\ge0$, (ii) $\int_{-1/2}^{1/2}P_r(x)\,dx=1$ och (iii) $\lim_{r\to1^-}\int_{\delta\le|x|\le1/2}P_r(x)\,dx=0$ för varje $0<\delta<1/2$, dvs. $P_r$ koncentreras kring $0$ då $r\to1^-$. En bilateral serie $\sum_{k=-\infty}^\infty a_k$ definieras som $\lim_n\sum_{k=-n}^na_k$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB Kap. 7 Lemma 7.1
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
