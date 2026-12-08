---
id: 9cb04eeb-af6d-4163-920c-f0b69f7f3679
kind: theorem
topic: '[[Differentialekvationer]]'
prerequisites:
  - '[[Analysens huvudsats]]'
  - '[[Kedjeregeln]]'
  - '[[Linjär differentialekvation av första ordningen]]'
  - '[[Primitiv funktion]]'
subjects:
  - TMA976
aliases:
  - Integrating factor
  - Lösningsformel för linjära första ordningens ekvationer
mastery:
  knows: inferred
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-11'
---
## Sammanfattning
Låt $f,g:[a,b)\to\mathbb{C}$ vara kontinuerliga och $F(x)=\int_a^x f(t)\,dt$. Då är $y(x)=e^{-F(x)}y_0+e^{-F(x)}\int_a^x e^{F(t)}g(t)\,dt$ den entydiga lösningen till $y(a)=y_0$, $y'+fy=g$. Beviset: multiplicera med den integrerande faktorn $e^{F}$ så att vänsterledet blir $(e^{F}y)'$ och integrera med analysens huvudsats. Specialfall $f\equiv r$: $y(x)=e^{-r(x-a)}y_0+e^{-rx}\int_a^x e^{rt}g(t)\,dt$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 1 Thm 1.1, Cor 1.2, s. 1–4 · Föreläsning 3/11 s.1–2 Sats · Kumlin dagbok Vecka 1
- Tentor: 18 deluppgifter, 94 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-10: Tappar tecknet på f(x) när F bestäms (tog F=2ln x för y'−(2/x)y=x², gav faktorn x² i stället för x⁻²).
- 2026-11-10: Sätter in begynnelsevärdet som y(a)=y0 i stället för i hela e^{F(a)}y(a) när F inte normerats till F(a)=0 (fick C fel i MB 1.2).
- ~~2026-11-10: Multiplicerar bara vänsterledet med den integrerande faktorn och glömmer högerledet (fick $(ye^x)'=x$ i stället för $xe^x$).~~ (löst 2026-11-10)
<!-- engine:end -->
