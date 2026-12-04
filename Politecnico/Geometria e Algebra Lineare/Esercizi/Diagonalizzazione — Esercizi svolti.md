---
tags:
  - geometria-algebra-lineare
  - esercizi
  - diagonalizzazione
---
# Diagonalizzazione — Esercizi svolti

Teoria: [[Criterio di diagonalizzabilità e invarianza del polinomio caratteristico]] · Parte 1: [[Autovalori e autospazi — Esercizi svolti]] · HTML: [[Lezione 10 parte 2 — Criterio di diagonalizzabilità.html|Lezione 10 parte 2 (interattiva)]]

> [!tip] Ricetta "è diagonalizzabile? trova $S$, $D$"
> 1. $p_A(\lambda)$ → autovalori e $m_a$. (Su $\mathbb R$: radici non reali ⇒ no.)
> 2. Autovalori semplici: regolari gratis.
> 3. Autovalori multipli: $m_g=n-r(A-\lambda I)$. Basta il rango.
> 4. Tutti regolari ⇒ sì. Base di ogni autospazio → colonne di $S$; autovalori nello stesso ordine in $D$.
> 5. Controllo: $AS=SD$ (più comodo di $S^{-1}AS$).

---

## Parte A — Esempi della lezione

### A1. Triangolare con autovalori distinti (Es. 1, pp. 7–8)
$A=\begin{bmatrix}2&1&1\\0&3&0\\0&0&-1\end{bmatrix}$: triangolare ⇒ autovalori $2,3,-1$, reali e distinti ⇒ **diagonalizzabile su $\mathbb R$** (Corollario). Nessun rango da calcolare.
Con gli autospazi della parte 1: $S=\begin{bmatrix}1&1&-1\\0&1&0\\0&0&3\end{bmatrix}$, $D=\mathrm{diag}(2,3,-1)$.

### A2. Rotazione di $90°$ (Es. 2, pp. 8–10)
$A=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$, $p_A=\lambda^2+1$, radici $\pm i$.
- Su $\mathbb R$: nessun autovalore reale ⇒ **non** diagonalizzabile su $\mathbb R$ (Teorema 1a). Geometricamente nessuna direzione resta fissa.
- Su $\mathbb C$: due autovalori distinti ⇒ diagonalizzabile (Corollario I).

### A3. Autovalore doppio regolare (Es. 3, pp. 10–14, 30–33)
$A=\begin{bmatrix}3&0&-2\\1&1&-1\\1&0&0\end{bmatrix}$, $p_A=(2-\lambda)(1-\lambda)^2$.
- $\lambda=2$ semplice ⇒ regolare.
- $\lambda=1$: $A-I=\begin{bmatrix}2&0&-2\\1&0&-1\\1&0&-1\end{bmatrix}$, colonne multiple della prima ⇒ $r=1$ ⇒ $m_g=3-1=2=m_a$ ⇒ regolare.

⇒ **Diagonalizzabile.** $W_2=\mathrm{span}\{(2,1,1)\}$, $W_1=\mathrm{span}\{(0,1,0),(1,0,1)\}$:
$$S=\begin{bmatrix}2&0&1\\1&1&0\\1&0&1\end{bmatrix},\quad D=\mathrm{diag}(2,1,1).$$
Controllo $AS=SD$: $A(2,1,1)^T=(4,2,2)^T=2(2,1,1)^T$, $A(0,1,0)^T=(0,1,0)^T$, $A(1,0,1)^T=(1,0,1)^T$ ✓

### A4. Autovalore doppio irregolare (Es. 4, pp. 14–16)
$A=\begin{bmatrix}3&1&-3\\1&2&-2\\1&1&-1\end{bmatrix}$, stesso $p_A=(2-\lambda)(1-\lambda)^2$.
$A-I\to\begin{bmatrix}1&1&-2\\0&-1&1\\0&0&0\end{bmatrix}$ ⇒ $r=2$ ⇒ $m_g(1)=1<2$ ⇒ **non diagonalizzabile**, né su $\mathbb R$ né su $\mathbb C$.

> [!note] A3 e A4 non sono simili
> Stesso polinomio caratteristico, ma A3 è simile a $\mathrm{diag}(2,1,1)$ e A4 no. Stesso $p$ **non** basta per la similitudine.

### A5. Fibonacci e formula di Binet (pp. 34–45)
$A=\begin{bmatrix}1&1\\1&0\end{bmatrix}$, $p_A=\lambda^2-\lambda-1$, $\lambda_{1,2}=\frac{1\mp\sqrt5}2$ (reali distinti ⇒ diagonalizzabile).

**$\lambda_1=\frac{1-\sqrt5}2$:** $A-\lambda_1I=\begin{bmatrix}\frac{1+\sqrt5}2&1\\1&\frac{\sqrt5-1}2\end{bmatrix}$ → equazione $x+\frac{\sqrt5-1}2y=0$; con $y=\frac{\sqrt5+1}2$ si ha $x=-1$ (usa $\frac{\sqrt5-1}2\cdot\frac{\sqrt5+1}2=1$).
**$\lambda_2=\frac{1+\sqrt5}2$:** equazione $x-\frac{\sqrt5+1}2y=0$; $y=1$ ⇒ $x=\frac{\sqrt5+1}2$.

$$S=\begin{bmatrix}-1&\lambda_2\\\lambda_2&1\end{bmatrix},\quad\det S=-1-\lambda_2^2=-\tfrac{5+\sqrt5}2,\quad S^{-1}=\frac1{\sqrt5}\begin{bmatrix}\lambda_1&1\\1&-\lambda_1\end{bmatrix}.$$
Prodotto ($\lambda_1\lambda_2=-1$):
$$A^k=\frac1{\sqrt5}\begin{bmatrix}\lambda_2^{k+1}-\lambda_1^{k+1}&\lambda_2^k-\lambda_1^k\\\lambda_2^k-\lambda_1^k&\lambda_2^{k-1}-\lambda_1^{k-1}\end{bmatrix}\ \Rightarrow\ F_k=(A^{k-1})_{11}=\frac{\lambda_2^k-\lambda_1^k}{\sqrt5}.$$
Prova: $k=10$: $\varphi^{10}/\sqrt5\approx55{,}004$ ⇒ $F_{10}=55$ ✓.

### A6. Autovalori a occhio con tr e det (p. 49)
$A=\begin{bmatrix}4&2\\-1&1\end{bmatrix}$: tr $=5$, det $=4+2=6$ ⇒ due numeri con somma 5 e prodotto 6: $\lambda=2,3$. Infatti $p_A=\lambda^2-5\lambda+6$.

### A7. Sistema di EDO (pp. 61–64)
$y_1'=y_1-y_2$, $y_2'=4y_1+y_2$, $y_1(0)=1$, $y_2(0)=0$.
$A=\begin{bmatrix}1&-1\\4&1\end{bmatrix}$: tr $=2$, det $=5$ ⇒ $p_A=\lambda^2-2\lambda+5$, $\lambda=1\pm2i$.
$S=\begin{bmatrix}i&-i\\2&2\end{bmatrix}$, $S^{-1}=\begin{bmatrix}-i/2&1/4\\i/2&1/4\end{bmatrix}$, $D=\mathrm{diag}(1+2i,1-2i)$.
$$e^{tA}=S\,\mathrm{diag}\big(e^{(1+2i)t},e^{(1-2i)t}\big)S^{-1}=\begin{bmatrix}e^t\cos2t&-\tfrac12e^t\sin2t\\2e^t\sin2t&e^t\cos2t\end{bmatrix}$$
(Eulero: $e^{2it}+e^{-2it}=2\cos2t$, $e^{2it}-e^{-2it}=2i\sin2t$.)
$$\underline y(t)=e^{tA}\begin{bmatrix}1\\0\end{bmatrix}=\begin{bmatrix}e^t\cos2t\\2e^t\sin2t\end{bmatrix}.$$
Verifica: $y_1'=e^t\cos2t-2e^t\sin2t=y_1-y_2$ ✓.

---

## Parte B — Esercizi extra (tipo esame)

**B1.** Per quali $k\in\mathbb R$ è diagonalizzabile $A_k=\begin{bmatrix}1&k&0\\0&1&0\\0&0&2\end{bmatrix}$?

> [!success]- Soluzione
> Triangolare: $\lambda=1$ ($m_a=2$), $\lambda=2$ (semplice). $A_k-I=\begin{bmatrix}0&k&0\\0&0&0\\0&0&1\end{bmatrix}$: rango $2$ se $k\neq0$, $1$ se $k=0$.
> $m_g(1)=3-r$ ⇒ regolare solo per $k=0$. **Diagonalizzabile $\iff k=0$** (e allora $A_0$ è già diagonale).

**B2.** Per quali $k$ è diagonalizzabile $A_k=\begin{bmatrix}k&0&0\\1&1&0\\0&0&1\end{bmatrix}$? Per $k=5$ trova $S$ e $D$.

> [!success]- Soluzione
> Triangolare inferiore: autovalori $k,1,1$.
> $A_k-I=\begin{bmatrix}k-1&0&0\\1&0&0\\0&0&0\end{bmatrix}$ ha rango $1$ per ogni $k$ ⇒ $m_g(1)=2$.
> - $k\neq1$: $m_a(1)=2=m_g$, e $\lambda=k$ è semplice ⇒ **diagonalizzabile**.
> - $k=1$: $m_a(1)=3>m_g=2$ ⇒ **non** diagonalizzabile.
>
> $k=5$: $W_1=\mathrm{span}\{(0,1,0),(0,0,1)\}$; $A-5I=\begin{bmatrix}0&0&0\\1&-4&0\\0&0&-4\end{bmatrix}$ ⇒ $z=0$, $x=4y$ ⇒ $W_5=\mathrm{span}\{(4,1,0)\}$.
> $S=\begin{bmatrix}4&0&0\\1&1&0\\0&0&1\end{bmatrix}$, $D=\mathrm{diag}(5,1,1)$.

**B3.** Calcola $A^n$ per $A=\begin{bmatrix}2&1\\1&2\end{bmatrix}$.

> [!success]- Soluzione
> tr $=4$, det $=3$ ⇒ $\lambda=1,3$. $W_1=\mathrm{span}\{(1,-1)\}$, $W_3=\mathrm{span}\{(1,1)\}$.
> $S=\begin{bmatrix}1&1\\-1&1\end{bmatrix}$, $D=\mathrm{diag}(1,3)$, $S^{-1}=\tfrac12\begin{bmatrix}1&-1\\1&1\end{bmatrix}$.
> $$A^n=S\,\mathrm{diag}(1,3^n)\,S^{-1}=\frac12\begin{bmatrix}3^n+1&3^n-1\\3^n-1&3^n+1\end{bmatrix}.$$
> Prova $n=1$: $\tfrac12\begin{bmatrix}4&2\\2&4\end{bmatrix}=A$ ✓.

**B4.** $A=\begin{bmatrix}1&1\\0&1\end{bmatrix}$ e $I_2$ sono simili?

> [!success]- Soluzione
> Stesso $p=(1-\lambda)^2$, ma **no**: $S^{-1}I_2S=I_2$ per ogni $S$, quindi l'unica matrice simile a $I_2$ è $I_2$. (Oppure: $A$ non è diagonalizzabile, $m_g(1)=1$, e $I_2$ sì.)

**B5.** $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$ e $B=\begin{bmatrix}1&0\\0&4\end{bmatrix}$ sono simili?

> [!success]- Soluzione
> tr $A=5$ = tr $B$, ma $\det A=-2\neq4=\det B$ ⇒ polinomi caratteristici diversi ⇒ **non** simili (Teorema 2).

**B6.** Risolvi $y_1'=y_2$, $y_2'=-2y_1+3y_2$ con $\underline y(0)=(1,0)$.

> [!success]- Soluzione
> $A=\begin{bmatrix}0&1\\-2&3\end{bmatrix}$: tr $=3$, det $=2$ ⇒ $\lambda=1,2$. $W_1=\mathrm{span}\{(1,1)\}$, $W_2=\mathrm{span}\{(1,2)\}$.
> $S=\begin{bmatrix}1&1\\1&2\end{bmatrix}$, $S^{-1}=\begin{bmatrix}2&-1\\-1&1\end{bmatrix}$, $S^{-1}\underline y_0=(2,-1)$.
> $$\underline y(t)=S\begin{bmatrix}2e^t\\-e^{2t}\end{bmatrix}=\begin{bmatrix}2e^t-e^{2t}\\2e^t-2e^{2t}\end{bmatrix}.$$
> Verifica: $y_1'=2e^t-2e^{2t}=y_2$ ✓; $y_2'=2e^t-4e^{2t}=-2y_1+3y_2$ ✓; $\underline y(0)=(1,0)$ ✓.

---

## Parte C — Esercitazione del 25/11

Fonte: appunti a mano [[Drawing 2026-11-25 15.31.24.excalidraw|esercitazione del 25/11]]. Ho corretto o completato i punti segnati con ⚠.

### C0. Richiami usati nell'esercitazione
- $A\sim B$ ($A$ **simile** a $B$) $\iff$ esiste $P$ con $\det P\ne0$ e $P^{-1}AP=B$.
- $A$ diagonalizzabile $\iff$ $A\sim\Delta$, con $\Delta$ diagonale.
- $A-\lambda I$ = **matrice caratteristica**; $\chi(\lambda)=\det(A-\lambda I)$ = **polinomio caratteristico**; $\chi(\lambda)=0$ = **equazione caratteristica**. Le sue radici sono gli autovalori, e il loro insieme è lo **spettro** $\mathrm{spec}\,A$.
- $\det A=\prod\lambda_i$ e $\mathrm{tr}A=\sum\lambda_i$.
- $\bar\lambda$ è **regolare** $\iff$ $m_a(\bar\lambda)=m_g(\bar\lambda)$, dove $m_g(\bar\lambda)=n-\mathrm{rk}(A-\bar\lambda I)$. $A$ è diagonalizzabile $\iff$ tutti gli autovalori sono regolari. Gli autovalori semplici sono sempre regolari.

**Simili o no? I tre casi.**
1. $A$ e $B$ entrambe diagonalizzabili **con gli stessi autovalori** (contati con molteplicità) ⇒ $A\sim\Delta\sim B$, quindi $A\sim B$ (la similitudine è transitiva). ⚠ Negli appunti manca "con gli stessi autovalori": senza, è falso. Esempio: $\mathrm{diag}(1,2)\not\sim\mathrm{diag}(1,3)$.
2. Una diagonalizzabile e l'altra no ⇒ $A\not\sim B$. Se fossero simili, anche l'altra sarebbe simile a $\Delta$.
3. Nessuna delle due diagonalizzabile ⇒ **nessuna conclusione immediata**. Si controllano le condizioni necessarie: stesso $\chi$ (quindi stessi $\det$, $\mathrm{tr}$, autovalori) e stesso $\mathrm{rk}(A-\lambda I)$ per ogni autovalore. Se una di queste fallisce, non sono simili.

### C1. Polinomio caratteristico di una 2×2
$A=\begin{bmatrix}2&1\\3&5\end{bmatrix}$: $\chi(\lambda)=(2-\lambda)(5-\lambda)-3=\lambda^2-7\lambda+7$.
Scorciatoia per le $2\times2$: $\chi(\lambda)=\lambda^2-(\mathrm{tr}A)\lambda+\det A=\lambda^2-7\lambda+(10-3)$ ✓.

### C2. Spettro da informazioni indirette ($A\in M_2(\mathbb R)$)
**(a)** $|A-2I|=|A-I|=0$. Allora $\chi(2)=\chi(1)=0$, e un polinomio di grado 2 ha al massimo 2 radici: $\mathrm{spec}\,A=\{1,2\}$.

**(b)** $|I-A|=4$ e $|4I-A|=1$. Trova $\mathrm{spec}\,A$.
> [!success]- Soluzione
> Usa $|\alpha M|=\alpha^n|M|$ con $\alpha=-1$, $n=2$: $|I-A|=(-1)^2|A-I|$. Quindi $\chi(1)=4$ e $\chi(4)=1$.
> Per $n=2$, $\chi(\lambda)=\lambda^2+p\lambda+q$:
> $$\begin{cases}1+p+q=4\\16+4p+q=1\end{cases}\Rightarrow 3p=-18,\quad p=-6,\quad q=9.$$
> $\chi(\lambda)=\lambda^2-6\lambda+9=(\lambda-3)^2$, quindi $\mathrm{spec}\,A=\{3,3\}$: autovalore $3$ con $m_a=2$.
> Diagonalizzabile? Solo se $m_g(3)=2$, cioè $A-3I=0$, cioè $A=3I$. Con i soli dati non si può dire.

### C3. Endomorfismo con $f^2+f=0$
Se $f\in\mathrm{End}(V)$ e $f^2+f=0$ (cioè $f(f(\underline v))+f(\underline v)=\underline0$ per ogni $\underline v$), allora $\mathrm{spec}\,f\subseteq\{0,-1\}$.

*Dim.* Sia $f(\bar{\underline v})=\bar\lambda\bar{\underline v}$ con $\bar{\underline v}\ne\underline0$. Allora
$$\underline0=(f^2+f)(\bar{\underline v})=f(\bar\lambda\bar{\underline v})+\bar\lambda\bar{\underline v}=\bar\lambda^2\bar{\underline v}+\bar\lambda\bar{\underline v}=\bar\lambda(\bar\lambda+1)\bar{\underline v}.$$
Siccome $\bar{\underline v}\ne\underline0$: $\bar\lambda(\bar\lambda+1)=0$, cioè $\bar\lambda=0$ oppure $\bar\lambda=-1$. $\blacksquare$

> [!tip] Schema generale
> Se $p(f)=0$ per un polinomio $p$, ogni autovalore soddisfa $p(\lambda)=0$. Esempi: $f^2=f$ (proiezione) dà $\lambda\in\{0,1\}$; $f^2=\mathrm{id}$ (involuzione) dà $\lambda\in\{1,-1\}$.

### C4. Esercizio completo 3×3
$A=\begin{bmatrix}0&6&0\\1&0&1\\1&0&1\end{bmatrix}$. (i) $\mathrm{spec}\,A$; (ii) autospazi; (iii) $A$ è diagonalizzabile?

> [!success]- Soluzione
> **(i)** Sviluppo lungo la prima riga:
> $$\chi(\lambda)=-\lambda\begin{vmatrix}-\lambda&1\\0&1-\lambda\end{vmatrix}-6\begin{vmatrix}1&1\\1&1-\lambda\end{vmatrix}=\lambda^2(1-\lambda)+6\lambda=-\lambda(\lambda^2-\lambda-6)=-\lambda(\lambda-3)(\lambda+2).$$
> $\mathrm{spec}\,A=\{0,3,-2\}$. Controllo: $\mathrm{tr}A=1=0+3-2$ ✓, $\det A=0$ ✓ (due righe uguali).
>
> **(iii)** Tre autovalori distinti, tutti semplici e quindi regolari: **sì**.
>
> **(ii)**
> - $\lambda=0$: $6y=0$, $x+z=0$, quindi $E_0=\langle(-1,0,1)\rangle$.
> - $\lambda=3$: $-3x+6y=0$, $x-2z=0$, quindi $x=2y$, $z=y$, e $E_3=\langle(2,1,1)\rangle$.
> - $\lambda=-2$: $2x+6y=0$, $x+3z=0$, quindi $x=-3y$, $z=y$, e $E_{-2}=\langle(-3,1,1)\rangle$. (⚠ negli appunti è scritto $E_2$.)
>
> Con $P=\begin{bmatrix}-1&-3&2\\0&1&1\\1&1&1\end{bmatrix}$ (colonne nell'ordine $E_0,E_{-2},E_3$) si ha $P^{-1}AP=\Delta=\mathrm{diag}(0,-2,3)$.
> Il diagramma del cambio di base: $(\mathbb R^3,e)\xrightarrow{A}(\mathbb R^3,e)$ in alto, $(\mathbb R^3,\mathcal B)\xrightarrow{\Delta}(\mathbb R^3,\mathcal B)$ in basso, collegati da $P$ e $P^{-1}$. Quindi $\Delta=P^{-1}AP$.

### C5. Diagonalizzabilità con parametro
$A=\begin{bmatrix}-5&0&6\\k&1&-3\\-9&0&10\end{bmatrix}$, $k\in\mathbb R$. (i) autovalori; (ii) per quali $k$ è diagonalizzabile; (iii) $P$ con $P^{-1}AP=\Delta$.

> [!success]- Soluzione
> **(i)** La seconda colonna ha un solo elemento non nullo: sviluppo lungo di essa.
> $$\chi(\lambda)=(1-\lambda)\begin{vmatrix}-5-\lambda&6\\-9&10-\lambda\end{vmatrix}=(1-\lambda)(\lambda^2-5\lambda+4)=(4-\lambda)(1-\lambda)^2.$$
> $\mathrm{spec}\,A=\{4,1,1\}$. Nota: $\chi$ non dipende da $k$.
>
> **(ii)** $\lambda=4$ è semplice, quindi regolare. $\lambda=1$ ha $m_a=2$: serve $m_g(1)=3-\mathrm{rk}(A-I)=2$, cioè $\mathrm{rk}(A-I)=1$.
> $$A-I=\begin{bmatrix}-6&0&6\\k&0&-3\\-9&0&9\end{bmatrix}.$$
> Le righe 1 e 3 sono proporzionali. Il minore $\begin{vmatrix}-6&6\\k&-3\end{vmatrix}=18-6k$ è $\ne0$ $\iff$ $k\ne3$.
> - $k\ne3$: $\mathrm{rk}=2$, $m_g(1)=1<2$, **non** diagonalizzabile.
> - $k=3$: tutte le righe proporzionali a $(1,0,-1)$, $\mathrm{rk}=1$, $m_g(1)=2$: **diagonalizzabile**.
>
> **(iii)** con $k=3$:
> - $\lambda=4$: $A-4I=\begin{bmatrix}-9&0&6\\3&-3&-3\\-9&0&6\end{bmatrix}$ dà $z=\tfrac32x$ e $y=x-z=-\tfrac12x$. Con $x=2$: $E_4=\langle(2,-1,3)\rangle$. (⚠ Negli appunti la prima componente è tagliata; $(-2,1,-3)$ va bene uguale.)
> - $\lambda=1$: $x-z=0$, $y$ libera: $E_1=\langle(0,1,0),(1,0,1)\rangle$.
>
> $P=\begin{bmatrix}2&0&1\\-1&1&0\\3&0&1\end{bmatrix}$ e $\Delta=\mathrm{diag}(4,1,1)$.
> ⚠ Negli appunti c'è scritto $\mathrm{diag}(1,4,1)$: l'ordine degli autovalori in $\Delta$ **deve** seguire l'ordine delle colonne di $P$.
> Verifica: $A(2,-1,3)^T=(-10+18,\ 6-1-9,\ -18+30)^T=(8,-4,12)^T=4\,(2,-1,3)^T$ ✓.

### C6. Possono rappresentare lo stesso endomorfismo?
$A=\begin{bmatrix}1&0&-1\\1&-1&h\\0&0&1\end{bmatrix}$ e $B=\begin{bmatrix}h&-1&0\\-1&1&h\\0&0&1\end{bmatrix}$. Per quali $h$ possono rappresentare lo stesso endomorfismo in basi diverse, cioè essere simili?

> [!success]- Soluzione
> Condizione necessaria: $\chi_A=\chi_B$.
> - $\chi_A=(1-\lambda)\begin{vmatrix}1-\lambda&0\\1&-1-\lambda\end{vmatrix}=-(1-\lambda)^2(1+\lambda)=-\lambda^3+\lambda^2+\lambda-1$.
>   ⚠ Negli appunti c'è $-\lambda^3-\lambda^2+\dots$: il segno di $\lambda^2$ è sbagliato. La tabella dei coefficienti, invece, è giusta.
> - $\chi_B=(1-\lambda)\big[(h-\lambda)(1-\lambda)-1\big]=-\lambda^3+(h+2)\lambda^2-2h\lambda+(h-1)$.
>
> Confronto dei coefficienti:
>
> | | $\lambda^3$ | $\lambda^2$ | $\lambda$ | $1$ |
> |---|---|---|---|---|
> | $\chi_A$ | $-1$ | $1$ | $1$ | $-1$ |
> | $\chi_B$ | $-1$ | $h+2$ | $-2h$ | $h-1$ |
>
> - $\lambda^2$: $h+2=1$, quindi $h=-1$.
> - $\lambda$: $-2h=1$, quindi $h=-\tfrac12$.
> - $1$: $h-1=-1$, quindi $h=0$.
>
> Le tre condizioni sono incompatibili. ⚠ Gli appunti si fermano a $h=-1$, ma bisogna controllare **tutti** i coefficienti.
> **Risposta: per nessun $h$.** Controllo più veloce: $\mathrm{tr}A=1$ e $\mathrm{tr}B=h+2$ danno $h=-1$; ma allora $\det A=-1$ e $\det B=(h-1)\cdot1=-2$ (sviluppo lungo la 3ª riga). Diversi.

---

## Parte D — Esercitazione del 02/12

Fonte: appunti a mano [[Drawing 2026-12-02 15.41.32.excalidraw|esercitazione del 02/12]].

### D1. Diagonalizzabile? Autovalori distinti
$A=\begin{bmatrix}1&0&-2\\3&2&0\\0&2&6\end{bmatrix}$. (i) $A$ è diagonalizzabile? (ii) Se sì, trovare $\Delta$ e la matrice di passaggio.

> [!success]- Soluzione
> $$p_A(\lambda)=\det(A-\lambda I)=-\lambda(\lambda-4)(\lambda-5)\quad\Rightarrow\quad\mathrm{Spec}A=\{0,4,5\}.$$
> Tre autovalori **distinti** in $M_3$: ognuno ha $m_a=m_g=1$, quindi $A$ è diagonalizzabile (basta questo, non serve calcolare i ranghi).
>
> Autospazi (non svolti negli appunti, aggiunti):
> - $E_0=\ker A=\langle(2,-3,1)^T\rangle$;
> - $E_4=\ker(A-4I)=\langle(2,3,-3)^T\rangle$;
> - $E_5=\ker(A-5I)=\langle(1,1,-2)^T\rangle$.
>
> $$P=\begin{bmatrix}2&2&1\\-3&3&1\\1&-3&-2\end{bmatrix},\qquad \Delta=P^{-1}AP=\mathrm{diag}(0,4,5).$$
> Verifica su $E_5$: $A(1,1,-2)^T=(1+4,\ 3+2,\ 2-12)^T=(5,5,-10)^T=5\,(1,1,-2)^T$ ✓.

### D2. Base di autovettori, matrice in quella base, nucleo e immagine
$A=\begin{bmatrix}1&2&1\\0&1&0\\0&-2&0\end{bmatrix}$, $f_A:\mathbb R^3\to\mathbb R^3$, $f_A(\underline x)=A\underline x$. Trovare:
(i) una base $\mathcal B=\{\underline b_1,\underline b_2,\underline b_3\}$ di autovettori; (ii) $M_{\mathcal B}^{\mathcal B}(f_A)$; (iii) basi di $\ker f_A$ e $\mathrm{Im}\,f_A$.

> [!success]- Soluzione
> **Spettro.** Sviluppo lungo la 1ª colonna: $p_A(\lambda)=(1-\lambda)\big[(1-\lambda)(-\lambda)-0\big]=-\lambda(1-\lambda)^2$, quindi $\mathrm{Spec}A=\{0,1,1\}$.
>
> **Regolarità di $\lambda=1$.** $m_a(1)=2$;
> $$A-I=\begin{bmatrix}0&2&1\\0&0&0\\0&-2&-1\end{bmatrix},\quad \mathrm{rk}(A-I)=1\ \Rightarrow\ m_g(1)=3-1=2.$$
> $m_a=m_g$ per ogni autovalore ⇒ $A$ diagonalizzabile.
>
> **Autospazi.**
> - $E_0$: $A\underline x=\underline0$ dà $y=0$ e $x+z=0$, quindi $E_0=\langle(-1,0,1)^T\rangle$.
> - $E_1$: $2y+z=0$, cioè $z=-2y$ con $x$ libero, quindi $E_1=\langle(1,0,0)^T,(0,1,-2)^T\rangle$.
>   ⚠ Negli appunti c'è $(0,1,2)$: il segno corretto è $(0,1,-2)$, perché $2y+z=0$.
>
> **(i)** $\mathcal B=\{(-1,0,1),\ (1,0,0),\ (0,1,-2)\}$.
>
> **(ii)** $f(\underline b_1)=\underline0=0\underline b_1+0\underline b_2+0\underline b_3$, $f(\underline b_2)=\underline b_2$, $f(\underline b_3)=\underline b_3$, quindi
> $$M_{\mathcal B}^{\mathcal B}(f_A)=\begin{bmatrix}0&0&0\\0&1&0\\0&0&1\end{bmatrix}.$$
> Diagramma: $(\mathbb R^3,\mathcal E)\xrightarrow{A}(\mathbb R^3,\mathcal E)$ in alto, $(\mathbb R^3,\mathcal B)\xrightarrow{M_{\mathcal B}^{\mathcal B}}(\mathbb R^3,\mathcal B)$ in basso, collegati da $P$ (colonne = $\underline b_i$):
> $$P=\begin{bmatrix}-1&1&0\\0&0&1\\1&0&-2\end{bmatrix},\qquad P^{-1}=\begin{bmatrix}0&2&1\\1&2&1\\0&1&0\end{bmatrix},\qquad P^{-1}AP=M_{\mathcal B}^{\mathcal B}(f_A).$$
> ($P^{-1}$ con i cofattori: $P^{-1}=\frac1{\det P}\,\mathrm{cof}(P)^T$, con $\det P=1$.)
>
> **(iii)** $A\underline x=\underline0\iff f(\underline x)=\underline0=0\cdot\underline x$: **l'autospazio di $0$ è il nucleo.**
> - $\ker f_A=E_0=\langle(-1,0,1)^T\rangle$.
> - $\mathrm{Im}\,f_A$: per nullità + rango ha dimensione $2$. Base: $\{f(\underline b_2),f(\underline b_3)\}=\{(1,0,0)^T,(0,1,-2)^T\}$, cioè $\mathrm{Im}\,f_A=E_1$. (Vale in generale per un endomorfismo diagonalizzabile: $\mathrm{Im}\,f$ è la somma degli autospazi degli autovalori non nulli.)

### D3. Potenze di una matrice
$A=\begin{bmatrix}5/2&-1\\3&-1\end{bmatrix}$. Calcolare $A^n$ per ogni $n\ge1$.

> [!success]- Soluzione
> **Idea.** Se $P^{-1}AP=\Delta=\mathrm{diag}(\lambda_1,\lambda_2)$, allora $A=P\Delta P^{-1}$ e
> $$A^n=\underbrace{(P\Delta P^{-1})(P\Delta P^{-1})\cdots(P\Delta P^{-1})}_{n\text{ volte}}=P\Delta^nP^{-1},\qquad \Delta^n=\mathrm{diag}(\lambda_1^n,\lambda_2^n).$$
> I $P^{-1}P$ interni si semplificano.
>
> $\mathrm{tr}A=\tfrac32$, $\det A=-\tfrac52+3=\tfrac12$, quindi $\lambda^2-\tfrac32\lambda+\tfrac12=0$ e $\lambda\in\{1,\tfrac12\}$.
> $E_1=\langle(2,3)^T\rangle$, $E_{1/2}=\langle(1,2)^T\rangle$.
> $$P=\begin{bmatrix}2&1\\3&2\end{bmatrix},\quad P^{-1}=\begin{bmatrix}2&-1\\-3&2\end{bmatrix},\quad \Delta^n=\begin{bmatrix}1&0\\0&2^{-n}\end{bmatrix}.$$
> $$\boxed{A^n=\begin{bmatrix}4-\dfrac3{2^n}&-2+\dfrac2{2^n}\\[2mm]6-\dfrac6{2^n}&-3+\dfrac4{2^n}\end{bmatrix}}$$
> Forma degli appunti (equivalente): $\begin{bmatrix}\frac{2^{n+2}-3}{2^n}&\frac{1-2^n}{2^{n-1}}\\\frac{3(2^n-1)}{2^{n-1}}&\frac{1-3\cdot2^{n-2}}{2^{n-2}}\end{bmatrix}$.
> Verifica con $n=1$: $\begin{bmatrix}4-\frac32&-2+1\\6-3&-3+2\end{bmatrix}=\begin{bmatrix}5/2&-1\\3&-1\end{bmatrix}$ ✓. Per $n\to\infty$: $A^n\to\begin{bmatrix}4&-2\\6&-3\end{bmatrix}$ (proiezione su $E_1$).

### D4. Similitudine tra matrici non diagonalizzabili
$A=\begin{bmatrix}1&2\\0&1\end{bmatrix}$, $B=\begin{bmatrix}1&0\\1&1\end{bmatrix}$. $A\sim B$? Se sì, trovare $P$ con $P^{-1}AP=B$.

> [!success]- Soluzione
> **Invarianti.** Entrambe hanno $\mathrm{Spec}=\{1,1\}$, $m_a(1)=2$ e
> $$A-I=\begin{bmatrix}0&2\\0&0\end{bmatrix},\quad B-I=\begin{bmatrix}0&0\\1&0\end{bmatrix},\quad \mathrm{rk}=1\Rightarrow m_g(1)=2-1=1.$$
> $\lambda=1$ non è regolare: **nessuna delle due è diagonalizzabile**. Non si può passare per una diagonale comune: si cerca $P$ direttamente.
>
> **Sistema.** $P^{-1}AP=B\iff AP=PB$ con $\det P\ne0$. Sia $P=\begin{bmatrix}a&b\\c&d\end{bmatrix}$:
> $$AP=\begin{bmatrix}a+2c&b+2d\\c&d\end{bmatrix},\qquad PB=\begin{bmatrix}a+b&b\\c+d&d\end{bmatrix}.$$
> Confronto: $a+2c=a+b\Rightarrow b=2c$; $b+2d=b\Rightarrow d=0$; $c=c+d$ ✓.
> $$P=\begin{bmatrix}a&2c\\c&0\end{bmatrix},\qquad \det P=-2c^2\ne0\iff c\ne0.$$
> **Sì, $A\sim B$.** Per esempio $a=0$, $c=1$: $P=\begin{bmatrix}0&2\\1&0\end{bmatrix}$.

> [!tip] Morale
> Stesso polinomio caratteristico **e** stesse $m_g$ sono necessari per la similitudine. Per matrici $2\times2$ non diagonalizzabili con lo stesso autovalore doppio bastano anche (sono entrambe simili al blocco $\begin{bmatrix}1&1\\0&1\end{bmatrix}$).

---

## Esercizi assegnati dal docente (p. 46)
ALG (Mauri–Schlesinger): 6.1, 6.3, 6.4 · 6.5, 6.6, 6.7 · 6.8, 6.13, 6.14, 6.15, 6.17, 6.18, 6.24.
