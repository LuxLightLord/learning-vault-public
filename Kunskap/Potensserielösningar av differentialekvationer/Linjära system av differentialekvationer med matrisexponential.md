---
id: 10bcfb88-aaba-4373-93c6-2aa25031b0e0
kind: method
topic: '[[Potensserielösningar av differentialekvationer]]'
prerequisites:
  - >-
    [[Linjär differentialekvation av andra ordningen med konstanta
    koefficienter]]
  - '[[Matrisexponentialfunktionen]]'
subjects:
  - TMA976
aliases:
  - Linear systems of ODEs
  - Systemform av andra ordningens ekvation
mastery:
  knows: untested
  understands: untested
  applies: untested
---
## Sammanfattning
Ekvationen $y''+py'+qy=f$ med konstanter $p,q$ skrivs som systemet $u'=Zu+F$ med $u=(y,y')^T$, $Z=\begin{pmatrix}0&1\\-q&-p\end{pmatrix}$ och $F=(0,f)^T$. Lösningen är $u(x)=e^{xZ}u(0)+e^{xZ}\int_0^xe^{-tZ}F(t)\,dt$ (integration elementvis), och $y$ är första komponenten. $Z$ har karakteristiskt polynom $r^2+pr+q$, så egenvärdena är rötterna till den karakteristiska ekvationen. För icke-konstant $Z(x)$ fungerar formeln i allmänhet inte, eftersom matriserna inte kommuterar.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB Kap. 5 Andra ordningens ekv., Lemma 5.4
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
