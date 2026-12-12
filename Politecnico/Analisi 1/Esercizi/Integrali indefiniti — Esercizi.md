---
tags:
  - analisi1
  - integrali
  - esercizi
  - politecnico
---
# Integrali indefiniti — Esercizi

Fonte: appunti a mano [[Drawing 2026-12-11 15.21.17.excalidraw|Esercizi a mano 11/12]].
Teoria: [[Integrali indefiniti]] · [[Integrale definito e teorema fondamentale del calcolo integrale]] · [[Calcolo di integrali definiti e integrali impropri]].

Gli esercizi 1-11 sono integrali indefiniti; 12-14 sono integrali definiti (negli appunti, a seguire).

## 1. Integrale immediato $\frac{g'}{g}$

$$\int\frac{1+\cos x}{x+\sin x}\,dx$$

Con $g(x)=x+\sin x$ si ha $g'(x)=1+\cos x$, quindi
$$\int\frac{g'(x)}{g(x)}\,dx=\log|g(x)|+c=\boxed{\log|x+\sin x|+c}$$

## 2. Integrale immediato con potenza

$$\int\frac{x}{\sqrt{x^2-1}}\,dx=\int\frac{\frac12 g'(x)}{\sqrt{g(x)}}\,dx=\frac12\int g(x)^{-1/2}g'(x)\,dx,\qquad g(x)=x^2-1$$
$$=\frac12\cdot\frac{g(x)^{-\frac12+1}}{-\frac12+1}+c=\boxed{\sqrt{x^2-1}+c}$$

## 3. Per parti

$$\int\frac{\log x}{x^3}\,dx$$

Pongo $f'(x)=\frac1{x^3}=x^{-3}$, $f(x)=-\frac1{2x^2}$, $g(x)=\log x$, $g'(x)=\frac1x$.

> [!warning] ⚠ Correzione:
> Negli appunti è scritto $f(x)=\frac1{2x^2}$ (manca il segno meno). Lo svolgimento poi usa correttamente $-\frac1{2x^2}$.

$$\int\frac{\log x}{x^3}dx=-\frac{\log x}{2x^2}-\int\left(-\frac1{2x^2}\right)\frac1x\,dx=-\frac{\log x}{2x^2}+\frac12\int\frac1{x^3}\,dx$$

> [!warning] ⚠ Correzione:
> Negli appunti l'integrale residuo è scritto $\frac12\int\frac1{2x^2}dx$. L'integrando giusto è $\frac1{x^3}$ (cioè $\frac{1}{2x^2}\cdot\frac1x$, con il fattore $\frac12$ fuori).

$$\frac12\int x^{-3}dx=\frac12\cdot\left(-\frac1{2x^2}\right)=-\frac1{4x^2}$$
$$\boxed{\int\frac{\log x}{x^3}dx=-\frac{\log x}{2x^2}-\frac1{4x^2}+c}$$

## 4. Per parti due volte (integrale ciclico)

$$I=\int e^x\sin x\,dx$$

Con $f'=e^x$, $f=e^x$, $g=\sin x$, $g'=\cos x$:
$$I=e^x\sin x-\int e^x\cos x\,dx=e^x\sin x-\left[e^x\cos x+\int e^x\sin x\,dx\right]=e^x(\sin x-\cos x)-I$$
Da cui $2I=e^x(\sin x-\cos x)$:
$$\boxed{\int e^x\sin x\,dx=\frac{e^x}2(\sin x-\cos x)+c}$$

## 5. Per parti con $\operatorname{arctg}$

$$\int\operatorname{arctg}x\,dx$$

Scrivo $\operatorname{arctg}x=1\cdot\operatorname{arctg}x$: $f'=1$, $f=x$, $g=\operatorname{arctg}x$, $g'=\frac1{1+x^2}$.

> [!warning] ⚠ Correzione:
> Negli appunti è scritto $g'(x)=\frac{x}{1+x^2}$. La derivata giusta è $\frac1{1+x^2}$ (il fattore $x$ compare dopo, da $f\cdot g'$).

$$\int\operatorname{arctg}x\,dx=x\operatorname{arctg}x-\int\frac{x}{1+x^2}dx=x\operatorname{arctg}x-\frac12\int\frac{2x}{1+x^2}dx$$
$$\boxed{=x\operatorname{arctg}x-\frac12\log(1+x^2)+c}$$

## 6. Sostituzione $t=\log x$

$$\int\frac{dx}{x\sqrt{1-\log^2x}}$$

Pongo $t=\log x$, $\frac1x\,dx=dt$:
$$\int\frac{dt}{\sqrt{1-t^2}}=\arcsin t+c=\boxed{\arcsin(\log x)+c}$$
(definito per $|\log x|<1$, cioè $\frac1e<x<e$).

## 7. Sostituzione iperbolica

$$\int\sqrt{x^2-1}\,dx\qquad\text{su }I=[1,+\infty)$$

Uso $\cosh^2t-\sinh^2t=1$, cioè $\cosh^2t-1=\sinh^2t$, con
$$\cosh t=\frac{e^t+e^{-t}}2,\qquad\sinh t=\frac{e^t-e^{-t}}2.$$
Pongo $x=\cosh t$ con $t\ge0$, $dx=\sinh t\,dt$. Per $t\ge0$ è $\sinh t\ge0$, quindi $\sqrt{\sinh^2t}=\sinh t$:
$$\int\sqrt{\sinh^2t}\,\sinh t\,dt=\int\sinh^2t\,dt=\int\frac{e^{2t}-2+e^{-2t}}4dt=\frac14\left[\frac{e^{2t}}2-2t-\frac{e^{-2t}}2\right]+c$$
$$=\frac{e^{2t}-e^{-2t}}8-\frac t2+c=\frac12\cdot\frac{e^t+e^{-t}}2\cdot\frac{e^t-e^{-t}}2-\frac t2+c=\frac12\cosh t\sinh t-\frac t2+c$$
Ritorno a $x$: $\cosh t=x$, $\sinh t=\sqrt{x^2-1}$, quindi $\frac12x\sqrt{x^2-1}-\frac t2+c$.

**Inversione di $x=\cosh t$** ($t\ge0$): da $2x=e^t+e^{-t}$ si ottiene $e^{2t}-2xe^t+1=0$, e con $u=e^t$: $u^2-2xu+1=0$, da cui
$$u=x\pm\sqrt{x^2-1}.$$
Poiché $t\ge0$ serve $u=e^t\ge1$: vale $x+\sqrt{x^2-1}\ge1$, mentre $x-\sqrt{x^2-1}\le1$ darebbe $t\le0$. Quindi
$$t=\log\!\left(x+\sqrt{x^2-1}\right)=\operatorname{arcosh}x.$$

> [!warning] ⚠ Correzione:
> Negli appunti compaiono "$\frac1{2}\arccos x$" (riga intermedia) e la condizione "$t\ge1$": sono refusi. Va usato $\operatorname{arcosh}x$ (non $\arccos$) e la condizione è $t\ge0$ (cioè $u=e^t\ge1$). Il risultato finale scritto è corretto.

$$\boxed{\int\sqrt{x^2-1}\,dx=\frac12x\sqrt{x^2-1}-\frac12\log\!\left(x+\sqrt{x^2-1}\right)+c}$$

## 8. Funzione razionale, denominatore con due radici reali

$$\int\frac{5x-19}{x^2-4x+3}\,dx$$

$N(x)=5x-19$, $D(x)=x^2-4x+3=(x-1)(x-3)$. $N$ non è multiplo di $D'$, quindi cerco $A,B$ con
$$\frac{5x-19}{(x-1)(x-3)}=\frac A{x-1}+\frac B{x-3}=\frac{(A+B)x+(-3A-B)}{(x-1)(x-3)}.$$
$$\begin{cases}A+B=5\\-3A-B=-19\end{cases}\Rightarrow A=7,\ B=-2.$$
$$\int\left(\frac7{x-1}-\frac2{x-3}\right)dx=\boxed{7\log|x-1|-2\log|x-3|+c}$$

> [!warning] ⚠ Correzione:
> Negli appunti i logaritmi sono senza valore assoluto ($7\log(x-1)-2\log(x-3)$). Sul dominio $x\ne1,3$ vanno messi i moduli.

## 9. Denominatore irriducibile (arcotangente)

$$\int\frac{dx}{x^2+x+2}$$

$\Delta<0$, quindi $D$ è irriducibile: completo il quadrato per ricondurmi a $\frac1{t^2+1}$.
$$x^2+x+2=\left(x+\tfrac12\right)^2+\tfrac74=\frac74\left[\frac47\left(x+\tfrac12\right)^2+1\right]=\frac74\left[\left(\frac{2x+1}{\sqrt7}\right)^2+1\right]$$
Pongo $t=\frac{2x+1}{\sqrt7}$, $dt=\frac2{\sqrt7}dx$, cioè $dx=\frac{\sqrt7}2dt$:
$$\int\frac{dx}{x^2+x+2}=\frac47\cdot\frac{\sqrt7}2\int\frac{dt}{t^2+1}=\frac2{\sqrt7}\operatorname{arctg}t=\boxed{\frac2{\sqrt7}\operatorname{arctg}\!\left(\frac{2x+1}{\sqrt7}\right)+c}$$

## 10. Sostituzione per radici + frazioni parziali

$$\int\frac{1+\sqrt x}{x\left(1+\sqrt[3]x\right)}\,dx$$

Il minimo comune multiplo degli indici è 6: pongo $t=x^{1/6}$, $x=t^6$, $\sqrt x=t^3$, $\sqrt[3]x=t^2$, $dx=6t^5dt$.
$$\int\frac{1+t^3}{t^6(1+t^2)}\,6t^5\,dt=6\int\frac{1+t^3}{t(1+t^2)}dt=6\int\frac{1+t^3}{t+t^3}dt$$
Poiché $1+t^3=(t^3+t)+(1-t)$:
$$=6\int\left(1+\frac{1-t}{t(t^2+1)}\right)dt=6\left[t+\int\frac{1-t}{t(t^2+1)}dt\right]$$
Frazioni parziali:
$$\frac{1-t}{t(t^2+1)}=\frac At+\frac{Bt+C}{t^2+1}=\frac{(A+B)t^2+Ct+A}{t(t^2+1)}\Rightarrow\begin{cases}A+B=0\\C=-1\\A=1\end{cases}\Rightarrow A=1,\ B=-1,\ C=-1.$$
$$\int\left(\frac1t-\frac{t+1}{t^2+1}\right)dt=\log|t|-\int\frac{t+1}{t^2+1}dt=\log|t|-\frac12\int\frac{2t}{t^2+1}dt-\int\frac1{t^2+1}dt$$
$$=\log|t|-\frac12\log(t^2+1)-\operatorname{arctg}t+c$$

> [!warning] ⚠ Correzione:
> Negli appunti, passando da $-\int\frac{t+1}{t^2+1}dt$ a $-\frac12\int\frac{2t}{t^2+1}+\int\frac1{t^2+1}$, il segno dell'arcotangente è sbagliato (viene $-\operatorname{arctg}t$) e nella riga successiva manca il logaritmo ($-\frac12(t^2+1)$ invece di $-\frac12\log(t^2+1)$). Il primo risultato in $x$ scritto è invece corretto.

Torno a $x$ ($t=\sqrt[6]x$, $t^2=\sqrt[3]x$):
$$\int\frac{1+\sqrt x}{x(1+\sqrt[3]x)}dx=6\sqrt[6]x+6\left(\log\sqrt[6]x-\frac12\log\!\left(\sqrt[3]x+1\right)-\operatorname{arctg}\sqrt[6]x\right)+c$$

> [!warning] ⚠ Correzione:
> Nella riga di semplificazione degli appunti c'è $6\log x$: invece $6\log\sqrt[6]x=\log x$. L'ultimo termine è $-6\operatorname{arctg}\sqrt[6]x$ (il segno è poco leggibile negli appunti).

$$\boxed{=6\sqrt[6]x+\log|x|-3\log\!\left(\sqrt[3]x+1\right)-6\operatorname{arctg}\sqrt[6]x+c}$$

## 11. Solo testo

$$\int\frac{dx}{\sin x+6\cos x}$$

Negli appunti c'è solo il testo (il denominatore è poco leggibile: letto come $\sin x+6\cos x$). Non svolto.

## 12. Integrale definito con sostituzione

$$\int_e^{e^2}\frac{\log(\log x)}{x}\,dx$$

L'integranda $f$ è continua su $[e,e^2]$ (qui $\log x\ge1>0$), quindi integrabile. Pongo $t=\log x$, $\frac{dx}x=dt$; gli estremi diventano $t=1$ e $t=2$:
$$\int_1^2\log t\,dt=\Big[t\log t-t\Big]_1^2=2\log2-2+1=\boxed{2\log2-1}$$

## 13. Solo testo

$$\int_{3/2}^{\sqrt3}\frac{\sqrt{3-x^2}}{x^2}\,dx$$

Negli appunti c'è solo il testo. Non svolto.

## 14. Area e parametro $a$ (impostazione)

**Testo.** Determinare per quali valori di $a>0$ l'area $A$ della regione piana delimitata dalla curva $y=\frac{x}{x^2+3}$, dall'asse $x$ e dalle rette $x=a$ e $x=-a$ è $A=\log(2a)$.

Negli appunti c'è solo l'impostazione:
$$\int_{-a}^{a}\left|\frac x{x^2+3}\right|dx=\log(2a),$$
e si osserva che $f(x)=\frac{x}{x^2+\dots}$ è dispari.

> [!warning] ⚠ Correzione:
> Negli appunti il denominatore compare come $x^2+3$ nel testo e come $x^2+1$ nell'osservazione sulla parità. Il testo dell'esercizio ha $x^2+3$ (la parità vale comunque).

Il resto è un completamento (non presente negli appunti): $|f|$ è pari, quindi
$$A=2\int_0^a\frac{x}{x^2+3}dx=\Big[\log(x^2+3)\Big]_0^a=\log\frac{a^2+3}3.$$
L'uguaglianza $\log\frac{a^2+3}3=\log(2a)$ equivale a $a^2-6a+3=0$, cioè $a=3\pm\sqrt6$, entrambe positive.
