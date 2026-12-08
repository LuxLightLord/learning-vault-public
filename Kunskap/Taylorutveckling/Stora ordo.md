---
id: 9e80b513-c1d0-4c23-b144-720b6d9fe178
kind: definition
topic: '[[Taylorutveckling]]'
prerequisites: []
subjects:
  - TMA976
aliases:
  - Big O
  - Ordo
  - Ordobegreppet
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-14'
---
## Sammanfattning
För funktioner $f,g$ på $(-a,a)$ skriver man $f=O(g)$ (då $x\to0$) om det finns $\delta>0$ och $M<\infty$ så att $|f(x)|\le M|g(x)|$ för alla $|x|\le\delta$. Exakta värden på $\delta$ och $M$ är oviktiga; poängen är att $f$ domineras av en enkel funktion $g$ (ofta en monom $x^r$) nära $0$. Standardutvecklingarna kan då skrivas t.ex. $e^x=\sum_{k=0}^n x^k/k!+O(x^{n+1})$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB kap. 2 Big O-calculus (s. 38–39) · ELW3A 16.8 Def. O(x^n) · Kumlin dagbok 3.1
- Tentor: 4 deluppgifter, 22 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-14: Ersätter en känd ledande term med ordo för tidigt (t.ex. $e^{x^2}-1=\mathcal O(x^2)$) och missar därför att den tar ut en annan term, vilket ger för låg ordning.
- ~~2026-11-12: Använder $\sin y\approx y$ även när argumentet inte går mot 0 (t.ex. $\sin(1/x)$ då $x\to0$) i stället för att bara utnyttja att $\sin$ är begränsad.~~ (löst 2026-11-14)
<!-- engine:end -->
