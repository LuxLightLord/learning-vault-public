---
id: 8ca23a4d-520d-4e3b-af86-c37f8e9681af
kind: method
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Maclaurinutveckling av produkter, kvoter och sammansättningar]]'
  - '[[Räkneregler för ordo]]'
  - '[[Standardutvecklingar av elementära funktioner]]'
subjects:
  - TMA976
aliases:
  - Limits via Taylor expansion
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-25'
---
## Sammanfattning
Används för gränsvärden av typen $0/0$ eller $\infty\cdot 0$. Ersätt ingående funktioner med sina Maclaurinutvecklingar med restterm $O(x^{m})$ (t.ex. $e^t=1+t+O(t^2)$ då $t\to0$), förenkla och låt variabeln gå mot gränspunkten. Exempel: $n(\sqrt[n]{a}-1)=n(e^{\ln a/n}-1)=\ln a+O(1/n)\to\ln a$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB kap. 2 Solved problems on Big O, Ex. 1–6, Övn. 2.6–2.9 (s. 41–47) · ELW-diverse Rep. kap. 16 fr. 13; Bl. uppg. 2, 8, 17, 23, 32, 36, 44, 47, 53 · ELW3A 16.9 Ex. 15–17
- Tentor: 34 deluppgifter, 224 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-25: I sista steget slarvas kvoten bort: tecknet i nämnaren tappas och kvoten inverteras ((−x³)/(−x³/3) blev −1/3 i stället för 3), och motiveringen för att gränsvärdet saknas för övriga parametervärden (→ ±∞) utelämnas.
<!-- engine:end -->
