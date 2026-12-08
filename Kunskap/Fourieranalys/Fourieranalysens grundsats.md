---
id: c3062816-af6d-4f17-b1ef-590a01d5bb9c
kind: theorem
topic: '[[Fourieranalys]]'
prerequisites:
  - '[[Fourierkoefficienter]]'
  - '[[Kontinuitet på kompakt mängd ger likformig kontinuitet]]'
  - '[[Poissonkärnan]]'
  - '[[Termvis integration vid likformig konvergens]]'
subjects:
  - TMA976
aliases:
  - Basic theorem of Fourier analysis
  - Abel-Poisson-summation
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
Låt $f$ vara kontinuerlig och 1-periodisk och sätt $f_r(x)=\int_{-1/2}^{1/2}P_r(y)f(x-y)\,dy=\sum_{n=-\infty}^\infty r^{|n|}\hat f(n)e^{2\pi inx}$ för $0\le r<1$. Då gäller $f_r\to f$ likformigt på $\mathbb R$ då $r\to1^-$; varje kontinuerlig periodisk funktion är alltså likformigt gränsvärde av trigonometriska serier. Beviset delar integralen i $|y|<\delta$ (likformig kontinuitet) och $\delta\le|y|\le1/2$ (Poissonkärnans egenskap (iii)).
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB Kap. 7 Thm 7.2
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
