---
id: 73e1dcb8-04e5-4dfb-b7b1-38d42a7745f8
kind: definition
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Stora ordo]]'
subjects:
  - TMA976
aliases:
  - Little o
  - Litet ordo
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-15'
---
## Sammanfattning
Man skriver $h(x)=o(x^n)$ då $x\to0$ om $h(x)/x^n\to0$ då $x\to0$. Om $h(x)=O(x^n)$ så är $h(x)=o(x^{n-1})$, men omvändningen gäller inte. Resttermen i en Maclaurinutveckling uppfyller både $R_{n+1}(x)=O(x^{n+1})$ och $R_{n+1}(x)=o(x^n)$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- ELW3A 16.8 Anm. 5 · Kumlin dagbok 3.1
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- ~~2026-11-15: Behandlar $o(x^n)$ som $\mathcal O(x^n)$ (tror att $3x^2=o(x^2)$ eftersom "konstanten inte spelar roll") och ser inte att $\mathcal O(x^{2.5})\subset o(x^2)$.~~ (löst 2026-11-15)
- ~~2026-11-15: Vänder inklusionen: tror att $o(x^3)\subset\mathcal O(x^4)$ (i stället för $\mathcal O(x^4)\subset o(x^3)$) och att $o(x^3)/x^3$ inte går mot 0.~~ (löst 2026-11-15)
<!-- engine:end -->
