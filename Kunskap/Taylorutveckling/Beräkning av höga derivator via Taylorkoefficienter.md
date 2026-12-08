---
id: 63eaece8-39b8-462b-a422-cba93acd42cf
kind: method
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Entydighet för Taylorpolynom]]'
  - '[[Geometrisk summa]]'
subjects:
  - TMA976
aliases:
  - Computing high-order derivatives from Taylor coefficients
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-25'
---
## Sammanfattning
För att beräkna t.ex. $f^{(17)}(0)$ för $f=\arctan$ eller $f^{(32)}(0)$ för $f(x)=\ln(1+x^4)$: ta fram en polynomapproximation $q_m$ (ofta via geometrisk summa och integration, eller substitution i en känd utveckling) med en rest $Q$ som uppfyller $Q(x)/|x-x_0|^m\to0$. Enligt entydigheten är $q_m$ Taylorpolynomet, så $f^{(k)}(x_0)=k!\cdot$(koefficienten för $(x-x_0)^k$).
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 2 Ex. II.1–II.2, s. 35–36 · MB Övn. 2.4 (s. 46) · ELW-diverse Rep. kap. 16 fr. 9; Bl. uppg. 27
- Tentor: 1 deluppgift, 6 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- ~~2026-11-20: Lägger in en fakultet j! i serier som saknar den (geometrisk serie: 10!/5! i st.f. 10!; ln(1+t): 12!/4! i st.f. 12!/4), som om alla standardserier hade e^u:s nämnare.~~ (löst 2026-11-20)
<!-- engine:end -->
