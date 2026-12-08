---
id: 7584e575-3a89-4414-bbc0-5ea077f080b4
kind: method
topic: '[[Potensserielösningar av differentialekvationer]]'
prerequisites:
  - '[[Entydighetssatsen för potensserier]]'
  - '[[Mertens sats om Cauchyprodukt]]'
  - '[[Termvis derivering av potensserier]]'
subjects:
  - TMA976
aliases:
  - Series solutions of ODEs
  - Power series ansatz
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
För linjära ekvationer med variabla koefficienter, t.ex. $xy''+y=0$, ansätt $y=\sum_k a_kx^k$, derivera termvis, flytta index så att alla serier har samma potens $x^n$ och identifiera koefficienterna. Det ger en rekursion (t.ex. $a_k=-a_{k-1}/(k(k-1))$) och begynnelsevillkor ger de första $a_k$. Gissa en sluten formel och visa den med induktion, och kontrollera till sist att konvergensradien är positiv så att termvis derivering var tillåten. För system $u'=Z(x)u+F(x)$ ger Mertens sats rekursionen $u_{n+1}=\frac1{n+1}\big(\sum_{k=0}^nZ_{n-k}u_k+F_n\big)$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB Kap. 5 Exempel 1 · ELW-diverse Rep. kap. 19 fr. 6; Bl. uppg. 14, 34, 42, 52 · ELW3A 19.4 Ex. 7–8 · Kumlin dagbok Vecka 6
- Tentor: 1 deluppgift, 8 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
