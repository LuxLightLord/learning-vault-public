---
id: 55e7fc2b-20a8-4f74-8fc4-1c80ac272df7
kind: theorem
topic: '[[Serier]]'
prerequisites:
  - '[[Generaliserad integral]]'
  - '[[Serier med icke-negativa termer]]'
  - '[[Uppskattning av summor med integraler]]'
subjects:
  - TMA976
aliases:
  - Integral test
  - Cauchys integralkriterium
mastery:
  knows: 'no'
  understands: 'no'
  applies: 'no'
assessed: '2026-11-30'
---
## Sammanfattning
Låt $f:[1,\infty)\to(0,\infty)$ vara kontinuerlig och avtagande. Då är $\sum_{k=1}^\infty f(k)$ konvergent om och endast om $\int_1^\infty f(x)\,dx<\infty$. Det räcker att $f$ är avtagande från något $x_0$. Monotoniantagandet är väsentligt: utan det kan serien konvergera medan integralen divergerar, och omvänt.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB Kor. 3.4 (s. 51–55) · ELW-diverse Rep. kap. 18 fr. 9 · ELW 18.3 Sats 18.6 · Kumlin dagbok Vecka 4
- Krävs bevis på tentan (TMA976)
- Tentor: 11 deluppgifter, 69 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-30: Tror att varje extra avtagande faktor gör en serie konvergent om termerna blir mindre än $1/n$ (svarade att $\sum 1/(n(\ln n)^p)$ konvergerar för alla $p>0$).
- 2026-12-03: Tror att integralkriteriet inte kan avgöra gränsfallet p=1 (som kvotkriteriet vid A=1) och tog därför med p=1 i konvergensmängden för Σ1/(n(ln n)^p) i stället för att räkna ∫dx/(x ln x)=ln ln x→∞.
<!-- engine:end -->
