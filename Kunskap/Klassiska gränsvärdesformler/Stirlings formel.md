---
id: b2dd13f7-6e87-490e-910e-6a84ba763f9f
kind: theorem
topic: '[[Klassiska gränsvärdesformler]]'
prerequisites:
  - '[[Fakultet som integral]]'
  - '[[Gaussintegralen]]'
  - '[[Gränsövergång i generaliserade integraler med integrerbar majorant]]'
subjects:
  - TMA976
aliases:
  - Stirling's formula
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
$$\lim_{n\to\infty}\frac{n!}{n^ne^{-n}\sqrt{2\pi n}}=1.$$ Beviset skriver $n!=\int_0^\infty x^ne^{-x}dx$, substituerar $x=n+t\sqrt n$ och visar att $\int_{-\sqrt n}^\infty(1+t/\sqrt n)^ne^{-t\sqrt n}dt\to\int_{-\infty}^\infty e^{-t^2/2}dt=\sqrt{2\pi}$ med en majorantsats för generaliserade integraler. Används t.ex. för att få $(n!)^{1/n^2}\to1$ eller $(k^k/k!)^{1/k}\to e$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 3 Appendix Thm 3.19 · ELW-diverse Rep. kap. 18 fr. 7 · ELW 18.2 Ex. 11, Sats 18.3
- Tentor: 3 deluppgifter, 17 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
