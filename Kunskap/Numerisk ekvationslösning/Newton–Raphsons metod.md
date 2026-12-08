---
id: aeaf4198-8ce1-4429-b75b-f7a016b607ed
kind: method
topic: '[[Numerisk ekvationslösning]]'
prerequisites:
  - '[[Konvergens av rekursivt definierade talföljder]]'
  - '[[Taylors formel med Lagranges restterm]]'
subjects:
  - TMA976
aliases:
  - Newton-Raphson method
  - Newtons metod
mastery:
  knows: 'no'
  understands: untested
  applies: untested
assessed: '2026-11-30'
---
## Sammanfattning
För att lösa $f(x)=0$ itererar man $x_{n+1}=x_n-f(x_n)/f'(x_n)$ från ett startvärde $x_0$; konvergens är inte garanterad ens om $f'\ne0$. Om $x_n,x_{n+1},\alpha\in I$ med $f(\alpha)=0$ och $L=\inf_I|f'|$, $M=\sup_I|f'|$, $K=\sup_I|f''|$ gäller $|x_{n+1}-\alpha|\le\frac{K}{2L}|x_n-\alpha|^2$, $|x_{n+1}-\alpha|\le\frac{K}{2L}|x_{n+1}-x_n|^2$ ($f\in C^2$) och $|x_n-\alpha|\le\frac{M}{L}|x_{n+1}-x_n|$ ($f\in C^1$). Skattningarna visas med Taylorutveckling kring $x_n$ med Lagranges restterm.
## Källor
<!-- engine:start (genereras, ändra inte) -->
- Kumlin dagbok 4.2
- Tentor: 1 deluppgift, 5 p (TMA976)
<!-- engine:end -->
## Lärt mig

## Svårigheter
<!-- engine:start (genereras, ändra inte) -->

<!-- engine:end -->
