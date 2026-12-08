---
id: f345135a-7c38-4222-b061-96c1e87af62b
kind: method
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Ordinär differentialekvation av första ordningen]]'
  - '[[Taylors formel med Lagranges restterm]]'
subjects:
  - TMA976
aliases:
  - Taylor expansion of ODE solutions
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-25'
---
## Sammanfattning
För ett begynnelsevärdesproblem $y'=F(x,y)$, $y(x_0)=y_0$ med (oändligt) deriverbar lösning: derivera ekvationen upprepade gånger för att få $y'',y''',\dots$ uttryckta i $x,y,y',\dots$, sätt in $x_0$ och bilda Taylorpolynomet. Resttermen uppskattas med Lagranges form genom att begränsa $|y^{(n+1)}|$ med hjälp av ekvationen, t.ex. $y'=\cos2x-\sin y$, $y(0)=0$ ger $y=x-x^2/2-x^3/2+R_4(x)$ med $|R_4(x)|\le\frac{13}{6}|x|^4$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- ELW-diverse Bl. uppg. 21 · ELW3A 16.2 Ex. 7
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- ~~2026-11-25: Förskjuter indexet när Taylorpolynomet byggs ur beräknade derivator (satte y'''(0) som koefficient till x^4/4!) och glömde en gång att dela restgränsen med (n+1)!.~~ (löst 2026-11-25)
<!-- engine:end -->
