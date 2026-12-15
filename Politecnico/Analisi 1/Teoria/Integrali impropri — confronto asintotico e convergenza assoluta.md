---
tags:
  - analisi1
  - integrali
  - integrali-impropri
  - politecnico
---
# Integrali impropri — confronto asintotico e convergenza assoluta

Fonte: appunti a mano [[Drawing 2026-12-14 08.15.56.excalidraw|lezione del 14/12]].
Prerequisiti: [[Calcolo di integrali definiti e integrali impropri]] (definizione di integrale improprio, $\int\frac1{x^\beta}$, teoremi del confronto), [[Criteri per le serie, serie alternate e convergenza assoluta]] (convergenza assoluta per le serie).

## 1. Ultimo esempio del confronto: $\int_1^{+\infty}e^{-x^2}dx$

Per ogni $x\in[1,+\infty)$: $x^2\ge x\iff -x^2\le -x\iff e^{-x^2}\le e^{-x}$.

Sia $f(x)=e^{-x^2}\ge0$ e $g(x)=e^{-x}\ge0$ su $[1,+\infty)$, con $f\le g$.

$$\int_1^{+\infty}e^{-x}dx=\lim_{\alpha\to+\infty}\big(-e^{-\alpha}+\tfrac1e\big)=\frac1e.$$

Quindi $g$ è integrabile in senso improprio in $[1,+\infty)$ e, per il teorema del confronto, anche $f$.

## 2. Teorema del confronto asintotico

**Teorema.** Siano $f,g:[a,+\infty)\to\mathbb R$ continue in $[a,+\infty)$ e $f,g\ge0$. Assumiamo che esista
$$\lim_{x\to+\infty}\frac{f(x)}{g(x)}=L\in[0,+\infty].$$
Allora:

| Caso | Ipotesi su $g$ | Conclusione su $f$ |
|---|---|---|
| (i) $L\in\mathbb R\setminus\{0\}$ | $\int_a^{+\infty}g<+\infty$ | $\int_a^{+\infty}f<+\infty$ |
| (i) $L\in\mathbb R\setminus\{0\}$ | $\int_a^{+\infty}g=+\infty$ | $\int_a^{+\infty}f=+\infty$ |
| (ii) $L=0$ | $\int_a^{+\infty}g<+\infty$ | $\int_a^{+\infty}f<+\infty$ |
| (iii) $L=+\infty$ | $\int_a^{+\infty}g=+\infty$ | $\int_a^{+\infty}f=+\infty$ |

Se $L\in(0,+\infty)$ i due integrali hanno lo **stesso carattere**. Se $L=0$ vale solo la convergenza (da $g$ a $f$), se $L=+\infty$ solo la divergenza.

**Gli altri casi.** Lo stesso enunciato vale per:
- $f,g:(-\infty,a]\to\mathbb R$, con $\displaystyle\lim_{x\to-\infty}\frac{f(x)}{g(x)}=L$;
- $f,g:(a,b]\to\mathbb R$, con $\displaystyle\lim_{x\to a^+}\frac{f(x)}{g(x)}=L$;
- $f,g:[a,b)\to\mathbb R$, con $\displaystyle\lim_{x\to b^-}\frac{f(x)}{g(x)}=L$.

### Perché basta la condizione vicino all'estremo (caso $(a,b]$, $L>0$)

Sia $g>0$ in $(a,b]$, $\int_a^bg$ convergente e $\displaystyle\lim_{x\to a^+}\frac f g=L>0$. Poiché $g>0$ e $L>0$, per il teorema della permanenza del segno esiste $\delta>0$ tale che $f>0$ in $(a,a+\delta)$. Allora
$$\int_a^bf=\underbrace{\int_a^{a+\delta}f}_{\text{posso usare il criterio del confronto asintotico, perché }f\ge0\text{ in }(a,a+\delta)}+\underbrace{\int_{a+\delta}^bf}_{\in\mathbb R,\ f\text{ integrabile (secondo Riemann)}}$$

### Esempio: $\displaystyle\int_0^1\frac1{\sin\sqrt x}dx$

$f(x)=\dfrac1{\sin\sqrt x}$ è illimitata in $(0,1]$, quindi l'integrale è improprio. $f$ è continua e $f>0$ in $(0,1]$.

Sia $g(x)=\dfrac1{\sqrt x}$. Allora
$$\lim_{x\to0^+}\frac{f(x)}{g(x)}=\lim_{x\to0^+}\frac{\sqrt x}{\sin\sqrt x}=1=:L\in(0,+\infty).$$
$\int_0^1\frac1{\sqrt x}dx<+\infty$ perché $g(x)=\frac1{x^\alpha}$ con $\alpha=\frac12<1$. Per il confronto asintotico $\displaystyle\int_0^1\frac1{\sin\sqrt x}dx<+\infty$.

### Esempio da finire: $\displaystyle\int_0^1\frac{1}{e^{3x}-\frac12\sin(6x)-1}dx$

Annotato a fine lezione, senza svolgimento. Da fare con Taylor: $e^{3x}-1=3x+\frac92x^2+o(x^2)$ e $\frac12\sin6x=3x+o(x^2)$, quindi il denominatore è $\sim\frac92x^2$ e $f\sim\frac{2}{9x^2}$ per $x\to0^+$. Confronto con $\frac1{x^2}$ ($\alpha=2\ge1$): l'integrale **diverge**. *(Svolgimento mio, da verificare a lezione.)*

## 3. Parte positiva e parte negativa

Per $a\in\mathbb R$: $a^+:=\max\{a,0\}$, $a^-:=\max\{-a,0\}$.

Per $f:A\subseteq\mathbb R\to\mathbb R$:
$$f^+(x):=\max\{f(x),0\}\ge0\ \text{in }A,\qquad f^-(x):=\max\{-f(x),0\}\ge0\ \text{in }A.$$
$$f(x)=f^+(x)-f^-(x),\qquad |f(x)|=f^+(x)+f^-(x).$$

Nel grafico: $f^+$ tiene i tratti sopra l'asse $x$, $f^-$ ribalta sopra l'asse i tratti sotto.

## 4. Convergenza assoluta

Sia $f:[a,+\infty)\to\mathbb R$ continua. Allora $|f|$ è continua in $[a,+\infty)$, quindi $\displaystyle\int_a^\alpha|f(x)|dx\in\mathbb R$ per ogni $\alpha\in(a,+\infty)$.

**Def.** L'integrale improprio $\displaystyle\int_a^{+\infty}f(x)dx$ **converge assolutamente** se esiste finito
$$\lim_{\alpha\to+\infty}\int_a^\alpha|f(x)|dx<+\infty.$$
**Diverge assolutamente** se $\displaystyle\lim_{\alpha\to+\infty}\int_a^\alpha|f(x)|dx=+\infty$.

**Teorema.** Sia $f:[a,+\infty)\to\mathbb R$ continua. Se $|f|$ è integrabile in senso improprio in $[a,+\infty)$ (cioè $\int_a^{+\infty}f$ converge assolutamente), allora anche $f$ è integrabile in senso improprio (cioè $\int_a^{+\infty}f<+\infty$). Inoltre
$$\Big|\int_a^{+\infty}f(x)dx\Big|\le\int_a^{+\infty}|f(x)|dx.$$

Vale lo stesso per $\int_{-\infty}^af$ e per $\int_a^bf$ con $f:(a,b]\to\mathbb R$ o $f:[a,b)\to\mathbb R$.

> È l'analogo per gli integrali della convergenza assoluta delle serie. Il viceversa è falso: $\int_0^{+\infty}\sin(x^2)dx$ e $\int_0^{+\infty}\cos(x^2)dx$ convergono (**integrali di Fresnel**) ma non ammettono il limite $\lim_{x\to+\infty}\sin(x^2)$, $\lim_{x\to+\infty}\cos(x^2)$.

### Osservazione: se $f\to L>0$, l'integrale diverge

Sia $f:[a,+\infty)\to\mathbb R$ continua con $f\ge0$ in $[a,+\infty)$. Se esiste finito $\displaystyle\lim_{x\to+\infty}f(x)=L>0$, allora $\displaystyle\int_a^{+\infty}f(x)dx$ **diverge**.

Quindi condizione *necessaria* per la convergenza (con $f\ge0$) è $f\not\to L>0$. **Non** serve che $f\to0$: gli integrali di Fresnel convergono senza che l'integrando abbia limite.

## 5. Criterio integrale per le serie

**Teorema.** Sia $f:[a,+\infty)\to\mathbb R$ una funzione **decrescente**, $f\ge0$ e continua. Allora
$$\int_1^{+\infty}f(x)dx<+\infty\iff\sum_{n=1}^{+\infty}f(n)<+\infty\qquad(\text{converge}),$$
$$\int_1^{+\infty}f(x)dx=+\infty\iff\sum_{n=1}^{+\infty}f(n)=+\infty.$$

**Osservazione.** $f(x)=\dfrac1{x^\beta}$, $x\in[1,+\infty)$, è continua, $f\ge0$ e decrescente in $[1,+\infty)$ (per $\beta>0$). Quindi $\displaystyle\sum_{n=1}^{+\infty}\frac1{n^\beta}$ converge se $\beta>1$ e diverge se $\beta\le1$, come $\displaystyle\int_1^{+\infty}\frac1{x^\beta}dx$.

## 6. Singolarità interna

Sia $f:[a,c)\cup(c,b]\to\mathbb R$ continua nel suo dominio $D$, con $\displaystyle\lim_{x\to c^-}f(x)=\pm\infty$ e/o $\displaystyle\lim_{x\to c^+}f(x)=\pm\infty$. Allora
$$\int_a^bf(x)dx=\int_a^cf(x)dx+\int_c^bf(x)dx$$
è la somma di **due integrali impropri**:
- $\int_a^cf$ ha senso se $f$ è continua in $[a,\alpha]$ per ogni $\alpha\in(a,c)$, quindi integrabile in $[a,\alpha]$; $f$ è integrabile in senso improprio in $[a,c)$ se esiste finito $\displaystyle\lim_{\alpha\to c^-}\int_a^\alpha f$;
- $\int_c^bf$ ha senso se $f$ è integrabile in $[\beta,b]$ per ogni $\beta\in(c,b)$; $f$ è integrabile in senso improprio in $(c,b]$ se esiste finito $\displaystyle\lim_{\beta\to c^+}\int_\beta^bf$.

$\int_a^bf$ converge **solo se convergono entrambi**, e vale la somma dei due limiti.

**Esempio.** $\displaystyle\int_{-1}^1\frac1xdx$, con $f(x)=\frac1x$, $f:[-1,0)\cup(0,1]\to\mathbb R$.
$$\int_{-1}^1\frac1xdx=\int_{-1}^0\frac1xdx+\int_0^1\frac1xdx=\lim_{\alpha\to0^-}\int_{-1}^\alpha\frac1xdx+\lim_{\beta\to0^+}\int_\beta^1\frac1xdx=-\infty+\infty.$$
**Non integrabile** in senso improprio in $[-1,1]$: i due pezzi divergono e non si "compensano".

## 7. Altre osservazioni

**Intervallo illimitato e funzione illimitata insieme.** $f:(a,+\infty)\to\mathbb R$ continua in $(a,+\infty)$ con $\displaystyle\lim_{x\to a^+}f(x)=\pm\infty$ (funzione illimitata), su un intervallo illimitato. Si spezza in un punto $\xi\in(a,+\infty)$:
$$\int_a^{+\infty}f=\int_a^\xi f+\int_\xi^{+\infty}f=\lim_{\alpha\to a^+}\int_\alpha^\xi f+\lim_{\beta\to+\infty}\int_\xi^\beta f.$$

**Singolarità eliminabile.** Sia $f:(a,b]\to\mathbb R$ continua in $(a,b]$ con $\displaystyle\lim_{x\to a^+}f(x)=L\in\mathbb R$. Allora $\int_a^bf(x)dx$ converge: si può definire
$$\hat f(x):=\begin{cases}f(x)&x\in(a,b]\\ L&x=a\end{cases}$$
che è continua in $[a,b]$, quindi integrabile secondo Riemann.

## 8. Mini-quiz

1. $\displaystyle\int_1^{+\infty}\frac{dx}{x^2+\sqrt x}$ converge? *(Sì: $\frac{1/(x^2+\sqrt x)}{1/x^2}\to1$, $L=1$, e $\int_1^{+\infty}\frac1{x^2}<+\infty$.)*
2. Con $L=0$ e $\int g=+\infty$, cosa si può dire su $\int f$? *(Niente: il caso (ii) copre solo $\int g<+\infty$.)*
3. Vale $\int_{-1}^1\frac1xdx=0$ "per simmetria"? *(No: non è integrabile in senso improprio, i due pezzi divergono.)*
4. $\int_0^{+\infty}\sin(x^2)dx$ converge assolutamente? *(No. Converge, ma non vale il teorema di confronto con $|f|$.)*
