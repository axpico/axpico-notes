---
tags:
  - geometria-algebra-lineare
  - formulario
---
# Formulario — Lezioni 11–15 e distanze

Note complete: [[Prodotti scalari, spazi euclidei e basi ortonormali]] · [[Gram-Schmidt, matrici ortogonali e teorema spettrale]] · [[Forme quadratiche e criterio di Sylvester]] · [[Isometrie, orientazione, complemento ortogonale e prodotto vettoriale]] · [[Distanza tra sottospazi affini e proiezioni ortogonali]] · [[Quadriche e coniche — forme canoniche e classificazione]]

## Lezione 11 — Prodotto scalare

| Cosa                           | Formula                                                                                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Prodotto scalare               | bilineare, simmetrico, $\langle\mathbf v,\mathbf v\rangle>0$ per $\mathbf v\ne\mathbf 0$                                                                                             |
| In coordinate                  | $\langle\mathbf x,\mathbf y\rangle=\mathbf x^TG\mathbf y$, con $G=G^T$ definita positiva                                                                                             |
| Standard                       | $\langle\mathbf x,\mathbf y\rangle=x_1y_1+\dots+x_ny_n$                                                                                                                              |
| Norma                          | $\lVert\mathbf v\rVert=\sqrt{\langle\mathbf v,\mathbf v\rangle}$                                                                                                                     |
| Distanza                       | $d(\mathbf u,\mathbf v)=\lVert\mathbf u-\mathbf v\rVert$                                                                                                                             |
| Angolo                         | $\cos\theta=\dfrac{\langle\mathbf u,\mathbf v\rangle}{\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert}$                                                                                 |
| Ortogonali                     | $\mathbf u\perp\mathbf v\iff\langle\mathbf u,\mathbf v\rangle=0$                                                                                                                     |
| Carnot                         | $\lVert\mathbf u\pm\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2\pm2\langle\mathbf u,\mathbf v\rangle$                                                           |
| Pitagora                       | $\mathbf u\perp\mathbf v\iff\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2$                                                                       |
| Cauchy–Schwarz                 | $\lvert\langle\mathbf u,\mathbf v\rangle\rvert\le\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert$ (uguale $\iff$ paralleli)                                                             |
| Triangolare                    | $\lVert\mathbf u+\mathbf v\rVert\le\lVert\mathbf u\rVert+\lVert\mathbf v\rVert$                                                                                                      |
| Proiezione su $\mathbf w$      | $\mathrm{proj}_{\mathbf w}\mathbf v=\dfrac{\langle\mathbf v,\mathbf w\rangle}{\lVert\mathbf w\rVert^2}\mathbf w$, resto $\mathbf v-\mathrm{proj}_{\mathbf w}\mathbf v\perp\mathbf w$ |
| Coordinate in base ortogonale  | $c_i=\dfrac{\langle\mathbf v,\mathbf v_i\rangle}{\lVert\mathbf v_i\rVert^2}$                                                                                                         |
| Coordinate in base ortonormale | $c_i=\langle\mathbf v,\mathbf e_i\rangle$, $\ \lVert\mathbf v\rVert^2=\sum c_i^2$                                                                                                    |
| Versore                        | $\dfrac{\mathbf v}{\lVert\mathbf v\rVert}$                                                                                                                                           |

## Lezione 12 — Gram-Schmidt, matrici ortogonali, teorema spettrale

| Cosa | Formula |
|---|---|
| Gram-Schmidt | $\mathbf w_1=\mathbf v_1$, $\ \mathbf w_k=\mathbf v_k-\displaystyle\sum_{i<k}\frac{\langle\mathbf v_k,\mathbf w_i\rangle}{\lVert\mathbf w_i\rVert^2}\mathbf w_i$ (se $\mathbf w_k=\mathbf 0$, scarta) |
| Proiezione su $W$ (base ortogonale $\mathbf w_i$) | $\mathrm{proj}_W\mathbf v=\sum_i\dfrac{\langle\mathbf v,\mathbf w_i\rangle}{\lVert\mathbf w_i\rVert^2}\mathbf w_i$ |
| Matrice ortogonale | $Q^TQ=I\iff Q^{-1}=Q^T\iff$ colonne (e righe) ortonormali |
| Conseguenze | $\det Q=\pm1$, $\ \lVert Q\mathbf x\rVert=\lVert\mathbf x\rVert$, $\ \langle Q\mathbf x,Q\mathbf y\rangle=\langle\mathbf x,\mathbf y\rangle$ |
| Teorema spettrale | $A=A^T\iff A=QDQ^T$, con $Q$ ortogonale e $D$ diagonale |
| Simmetrica | autovalori reali; autospazi di autovalori diversi $\perp$ |
| Autospazi | $\mathbb R^n=W_{\lambda_1}\oplus\dots\oplus W_{\lambda_k}$, e $W_{\lambda_j}=\Big(\bigoplus_{i\ne j}W_{\lambda_i}\Big)^\perp$ |

## Lezioni 12bis–12tres — Forme quadratiche

| Cosa | Formula |
|---|---|
| Forma quadratica | $Q(\mathbf x)=\mathbf x^TA\mathbf x=\sum_{i,j}a_{ij}x_ix_j$, $\ A=A^T$ |
| Matrice | $a_{ii}$ = coefficiente di $x_i^2$; $\ a_{ij}=a_{ji}=\frac12$ coefficiente di $x_ix_j$ |
| Assi principali | $\mathbf x=Q\mathbf y\Rightarrow Q(\mathbf x)=\lambda_1y_1^2+\dots+\lambda_ny_n^2$ |
| Segno con autovalori | tutti $>0$ def. pos.; tutti $<0$ def. neg.; tutti $\ge0$ ($\le0$) semidef.; segni misti indefinita |
| Caso $2\times2$ | $\det A>0$ e $a_{11}>0$: def. pos.; $\det A>0$ e $a_{11}<0$: def. neg.; $\det A<0$: indefinita; $\det A=0$: semidefinita |
| Minori di testa | $\Delta_k=\det$ della sottomatrice $k\times k$ in alto a sinistra |
| Sylvester | $\Delta_1,\dots,\Delta_n>0\iff$ def. pos.; $\ (-1)^k\Delta_k>0$ (segni $-,+,-,\dots$) $\iff$ def. neg. |
| | tutti $\Delta_k\ne0$, altri segni: indefinita; qualche $\Delta_k=0$: Sylvester non decide |
| Utili | $\det A=\prod\lambda_i$, $\ \mathrm{tr}\,A=\sum\lambda_i$ |

## Lezione 14 — Isometrie, orientazione, $W^\perp$, prodotto vettoriale

| Cosa | Formula |
|---|---|
| Isometria | $\lVert L\mathbf v\rVert=\lVert\mathbf v\rVert\iff\langle L\mathbf u,L\mathbf v\rangle=\langle\mathbf u,\mathbf v\rangle\iff$ matrice ortogonale (in base ortonormale) |
| Determinante | isometria $\Rightarrow\det=\pm1$ (non vale il viceversa) |
| Rotazione nel piano | $\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix}$, $\det=1$ |
| Riflessione nel piano | $\begin{bmatrix}\cos\theta&\sin\theta\\\sin\theta&-\cos\theta\end{bmatrix}$, $\det=-1$ |
| Orientazione | basi $\mathcal B,\mathcal B'$ concordi $\iff\det M_{\mathcal B\to\mathcal B'}>0$; scambio di due vettori: cambia; permutazione ciclica in $\mathbb R^3$: non cambia |
| Complemento ortogonale | $W^\perp=\{\mathbf v:\langle\mathbf v,\mathbf w\rangle=0\ \forall\mathbf w\in W\}$ |
| Proprietà | $V=W\oplus W^\perp$, $\ \dim W^\perp=\dim V-\dim W$, $\ (W^\perp)^\perp=W$ |
| Calcolo | $W=\ker A\Rightarrow W^\perp=\mathrm{Row}(A)$; $\ W=\mathrm{span}\{\mathbf w_i\}\Rightarrow W^\perp=\ker\begin{bmatrix}\mathbf w_1^T\\\vdots\end{bmatrix}$ |
| Prodotto vettoriale | $\mathbf u\times\mathbf v=(y_1z_2-z_1y_2,\ z_1x_2-x_1z_2,\ x_1y_2-y_1x_2)=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\\x_1&y_1&z_1\\x_2&y_2&z_2\end{vmatrix}$ |
| Norma | $\lVert\mathbf u\times\mathbf v\rVert=\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert\sin\theta$ = area del parallelogramma (triangolo: metà) |
| Proprietà | $\mathbf u\times\mathbf v\perp\mathbf u,\mathbf v$; $\ \mathbf v\times\mathbf u=-\mathbf u\times\mathbf v$; $\ =\mathbf 0\iff$ paralleli; $\ \mathbf i\times\mathbf j=\mathbf k$, $\mathbf j\times\mathbf k=\mathbf i$, $\mathbf k\times\mathbf i=\mathbf j$ |
| Normale a un piano | direzioni $\mathbf u,\mathbf v\Rightarrow\mathbf n=\mathbf u\times\mathbf v$ |
| Retta intersezione di due piani | direzione $\mathbf n_1\times\mathbf n_2$ |

## Distanze e proiezioni

| Cosa | Formula |
|---|---|
| Sottospazio affine | $W=\mathbf x_0+\tilde W$, $\tilde W$ = giacitura (sottospazio vettoriale) |
| Soluzioni di $A\mathbf x=\mathbf b$ | $\mathbf x_p+\ker A$ |
| Distanza | $\mathrm{dist}(U,W)=\min_{A\in U,B\in W}\lVert\overrightarrow{AB}\rVert$ |
| Algoritmo | $\mathbf v=\overrightarrow{A_0B_0}$, $\ H=(\tilde U+\tilde W)^\perp$, $\ \mathrm{dist}=\lVert\mathrm{proj}_H\mathbf v\rVert$ |
| Se $H=\mathrm{span}\{\mathbf n\}$ | $\mathrm{dist}=\dfrac{\lvert\langle\mathbf v,\mathbf n\rangle\rvert}{\lVert\mathbf n\rVert}$ |
| Alternativa | $\mathbf v_0=\mathbf v-\mathrm{proj}_{\tilde U+\tilde W}\mathbf v$ |
| Punto – piano $ax+by+cz=d$ | $\dfrac{\lvert ax_0+by_0+cz_0-d\rvert}{\sqrt{a^2+b^2+c^2}}$ |
| Punto – retta $Q+t\mathbf u$ | $\lVert\mathbf v-\mathrm{proj}_{\mathbf u}\mathbf v\rVert$, $\mathbf v=\overrightarrow{QP}$ (oppure $\dfrac{\lVert\mathbf v\times\mathbf u\rVert}{\lVert\mathbf u\rVert}$) |
| Rette sghembe | $\mathbf n=\mathbf u_1\times\mathbf u_2$, $\ \mathrm{dist}=\dfrac{\lvert\langle\overrightarrow{A_0B_0},\mathbf n\rangle\rvert}{\lVert\mathbf n\rVert}$ |
| Sghembe? | $\det[\mathbf u_1\,|\,\mathbf u_2\,|\,\overrightarrow{A_0B_0}]\ne0$ |
| Punti più vicini | $\mathbf v-\mathbf v_0=\mathbf v_U+\mathbf v_W$, $\ A=A_0+\mathbf v_U$, $\ B=B_0-\mathbf v_W$ |
| Matrice proiezione su retta | $P=\dfrac{\mathbf x_0\mathbf x_0^T}{\lVert\mathbf x_0\rVert^2}$ (base ortonormale) |
| Su sottospazio | $P_W=\sum_i\dfrac{\mathbf x_i\mathbf x_i^T}{\lVert\mathbf x_i\rVert^2}$ ($\mathbf x_i$ base ortogonale), $\ P_W+P_{W^\perp}=I$ |
| Proprietà | $P^2=P$, $P^T=P$, autovalori $0,1$, $\mathrm{rk}P=\mathrm{tr}P=\dim W$ |

## Lezione 15 — Quadriche e coniche

| Cosa | Formula |
|---|---|
| Quadrica | $p(\mathbf x)=\mathbf x^TA\mathbf x+2\mathbf x^T\mathbf b+c=0$, $\ A=A^T\ne0$ |
| Coefficienti | termine $xy$: $a_{12}=\frac12$ coeff.; termine $x_i$: $b_i=\frac12$ coeff. |
| Centro | $A\mathbf x_0=-\mathbf b$ (unico se $\det A\ne0$: $\mathbf x_0=-A^{-1}\mathbf b$) |
| Termine noto nel centro | $\tilde c=p(\mathbf x_0)=c+\mathbf x_0^T\mathbf b$ |
| Forma canonica metrica | $\lambda_1z_1^2+\dots+\lambda_nz_n^2+\tilde c=0$ ($\mathbf x-\mathbf x_0=Q\mathbf z$) |
| Forma canonica affine | $w_1^2+\dots+w_k^2-w_{k+1}^2-\dots-w_n^2+\hat c=0$, $\hat c\in\{-1,0\}$ |
| Semiasse lungo $\mathbf u_i$ | $\sqrt{\lvert\tilde c/\lambda_i\rvert}$; estremi $\mathbf x_0\pm\sqrt{\lvert\tilde c/\lambda_i\rvert}\,\mathbf u_i$ |
| Ellisse | $\lambda_1,\lambda_2$ stesso segno, $\tilde c$ opposto (stesso segno: $\emptyset$; $\tilde c=0$: punto) |
| Iperbole | $\lambda_1\lambda_2<0$, $\tilde c\ne0$ (con $\tilde c=0$: due rette incidenti $y=\pm\sqrt{\lvert\lambda_1/\lambda_2\rvert}\,x$) |
| $\det A=0$, a centro | $\lambda x^2+c=0$: rette parallele, retta doppia o $\emptyset$ |
| $\det A=0$, senza centro | parabola: $y=-\dfrac{\tilde c}{2b}-\dfrac{\lambda}{2b}\tilde x^2$ |
| Riassunto coniche | $\det A>0$ ellisse/punto/$\emptyset$; $\det A<0$ iperbole/2 rette; $\det A=0$ parabola/rette parallele/$\emptyset$ |
