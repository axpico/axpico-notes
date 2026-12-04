---
tags:
  - analisi1
  - taylor
  - limiti
  - esercizi
  - politecnico
---
# Taylor — Esercizi

Fonte: appunti a mano [[Drawing 2026-11-30 08.01.28.excalidraw|lezione del 30/11]] (prima parte).
Teoria: [[Teorema di de L'Hôpital e formula di Taylor]] (sviluppi di Mac-Laurin, ricetta per i limiti).

## 1. Limite con arcsin e tangente

$$\lim_{x\to0}\frac{2\arcsin x-\operatorname{tg}x-x}{x^5}$$

Negli appunti c'è solo il testo. Lo svolgimento qui sotto è un completamento.

Il denominatore è $x^5$, quindi sviluppo tutto all'**ordine 5**:
$$\arcsin x=x+\frac{x^3}6+\frac{3x^5}{40}+o(x^5),\qquad \operatorname{tg}x=x+\frac{x^3}3+\frac{2x^5}{15}+o(x^5).$$

Numeratore:
$$2x+\frac{x^3}3+\frac{3x^5}{20}-x-\frac{x^3}3-\frac{2x^5}{15}-x+o(x^5)=\left(\frac{9}{60}-\frac{8}{60}\right)x^5+o(x^5)=\frac{x^5}{60}+o(x^5).$$

I termini di grado 1 e 3 si cancellano. Per questo serviva arrivare al grado 5.
$$\lim_{x\to0}\frac{\frac{x^5}{60}+o(x^5)}{x^5}=\boxed{\frac1{60}}$$

## 2. Sviluppo di $\log(1+\sin x)$ all'ordine 4

**Testo.** Determinare lo sviluppo di Taylor centrato in $x_0=0$, di ordine 4, di
$$f(x)=\log(1+\sin x).$$

**Idea: sostituzione.** $\sin 0=0$, quindi pongo $t=\sin x\to0$ e uso lo sviluppo noto di $\log(1+t)$:
$$\log(1+t)=t-\frac{t^2}2+\frac{t^3}3-\frac{t^4}4+o(t^4),\qquad t=\sin x=x-\frac{x^3}6+o(x^4).$$
Poiché $t\sim x$, vale $o(t^4)=o(x^4)$.

> [!warning] Correzione agli appunti
> In una riga è scritto $\sin x=x-\frac{x^2}6+\dots$. Il termine giusto è $-\frac{x^3}6$: lo sviluppo di $\sin x$ ha solo potenze dispari.

**Potenze di $t$** (tengo solo i termini fino a $x^4$):
- $t^2=\left(x-\frac{x^3}6+o(x^4)\right)^2=x^2-\frac{x^4}3+o(x^4)$ (il doppio prodotto è $2\cdot x\cdot\left(-\frac{x^3}6\right)$);
- $t^3=x^3+o(x^4)$ (il termine successivo è $-\frac{x^5}2$, che finisce nell'o-piccolo);
- $t^4=x^4+o(x^4)$.

> [!warning] Correzione agli appunti
> Negli appunti compare $t^2=x^2+\frac{x^5}3+o(x^5)$. Il termine corretto è $-\frac{x^4}3$. Il risultato finale degli appunti però è giusto.

**Sostituisco:**
$$\log(1+\sin x)=\left(x-\frac{x^3}6\right)-\frac12\left(x^2-\frac{x^4}3\right)+\frac{x^3}3-\frac{x^4}4+o(x^4)$$
$$=x-\frac{x^2}2+\left(-\frac16+\frac13\right)x^3+\left(\frac16-\frac14\right)x^4+o(x^4)$$
$$\boxed{\log(1+\sin x)=x-\frac{x^2}2+\frac{x^3}6-\frac{x^4}{12}+o(x^4)}$$

## 3. Limite che usa lo sviluppo del punto 2

$$\lim_{x\to0}\frac{\log(1+\sin x)-x+\frac{x^2}2-\frac{x^3}6}{x^4}$$

> [!warning] Correzione agli appunti
> Nel testo è scritto $-x-\frac{x^2}2-\frac{x^3}6$, ma nello svolgimento si usa $-x+\frac{x^2}2-\frac{x^3}6$. Il segno giusto è $+\frac{x^2}2$. Con il testo letterale il numeratore sarebbe $\sim-x^2$ e il limite verrebbe $-\infty$.

Uso lo sviluppo del punto 2: i primi tre termini si cancellano.
$$\frac{x-\frac{x^2}2+\frac{x^3}6-\frac{x^4}{12}+o(x^4)-x+\frac{x^2}2-\frac{x^3}6}{x^4}=\frac{-\frac{x^4}{12}+o(x^4)}{x^4}=-\frac1{12}+\underbrace{\frac{o(x^4)}{x^4}}_{\to0}\to\boxed{-\frac1{12}}$$
