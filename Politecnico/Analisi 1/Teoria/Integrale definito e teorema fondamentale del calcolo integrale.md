---
tags:
  - analisi1
  - integrali
  - riemann
  - politecnico
---
# Integrale definito e teorema fondamentale del calcolo integrale

Fonte: appunti a mano [[Drawing 2026-12-02 10.41.40.excalidraw|lezione del 02/12]] (seconda metà).
Prerequisiti: [[Integrali indefiniti]], [[Estremo superiore ed estremo inferiore, completezza di ℝ]], [[Funzioni continue e punti di discontinuità]] (teorema dei valori intermedi, Weierstrass).
Dimostrazioni: [[6.4 Teorema della media integrale (★)|6.4]] · [[6.5 Teorema e formula fondamentale del calcolo integrale (★)|6.5]]

## 0. L'idea in parole povere

L'integrale **indefinito** cerca una primitiva. L'integrale **definito** misura un'**area**: quella sotto il grafico di $f$ tra $a$ e $b$. La si approssima con rettangoli, per eccesso e per difetto; se le due approssimazioni si "toccano", quella è l'area.

Il **teorema fondamentale** collega le due cose: l'area si calcola con una primitiva, $\int_a^bf=G(b)-G(a)$.

| | Punto di forza | Punto debole |
|---|---|---|
| Integrale indefinito | si **calcola** (primitive) | non è detto che la primitiva esista/si trovi |
| Integrale definito | **esiste** (è un'area) | non è detto di saperlo calcolare |

## 1. Somme superiori e inferiori

Sia $f:[a,b]\to\mathbb R$ **limitata**: $\exists\,m,M$ con $m\le f(x)\le M$. Il sottografico è
$$R=\{(x,y)\in\mathbb R^2:\ a\le x\le b,\ 0\le y\le f(x)\}.$$

**Partizione** di $[a,b]$: $P=\{a=x_0<x_1<\dots<x_n=b\}$. Su ogni intervallino:
$$M_k=\sup_{[x_{k-1},x_k]}f,\qquad m_k=\inf_{[x_{k-1},x_k]}f,\qquad k=1,\dots,n.$$

**Somma superiore e inferiore:**
$$S(P)=\sum_{k=1}^nM_k\,(x_k-x_{k-1}),\qquad s(P)=\sum_{k=1}^nm_k\,(x_k-x_{k-1}).$$
Poiché $M_k\ge m_k$, si ha $S(P)\ge s(P)$.

**Integrale superiore e inferiore:**
$$S(f)=\inf_PS(P),\qquad s(f)=\sup_Ps(P),\qquad s(f)\le S(f).$$

```desmos-graph
left=-0.2; right=3.2;
top=3.5; bottom=-0.3;
---
y=1+\frac{x^2}{3}\{0\le x\le3\}
0\le y\le1+\frac{\operatorname{floor}(x)^2}{3}\{0\le x\le3\}
```
*(Somma inferiore di $f(x)=1+\frac{x^2}3$ su $[0,3]$ con 3 intervalli: i rettangoli stanno sotto il grafico.)*

## 2. Integrabilità secondo Riemann

**Def.** $f$ limitata su $[a,b]$ è **integrabile secondo Riemann** se $s(f)=S(f)$. Il valore comune è l'**integrale definito**
$$\int_a^bf(x)\,dx=s(f)=S(f).$$

**Teoremi (classi di funzioni integrabili).**
- $f$ **continua** su $[a,b]$ ⇒ integrabile.
- $f$ **monotona** (e limitata) su $[a,b]$ ⇒ integrabile.

## 3. Proprietà

1. **Linearità:** $\int_a^b(f+g)=\int_a^bf+\int_a^bg$, $\ \int_a^b\alpha f=\alpha\int_a^bf$.
2. **Monotonia:** $f\le g$ su $[a,b]$ ⇒ $\int_a^bf\le\int_a^bg$.
3. **Additività rispetto all'intervallo:** $a<b<c$ ⇒ $\int_a^cf=\int_a^bf+\int_b^cf$.
4. **Convenzione:** $\int_a^bf=-\int_b^af$ (e $\int_a^af=0$).
5. **Disuguaglianza del valore assoluto:**
$$\left|\int_a^bf\right|\le\int_a^b|f|\qquad(a<b).$$
*Dim.* $-|f|\le f\le|f|$; per monotonia $-\int_a^b|f|\le\int_a^bf\le\int_a^b|f|$, cioè $|t|\le\alpha$ con $t=\int f$, $\alpha=\int|f|$. $\square$
Senza supporre $a<b$: $\left|\int_\alpha^\beta f\right|\le\left|\int_\alpha^\beta|f|\right|$.

## 4. Teorema della media integrale

**Teorema.** Sia $f$ integrabile su $[a,b]$, $m=\inf f$, $M=\sup f$. Allora
$$m(b-a)\le\int_a^bf(x)\,dx\le M(b-a).$$
Se inoltre $f$ è **continua**, esiste $\xi\in[a,b]$ tale che
$$\boxed{\int_a^bf(x)\,dx=f(\xi)\,(b-a)}$$

**Dimostrazione.**
- $m\le f\le M$ e monotonia: $\int_a^bm\le\int_a^bf\le\int_a^bM$, cioè $m(b-a)\le\int_a^bf\le M(b-a)$.
- Divido per $b-a>0$: $m\le\eta:=\frac1{b-a}\int_a^bf\le M$. $f$ continua su $[a,b]$ assume min $m$ e max $M$ (Weierstrass) e, per il **teorema dei valori intermedi**, ogni valore tra i due: $\exists\,\xi$ con $f(\xi)=\eta$. $\square$

**Significato.** $f(\xi)=\frac1{b-a}\int_a^bf$ è la **media integrale**: il rettangolo di base $[a,b]$ e altezza $f(\xi)$ ha la stessa area del sottografico.

```desmos-graph
left=-0.2; right=3.2;
top=4.5; bottom=-0.3;
---
y=1+\frac{x^2}{3}\{0\le x\le3\}
0\le y\le2\{0\le x\le3\}
(\sqrt{3},2)|label:f(ξ) = media = 2
```
*($\int_0^3\left(1+\frac{x^2}3\right)dx=3+3=6$, media $=\frac63=2$, raggiunta in $\xi=\sqrt3$.)*

## 5. Funzione integrale e teorema fondamentale

**Def. (funzione integrale).** Per $f$ integrabile su $[a,b]$:
$$F(x)=\int_a^xf(t)\,dt,\qquad x\in[a,b].$$

**Teorema fondamentale del calcolo integrale.** Sia $f$ **continua** su $[a,b]$.
1. $F$ è derivabile e $F'(x)=f(x)$ per ogni $x\in[a,b]$: **$F$ è una primitiva di $f$**.
2. Se $G$ è una qualsiasi primitiva di $f$ su $[a,b]$, allora $F(x)=G(x)-G(a)$. In particolare (**formula fondamentale**)
$$\boxed{\int_a^bf(x)\,dx=G(b)-G(a)=\big[G(x)\big]_a^b}$$

> [!note] Idea della dimostrazione (vedi [[6.5 Teorema e formula fondamentale del calcolo integrale (★)|6.5]])
> - Parte 1: $\dfrac{F(x+h)-F(x)}h=\dfrac1h\int_x^{x+h}f(t)\,dt=f(\xi_h)$ per la **media integrale**, con $\xi_h$ tra $x$ e $x+h$. Per $h\to0$, $\xi_h\to x$ e, per continuità, $f(\xi_h)\to f(x)$.
> - Parte 2: $F$ e $G$ sono primitive della stessa $f$ su un intervallo, quindi $F=G+c$ ([[Integrali indefiniti#2. Struttura dell'integrale indefinito|struttura dell'integrale indefinito]]). Da $F(a)=0$ segue $c=-G(a)$.

**Esempio.** $\displaystyle\int_0^\pi\sin x\,dx=\big[-\cos x\big]_0^\pi=-\cos\pi+\cos0=2.$

## 6. Mini-quiz

1. Perché una funzione continua su $[a,b]$ è sempre integrabile, ma non sempre ha una primitiva "elementare"? *(Es. $e^{-x^2}$: $\int_0^xe^{-t^2}dt$ esiste ed è una primitiva, ma non si scrive con funzioni elementari.)*
2. Media integrale di $x^2$ su $[0,3]$? *(Risposta: $\frac13\cdot9=3$, raggiunta in $\xi=\sqrt3$.)*
3. $\dfrac{d}{dx}\displaystyle\int_0^{x}\cos(t^2)\,dt=$ ? *(Risposta: $\cos(x^2)$.)*
4. $\displaystyle\int_{-1}^1|x|\,dx$ e $\left|\int_{-1}^1x\,dx\right|$: quale è maggiore? *(Risposta: $1>0$.)*
