---
id: 813cd699-2fbb-4737-bc3d-c0435fab59e5
kind: definition
topic: '[[Komplexa tal]]'
prerequisites: []
subjects:
  - TMA976
aliases:
  - Complex exponential
  - Eulers formel
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-30'
---
## Sammanfattning
För $z=x+iy$ definieras $e^{z}=e^{x}(\cos y+i\sin y)$. Den uppfyller $e^{z+w}=e^{z}e^{w}$ och $\frac{d}{dx}e^{rx}=re^{rx}$ för $r\in\mathbb{C}$, och Eulers formler ger $\cos x=\frac{e^{ix}+e^{-ix}}{2}$, $\sin x=\frac{e^{ix}-e^{-ix}}{2i}$.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- MB 1 s. 14, 22–23 · ELW3A App. E · Kumlin dagbok Vecka 1
- Tentor: 4 deluppgifter, 21 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-30: Såg inte att $e^z=w$ löses genom att skriva $w$ på polär form ($x=\ln|w|$, $y=\arg w+2\pi k$) och var osäker på att bestämma argumentet utifrån kvadranten.
- 2026-11-30: Tappar delar av täljaren vid konjugatförlängningen (skrev t.ex. $xe^{-i\alpha}$ i stället för $1-xe^{-i\alpha}$) och får därför fel tecken på imaginärdelen.
- 2026-11-30: Blandar ihop $|1-xe^{i\alpha}|^2=1-2x\cos\alpha+x^2$ med specialfallet $|1-e^{i\alpha}|^2=2-2\cos\alpha$ (sätter $x^2=1$ för tidigt), och förenklar inte gränsvärdet till ett tal.
- ~~2026-11-10: Tolkar $e^{(a+ib)x}$ som $(a+ib)(\cos x+i\sin x)$ i stället för $e^{ax}(\cos bx+i\sin bx)$.~~ (löst 2026-11-28)
- ~~2026-11-28: Skriver om $\cos(k\alpha)$ som $\mathrm{Re}\,e^{ik\alpha}$ men ser inte direkt att $x^ke^{ik\alpha}=(xe^{i\alpha})^k$ ger en geometrisk serie, och fastnar därför innan summan räknas ut.~~ (löst 2026-11-29)
- ~~2026-11-28: Tar konjugatet av $1-xe^{i\alpha}$ som $1+xe^{i\alpha}$ (byter tecken på termen) i stället för $1-xe^{-i\alpha}$, och får därmed fel tecken i täljaren.~~ (löst 2026-11-30)
<!-- engine:end -->
