---
id: fe83c178-0705-4c7e-9cf7-d40605da91ca
kind: theorem
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Medelvärdessatsen för integraler]]'
  - '[[Rolles sats]]'
  - '[[Taylorpolynom]]'
  - '[[Taylors formel med integralrestterm]]'
subjects:
  - TMA976
aliases:
  - Taylor's theorem with Lagrange remainder
  - Lagranges restterm
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-17'
---
## Sammanfattning
Låt $f:(a,b)\to\mathbb{R}$ vara $m+1$ gånger kontinuerligt deriverbar och $x_0\in(a,b)$. För varje $x\in(x_0,b)$ finns $\theta(x)\in(0,1)$ så att $$f(x)=p_m(x)+\frac{f^{(m+1)}(x_0+\theta(x)(x-x_0))}{(m+1)!}(x-x_0)^{m+1}.$$ Särskilt gäller $|f(x)-p_m(x)|\le \sup_{y\in[x_0,x]}|f^{(m+1)}(y)|\,\frac{|x-x_0|^{m+1}}{(m+1)!}$. Beviset använder Rolles sats på en hjälpfunktion.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 2 Thm 2.1, s. 27–28 · ELW-diverse Rep. kap. 16 fr. 1, 3b, 4 · ELW3A 16.1 Sats 16.2–16.3 · Kumlin dagbok 2.3
- Krävs bevis på tentan (TMA976)
- Tentor: 10 deluppgifter, 63 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-17: Blandar in integralresten när Lagranges form ska användas (integrerar vikten som −t^m/m! i stället för (x−t)^m/m!) och får därmed fel tecken/faktor på resttermen.
- 2026-11-25: Kopierar resttermen från ett känt exempel i stället för att derivera den aktuella funktionen (skrev e^ξ/m! för e^{-x} i st.f. (-1)^{m+1}e^{-ξ}/(m+1)!).
- ~~2026-11-17: Vid uppskattning av resttermen väljer hen ξ (t.ex. ξ=x eller största ξ) i stället för det ξ som maximerar faktorn |f^{(m+1)}(ξ)|, och får då ingen konstant/säker gräns.~~ (löst 2026-11-17)
<!-- engine:end -->
