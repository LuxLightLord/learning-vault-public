---
id: d4789539-9083-4586-9837-131b37d4a880
kind: theorem
topic: '[[Taylorutveckling]]'
prerequisites:
  - '[[Analysens huvudsats]]'
  - '[[Partiell integration]]'
  - '[[Taylorpolynom]]'
subjects:
  - TMA976
aliases:
  - Taylor's formula with integral remainder
  - Integralformen av resttermen
mastery:
  knows: 'yes'
  understands: 'yes'
  applies: 'yes'
assessed: '2026-11-16'
---
## Sammanfattning
Om $f$ har kontinuerlig $(n+1)$:a derivata på ett intervall $I$ som innehåller $a$ så gäller för varje $x\in I$ att $$f(x)=\sum_{k=0}^n\frac{f^{(k)}(a)}{k!}(x-a)^k+R_{n+1}(x),\qquad R_{n+1}(x)=\int_a^x\frac{(x-t)^n}{n!}f^{(n+1)}(t)\,dt.$$ Beviset utgår från $f(x)=f(a)+\int_a^x f'(t)\,dt$ och integrerar partiellt upprepade gånger (med primitiven $-(x-t)^k/k!$). Specialfallet $a=0$ kallas Maclaurins formel.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- ELW-diverse Rep. kap. 16 fr. 3a · ELW3A 16.1 Sats 16.1
- Krävs bevis på tentan (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->
- 2026-11-16: I partiell integration med parametern x tappade användaren att u(x)=0 tar bort termen med f^{(k)}(x) och glömde minustecknet i −∫u v' (rättat efter en radvis genomgång, men nyinlärt).
<!-- engine:end -->
