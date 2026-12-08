---
id: f3abbe74-47e0-4503-b65d-1c2e5184b0e5
kind: method
topic: '[[Integraler]]'
prerequisites:
  - '[[Generaliserad integral]]'
  - '[[Partiell integration]]'
subjects:
  - TMA976
aliases:
  - Oscillatory integrals
  - Riemann-Lebesgue-typ gränsvärden
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-12-03'
---
## Sammanfattning
För gränsvärden som $\lim_n n\int_0^\infty f(x)\sin(nx)\,dx$: integrera partiellt (en eller flera gånger) så att varje ny term får en faktor $1/n$, och uppskatta resttermen med $\frac1n\int|f''|\,dx\to0$. Om $f\in C^2$, $f,f'\to0$ i oändligheten och $f,f',f''$ är absolutintegrerbara ger detta $\lim_n n\int_0^\infty f(x)\sin(nx)\,dx=f(0)$, t.ex. $\lim_n n\int_0^\infty\frac{\sin nx}{1+x^2}dx=1$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 4 Solved problems Ex. 6–7
- Tentor: 1 deluppgift, 6 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-12-03: Uppskattar resttermen utan belopp (∫sin(nx)g ≤ ∫g i stället för |∫sin(nx)g| ≤ ∫|g|) och visar inte att den generaliserade integralen ∫|g| är ändlig.
- ~~2026-12-02: Tillämpar resultatet lim n∫f(x)sin(nx)dx = f(0) mekaniskt, utan att kontrollera att randtermen i den andra ändpunkten försvinner (t.ex. på [0,1] med f(1)≠0, där −f(1)cos n saknar gränsvärde).~~ (löst 2026-12-03)
<!-- engine:end -->
