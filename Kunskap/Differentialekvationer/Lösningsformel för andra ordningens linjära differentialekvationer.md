---
id: cf4e04d4-8137-4c40-984f-2cb1d3303613
kind: theorem
topic: '[[Differentialekvationer]]'
prerequisites:
  - '[[Integrerande faktor]]'
  - '[[Karakteristisk ekvation]]'
  - >-
    [[Linjär differentialekvation av andra ordningen med konstanta
    koefficienter]]
subjects:
  - TMA976
aliases:
  - Homogen lösning och partikulärlösning
  - Solution formula for second order linear ODE
mastery:
  knows: 'yes'
  understands: inferred
  applies: 'no'
assessed: '2026-11-10'
---
## Sammanfattning
Problemet $y(a)=y_0$, $y'(a)=y_1$, $y''+py'+qy=h$ har en entydig lösning $y=y_{hom}+y_{part}$, där $y_{hom}=Ae^{r_1x}+Be^{r_2x}$ ($r_1\neq r_2$) resp. $e^{r_1x}(Ax+B)$ ($r_1=r_2$) med $A,B$ bestämda av $y_{hom}(a)=y_0$, $y_{hom}'(a)=y_1$, och $$y_{part}(x)=e^{r_1x}\int_a^x e^{-(r_1-r_2)t}\Bigl(\int_a^t e^{-r_2\tau}h(\tau)\,d\tau\Bigr)dt$$ (med $r_1=r_2$ som specialfall). Här gäller $y_{part}(a)=y_{part}'(a)=0$. Beviset sätter $u=e^{-r_1x}y$, vilket ger en första ordningens linjär ekvation för $u'$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 1 Thm 1.4, s. 12–13 · Kumlin dagbok Vecka 1–2
- Krävs bevis på tentan (TMA976)
- Tentor: 27 deluppgifter, 179 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
