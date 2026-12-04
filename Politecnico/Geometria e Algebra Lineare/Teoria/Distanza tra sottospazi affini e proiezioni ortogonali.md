---
tags:
  - geometria-algebra-lineare
  - distanza
  - sottospazi-affini
  - proiezione-ortogonale
---
# Distanza tra sottospazi affini e proiezioni ortogonali

Fonte: [[DISTANZA (aggiornato).pdf]] (manoscritto, 63 pp.). I numeri di pagina sono quelli del PDF.
Prerequisiti: [[Prodotti scalari, spazi euclidei e basi ortonormali]], [[Gram-Schmidt, matrici ortogonali e teorema spettrale]] (proiezione su un sottospazio), [[Isometrie, orientazione, complemento ortogonale e prodotto vettoriale]] ($W^\perp$, prodotto vettoriale).
Collegamenti: [[Rette e piani — equazioni parametriche e cartesiane]], [[Posizione reciproca di rette e piani]], [[Sistemi lineari e teorema di Rouché-Capelli]].

## 0. L'idea in parole povere

Una retta o un piano che **non** passa per l'origine non è un sottospazio vettoriale: è un sottospazio vettoriale **traslato**. Si chiama sottospazio affine.

Per la distanza tra due di questi oggetti c'è **un solo algoritmo**, che vale per punto-retta, punto-piano, retta-piano, retta-retta sghembe:
1. prendi un punto qualsiasi su ciascuno e il vettore $\underline v$ che li congiunge;
2. tieni solo la parte di $\underline v$ **perpendicolare a entrambe le direzioni**;
3. la sua lunghezza è la distanza.

## 1. Spazi e sottospazi affini (pp. 2–9)

Il piano e lo spazio della geometria, fissato un riferimento, "sono" $\mathbb R^2$ e $\mathbb R^3$. Ma c'è una differenza: **tra punti** non ha senso sommare o moltiplicare per uno scalare, tra **vettori** sì. La corrispondenza punti ↔ vettori dipende dalla scelta di un'origine $O$ (a cui corrisponde $\underline0$). Un vettore è una classe di segmenti orientati equipollenti.

**Spazio affine** = spazio vettoriale in cui si "dimentica" dove sta l'origine (che si può rimettere dove si vuole).

**Def. (sottospazio affine, p. 6).** Sia $V$ spazio vettoriale, $\dim V<\infty$. Un sottoinsieme non vuoto $W\subseteq V$ è un **sottospazio affine** se, per qualche (e quindi per ogni) $\underline x_0\in W$,
$$\tilde W:=W-\underline x_0=\{\underline x-\underline x_0:\ \underline x\in W\}$$
è un sottospazio vettoriale di $V$. $\tilde W$ si chiama **giacitura** (o direzione) di $W$, e $W=\underline x_0+\tilde W$.

| | Sottospazi vettoriali di $\mathbb R^3$ | Sottospazi affini di $\mathbb R^3$ |
|---|---|---|
| dim 0 | $\{\underline0\}$ | ogni punto $\{\underline x_0\}$ |
| dim 1 | rette **per l'origine** | tutte le rette |
| dim 2 | piani **per l'origine** | tutti i piani |
| dim 3 | $\mathbb R^3$ | $\mathbb R^3$ |

**Esempio (pp. 7–8).** Se $A\underline x=\underline b$ è risolubile, l'insieme delle soluzioni è un sottospazio affine di $\mathbb R^n$ (Rouché-Capelli: soluzione particolare + $\ker A$). È un sottospazio **vettoriale** se e solo se $\underline b=\underline0$.

## 2. Distanza e algoritmo (pp. 9–12)

Con un prodotto scalare su $V$: $\mathrm{dist}(A,B)=\|\overrightarrow{AB}\|=\sqrt{\langle\overrightarrow{AB},\overrightarrow{AB}\rangle}$, e per sottospazi affini $U,W$
$$\mathrm{dist}(U,W):=\min_{A\in U,\ B\in W}\mathrm{dist}(A,B).$$

> [!important] Algoritmo della distanza
> 1. Scegli $A_0\in U$, $B_0\in W$ a caso e poni $\underline v=\overrightarrow{A_0B_0}$.
> 2. Trova le giaciture $\tilde U,\tilde W$.
> 3. Calcola $H=(\tilde U+\tilde W)^\perp$.
> 4. $\underline v_0=$ proiezione ortogonale di $\underline v$ su $H$. Allora $\mathrm{dist}(U,W)=\|\underline v_0\|$.

**Perché funziona.** Spostando $A_0$ dentro $U$ e $B_0$ dentro $W$, $\overrightarrow{AB}$ cambia di un vettore di $\tilde U+\tilde W$. La componente in $\tilde U+\tilde W$ si può quindi annullare, quella in $H$ no. Per Pitagora la lunghezza minima è $\|\underline v_0\|$.

> [!tip] Trucchi per trovare $\underline v_0$
> - Se $H=\mathrm{span}\{\underline n\}$ (caso tipico in $\mathbb R^3$): $\underline v_0=\dfrac{\langle\underline v,\underline n\rangle}{\|\underline n\|^2}\underline n$, quindi $\mathrm{dist}=\dfrac{|\langle\underline v,\underline n\rangle|}{\|\underline n\|}$.
> - Se è più facile proiettare su $\tilde U+\tilde W$: $\underline v_0=\underline v-\mathrm{proj}_{\tilde U+\tilde W}\,\underline v$ (proiezioni su un sottospazio e sul suo complemento sommano a $\underline v$).
> - Il generatore di $H$: per un piano $ax+by+cz=d$ è $(a,b,c)$; per due rette sghembe è $\underline u_1\times\underline u_2$.

## 3. Esempi di calcolo della distanza (pp. 12–24)

### Es. 1 — piano e retta parallela (pp. 12–17)
$U:\ x+y+z=3$, $W:\ 2x+z-2=0,\ x-y-1=0$.
- $U\cap W=\emptyset$: il sistema completo ha $\mathrm{rk}A=2\ne3=\mathrm{rk}[A|\underline b]$. Quindi $W\parallel U$, cioè $\tilde W\subset\tilde U$ e $\tilde U+\tilde W=\tilde U:\ x+y+z=0$.
- $H=\tilde U^\perp=\mathrm{span}\{(1,1,1)\}$.
- $A_0=(1,1,1)\in U$, $B_0=(1,0,0)\in W$, $\underline v=(0,-1,-1)$.
- $\underline v_0=\frac{-2}{3}(1,1,1)$, $\ \mathrm{dist}(U,W)=\dfrac{2}{\sqrt3}=\dfrac{2\sqrt3}{3}$.

### Es. 2 — punto e retta (pp. 17–20)
$P=(1,2,3)$, $U:\ x+y-2=0,\ y-z=0$. Qui $W=\{P\}$, $\tilde W=\{\underline0\}$.
- Parametriche ($z=t$): $U:\ (2,0,0)+t(-1,1,1)$, $\tilde U=\mathrm{span}\{(-1,1,1)\}$.
- $Q=(2,0,0)$, $\underline v=\overrightarrow{QP}=(-1,2,3)$.
- Proietto su $\tilde U$ (più facile di $H$, che ha dimensione 2): $\frac{6}{3}(-1,1,1)=(-2,2,2)$.
- $\underline v_0=\underline v-(-2,2,2)=(1,0,1)$, $\ \mathrm{dist}(P,U)=\sqrt2$.

### Es. 3 — rette sghembe (pp. 20–24)
$U:\ (1,2,3)+t(1,-1,0)$, $W:\ (3,2,1)+s(2,1,1)$.
- $\underline u_1=(1,-1,0)$, $\underline u_2=(2,1,1)$ non paralleli; $\underline v=\overrightarrow{A_0B_0}=(2,0,-2)$.
- $\det[\underline u_1|\underline u_2|\underline v]=-8\ne0$ ⇒ le tre direzioni sono indipendenti ⇒ rette **sghembe**.
- $H=\mathrm{span}\{\underline u_1\times\underline u_2\}=\mathrm{span}\{(-1,-1,3)\}$.
- $\langle\underline v,(-1,-1,3)\rangle=-8$, $\ \mathrm{dist}(U,W)=\dfrac{8}{\sqrt{11}}=\dfrac{8\sqrt{11}}{11}$.

## 4. I punti di minima distanza (pp. 25–28)

$\underline v-\underline v_0\in\tilde U+\tilde W$, quindi si scrive (anche non in modo unico)
$$\underline v-\underline v_0=\underline v_U+\underline v_W,\qquad \underline v_U\in\tilde U,\ \underline v_W\in\tilde W.$$
Pongo $A:=A_0+\underline v_U\in U$ e $B:=B_0-\underline v_W\in W$. Allora
$$\overrightarrow{AB}=-\underline v_U+\underline v-\underline v_W=\underline v-(\underline v-\underline v_0)=\underline v_0,$$
quindi $\mathrm{dist}(A,B)=\mathrm{dist}(U,W)$: **$A$ e $B$ sono i punti più vicini.**

### Es. 4 — punti più vicini di due rette sghembe (pp. 28–36)
$\ell_1:\ (2,1,0)+t(2,1,-3)$, $\ell_2:\ x+y=3,\ z=3$, cioè $(3,0,3)+s(-1,1,0)$.
- $H$: $2x+y-3z=0$ e $-x+y=0$ ⇒ $H=\mathrm{span}\{(1,1,1)\}$.
- $\underline v=(1,-1,3)$, $\underline v_0=\frac33(1,1,1)=(1,1,1)$, $\ \mathrm{dist}=\sqrt3$.
- $\underline v-\underline v_0=(0,-2,2)=t(2,1,-3)+s(-1,1,0)$ ⇒ $t=-\frac23$, $s=-\frac43$.
- $\underline v_U=(-\frac43,-\frac23,2)$, $\underline v_W=(\frac43,-\frac43,0)$.
- $A=A_0+\underline v_U=\left(\frac23,\frac13,2\right)\in\ell_1$, $\ B=B_0-\underline v_W=\left(\frac53,\frac43,3\right)\in\ell_2$.
- Controllo: $\overrightarrow{AB}=(1,1,1)=\underline v_0$ ✓.

### Es. 5 — punto del piano più vicino a $P$ (pp. 36a–39)
$\Pi:\ x-2y+z=3$, $P=(2,6,1)$.
- $H=\mathrm{span}\{(1,-2,1)\}$, $A_0=(3,0,0)$, $\underline v=\overrightarrow{A_0P}=(-1,6,1)$.
- $\underline v_0=\frac{-12}{6}(1,-2,1)=(-2,4,-2)$ (quindi $\mathrm{dist}=2\sqrt6$).
- $\tilde W=\{\underline0\}$ ⇒ $\underline v_W=\underline0$, $\underline v_U=\underline v-\underline v_0=(1,2,3)$.
- $A=A_0+\underline v_U=(4,2,3)$. Controllo: $4-4+3=3$ ✓.

### Es. 6 — punto della retta più vicino a $P$ (pp. 39–42)
$\ell:\ (1,2,3)+t(1,0,1)$, $P=(1,3,-1)$.
- $\underline v=(0,1,-4)$. Qui $\tilde U+\tilde W=\tilde U$, quindi $\underline v-\underline v_0=\mathrm{proj}_{\tilde U}\underline v=\frac{-4}{2}(1,0,1)=(-2,0,-2)=\underline v_U$.
- $A=(1,2,3)+(-2,0,-2)=(-1,2,1)$.
- Controllo: $\overrightarrow{AP}=(2,1,-2)$ e $\langle(1,0,1),(2,1,-2)\rangle=0$ ✓. Distanza $=\|\overrightarrow{AP}\|=3$.

> [!warning] Nota sul PDF
> In qualche passaggio (es. p. 39) il segno in $A=\tau_{\pm\underline v_U}(A_0)$ non è scritto in modo coerente. La regola giusta è quella del §4: $A=A_0+\underline v_U$, $B=B_0-\underline v_W$. I risultati numerici del PDF sono corretti.

## 5. La proiezione ortogonale come mappa lineare (pp. 42–62)

### 5.1 Proiezione su una retta
In uno spazio euclideo, la proiezione di $\underline v$ su $\mathrm{span}\{\underline u\}$ è $\dfrac{\langle\underline u,\underline v\rangle}{\|\underline u\|^2}\underline u$. È composizione di due mappe lineari: $\underline v\mapsto t=\frac{\langle\underline u,\underline v\rangle}{\|\underline u\|^2}\in\mathbb R$ e $t\mapsto t\underline u$.

In una base **ortonormale**, con $\underline x_0$ = coordinate di $\underline u$ (colonna):
$$\boxed{P=\frac{1}{\|\underline x_0\|^2}\,\underline x_0\,\underline x_0^{T}}\qquad p_{ij}=\frac{x^0_ix^0_j}{\|\underline x_0\|^2}.$$
$\underline x_0\underline x_0^T$ è colonna × riga, cioè una matrice $n\times n$ (non il prodotto scalare $\underline x_0^T\underline x_0$, che è un numero).

**Es. (p. 49).** $\underline x_0=(1,2,3)$: $\ P=\dfrac1{14}\begin{bmatrix}1&2&3\\2&4&6\\3&6&9\end{bmatrix}$.

**Es. (pp. 50–54) — polinomi.** $V=\mathbb R_1[t]$ con $\langle p,q\rangle=\int_{-1}^1p(t)q(t)\,dt$.
- $\mathcal B=\left\{\frac1{\sqrt2},\ \sqrt{\tfrac32}\,t\right\}$ è ortonormale: $\int_{-1}^1\frac12\,dt=1$, $\int_{-1}^1\frac32t^2\,dt=1$, $\int_{-1}^1\frac{\sqrt3}{2}t\,dt=0$.
- Coordinate di $2+t$: $\underline x_0=\left(2\sqrt2,\ \sqrt{\tfrac23}\right)$, $\|\underline x_0\|^2=8+\frac23=\frac{26}3$.
- Matrice della proiezione su $W=\mathrm{span}\{2+t\}$:
$$P=\frac3{26}\underline x_0\underline x_0^T=\frac{3}{13}\begin{bmatrix}4&\frac2{\sqrt3}\\\frac2{\sqrt3}&\frac13\end{bmatrix}.$$

> [!warning] La base deve essere ortonormale
> La formula $P=\frac{1}{\|\underline x_0\|^2}\underline x_0\underline x_0^T$ usa il prodotto scalare standard delle coordinate, che coincide con $\langle\cdot,\cdot\rangle$ solo in una base ortonormale. Per questo nell'esempio dei polinomi si usa $\mathcal B$ e non $\{1,t\}$.

### 5.2 Proiezione su un sottospazio $W$ di dimensione $k>1$
Se $\{\underline u_1,\dots,\underline u_k\}$ è una base **ortogonale** di $W$ (coordinate $\underline x_i$ in base ortonormale):
$$P_W=\sum_{i=1}^k\frac{1}{\|\underline x_i\|^2}\underline x_i\underline x_i^T,\qquad P_W+P_{W^\perp}=I.$$
La seconda uguaglianza viene da $\underline v=\underline v_0+(\underline v-\underline v_0)$ con $\underline v_0\in W$, $\underline v-\underline v_0\in W^\perp$.

**Es. (pp. 54–62).** $W:\ x-2y+z=0$ in $\mathbb R^3$.
- $W^\perp=\mathrm{span}\{(1,-2,1)\}$: $\ P_{W^\perp}=\dfrac16\begin{bmatrix}1&-2&1\\-2&4&-2\\1&-2&1\end{bmatrix}$.
- Base di $W$: $\{(2,1,0),(-1,0,1)\}$, non ortogonale. Gram-Schmidt: $\{(-1,0,1),(1,1,1)\}$.
- $P_1=\frac12\begin{bmatrix}1&0&-1\\0&0&0\\-1&0&1\end{bmatrix}$, $\ P_2=\frac13\begin{bmatrix}1&1&1\\1&1&1\\1&1&1\end{bmatrix}$, $\ P_W=P_1+P_2=\begin{bmatrix}5/6&1/3&-1/6\\1/3&1/3&1/3\\-1/6&1/3&5/6\end{bmatrix}$.
- Controllo: $P_W+P_{W^\perp}=I$ ✓.

> [!tip] Scorciatoia
> Se $\dim W>\dim W^\perp$ conviene calcolare $P_{W^\perp}$ (meno termini, niente Gram-Schmidt) e poi $P_W=I-P_{W^\perp}$. Nell'esempio sopra: $I-P_{W^\perp}$ dà subito $P_W$.

## 6. Mini-quiz

1. Distanza tra il piano $x-2y+z=3$ e l'origine? *(Risposta: $\frac{3}{\sqrt6}=\frac{\sqrt6}{2}$.)*
2. Perché per due rette sghembe in $\mathbb R^3$ $H$ ha dimensione 1? *(Risposta: $\tilde U+\tilde W$ ha dimensione 2.)*
3. Che rango ha la matrice di proiezione su una retta? *(Risposta: 1, è colonna × riga.)*
4. Autovalori di una matrice di proiezione ortogonale? *(Risposta: solo $0$ e $1$, perché $P^2=P$.)*
