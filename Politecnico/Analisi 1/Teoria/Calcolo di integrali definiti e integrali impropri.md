---
tags:
  - analisi1
  - integrali
  - integrali-impropri
  - politecnico
---
# Calcolo di integrali definiti e integrali impropri

Fonte: appunti a mano [[Drawing 2026-12-09 09.28.24.excalidraw|lezione del 09/12]].
Prerequisiti: [[Integrale definito e teorema fondamentale del calcolo integrale]] (media integrale, funzione integrale), [[Integrali indefiniti]] (sostituzione, per parti), [[Teoremi di Rolle e Lagrange, monotonia]] (funzioni a derivata nulla).
Dimostrazioni: [[6.5 Teorema e formula fondamentale del calcolo integrale (★)|6.5]] · [[6.6 Teorema del confronto per integrali impropri (★)|6.6]]
Continua in: [[Integrali impropri — confronto asintotico e convergenza assoluta]] (14/12).

## 0. L'idea in parole povere

1. Il **teorema fondamentale** dice che l'area si calcola con una primitiva: $\int_a^bf=G(b)-G(a)$.
2. Le tecniche dell'integrale indefinito (**sostituzione**, **per parti**) funzionano anche con gli estremi. Basta trasformare gli estremi insieme alla variabile.
3. Con due funzioni si calcola l'**area tra due grafici**.
4. Se la funzione "esplode" vicino a un estremo, o l'intervallo è illimitato, l'integrale si definisce con un **limite**. È l'**integrale improprio**: converge se il limite è finito.

## 1. Dimostrazione del teorema fondamentale

**Enunciato.** Sia $f$ continua su $[a,b]$ e $F(x)=\int_a^xf(t)\,dt$.
1. $F'(x)=f(x)$ per ogni $x\in[a,b]$.
2. Se $G$ è una primitiva di $f$, allora $\int_a^bf(t)\,dt=G(b)-G(a)$.

### Parte 1: $F'=f$

Siano $x\in(a,b)$ e $h\ne0$ tali che $x+h\in(a,b)$. Il rapporto incrementale di $F$ è
$$\frac{F(x+h)-F(x)}{h}=\frac1h\left\{\int_a^{x+h}f(t)\,dt-\int_a^xf(t)\,dt\right\}\quad(*)$$

**Caso $h>0$** ($x+h>x$). Per l'additività rispetto all'intervallo:
$$(*)=\frac1h\left\{\int_a^xf\,dt+\int_x^{x+h}f\,dt-\int_a^xf\,dt\right\}=\frac1h\int_x^{x+h}f(t)\,dt.$$
Per il **teorema della media integrale** esiste $\xi_h\in(x,x+h)$ tale che
$$\int_x^{x+h}f(t)\,dt=f(\xi_h)\,\big((x+h)-x\big)=h\,f(\xi_h)\quad\Longrightarrow\quad\frac1h\int_x^{x+h}f(t)\,dt=f(\xi_h).$$

**Caso $h<0$** ($x+h<x$). Ora
$$(*)=\frac1h\left\{\int_a^{x+h}f\,dt-\int_a^{x+h}f\,dt-\int_{x+h}^xf\,dt\right\}=-\frac1h\int_{x+h}^xf(t)\,dt.$$
Per la media integrale esiste $\xi_h\in(x+h,x)$ tale che
$$\int_{x+h}^xf(t)\,dt=f(\xi_h)\,\big(x-(x+h)\big)=-h\,f(\xi_h)\quad\Longrightarrow\quad(*)=f(\xi_h).$$

**Conclusione.** In entrambi i casi esiste $\xi_h$ compreso tra $\min\{x,x+h\}$ e $\max\{x,x+h\}$ tale che
$$\frac{F(x+h)-F(x)}h=f(\xi_h).$$
Cosa succede per $h\to0$?
- $\xi_h\to x$, perché $|\xi_h-x|<|h|$.
- $f(\xi_h)\to f(x)$, perché $f$ è continua.

Quindi
$$F'(x)=\lim_{h\to0}\frac{F(x+h)-F(x)}h=\lim_{h\to0}f(\xi_h)=f(x)\qquad\forall x\in(a,b).$$

**Estremi.** Per $x=a$ si considera solo $h>0$; per $x=b$ solo $h<0$. Lo stesso argomento dà la derivata destra in $a$ e la derivata sinistra in $b$.

### Parte 2: formula fondamentale

Sia $G$ una primitiva di $f$: $G'(x)=f(x)$ per ogni $x\in[a,b]$. Allora
$$\big[G(x)-F(x)\big]'=G'(x)-F'(x)=f(x)-f(x)=0\qquad\forall x\in[a,b].$$
Per il corollario di Lagrange (derivata nulla su un intervallo):
$$G(x)-F(x)=\text{costante}\qquad\forall x\in[a,b].$$
La costante si trova in $x=a$. Poiché $F(a)=\int_a^af=0$:
$$G(x)-F(x)=\big[G(x)-F(x)\big]_{x=a}=G(a)-F(a)=G(a).$$
Quindi $F(x)=G(x)-G(a)$. Con $x=b$:
$$\boxed{\int_a^bf(t)\,dt=G(b)-G(a)}\qquad\square$$

### Esempio: $f(t)=t$ su $[0,2]$

La funzione integrale è l'area del triangolo di base $x$ e altezza $x$:
$$F(x)=\int_0^xt\,dt=\frac{x\cdot x}2=\frac{x^2}2.$$
Quindi $F'(x)=x=f(x)$ per ogni $x\in[0,2]$: $F$ è una primitiva di $f$. Inoltre $F(2)=2=\int_0^2t\,dt$.

```desmos-graph
left=-0.5; right=2.5;
top=2.5; bottom=-0.5;
---
y=x\{0\le x\le2\}
0\le y\le x\{0\le x\le1.4\}
(1.4,1.4)|label:F(x) = x²/2
```
*(L'area colorata è $F(1{,}4)=0{,}98$.)*

## 2. Come si calcola $\int_a^bf(x)\,dx$

1. Trovare una primitiva $G$ di $f$.
2. Calcolare $G(b)-G(a)$.

Notazione:
$$\int_a^bf(x)\,dx=G(x)\Big|_a^b=\big[G(x)\big]_a^b=G(b)-G(a).$$

## 3. Integrazione per sostituzione

**Indefinito**, le due letture della stessa formula:
- $\displaystyle\int f\big(g(x)\big)\,g'(x)\,dx=\int f(u)\,du$, con $u=g(x)$.
- $\displaystyle\int f(x)\,dx=\int f\big(g(u)\big)\,g'(u)\,du$, con $x=g(u)\iff u=g^{-1}(x)$ ($g$ invertibile).

**Definito, prima lettura.** Con $u=g(x)$ gli estremi diventano $g(a)$ e $g(b)$:
$$\boxed{\int_a^bf\big(g(x)\big)\,g'(x)\,dx=\int_{g(a)}^{g(b)}f(u)\,du}$$

**Definito, seconda lettura.** Con $x=g(u)$ e $g$ invertibile, $x\in[a,b]$ corrisponde a $u$ tra $g^{-1}(a)$ e $g^{-1}(b)$.

- **$g$ crescente** ($g'>0$): $g^{-1}(a)<g^{-1}(b)$ e
$$\int_a^bf(x)\,dx=\int_{g^{-1}(a)}^{g^{-1}(b)}f\big(g(u)\big)\,g'(u)\,du.$$
- **$g$ decrescente** ($g'<0$): $g^{-1}(b)<g^{-1}(a)$. Riordinando gli estremi
$$\int_a^bf(x)\,dx=\int_{g^{-1}(a)}^{g^{-1}(b)}f\big(g(u)\big)\,g'(u)\,du=\int_{g^{-1}(b)}^{g^{-1}(a)}f\big(g(u)\big)\big(-g'(u)\big)\,du=\int_{g^{-1}(b)}^{g^{-1}(a)}f\big(g(u)\big)\,|g'(u)|\,du.$$

**Formula unica.** In entrambi i casi, integrando sull'intervallo con gli estremi in ordine crescente:
$$\int_a^bf(x)\,dx=\int_{\min}^{\max}f\big(g(u)\big)\,|g'(u)|\,du,\qquad x=g(u),$$
dove $\min$ e $\max$ sono il minimo e il massimo tra $g^{-1}(a)$ e $g^{-1}(b)$.

### Esempio: $\displaystyle\int_0^1\frac{dx}{1+\sqrt{1+x}}$

Sostituzione: $1+x=u^2$, cioè $u=\sqrt{1+x}$, $x=u^2-1$, $dx=2u\,du$.

**1° modo: primitiva, poi estremi.** Dall'integrale indefinito:
$$\int\frac{dx}{1+\sqrt{1+x}}=\int\frac{2u}{1+u}\,du=\int2\left(1-\frac1{1+u}\right)du=2\sqrt{1+x}-2\log\big(\sqrt{1+x}+1\big)+c.$$
Quindi
$$\int_0^1\frac{dx}{1+\sqrt{1+x}}=\Big[2\sqrt{1+x}-2\log\big(\sqrt{1+x}+1\big)\Big]_0^1=2\sqrt2-2\log\big(1+\sqrt2\big)-2+2\log2.$$

**2° modo: cambio anche gli estremi.**
- $x=0\implies u=1$ $\big(=g^{-1}(0)\big)$
- $x=1\implies u=\sqrt2$ $\big(=g^{-1}(1)\big)$

$$\int_0^1\frac{dx}{1+\sqrt{1+x}}=\int_1^{\sqrt2}2\left(1-\frac1{1+u}\right)du=2\Big[u-\log(1+u)\Big]_1^{\sqrt2}=2\sqrt2-2\log\big(1+\sqrt2\big)-2+2\log2.$$

Valore numerico: circa $0{,}451$. Con il 2° modo non serve tornare alla variabile $x$.

> [!warning] Errori nel manoscritto, già corretti qui
> - $dx=2u\,du$, non $dx=2\,du$.
> - Nel 2° modo manca il fattore $2$ davanti a $\left(1-\frac1{1+u}\right)$ e davanti a $\log(1+\sqrt2)$.

## 4. Integrazione per parti

**Indefinito:**
$$\int f(x)\,g'(x)\,dx=f(x)\,g(x)-\int f'(x)\,g(x)\,dx.$$

**Definito:**
$$\boxed{\int_a^bf(x)\,g'(x)\,dx=\Big[f(x)\,g(x)\Big]_a^b-\int_a^bf'(x)\,g(x)\,dx}$$
con $\big[f(x)g(x)\big]_a^b=f(b)g(b)-f(a)g(a)$.

**Esempio.** $\displaystyle\int_0^1x\,e^x\,dx=\Big[x\,e^x\Big]_0^1-\int_0^1e^x\,dx=e-(e-1)=1.$

## 5. Area delle regioni piane

Siano $f,g:[a,b]\to\mathbb R$ integrabili con $f\ge g$ su $[a,b]$. La regione compresa tra i due grafici è
$$H:=\{(x,y)\in\mathbb R^2:\ a\le x\le b,\ g(x)\le y\le f(x)\}.$$
La sua area è
$$\boxed{\operatorname{area}H=\int_a^bf(x)\,dx-\int_a^bg(x)\,dx=\int_a^b\big[f(x)-g(x)\big]\,dx}$$

La formula vale anche se i grafici scendono sotto l'asse $x$: conta solo la differenza $f-g\ge0$.

```desmos-graph
left=-0.5; right=2.5;
top=3; bottom=-0.5;
---
y=1+\frac{x}{2}
y=\frac{x^2}{2}
\frac{x^2}{2}\le y\le1+\frac{x}{2}\{0\le x\le2\}
```
*(Esempio: $f(x)=1+\frac x2$, $g(x)=\frac{x^2}2$ su $[0,2]$. Area $=\int_0^2\left(1+\frac x2-\frac{x^2}2\right)dx=2+1-\frac43=\frac53$.)*

## 6. Integrali impropri

### 6.1 Funzione illimitata in un estremo

Sia $f:(a,b]\to\mathbb R$ continua in $(a,b]$ e non limitata in $(a,b]$, ad esempio $\displaystyle\lim_{x\to a^+}f(x)=\pm\infty$.

Per ogni $\alpha\in(a,b)$, $f$ è continua, quindi integrabile, in $[\alpha,b]$:
$$\int_\alpha^bf(x)\,dx\in\mathbb R\qquad\forall\alpha\in(a,b).$$

```desmos-graph
left=-0.3; right=3;
top=5; bottom=-0.5;
---
y=\frac{1}{\sqrt{x-0.3}}\{0.3<x\le2.5\}
0\le y\le\frac{1}{\sqrt{x-0.3}}\{1\le x\le2.5\}
(0.3,0)|label:a
(1,0)|label:α
(2.5,0)|label:b
```

**Def.** $f$ è **integrabile in senso improprio** (o generalizzato) in $(a,b]$ se esiste finito
$$\lim_{\alpha\to a^+}\int_\alpha^bf(x)\,dx.$$
In tal caso si pone
$$\int_a^bf(x)\,dx:=\lim_{\alpha\to a^+}\int_\alpha^bf(x)\,dx\qquad\text{(integrale improprio)}$$
e si dice che l'integrale **converge**.

Se il limite non esiste, o è infinito, $f$ **non** è integrabile in senso improprio in $(a,b]$. Si dice che $\int_a^bf(x)\,dx$ **non converge**, oppure che **diverge** se il limite vale $\pm\infty$.

**Analogamente** per $f:[a,b)\to\mathbb R$ continua in $[a,b)$ e illimitata, ad esempio $\displaystyle\lim_{x\to b^-}f(x)=\pm\infty$:
$$\int_a^bf(x)\,dx:=\lim_{\alpha\to b^-}\int_a^\alpha f(x)\,dx.$$

### 6.2 Intervallo illimitato

Sia $f:[a,+\infty)\to\mathbb R$ continua in $[a,+\infty)$. Per ogni $\alpha>a$, $f$ è integrabile in $[a,\alpha]$:
$$\int_a^\alpha f(x)\,dx\in\mathbb R.$$

```desmos-graph
left=-0.5; right=6;
top=2; bottom=-0.3;
---
y=\frac{1}{x^2}\{x\ge0.8\}
0\le y\le\frac{1}{x^2}\{0.8\le x\le4\}
(0.8,0)|label:a
(4,0)|label:α
```

**Def.** $f$ è **integrabile in senso improprio** in $[a,+\infty)$ se esiste finito
$$\lim_{\alpha\to+\infty}\int_a^\alpha f(x)\,dx.$$
Si pone
$$\int_a^{+\infty}f(x)\,dx:=\lim_{\alpha\to+\infty}\int_a^\alpha f(x)\,dx\qquad\text{(integrale improprio)}.$$

Se il limite non esiste, o è infinito, $f$ non è integrabile in senso improprio in $[a,+\infty)$: l'integrale non converge, oppure diverge se il limite vale $\pm\infty$.

**Analogamente** per $f:(-\infty,a]\to\mathbb R$ continua in $(-\infty,a]$:
$$\int_{-\infty}^af(x)\,dx:=\lim_{\alpha\to-\infty}\int_\alpha^af(x)\,dx.$$

### 6.3 Esempio notevole: $\displaystyle\int_0^1\frac1{x^\beta}\,dx$, $\beta\in\mathbb R^+$

$f(x)=\frac1{x^\beta}$ su $(0,1]$. Per ogni $\alpha\in(0,1)$, $f$ è continua, quindi integrabile, in $[\alpha,1]$.

**Caso $\beta\ne1$:**
$$\int_\alpha^1\frac{dx}{x^\beta}=\int_\alpha^1x^{-\beta}\,dx=\frac{x^{1-\beta}}{1-\beta}\Bigg|_\alpha^1=\frac1{1-\beta}\big\{1-\alpha^{1-\beta}\big\}.$$
$$\int_0^1\frac{dx}{x^\beta}=\lim_{\alpha\to0^+}\frac1{1-\beta}\big\{1-\alpha^{1-\beta}\big\}=\begin{cases}+\infty&1-\beta<0\ (\beta>1)\\[4pt]\dfrac1{1-\beta}&1-\beta>0\ (\beta<1)\end{cases}$$

**Caso $\beta=1$:**
$$\int_\alpha^1\frac{dx}x=\log x\,\Big|_\alpha^1=-\log\alpha,\qquad\int_0^1\frac{dx}x=\lim_{\alpha\to0^+}(-\log\alpha)=+\infty.$$

**Riassunto:**
$$\boxed{\int_0^1\frac{dx}{x^\beta}\ \begin{cases}\text{converge}&\beta<1\\\text{diverge}&\beta\ge1\end{cases}}$$

### 6.4 Esempio notevole: $\displaystyle\int_1^{+\infty}\frac1{x^\beta}\,dx$, $\beta\in\mathbb R$

$f(x)=\frac1{x^\beta}$ su $[1,+\infty)$. Per ogni $\alpha>1$, $f$ è continua, quindi integrabile, in $[1,\alpha]$.

**Caso $\beta\ne1$:**
$$\int_1^\alpha\frac{dx}{x^\beta}=\frac{x^{1-\beta}}{1-\beta}\Bigg|_1^\alpha=\frac1{1-\beta}\big\{\alpha^{1-\beta}-1\big\}.$$
$$\int_1^{+\infty}\frac{dx}{x^\beta}=\lim_{\alpha\to+\infty}\frac1{1-\beta}\big\{\alpha^{1-\beta}-1\big\}=\begin{cases}-\dfrac1{1-\beta}=\dfrac1{\beta-1}&1-\beta<0\ (\beta>1)\\[4pt]+\infty&1-\beta>0\ (\beta<1)\end{cases}$$

**Caso $\beta=1$:**
$$\int_1^\alpha\frac{dx}x=\log x\,\Big|_1^\alpha=\log\alpha\xrightarrow{\alpha\to+\infty}+\infty.$$

**Riassunto:**
$$\boxed{\int_1^{+\infty}\frac{dx}{x^\beta}\ \begin{cases}\text{converge}&\beta>1\\\text{diverge}&\beta\le1\end{cases}}$$

> [!tip] Come ricordarlo
> $\frac1x$ diverge sia vicino a $0$ sia all'infinito: è il "confine".
> - Vicino a $0$ serve una funzione che esplode **meno** di $\frac1x$: $\beta<1$.
> - All'infinito serve una funzione che va a zero **più in fretta** di $\frac1x$: $\beta>1$.
>
> Stesso confine della serie armonica generalizzata $\sum\frac1{n^\beta}$ (vedi [[Serie numeriche]]).

```desmos-graph
left=0; right=4;
top=4; bottom=0;
---
y=\frac{1}{\sqrt{x}}\{x>0\}
y=\frac{1}{x}\{x>0\}
y=\frac{1}{x^2}\{x>0\}
(0.25,2)|label:1/√x
(0.5,2)|label:1/x
(0.7,2.04)|label:1/x²
```
*(Vicino a $0$: $\frac1{\sqrt x}$ ha area finita, $\frac1x$ e $\frac1{x^2}$ no. Per $x\to+\infty$: solo $\frac1{x^2}$ ha area finita.)*

## 7. Criteri di convergenza

### 7.1 Teorema del confronto (convergenza)

**Teorema.** Sia $f:[a,+\infty)\to\mathbb R$ continua in $[a,+\infty)$ e $f\ge0$ in $[a,+\infty)$. Supponiamo che esista $g$ integrabile in senso improprio in $[a,+\infty)$ tale che
$$f(x)\le g(x)\qquad\forall x\in[a,+\infty).$$
Allora anche $f$ è integrabile in senso improprio in $[a,+\infty)$ e
$$\int_a^{+\infty}f(x)\,dx\le\int_a^{+\infty}g(x)\,dx.$$

**Dimostrazione.** Da $f(x)\le g(x)$ per ogni $x\in[a,+\infty)$ segue, per la monotonia dell'integrale:
$$\forall t>a\qquad\underbrace{\int_a^tf(x)\,dx}_{=:F(t)}\le\underbrace{\int_a^tg(x)\,dx}_{=:G(t)}.$$
- $f\ge0$, quindi $F(t)$ è crescente.
- $g\ge f\ge0$, quindi $G(t)$ è crescente.

Per il **teorema di regolarità delle funzioni monotone**, $F$ e $G$ ammettono limite per $t\to+\infty$. Inoltre
$$\lim_{t\to+\infty}G(t)=\lim_{t\to+\infty}\int_a^tg(x)\,dx=\int_a^{+\infty}g(x)\,dx$$
esiste finito, perché $g$ è integrabile in senso improprio. Allora
$$\lim_{t\to+\infty}F(t)\le\lim_{t\to+\infty}G(t)\in\mathbb R.$$
$F$ è crescente, quindi il suo limite non è $-\infty$; è maggiorato da un numero reale, quindi non è $+\infty$. Perciò $\displaystyle\lim_{t\to+\infty}F(t)\in\mathbb R$: $f$ è integrabile in senso improprio in $[a,+\infty)$ e
$$\int_a^{+\infty}f(x)\,dx\le\int_a^{+\infty}g(x)\,dx.\qquad\square$$

### 7.2 Teorema del confronto (divergenza)

**Teorema.** Sia $f:[a,+\infty)\to\mathbb R$ continua in $[a,+\infty)$. Supponiamo che esista $g$ **non** integrabile in senso improprio tale che
$$f(x)\ge g(x)\ge0\quad\forall x\in[a,+\infty)\qquad\text{e}\qquad\int_a^{+\infty}g(x)\,dx=+\infty.$$
Allora
$$\int_a^{+\infty}f(x)\,dx=+\infty.$$

**Dimostrazione.** $f\ge0$, quindi $F(t)=\int_a^tf$ è crescente e ammette limite, finito o $+\infty$. Se il limite fosse finito, $f$ sarebbe integrabile in senso improprio. Per il teorema 7.1 (con i ruoli scambiati: $0\le g\le f$) anche $g$ lo sarebbe: assurdo. Quindi $\lim_{t\to+\infty}F(t)=+\infty$. $\square$

> [!important] L'ipotesi di segno è essenziale
> Entrambi i teoremi chiedono funzioni $\ge0$: è ciò che rende $F$ e $G$ monotone e garantisce l'esistenza del limite. Per funzioni di segno variabile si studia prima $|f|$.

### 7.3 Stessi teoremi per gli altri integrali impropri

Gli stessi due teoremi, con le stesse dimostrazioni, valgono per:
- $\displaystyle\int_{-\infty}^af(x)\,dx$, con $f:(-\infty,a]\to\mathbb R$ continua;
- $\displaystyle\int_a^bf(x)\,dx$, con $f:(a,b]\to\mathbb R$ continua in $(a,b]$ e $\displaystyle\lim_{x\to a^+}f(x)=\pm\infty$;
- $\displaystyle\int_a^bf(x)\,dx$, con $f:[a,b)\to\mathbb R$ continua in $[a,b)$ e $\displaystyle\lim_{x\to b^-}f(x)=\pm\infty$.

Ad esempio, nel caso $(a,b]$, l'enunciato diventa:

> Sia $f$ continua in $(a,b]$ con $0\le f(x)\le g(x)$ per ogni $x\in(a,b]$.
> - Se $\int_a^bg$ converge, allora converge anche $\int_a^bf$, e $\int_a^bf\le\int_a^bg$.
> - Se $\int_a^bf$ diverge, allora diverge anche $\int_a^bg$.

Nella dimostrazione si sostituisce $t\to+\infty$ con $\alpha\to a^+$. La funzione $\alpha\mapsto\int_\alpha^bf$ è **decrescente** in $\alpha$, quindi crescente quando $\alpha\to a^+$: il limite esiste sempre.

### 7.4 Esempi d'uso

In pratica si confronta con gli esempi notevoli $\frac1{x^\beta}$.

1. $\displaystyle\int_1^{+\infty}\frac{\sin^2x}{x^2}\,dx$ **converge**: $0\le\frac{\sin^2x}{x^2}\le\frac1{x^2}$, e $\int_1^{+\infty}\frac{dx}{x^2}$ converge ($\beta=2>1$).
2. $\displaystyle\int_1^{+\infty}\frac{2+\cos x}{x}\,dx$ **diverge**: $\frac{2+\cos x}x\ge\frac1x\ge0$, e $\int_1^{+\infty}\frac{dx}x=+\infty$ ($\beta=1$).
3. $\displaystyle\int_0^1\frac{e^{-x}}{\sqrt x}\,dx$ **converge**: $0\le\frac{e^{-x}}{\sqrt x}\le\frac1{\sqrt x}$ su $(0,1]$, e $\int_0^1\frac{dx}{\sqrt x}$ converge ($\beta=\frac12<1$).
4. $\displaystyle\int_1^{+\infty}e^{-x^2}\,dx$ **converge**: per $x\ge1$ si ha $x^2\ge x$, quindi $0\le e^{-x^2}\le e^{-x}$, e $\int_1^{+\infty}e^{-x}\,dx=\lim_{\alpha\to+\infty}\big(e^{-1}-e^{-\alpha}\big)=\frac1e$.

## 8. Mini-quiz

1. Nel rapporto incrementale di $F$, perché serve la continuità di $f$? *(Risposta: per passare da $f(\xi_h)$ a $f(x)$ quando $\xi_h\to x$.)*
2. Calcola $\displaystyle\int_0^{\pi/2}\sin x\cos x\,dx$ con $u=\sin x$. *(Risposta: $\int_0^1u\,du=\frac12$.)*
3. Area tra $y=x$ e $y=x^2$ su $[0,1]$? *(Risposta: $\int_0^1(x-x^2)\,dx=\frac12-\frac13=\frac16$.)*
4. $\displaystyle\int_0^1\frac{dx}{x^{3/2}}$ e $\displaystyle\int_1^{+\infty}\frac{dx}{x^{3/2}}$: quale converge? *(Risposta: solo il secondo, che vale $\frac1{\frac32-1}=2$.)*
5. $\displaystyle\int_1^{+\infty}\frac{dx}{x+\sqrt x}$ converge? *(Risposta: no. $x+\sqrt x\le2x$ per $x\ge1$, quindi $\frac1{x+\sqrt x}\ge\frac1{2x}\ge0$, e $\int_1^{+\infty}\frac{dx}{2x}=+\infty$.)*
