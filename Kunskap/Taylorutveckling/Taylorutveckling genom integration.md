---
id: ce616b06-17f3-48c4-8d5f-3d80ccae028f
kind: method
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Analysens huvudsats]]'
  - '[[Entydighet för Taylorpolynom]]'
  - '[[Geometrisk summa]]'
  - '[[Medelvärdessatsen för integraler]]'
  - '[[Standardutvecklingar av elementära funktioner]]'
subjects:
  - TMA976
aliases:
  - Maclaurin expansion by integration
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-20'
---
## Sammanfattning
Om $f(y)=\int_0^y g(t)\,dt$ och $g$ har en känd utveckling $g(t)=p(t)+R(t)$ med $R(t)/|t|^m\to0$, så är $\int_0^y p(t)\,dt$ Maclaurinpolynomet till $f$, eftersom den integrerade resttermen är $o(|y|^{m+1})$ (entydigheten för Taylorpolynom). Används t.ex. för $\arcsin y=\int_0^y(1-t^2)^{-1/2}dt$ via binomialutvecklingen och för $\arctan$. Sammansatta funktioner som $\arcsin(x+x^2)$ fås sedan genom insättning och att stryka termer av hög ordning.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB kap. 2 Ex. 3 (s. 37–38) · ELW3A 16.3, 16.5 (ln(1+x), arctan x)
- Tentor: 4 deluppgifter, 15 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-20: Blandar ihop konstanten f(0) med integrandens värde g(0) (lade till 1 i ∫₀ˣ ln(1+t)/t dt) och glömde i ett fall att integrera termvis (satte in integranden direkt).
<!-- engine:end -->
