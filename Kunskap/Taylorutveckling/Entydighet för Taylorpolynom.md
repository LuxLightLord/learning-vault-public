---
id: 6ac05f72-5559-4409-9890-858d142f49a0
kind: theorem
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Taylors formel med Lagranges restterm]]'
subjects:
  - TMA976
aliases:
  - Uniqueness of Taylor polynomials
  - Taylorpolynomet är lokalt optimalt
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-17'
---
## Sammanfattning
Låt $f$ vara $m+1$ gånger kontinuerligt deriverbar kring $x_0$. Om $f(x)=q_m(x)+Q_{m+1}(x)$ där $q_m$ är ett polynom av grad (högst) $m$ och $\lim_{x\to x_0}\frac{|Q_{m+1}(x)|}{|x-x_0|^m}=0$, så är $q_m=p_m$, Taylorpolynomet av grad $m$ kring $x_0$. Varje polynomapproximation med tillräckligt litet fel är alltså Taylorpolynomet.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 2 Thm 2.2, s. 33–34 · MB kap. 2 Ex. 3 (s. 37–38) · ELW3A 16.4 Sats 16.5 · Kumlin dagbok Vecka 3 · ELW-diverse Rep. kap. 16 fr. 7
- Krävs bevis på tentan (TMA976)
- Tentor: 4 deluppgifter, 23 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-24: Kallar den ledande Taylorkoefficienten a_n för derivatan och svarar med f^{(n)}(0)=a_n i stället för n!·a_n (återkom i extremvärdesuppgift 2026-11-24).
- 2026-11-25: Motiverar f^{(n)}(0) genom att derivera utvecklingen inklusive ordo-termen (f^{(6)}=−6!+O(x²)) i stället för att hänvisa till entydighetssatsen.
- ~~2026-11-17: Vid avläsning av derivator ur en utveckling svarar användaren ibland med koefficienten a_k i stället för f^{(k)}(0)=k!·a_k.~~ (löst 2026-11-17)
- ~~2026-11-17: Skriver ln(1+t)=t+t²/2+… och missar att serien är alternerande, ln(1+t)=t−t²/2+t³/3−…, vilket har gett teckenfel två gånger.~~ (löst 2026-11-25)
<!-- engine:end -->
