---
tags:
  - analisi1
  - integrali
  - primitive
  - politecnico
---
# Integrali indefiniti

Fonte: appunti a mano [[Drawing 2026-11-30 08.01.28.excalidraw|lezione del 30/11]] (seconda parte).
Prerequisiti: [[Derivate]], [[Teoremi di Rolle e Lagrange, monotonia]] (corollario di Lagrange: derivata nulla su un intervallo ⟹ funzione costante).
Prosegue da [[Teorema di de L'Hôpital e formula di Taylor]].
Dimostrazioni: [[6.1 Struttura dell'integrale indefinito (★)|6.1]] · [[6.3 Integrazione per sostituzione (★★)|6.3]]

## 0. L'idea in parole povere

Derivare va da $F$ a $F'$. Integrare fa il percorso inverso: data $f$, cerco una funzione $F$ la cui derivata è $f$. Le soluzioni sono infinite, perché aggiungere una costante non cambia la derivata. Su un intervallo, però, sono **tutte e sole** del tipo $F+c$.

## 1. Primitiva e integrale indefinito

**Def. (primitiva).** Sia $f$ definita in $(a,b)$ e sia $F$ derivabile in $(a,b)$. $F$ è una **primitiva** di $f$ in $(a,b)$ se
$$F'(x)=f(x)\qquad\forall x\in(a,b).$$
Al posto di "primitiva" si può dire **antiderivata**.

**Def. (integrale indefinito).** L'insieme di tutte le primitive di $f$ si indica con
$$\int f(x)\,dx$$
e si chiama **integrale indefinito** di $f$.

## 2. Struttura dell'integrale indefinito

**Proposizione.** Sia $F$ una primitiva di $f$ in $(a,b)$. Allora
$$\int f(x)\,dx=F(x)+c,\qquad c\in\mathbb R.$$
In modo equivalente: tutte le primitive di $f$ differiscono tra loro **al più per una costante**.

**Dimostrazione.** Bisogna provare due inclusioni.

($\supseteq$) Se $F$ è primitiva di $f$, anche $F+c$ lo è per ogni $c\in\mathbb R$:
$$\frac{d}{dx}\big(F(x)+c\big)=F'(x)+0=f(x).$$

($\subseteq$) Sia $G$ un'altra primitiva di $f$ in $(a,b)$ e considero $G-F$:
$$\frac{d}{dx}\big(G(x)-F(x)\big)=G'(x)-F'(x)=f(x)-f(x)=0\quad\forall x\in(a,b).$$
Per il **corollario di Lagrange** (derivata nulla su un intervallo ⟹ funzione costante):
$$\exists\,c\in\mathbb R:\ G(x)-F(x)=c\ \ \forall x\in(a,b)\iff G(x)=F(x)+c.\qquad\square$$

> [!warning] Serve un intervallo
> Il corollario di Lagrange vale solo su un **intervallo**. Su un'unione di intervalli la "costante" può cambiare da un pezzo all'altro. Per esempio, su $\mathbb R\setminus\{0\}$ la funzione uguale a $\log|x|+1$ per $x>0$ e a $\log|x|-5$ per $x<0$ è una primitiva di $\frac1x$, ma non è della forma $\log|x|+c$ con una sola $c$.

```desmos-graph
left=-3; right=3;
top=4; bottom=-4;
---
y=\frac{x^3}{3}
y=\frac{x^3}{3}+1
y=\frac{x^3}{3}-1
y=\frac{x^3}{3}+2
```
*(Alcune primitive di $x^2$: sono traslate verticali l'una dell'altra e hanno la stessa pendenza in ogni $x$.)*

## 3. Calcolo degli integrali indefiniti (ricerca di primitive)

### 3.1 Integrali immediati

Si ottengono leggendo al contrario la tabella delle derivate. Ogni riga va intesa "$+\,c$".

| $f(x)$ | $F(x)$ |
|---|---|
| $k$, $k\in\mathbb R$ | $kx$ |
| $x^\alpha$, $\alpha\ne-1$ | $\dfrac{x^{\alpha+1}}{\alpha+1}$ |
| $\dfrac1x$ | $\log\lvert x\rvert$ |
| $\sin x$ | $-\cos x$ |
| $\cos x$ | $\sin x$ |
| $\dfrac1{\cos^2x}=1+\operatorname{tg}^2x$ | $\operatorname{tg}x$ |
| $\dfrac1{\sin^2x}$ | $-\operatorname{cotg}x$ |
| $e^x$ | $e^x$ |
| $a^x$, $a>0$, $a\ne1$ | $\dfrac{a^x}{\log a}$ |
| $\dfrac1{1+x^2}$ | $\operatorname{arctg}x$ |
| $\dfrac1{\sqrt{1-x^2}}$ | $\arcsin x$ |
| $-\dfrac1{\sqrt{1-x^2}}$ | $\arccos x$ |
| $\cosh x$ | $\sinh x$ |
| $\sinh x$ | $\cosh x$ |

> [!warning] Correzioni alla tabella degli appunti
> - $\operatorname{tg}x$ è primitiva di $\dfrac1{\cos^2 x}$, non di $\dfrac1{\cos x}$.
> - $\dfrac1{\sin^2x}$ ha primitiva $-\operatorname{cotg}x$, con il segno meno, perché $(\operatorname{cotg}x)'=-\dfrac1{\sin^2x}$.
> - Per $\arcsin$ e $\arccos$ sotto radice c'è $1-x^2$, non $1+x^2$. ($\int\frac{dx}{\sqrt{1+x^2}}$ è $\operatorname{settsinh}x=\log\big(x+\sqrt{1+x^2}\big)$.)
> - Per $a^x$ le condizioni sono $a>0$, $a\ne1$.

**Esempio.** $\displaystyle\int x^2\,dx=\frac{x^3}3+c$.

### 3.2 Linearità

Poiché la derivata è lineare, $D[\alpha F+\beta G]=\alpha\,DF+\beta\,DG$, lo è anche l'integrale:
$$\int\big[\alpha f(x)+\beta g(x)\big]\,dx=\alpha\int f(x)\,dx+\beta\int g(x)\,dx.$$

**Esempio.**
$$\int(5x^3+2x-1)\,dx=5\int x^3\,dx+2\int x\,dx-\int1\,dx=\frac{5x^4}4+x^2-x+c,\quad c\in\mathbb R.$$

### 3.3 Integrazione per sostituzione

**Da dove viene.** È la regola della derivata composta letta al contrario:
$$\frac{d}{dx}F[g(x)]=F'[g(x)]\cdot g'(x)\quad\Longrightarrow\quad\boxed{\int F'[g(x)]\cdot g'(x)\,dx=F[g(x)]+c}$$

**Casi frequenti** ("integrali quasi immediati": si riconosce la derivata della funzione interna):
$$\int[g(x)]^\alpha g'(x)\,dx=\frac{[g(x)]^{\alpha+1}}{\alpha+1}+c\quad(\alpha\ne-1)$$
$$\int\frac{g'(x)}{g(x)}\,dx=\log\lvert g(x)\rvert+c$$
$$\int\sin(g(x))\,g'(x)\,dx=-\cos(g(x))+c$$
$$\int e^{g(x)}g'(x)\,dx=e^{g(x)}+c$$

> [!warning] Correzione agli appunti
> Negli appunti c'è $\log[g(x)]$. Ci va il valore assoluto, $\log\lvert g(x)\rvert$, come per $\int\frac1x\,dx$.

**Esempio.**
$$\int\frac{e^x}{1+e^{2x}}\,dx=\int\underbrace{\frac1{1+(e^x)^2}}_{F'(t)=\frac1{1+t^2}}\cdot\underbrace{e^x}_{g'(x)}\,dx=\operatorname{arctg}(e^x)+c.$$

**In generale (cambio di variabile $u=g(x)$).**
$$\int f(g(x))\,g'(x)\,dx=\int f(u)\,du\Big|_{u=g(x)}.$$
Si cerca una primitiva $F(u)$ di $f(u)$ e poi si sostituisce $u=g(x)$. Funziona perché
$$\int f(u)\,du=F(u)+c\ \leadsto\ F[g(x)]+c,\qquad D\big[F[g(x)]+c\big]=F'[g(x)]\cdot g'(x)=f(g(x))\,g'(x).$$
Formalmente: $u=g(x)\Rightarrow\dfrac{du}{dx}=g'(x)\Rightarrow du=g'(x)\,dx$.

Lo stesso esempio con il cambio di variabile $u=e^x$, $du=e^x\,dx$:
$$\int\frac{e^x}{1+e^{2x}}\,dx=\int\frac{du}{1+u^2}=\operatorname{arctg}u+c=\operatorname{arctg}(e^x)+c.$$

**Ruoli scambiati ($x=g(u)$).** Se $g$ è **invertibile**, posso porre $x=g(u)$, cioè $u=g^{-1}(x)$:
$$\int f(x)\,dx=\int f(g(u))\,g'(u)\,du\Big|_{u=g^{-1}(x)}.$$
Formalmente: $\dfrac{dx}{du}=g'(u)\Rightarrow dx=g'(u)\,du$.

**Esempio.** $\displaystyle\int\frac{dx}{1+\sqrt{1+x}}$, con $x\ge-1$.

Pongo $u=\sqrt{1+x}$, con $u\ge0$. Allora $1+x=u^2$, $x=u^2-1$, $dx=2u\,du$:
$$\int\frac{dx}{1+\sqrt{1+x}}=\int\frac{2u}{1+u}\,du=2\int\frac{u+1-1}{1+u}\,du=2\left\{\int du-\int\frac{du}{1+u}\right\}=2\big\{u-\log\lvert1+u\rvert\big\}+c.$$
Torno a $x$. Poiché $1+u>0$, il valore assoluto si può togliere:
$$\boxed{\int\frac{dx}{1+\sqrt{1+x}}=2\sqrt{1+x}-2\log\big(1+\sqrt{1+x}\big)+c,\quad c\in\mathbb R}$$

> [!warning] Correzioni agli appunti
> - Nella seconda riga il denominatore è scritto $1-\sqrt{1+x}$: è un refuso, va $1+\sqrt{1+x}$.
> - Nel risultato finale manca il fattore $2$ davanti al logaritmo. Il $2$ moltiplica tutta la parentesi graffa.

## 4. Mini-quiz

1. Perché $\int f(x)\,dx=F(x)+c$ richiede che il dominio sia un intervallo?
2. $\int\frac{2x}{1+x^2}\,dx=$ ? *(Risposta: $\log(1+x^2)+c$, caso $\frac{g'}{g}$.)*
3. $\int\cos(3x)\,dx=$ ? *(Risposta: $\frac13\sin(3x)+c$.)*
4. $\int x\,e^{x^2}\,dx=$ ? *(Risposta: $\frac12e^{x^2}+c$.)*
