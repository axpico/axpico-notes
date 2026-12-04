---
tags:
  - analisi1
  - integrali
  - primitive
  - politecnico
---
# Integrali indefiniti

Fonte: appunti a mano [[Drawing 2026-11-30 08.01.28.excalidraw|lezione del 30/11]] (seconda parte) e del 02/12 (§3.4–3.5).
Prerequisiti: [[Derivate]], [[Teoremi di Rolle e Lagrange, monotonia]] (corollario di Lagrange: derivata nulla su un intervallo ⟹ funzione costante).
Prosegue da [[Teorema di de L'Hôpital e formula di Taylor]].
Dimostrazioni: [[6.1 Struttura dell'integrale indefinito (★)|6.1]] · [[6.2 Integrazione per parti (★★)|6.2]] · [[6.3 Integrazione per sostituzione (★★)|6.3]]
Prosegue in [[Integrale definito e teorema fondamentale del calcolo integrale]].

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

### 3.4 Integrazione per parti

Fonte: [[Drawing 2026-12-02 10.30.03.excalidraw|lezione del 02/12]] e [[Drawing 2026-12-02 10.41.40.excalidraw|seguito]].

**Da dove viene.** È la regola della derivata del prodotto letta al contrario:
$$D\big[f(x)g(x)\big]=f'(x)g(x)+f(x)g'(x)\ \Longrightarrow\ f(x)g(x)=\int f'(x)g(x)\,dx+\int f(x)g'(x)\,dx.$$
$$\boxed{\int f(x)\,g'(x)\,dx=f(x)\,g(x)-\int f'(x)\,g(x)\,dx}$$
$f$ è il **fattore da derivare** (deve semplificarsi), $g'$ il **fattore da integrare** (devo saperne una primitiva).

**Esempio 1.** $\displaystyle\int(x+1)e^x\,dx$. Pongo $f=x+1\to f'=1$, $g'=e^x\to g=e^x$:
$$\int(x+1)e^x\,dx=(x+1)e^x-\int e^x\,dx=(x+1)e^x-e^x+c=xe^x+c.$$

**Esempio 2 — il "fattore 1".** $\displaystyle\int\log x\,dx=\int\log x\cdot1\,dx$, con $f=\log x\to f'=\frac1x$, $g'=1\to g=x$:
$$\int\log x\,dx=x\log x-\int\frac xx\,dx=x\log x-x+c.$$
> [!warning] Correzione agli appunti
> Negli appunti il risultato è scritto $x\log(x-1)+c$: va letto $x\log x-x+c=x(\log x-1)+c$. Verifica: $D[x\log x-x]=\log x+1-1=\log x$ ✓.

**Esempio 3 — l'integrale che "ritorna".** $I=\displaystyle\int\sin^2x\,dx$, con $f=\sin x\to f'=\cos x$, $g'=\sin x\to g=-\cos x$:
$$I=-\sin x\cos x+\int\cos^2x\,dx=-\sin x\cos x+\int(1-\sin^2x)\,dx=-\sin x\cos x+x-I.$$
Porto $I$ a sinistra: $2I=x-\sin x\cos x$, quindi
$$\int\sin^2x\,dx=\frac{x-\sin x\cos x}{2}+c.$$

> [!tip] Chi derivare?
> - $\text{polinomio}\times e^x$, $\sin x$, $\cos x$: deriva il **polinomio** (cala di grado).
> - $\text{polinomio}\times\log x$ o $\operatorname{arctg}x$: deriva **$\log$/$\operatorname{arctg}$** (diventano razionali).
> - $\sin^2$, $e^x\sin x$, …: dopo una o due volte ricompare l'integrale di partenza → risolvi l'equazione in $I$.

### 3.5 Integrali di funzioni razionali $\dfrac{P(x)}{Q(x)}$, $Q$ di grado 2

Se $\deg P\ge2$, prima si fa la **divisione** $P=S\cdot Q+R$ con $\deg R\le1$:
$$\int\frac PQ\,dx=\int S\,dx+\int\frac RQ\,dx,$$
il primo è un polinomio, il secondo rientra nei tre casi seguenti (numeratore di grado $\le1$). Si guarda il **discriminante** di $Q$.

**1° caso — $\Delta>0$**, $Q=(x-x_1)(x-x_2)$ con $x_1\ne x_2$. Cerco $A,B$ con
$$\frac PQ=\frac A{x-x_1}+\frac B{x-x_2}\ \Longrightarrow\ \int\frac PQ\,dx=A\log|x-x_1|+B\log|x-x_2|+c.$$
*Esempio.* $\displaystyle\int\frac{x+7}{x^2-x-2}\,dx$, $Q=(x+1)(x-2)$.
$x+7=A(x-2)+B(x+1)=(A+B)x+(-2A+B)$ ⇒ $A+B=1$, $-2A+B=7$ ⇒ $A=-2$, $B=3$.
$$\int\frac{x+7}{x^2-x-2}\,dx=-2\log|x+1|+3\log|x-2|+c.$$
(Scorciatoia: $A$ = numeratore valutato in $x=-1$ diviso $(x-2)$ valutato in $-1$, cioè $\frac{6}{-3}=-2$.)

**2° caso — $\Delta=0$**, $Q=(x-x_0)^2$. Cerco $A,B$ con
$$\frac PQ=\frac A{x-x_0}+\frac B{(x-x_0)^2}\ \Longrightarrow\ \int\frac PQ\,dx=A\log|x-x_0|-\frac B{x-x_0}+c.$$
*Esempio.* $\displaystyle\int\frac{x}{x^2+2x+1}\,dx$, $Q=(x+1)^2$. $x=A(x+1)+B$ ⇒ $A=1$, $B=-1$:
$$\int\frac{x}{(x+1)^2}\,dx=\log|x+1|+\frac1{x+1}+c.$$
> [!warning] Correzione agli appunti
> Negli appunti c'è $\log|x+1|-\frac1{x+1}$. Con $B=-1$: $-\frac{B}{x+1}=+\frac1{x+1}$. Verifica: $D\left[\log|x+1|+\frac1{x+1}\right]=\frac1{x+1}-\frac1{(x+1)^2}=\frac{x}{(x+1)^2}$ ✓.

**3° caso — $\Delta<0$**, $Q$ sempre di un segno. Scrivo il numeratore come multiplo di $Q'$ più una costante:
$$\frac PQ=\frac{A\,Q'(x)+B}{Q(x)}\ \Longrightarrow\ \int\frac PQ\,dx=A\underbrace{\int\frac{Q'}{Q}\,dx}_{\log|Q|}+\underbrace{\int\frac B{Q}\,dx}_{\operatorname{arctg}}.$$
Il secondo si fa **completando il quadrato** e riconducendosi a $\int\frac{du}{1+u^2}=\operatorname{arctg}u$.

*Esempio.* $\displaystyle\int\frac{1-2x}{x^2+2x+5}\,dx$. $\Delta=4-20<0$, $Q'=2x+2$.
- $1-2x=A(2x+2)+B$ ⇒ $2A=-2$, $2A+B=1$ ⇒ $A=-1$, $B=3$.
- $I_1=\int\frac{2x+2}{x^2+2x+5}\,dx=\log(x^2+2x+5)$ (niente modulo: $Q>0$).
- $I_2=\int\frac{3}{(x+1)^2+4}\,dx=\frac34\int\frac{dx}{\left(\frac{x+1}2\right)^2+1}$. Con $u=\frac{x+1}2$, $dx=2\,du$: $I_2=\frac32\operatorname{arctg}\frac{x+1}2$.
$$\int\frac{1-2x}{x^2+2x+5}\,dx=-\log(x^2+2x+5)+\frac32\operatorname{arctg}\frac{x+1}2+c.$$

> [!summary] Schema funzioni razionali
> | $\Delta$ di $Q$ | Scomposizione | Primitive |
> |---|---|---|
> | $>0$ | $\frac A{x-x_1}+\frac B{x-x_2}$ | due $\log$ |
> | $=0$ | $\frac A{x-x_0}+\frac B{(x-x_0)^2}$ | $\log$ + $\frac{-B}{x-x_0}$ |
> | $<0$ | $\frac{AQ'+B}{Q}$ | $\log Q$ + $\operatorname{arctg}$ |

## 4. Mini-quiz

1. Perché $\int f(x)\,dx=F(x)+c$ richiede che il dominio sia un intervallo?
2. $\int\frac{2x}{1+x^2}\,dx=$ ? *(Risposta: $\log(1+x^2)+c$, caso $\frac{g'}{g}$.)*
3. $\int\cos(3x)\,dx=$ ? *(Risposta: $\frac13\sin(3x)+c$.)*
4. $\int x\,e^{x^2}\,dx=$ ? *(Risposta: $\frac12e^{x^2}+c$.)*
5. $\int x\cos x\,dx=$ ? *(Risposta: per parti con $f=x$: $x\sin x+\cos x+c$.)*
6. $\int\frac{dx}{x^2-1}=$ ? *(Risposta: $\frac12\log\left|\frac{x-1}{x+1}\right|+c$.)*
