---
tags:
  - analisi1
  - taylor
  - limiti
  - serie
  - esercizi
  - politecnico
---
# Esercitazione 04/12 — Taylor, limiti e serie

Fonte: appunti a mano [[Drawing 2026-12-04 15.17.21.excalidraw|esercitazione del 04/12]].
Teoria: [[Teorema di de L'Hôpital e formula di Taylor]] (sviluppi di Mac-Laurin, ricetta per i limiti). Altri esercizi: [[Taylor — Esercizi]].

Negli appunti sono svolti l'esercizio 0 e, in parte, il 10. Per gli altri c'è solo il testo: lo svolgimento qui sotto è un completamento. Tutti i risultati sono stati controllati numericamente.

> [!tip] Sviluppi di Mac-Laurin usati
> $$\sin t=t-\tfrac{t^3}6+o(t^4)\qquad\cos t=1-\tfrac{t^2}2+\tfrac{t^4}{24}-\tfrac{t^6}{720}+o(t^7)$$
> $$e^t=1+t+\tfrac{t^2}2+\tfrac{t^3}6+\tfrac{t^4}{24}+o(t^4)\qquad\log(1+t)=t-\tfrac{t^2}2+o(t^2)$$
> $$\arctan t=t-\tfrac{t^3}3+o(t^4)\qquad\arcsin t=t+\tfrac{t^3}6+o(t^4)\qquad(1+t)^\alpha=1+\alpha t+\tbinom\alpha2t^2+o(t^2)$$

## 0. Sviluppo di $\log(2+x+x^2)$ in $x_0=-1$ (svolto negli appunti)

**Testo.** Sviluppo di Taylor di ordine 3 di $f(x)=\log(2+x+x^2)$ centrato in $x_0=-1$.

Qui il centro non è $0$: si calcolano le derivate in $-1$. Pongo $D(x)=2+x+x^2$, con $D(-1)=2$ e $D'(x)=1+2x$, $D'(-1)=-1$.

- $f(-1)=\log 2$.
- $f'(x)=\dfrac{1+2x}{D}$, quindi $f'(-1)=\dfrac{-1}{2}=-\dfrac12$.
- $f''(x)=\dfrac{2D-(1+2x)^2}{D^2}=\dfrac{-2x^2-2x+3}{D^2}$, quindi $f''(-1)=\dfrac{-2+2+3}{4}=\dfrac34$.
- $f'''(x)=\dfrac{(-4x-2)D^2-(-2x^2-2x+3)\cdot2D(1+2x)}{D^4}$, quindi
$$f'''(-1)=\frac{2\cdot4-3\cdot2\cdot2\cdot(-1)}{16}=\frac{8+12}{16}=\frac54.$$

Coefficienti $\dfrac{f^{(k)}(-1)}{k!}$:
$$\boxed{f(x)=\log2-\frac12(x+1)+\frac38(x+1)^2+\frac5{24}(x+1)^3+o\big((x+1)^3\big)}$$

> [!tip] Si poteva derivare meno
> In $f'''$ il fattore $D$ si semplifica: $f'''=\dfrac{(-4x-2)D-2(-2x^2-2x+3)(1+2x)}{D^3}$. Meno conti, stesso risultato.

## 1. Sviluppo di $\sqrt[4]{3x-2}+\sin\left(\frac\pi2x\right)$ in $x_0=1$

**Testo.** Sviluppo di ordine 2 centrato in $x_0=1$.

**Idea.** Pongo $t=x-1\to0$ e mi riporto agli sviluppi noti in $0$.

- Radice: $3x-2=3(1+t)-2=1+3t$. Con $(1+u)^{1/4}$ e $u=3t$:
$$(1+3t)^{1/4}=1+\frac14(3t)+\frac{\frac14\left(-\frac34\right)}{2}(3t)^2+o(t^2)=1+\frac34t-\frac{27}{32}t^2+o(t^2).$$
- Seno: $\sin\left(\frac\pi2+\frac\pi2t\right)=\cos\left(\frac\pi2t\right)=1-\frac{\pi^2}8t^2+o(t^2)$.

Sommando e tornando a $x$:
$$\boxed{f(x)=2+\frac34(x-1)-\left(\frac{27}{32}+\frac{\pi^2}8\right)(x-1)^2+o\big((x-1)^2\big)}$$

## 2. Mac-Laurin di $e^{\sin^2x}$ all'ordine 4

**Idea.** $\sin^2x\to0$: sostituisco $u=\sin^2x$ in $e^u$.

$$\sin^2x=\left(x-\frac{x^3}6+o(x^4)\right)^2=x^2-\frac{x^4}3+o(x^4).$$
Poiché $u\sim x^2$, basta $e^u=1+u+\frac{u^2}2+o(u^2)$ (e $o(u^2)=o(x^4)$). Con $u^2=x^4+o(x^4)$:
$$e^{\sin^2x}=1+x^2-\frac{x^4}3+\frac{x^4}2+o(x^4)=\boxed{1+x^2+\frac{x^4}6+o(x^4)}$$

## 3. Mac-Laurin di $\arctan(\cos x-1)$ all'ordine 6 (resto di Peano)

**Idea.** $u=\cos x-1\to0$, e $u\sim-\frac{x^2}2$. Quindi $u^3\sim x^6$: in $\arctan u$ servono i termini fino a $u^3$.

$$u=\cos x-1=-\frac{x^2}2+\frac{x^4}{24}-\frac{x^6}{720}+o(x^6),\qquad u^3=-\frac{x^6}8+o(x^6).$$
$$\arctan u=u-\frac{u^3}3+o(u^3)=-\frac{x^2}2+\frac{x^4}{24}-\frac{x^6}{720}+\frac{x^6}{24}+o(x^6).$$
Con $-\frac1{720}+\frac{30}{720}=\frac{29}{720}$:
$$\boxed{\arctan(\cos x-1)=-\frac{x^2}2+\frac{x^4}{24}+\frac{29}{720}x^6+o(x^6)}$$

> [!warning] Errore tipico
> Fermarsi a $\arctan u\approx u$ fa perdere il contributo $-\frac{u^3}3$, che è di ordine $x^6$.

## 4. Derivate in $0$ di $\log\left(e^{x^3}+\frac{x^8}{120}\right)$

**Testo.** Calcolare $f^{(8)}(0)$ e $f^{(6)}(0)$.

**Idea.** Non si derivano 8 volte: si trova lo sviluppo e si usa $f^{(k)}(0)=k!\cdot(\text{coefficiente di }x^k)$.

Raccolgo $e^{x^3}$:
$$f(x)=\log\left(e^{x^3}\Big(1+\frac{x^8}{120}e^{-x^3}\Big)\right)=x^3+\log\left(1+\frac{x^8}{120}e^{-x^3}\right).$$
L'argomento del secondo logaritmo è $\sim\frac{x^8}{120}$, quindi
$$f(x)=x^3+\frac{x^8}{120}+o(x^8).$$
- Coefficiente di $x^6$: $0$ ⇒ $\boxed{f^{(6)}(0)=0}$.
- Coefficiente di $x^8$: $\frac1{120}$ ⇒ $\boxed{f^{(8)}(0)=\frac{8!}{120}=\frac{40320}{120}=336}$.

## 5. $\displaystyle\lim_{x\to+\infty}\left(\frac{x^2e^{-1/|x|}}{x+5}-x\right)$

Per $x\to+\infty$ vale $|x|=x$. Pongo $y=\frac1x\to0^+$.

- $e^{-y}=1-y+o(y)$.
- $\dfrac{x^2}{x+5}=\dfrac{x}{1+5y}=x(1-5y+o(y))=x-5+o(1)$.

Prodotto (ogni $y$ moltiplicato per $x$ dà $1$):
$$\frac{x^2e^{-1/x}}{x+5}=(x-5+o(1))\left(1-\frac1x+o\Big(\frac1x\Big)\right)=x-1-5+o(1)=x-6+o(1).$$
$$\lim_{x\to+\infty}\big(x-6+o(1)-x\big)=\boxed{-6}$$

> [!tip] Lettura geometrica
> Il risultato dice che $y=x-6$ è l'asintoto obliquo di $\frac{x^2e^{-1/|x|}}{x+5}$ a $+\infty$.

## 6. $\displaystyle\lim_{x\to+\infty}x^3\left[\arctan x-\arccos\frac1x\right]$

Entrambi tendono a $\frac\pi2$: forma $\infty\cdot0$. Pongo $t=\frac1x\to0^+$ e uso due identità:
$$\arctan x=\frac\pi2-\arctan\frac1x\quad(x>0),\qquad\arccos t=\frac\pi2-\arcsin t.$$
Quindi
$$\arctan x-\arccos t=\arcsin t-\arctan t=\left(t+\frac{t^3}6\right)-\left(t-\frac{t^3}3\right)+o(t^3)=\frac{t^3}2+o(t^3).$$
$$\lim_{t\to0^+}\frac{1}{t^3}\left(\frac{t^3}2+o(t^3)\right)=\boxed{\frac12}$$

## 7. $\displaystyle\lim_{x\to0}\frac{x\sin^2x-x^3}{5x\log(1+x^4)}$

- Denominatore: $\log(1+x^4)\sim x^4$, quindi $5x\log(1+x^4)\sim5x^5$. Serve il numeratore all'ordine 5.
- Numeratore: $\sin^2x=x^2-\frac{x^4}3+o(x^4)$ (vedi es. 2), quindi
$$x\sin^2x-x^3=x^3-\frac{x^5}3-x^3+o(x^5)=-\frac{x^5}3+o(x^5).$$
$$\lim_{x\to0}\frac{-\frac{x^5}3}{5x^5}=\boxed{-\frac1{15}}$$

## 8. $\displaystyle\lim_{x\to2}\frac{e^{3(x-2)}-(x-1)^3-\frac32(x-2)^2}{(x-2)^4}$

Pongo $t=x-2\to0$, quindi $x-1=1+t$.
$$e^{3t}=1+3t+\frac92t^2+\frac92t^3+o(t^3),\qquad(1+t)^3=1+3t+3t^2+t^3.$$
Numeratore:
$$(1-1)+(3-3)t+\left(\frac92-3-\frac32\right)t^2+\left(\frac92-1\right)t^3+o(t^3)=\frac72t^3+o(t^3).$$
Si cancellano i termini fino a $t^2$, ma il numeratore è di ordine $3$ e il denominatore di ordine $4$:
$$\frac{\frac72t^3+o(t^3)}{t^4}\sim\frac{7}{2t}\ \Longrightarrow\ \lim_{x\to2^+}=+\infty,\quad\lim_{x\to2^-}=-\infty.$$
**Il limite non esiste** (limiti destro e sinistro diversi).

> [!warning] Probabile testo diverso
> Negli appunti l'esponente del denominatore è poco leggibile. Se fosse $(x-2)^3$, il limite varrebbe $\frac72$. Con $(x-2)^4$ il risultato è quello sopra: controlla il testo originale.

## 9. $\displaystyle\lim_{x\to0^+}\frac{2x^2\sin\frac1x}{x+\sin x}$

$\sin\frac1x$ non ha limite, ma è limitata: $\left|\sin\frac1x\right|\le1$. Il denominatore è $x+\sin x\sim2x$. Quindi
$$\left|\frac{2x^2\sin\frac1x}{x+\sin x}\right|\le\frac{2x^2}{x+\sin x}\sim\frac{2x^2}{2x}=x\to0.$$
Per il teorema dei carabinieri il limite è $\boxed{0}$.

> [!warning] Qui Taylor non serve (e non si può usare)
> $\sin\frac1x$ non ha sviluppo in $0$, perché $\frac1x\not\to0$. Si usa la limitatezza.

## 10. $\displaystyle\sum_{n=1}^{+\infty}\left(\frac1{\sqrt n}-\sin\frac1{\sqrt n}\right)$ (impostato negli appunti)

Con $x=\frac1{\sqrt n}\to0$ e $\sin x=x-\frac{x^3}6+o(x^3)$:
$$\sin\frac1{\sqrt n}=\frac1{n^{1/2}}-\frac1{6n^{3/2}}+o\left(\frac1{n^{3/2}}\right).$$
Quindi
$$a_n=\frac1{\sqrt n}-\sin\frac1{\sqrt n}=\frac1{6n^{3/2}}+o\left(\frac1{n^{3/2}}\right)\sim\frac1{6n^{3/2}}.$$
- **Segno**: $a_n>0$, perché $\sin x<x$ per $x>0$. La serie è a termini positivi.
- **Confronto asintotico** con $\sum\frac1{n^{3/2}}$, serie armonica generalizzata con $p=\frac32>1$, che converge.

$$\boxed{\text{la serie converge}}$$

> [!note] Rispetto agli appunti
> Negli appunti c'è un raccoglimento $\frac1{\sqrt n}\left(\dots\right)$ lasciato a metà. Non serve: i termini $\frac1{\sqrt n}$ si cancellano e resta subito $a_n\sim\frac1{6n^{3/2}}$.

## Riepilogo risultati

| # | Esercizio | Risultato |
|---|---|---|
| 0 | $\log(2+x+x^2)$, $x_0=-1$, ord. 3 | $\log2-\frac12(x+1)+\frac38(x+1)^2+\frac5{24}(x+1)^3$ |
| 1 | $\sqrt[4]{3x-2}+\sin\frac{\pi x}2$, $x_0=1$, ord. 2 | $2+\frac34(x-1)-\left(\frac{27}{32}+\frac{\pi^2}8\right)(x-1)^2$ |
| 2 | $e^{\sin^2x}$, ord. 4 | $1+x^2+\frac{x^4}6$ |
| 3 | $\arctan(\cos x-1)$, ord. 6 | $-\frac{x^2}2+\frac{x^4}{24}+\frac{29}{720}x^6$ |
| 4 | $f^{(6)}(0)$, $f^{(8)}(0)$ | $0$, $336$ |
| 5 | limite a $+\infty$ | $-6$ |
| 6 | limite a $+\infty$ | $\frac12$ |
| 7 | limite in $0$ | $-\frac1{15}$ |
| 8 | limite in $2$ | non esiste ($\pm\infty$) |
| 9 | limite in $0^+$ | $0$ |
| 10 | serie | converge |
