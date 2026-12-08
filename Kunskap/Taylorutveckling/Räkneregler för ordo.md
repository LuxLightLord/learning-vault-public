---
id: e2d3e7f9-356b-4b65-8693-d4a6162c9dde
kind: theorem
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Stora ordo]]'
subjects:
  - TMA976
aliases:
  - Ordokalkyl
  - Big O calculus rules
mastery:
  knows: inferred
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-15'
---
## Sammanfattning
För $r,s\ge0$ gäller: (i) $O(ax^r)=O(x^r)=aO(x^r)$; (ii) $O(x^r)O(x^s)=O(x^{r+s})$; (iii) $O(x^r)\pm O(x^s)=O(x^{\min(r,s)})$ och $O(ax^r+bx^s)=O(x^{\min(r,s)})$; (iv) $x^{-r}O(x^s)=O(x^{s-r})$ om $s\ge r$. Likheterna läses från vänster till höger, så t.ex. $x^3O(x^2+x)=O(x^4)$ är korrekt men $O(x)+O(x^2)=O(x^2)$ är fel.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB kap. 2 Big O-calculus (i)–(iv) (s. 39) · ELW3A 16.8 Sats 16.7 · Kumlin dagbok 3.1
- Tentor: 6 deluppgifter, 42 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- ~~2026-11-12: Tolkar $O(x^n)$ som "något som går mot 0" i stället för en storleksgräns, och tror därför att $O(x^2)-O(x^2)=0$.~~ (löst 2026-11-14)
- ~~2026-11-12: Tar den högsta exponenten vid summor, t.ex. $O(x)+O(x^2)=O(x^2)$, i stället för den lägsta ($O(x)$) då $x\to0$.~~ (löst 2026-11-14)
- ~~2026-11-14: Behåller termer av samma eller högre grad som resttermen (t.ex. $-x^4/6-x^5/12$ bredvid $\mathcal O(x^4)$) och ser inte att de slukas och att deras koefficienter är okända.~~ (löst 2026-11-15)
<!-- engine:end -->
