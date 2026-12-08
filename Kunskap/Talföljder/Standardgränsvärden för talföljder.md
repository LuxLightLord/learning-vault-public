---
id: 2daa9e53-121e-401a-8aed-b1bf0229954c
kind: theorem
topic: '[[Talföljder]]'
prerequisites:
  - '[[Gränsvärde för talföljd]]'
subjects:
  - TMA976
aliases:
  - Standard limits of sequences
  - 'n:te roten ur n'
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-27'
---
## Sammanfattning
(1) $\lim_{n\to\infty}\sqrt[n]{a}=1$ för varje konstant $a>0$; (2) $\lim_{n\to\infty}\sqrt[n]{n}=1$; (3) $\lim_{n\to\infty}\frac{a^n}{n!}=0$ för varje konstant $a$. (1) och (2) följer av $\sqrt[n]{a}=e^{(\ln a)/n}$ och $\frac{\ln n}{n}\to0$; (3) av uppskattningen $|a^n/n!|\le\frac{|a|^p}{p!}\cdot\frac{|a|}{n}$ för ett heltal $p>|a|$ och instängningsregeln.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- ELW-diverse Rep. kap. 17 fr. 2; kap. 18 fr. 4 · ELW 18.2 Sats 18.4
- Tentor: 1 deluppgift, 6 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- ~~2026-11-27: Tror att positivitet (x_k>0) räcker som nedre gräns vid instängning av ᵏ√x_k, fast nedre gränsen måste gå mot samma värde som den övre.~~ (löst 2026-11-27)
- ~~2026-11-27: Behandlar en polynomfaktor i en produkt som en begränsad konstant (t.ex. n²·5ⁿ ≤ 2·5ⁿ) eller delar upp n²·5ⁿ/n! som (n²/n!)·(5ⁿ/n!), i stället för att baka in polynomet i exponentialen (n² ≤ 2ⁿ ⇒ ≤ 10ⁿ/n!).~~ (löst 2026-11-27)
- ~~2026-11-27: Drar slutsatsen ⁿ√(x_n) → ⁿ√(lim x_n) "med kontinuitet" fast både basen och rotexponenten beror på n; hen behöver i stället stänga in x_n mellan positiva konstanter och använda ⁿ√c → 1.~~ (löst 2026-11-27)
- ~~2026-11-27: Tror att en positiv talföljd med gränsvärde 0 har en fast positiv konstant som nedre gräns (blandar ihop "för varje n finns a>0 med a<x_n" med "det finns a>0 så att a<x_n för alla n") och drar därför slutsatsen att ⁿ√x_n → 1 även när x_n → 0.~~ (löst 2026-11-27)
<!-- engine:end -->
