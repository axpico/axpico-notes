---
tags:
  - geometria-algebra-lineare
  - quadriche
  - coniche
  - forme-quadratiche
---
# Quadriche e coniche — forme canoniche e classificazione

Fonte: [[15 Quadriche.pdf|Lezione 15]] (manoscritto, 62 pp.; i numeri di pagina sono quelli scritti sul PDF, 1–57), [[15 Quadriche parte 2.pdf|parte 2]] (pp. 58–77, §§8–10) e [[15 Quadriche parte 3.pdf|parte 3]] (pp. 78–125, §§11–14). Le sezioni 8–15 sono le parti 2 e 3: classificazione in $\mathbb R^3$.
Prerequisiti: [[Forme quadratiche e criterio di Sylvester]] (matrice associata, segno), [[Gram-Schmidt, matrici ortogonali e teorema spettrale]] ($A=QDQ^T$), [[Isometrie, orientazione, complemento ortogonale e prodotto vettoriale]] (isometrie = matrici ortogonali).

## 0. L'idea in parole povere

Una quadrica è il luogo degli zeri di un polinomio di **secondo grado**. Nel piano sono le **coniche** (ellissi, iperboli, parabole), nello spazio superfici come la sfera o l'ellissoide.

Il problema: un'equazione come $57x^2+43y^2+48xy+50z^2=900$ non dice a colpo d'occhio che figura è. La ricetta è sempre la stessa:
1. **trasla** l'origine nel centro: sparisce la parte lineare;
2. **ruota** gli assi lungo gli autovettori di $A$ (teorema spettrale): sparisce il termine misto $xy$;
3. leggi la figura dai **segni** degli autovalori e del termine noto.

## 1. Definizione (pp. 1–6)

**Def.** Una **(iper)superficie quadrica** è un insieme
$$S=\{\underline x\in\mathbb R^n:\ p(\underline x)=0\},\qquad p(\underline x)=\sum_{i,j}a_{ij}x_ix_j+2\sum_ib_ix_i+c,$$
con $a_{ij}=a_{ji}$ e $A=[a_{ij}]\ne0$. In forma matriciale:
$$\boxed{p(\underline x)=\underline x^TA\underline x+2\,\underline x^T\underline b+c}\qquad A=A^T.$$
- $\underline x^TA\underline x$ = parte quadratica (forma quadratica), $2\underline x^T\underline b$ = parte lineare, $c$ = termine noto.
- Attenzione al **2**: per $x^2+y^2+2x$ si ha $\underline b=(1,0)$, non $(2,0)$. E il termine misto $xy$ si divide a metà: $a_{12}=a_{21}=\frac12$.
- "Iper": in $\mathbb R^n$ ha dimensione $n-1$. Per $n=3$ superficie, per $n=2$ curva (**conica**: intersezione di un piano con un cono).

**Esempi.**
- $x^2+y^2+z^2+2(x-z)-2=0\iff(x+1)^2+y^2+(z-1)^2=4$: sfera di centro $(-1,0,1)$ e raggio $2$.
- $x^2+y^2+z^2=0$ è un solo punto; $x^2+y^2+z^2+1=0$ è **vuota**.

**Fatto (coniche).** Ogni conica non vuota è un'ellisse (o circonferenza, o punto), un'iperbole (o due rette incidenti) o una parabola (o due rette parallele). La parabola sta "sulla frontiera" tra ellissi e iperboli.

## 2. Classificazione affine e metrica (pp. 7–11)

Si cambia riferimento con $\underline y=M(\underline x-\underline x_0)$, $M$ invertibile.
- **Classificazione affine**: $M$ qualsiasi invertibile. Si possono anche "stirare" gli assi: tutte le ellissi diventano $x^2+y^2=1$.
- **Classificazione metrica**: $M$ **ortogonale** (isometria: traslazione + rotazione/riflessione). Lunghezze e angoli si conservano: un'ellisse resta $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ con i suoi semiassi.

## 3. Quadriche a centro (pp. 11–17)

**Def.** $\underline x_0$ è un **centro** di $S$ se
$$\boxed{A\underline x_0=-\underline b}$$
$S$ è **a centro** se ha almeno un centro.

**Perché "centro".** Con $\underline y=\underline x-\underline x_0$ e $A\underline x_0=-\underline b$ (usando $A=A^T$):
$$\underline x^TA\underline x+2\underline x^T\underline b+c=\underline y^TA\underline y+\tilde c,\qquad\tilde c=c-\underline x_0^TA\underline x_0=c+\underline x_0^T\underline b.$$
La parte lineare sparisce. Allora $\underline y\in S\iff-\underline y\in S$: $S$ è simmetrica rispetto a $\underline x_0$.

> [!tip] Calcolo veloce di $\tilde c$
> $\tilde c=p(\underline x_0)$: è il valore del polinomio nel centro.

**Esempi (pp. 13–17).**
- $x^2+y^2+2x=0$: $A=I$, $\underline b=(1,0)$, centro unico $(-1,0)$. Circonferenza di raggio 1.
- $x^2+y^2-2xy-2y-1=0$: $A=\begin{bmatrix}1&-1\\-1&1\end{bmatrix}$ singolare, $\underline b=(0,-1)$. Il sistema $x-y=0,\ -x+y=1$ è impossibile: **non a centro**. È una parabola: $(x-y)^2=2y+1$, cioè $y=-\frac12+\frac12(x-y)^2$.
  ⚠ Nel PDF c'è $y=\frac12+\dots$: il segno corretto è $-\frac12$.
- $x^2+y^2-2xy+2x-2y-3=0$: stesso $A$, $\underline b=(1,-1)$. Il sistema si riduce a $y=x+1$: **infiniti centri**. Infatti $(x-y+1)^2=4$, quindi $S$ è l'unione delle rette parallele $y=x-1$ e $y=x+3$; la retta dei centri $y=x+1$ sta in mezzo.

## 4. Forme canoniche con $A$ invertibile (pp. 18–24)

**Proposizione.** Sia $S:\ \underline x^TA\underline x+2\underline x^T\underline b+c=0$ con $A$ **invertibile** (nessun autovalore nullo). Allora:
1. $S$ ha un **unico centro** $\underline x_0=-A^{-1}\underline b$;
2. **forma canonica metrica**: $\ \lambda_1z_1^2+\dots+\lambda_nz_n^2+\tilde c=0$, con $\lambda_i$ autovalori di $A$;
3. **forma canonica affine**: $\ w_1^2+\dots+w_k^2-(w_{k+1}^2+\dots+w_n^2)+\hat c=0$, con $\hat c\in\{-1,0\}$.

**Dimostrazione (traccia).**
- (1) $A\underline x=-\underline b$ ha soluzione unica.
- (2) Traslo nel centro: $\underline y^TA\underline y+\tilde c=0$. Per il teorema spettrale $A=QDQ^T$ con $Q$ ortogonale (colonne = base ortonormale di autovettori). Con $\underline y=Q\underline z$:
$$\underline y^TA\underline y=\underline z^TQ^TQDQ^TQ\underline z=\underline z^TD\underline z=\sum_i\lambda_iz_i^2.$$
- (3) Se $\tilde c\ne0$ divido per $-\tilde c$ e pongo $w_i=\sqrt{|\lambda_i/\tilde c|}\,z_i$; se $\tilde c=0$ pongo $w_i=\sqrt{|\lambda_i|}\,z_i$. Poi riordino mettendo prima i coefficienti positivi.

> [!important] Ricetta (caso $A$ invertibile)
> 1. Scrivi $A$, $\underline b$, $c$ (attenzione ai fattori $\frac12$ e $2$).
> 2. Centro: risolvi $A\underline x_0=-\underline b$. Poi $\tilde c=p(\underline x_0)$.
> 3. Autovalori di $A$ (e, se servono gli assi, autovettori normalizzati → $Q$).
> 4. Forma metrica $\sum\lambda_iz_i^2+\tilde c=0$ e lettura dei segni (vedi §6).

## 5. Esempi svolti (pp. 25–42)

### Es. 1 — $xy=1$ (pp. 25–27)
Già centrata. $A=\begin{bmatrix}0&\frac12\\\frac12&0\end{bmatrix}$, $p_A(\lambda)=\lambda^2-\frac14$, autovalori $\pm\frac12$.
- $E_{1/2}=\mathrm{span}\{\frac1{\sqrt2}(1,1)\}$, $E_{-1/2}=\mathrm{span}\{\frac1{\sqrt2}(1,-1)\}$: gli assi sono le bisettrici.
- Forma metrica: $\frac12z_1^2-\frac12z_2^2-1=0$. Forma affine ($w_i=z_i/\sqrt2$): $w_1^2-w_2^2-1=0$. **Iperbole** (equilatera, ruotata di $45°$).

> [!warning] Nota sul PDF
> Il manoscritto scrive $A$ con $-\frac12$ fuori diagonale, che corrisponde a $xy=-1$. Per $xy=1$ va $+\frac12$; gli autovalori $\pm\frac12$ non cambiano, si scambiano solo gli autospazi. La conclusione (iperbole) è la stessa.

```desmos-graph
left=-4; right=4;
top=4; bottom=-4;
---
xy=1
y=x|hidden
y=-x
```
*(L'iperbole $xy=1$; gli assi di simmetria sono le bisettrici, autovettori di $A$.)*

### Es. 2 — quali sono non vuote? (pp. 28–35)
**$S_1:\ x^2+y^2+xy+2x+3y+4=0$.**
- $A=\begin{bmatrix}1&\frac12\\\frac12&1\end{bmatrix}$, $\det A=\frac34\ne0$; $\underline b=(1,\frac32)$.
- Centro $\left(-\frac13,-\frac43\right)$, $\tilde c=p(\underline x_0)=\frac53$.
- Autovalori $\frac12,\frac32$. Forma metrica $\frac12z_1^2+\frac32z_2^2+\frac53=0$: tutto positivo ⇒ **$S_1=\emptyset$**.

**$S_2:\ x^2+y^2+3xy+2x+y+2=0$.**
- Parte quadratica **indefinita**: su $y=-x$ vale $-x^2<0$, su $y=0$ vale $x^2>0$. Autovalori di segno opposto ($\frac52$ e $-\frac12$).
- Centro $\left(\frac15,-\frac45\right)$, $\tilde c=\frac95\ne0$. Forma affine $w_1^2-w_2^2-1=0$: **iperbole**, non vuota.

**$S_3:\ x^2+y^2+xy-x+2y-2=0$.**
- Stessa $A$ di $S_1$ (autovalori $\frac12,\frac32$). Centro $\left(\frac43,-\frac53\right)$, $\tilde c=-\frac{13}3$.
- Forma metrica $\frac12z_1^2+\frac32z_2^2-\frac{13}3=0$: **ellisse** con semiassi $\sqrt{26/3}$ e $\sqrt{26/9}$. Forma affine $w_1^2+w_2^2-1=0$.

```desmos-graph
left=-4; right=5;
top=3; bottom=-5;
---
x^2+y^2+3xy+2x+y+2=0
x^2+y^2+xy-x+2y-2=0
(\frac{1}{5},-\frac{4}{5})|label:centro S2
(\frac{4}{3},-\frac{5}{3})|label:centro S3
```
*($S_2$ iperbole e $S_3$ ellisse; $S_1$ è vuota e non compare.)*

### Es. 3 — ellissoide $57x^2+43y^2+48xy+50z^2=900$ (pp. 35–42)
Trovare gli estremi dei semiassi.
- Già centrato. $A=\begin{bmatrix}57&24&0\\24&43&0\\0&0&50\end{bmatrix}$, $p_A=(50-\lambda)\big[(\lambda-50)^2-25^2\big]$ ⇒ $\lambda\in\{25,50,75\}$.
- $u_1=\left(\frac35,-\frac45,0\right)$ ($\lambda=25$), $u_2=(0,0,1)$ ($\lambda=50$), $u_3=\left(\frac45,\frac35,0\right)$ ($\lambda=75$; si può prendere $\pm u_1\times u_2$).
- $Q=[u_1|u_2|u_3]$. Forma metrica: $25z_1^2+50z_2^2+75z_3^2=900$, cioè
$$\frac{z_1^2}{6^2}+\frac{z_2^2}{(3\sqrt2)^2}+\frac{z_3^2}{(2\sqrt3)^2}=1.$$
- Semiassi $6,\ 3\sqrt2,\ 2\sqrt3$. Estremi in coordinate originali ($\underline x=Q\underline z$):
$$P_1=6u_1=\left(\tfrac{18}5,-\tfrac{24}5,0\right),\quad P_2=3\sqrt2\,u_2=(0,0,3\sqrt2),\quad P_3=2\sqrt3\,u_3=\left(\tfrac{8\sqrt3}5,\tfrac{6\sqrt3}5,0\right).$$
- Controllo: tutti e tre soddisfano l'equazione (danno $900$) ✓.

> [!tip] Regola pratica
> Semiasse lungo l'autovettore $u_i$: $\ \sqrt{|\tilde c/\lambda_i|}$. Autovalore **più piccolo** ⇒ semiasse **più lungo**.

## 6. Classificazione delle coniche (pp. 43–49)

### Caso I — $A$ invertibile: forma $\lambda_1x^2+\lambda_2y^2+c=0$

| Caso | Condizione | $S$ |
|---|---|---|
| Ia | $\lambda_1,\lambda_2,c$ stesso segno, $c\ne0$ | $\emptyset$ |
| Ib | $\lambda_1,\lambda_2$ stesso segno, $c=0$ | un punto (il centro) |
| Ic | $\lambda_1,\lambda_2$ stesso segno, $c$ segno opposto | **ellisse**, semiassi $\sqrt{|c/\lambda_1|},\sqrt{|c/\lambda_2|}$ |
| Id | $\lambda_1\lambda_2<0$, $c=0$ | due rette incidenti $y=\pm\sqrt{|\lambda_1/\lambda_2|}\,x$ |
| Ie | $\lambda_1\lambda_2<0$, $c\ne0$ | **iperbole**, asintoti = le rette di Id |

In Ie (es. $\lambda_1>0>\lambda_2$, $c<0$): $x=\pm\alpha\sqrt{1+(y/\beta)^2}$ con $\alpha=\sqrt{|c/\lambda_1|}$, $\beta=\sqrt{|c/\lambda_2|}$. Poiché $\sqrt{1+u^2}\approx|u|$ per $|u|$ grande, i due rami si avvicinano alle rette di Id.

```desmos-graph
left=-4; right=4;
top=3; bottom=-3;
---
x^2-2y^2=1
x^2-2y^2=0
x^2-2y^2=-1
```
*(Ie/Id con $\lambda_1=1$, $\lambda_2=-2$: per $c<0$ e $c>0$ due iperboli coniugate, per $c=0$ le loro asintoti.)*

### Caso II — $A$ singolare ($\lambda_1=\lambda\ne0$, $\lambda_2=0$)
- **IIa — a centro.** Nel centro e nella base di autovettori: $\lambda x^2+c=0$.
  - $c\lambda>0$: $\emptyset$; $\ c=0$: la retta $x=0$ (doppia); $\ c\lambda<0$: due rette parallele $x=\pm\sqrt{|c/\lambda|}$.
- **IIb — non a centro.** Nella base di autovettori: $\lambda x^2+2ax+2by+c=0$ con $b\ne0$. Completando il quadrato ($\tilde x=x+\frac a\lambda$):
$$\lambda\tilde x^2+2b\,y+\tilde c=0\ \Longrightarrow\ y=-\frac{\tilde c}{2b}-\frac{\lambda}{2b}\tilde x^2:\quad\textbf{parabola}.$$

> [!important] Riassunto pratico (coniche)
> - $\det A>0$: ellisse, punto o vuoto (dipende dal segno di $\tilde c$).
> - $\det A<0$: iperbole o due rette incidenti ($\tilde c=0$).
> - $\det A=0$: parabola (se non ha centro) oppure rette parallele / una retta / vuoto.

## 7. Es. 4 — vertice e asse di una parabola (pp. 52–57)
$S:\ (x-y)^2+x+2y=0$.
- La parte quadratica $(x-y)^2$ si annulla su $y=x$ ⇒ $u_2=\frac1{\sqrt2}(1,1)$ genera l'autospazio di $0$; $u_1=\frac1{\sqrt2}(1,-1)$ quello di $\lambda=2$.
  (Questo trucco vale perché la forma è **semidefinita**: per una forma indefinita gli zeri non sono un autospazio.)
- Cambio $x=\frac{z_1+z_2}{\sqrt2}$, $y=\frac{z_2-z_1}{\sqrt2}$, cioè $z_1=\frac{x-y}{\sqrt2}$, $z_2=\frac{x+y}{\sqrt2}$:
$$2z_1^2-\tfrac{\sqrt2}2z_1+\tfrac{3\sqrt2}2z_2=0\iff\left(z_1-\tfrac{\sqrt2}8\right)^2-\tfrac1{32}+\tfrac{3\sqrt2}4z_2=0.$$
- Con $\tilde z_1=z_1-\frac{\sqrt2}8$: $\ \tilde z_2=\frac{\sqrt2}{48}-\frac{2\sqrt2}3\tilde z_1^2$. Vertice in $\tilde z_1=0$, $z_2=\frac{\sqrt2}{48}$; la parabola si apre verso $z_2$ decrescenti.
- In coordinate $x,y$:
$$\boxed{V=\left(\tfrac7{48},-\tfrac5{48}\right),\qquad\text{asse: }x-y=\tfrac14\iff y=x-\tfrac14}$$

```desmos-graph
left=-2; right=2;
top=1; bottom=-3;
---
(x-y)^2+x+2y=0
y=x-\frac{1}{4}
(\frac{7}{48},-\frac{5}{48})|label:V
```

## 8. Classificazione delle quadriche in $\mathbb R^3$ (parte 2, pp. 58–59)

Stessa idea delle coniche (§6), ora con $A$ $3\times3$ e autovalori $\lambda_1,\lambda_2,\lambda_3$. Tre casi:
- **Caso I**: $A$ invertibile (nessun autovalore nullo) ⇒ a centro (centro unico).
- **Caso II**: $\lambda=0$ è autovalore, ma la quadrica **è a centro**.
- **Caso III**: $\lambda=0$ è autovalore e la quadrica **non è a centro**.

Criterio per distinguere II da III (pp. 91, 97): sia $W_0=\ker A$ l'autospazio di $0$. Poiché $A$ è simmetrica, $\operatorname{im}A=W_0^\perp$. Allora
$$\boxed{\text{a centro}\iff A\underline x=-\underline b\text{ ha soluzione}\iff\underline b\in\operatorname{im}A=W_0^\perp\iff\langle\underline u,\underline b\rangle=0\ \ \forall\,\underline u\in W_0.}$$

## 9. Caso I — $A$ invertibile (parte 2, pp. 59–69)

Forma canonica metrica $\lambda_1\tilde z_1^2+\lambda_2\tilde z_2^2+\lambda_3\tilde z_3^2+c=0$ (dopo aver centrato; $c=\tilde c=p(\underline x_0)$).

**I.1 — autovalori dello stesso segno** (pp. 60–61)
- $c=0$: un **punto**. $c$ concorde con gli autovalori: $\emptyset$. $c$ discorde: **ellissoide** con semiassi $\sqrt{|c/\lambda_i|}$ lungo gli autovettori (vedi Es. 3 della parte 1).

**I.2 — autovalori di segni misti** (pp. 61–63)
Quadrica sempre non vuota. Scambiando variabili e moltiplicando per $-1$ si può supporre $\lambda_1>0>\lambda_2,\lambda_3$. Con $\tilde z_j=\sqrt{|\lambda_j|}\,z_j$ (non isometria, ma lineare):
$$\tilde z_1^2-(\tilde z_2^2+\tilde z_3^2)+c=0.$$
Il termine $\tilde z_2^2+\tilde z_3^2$ è il quadrato della distanza dall'asse $\tilde z_1$: la superficie si ottiene **ruotando attorno a $\tilde z_1$** la conica $\tilde z_1^2-\tilde z_2^2+c=0$ (analisi di §6, caso Ie/Id). Quindi:

| $c$ (con un solo autovalore $+$ e due $-$) | Superficie |
|---|---|
| $c=0$ | **cono** |
| $c>0$ | **iperboloide a una falda** |
| $c<0$ | **iperboloide a due falde** |

> [!tip] Regola
> Chiama "solitario" l'autovalore di segno diverso dagli altri due. $c$ concorde col solitario ⇒ una falda; discorde ⇒ due falde. (Es. del PDF a p. 63: $x^2-y^2-z^2+\frac32yz+c=0$, autovalori $1,-\frac74,-\frac14$.)

### Es. 5 (pp. 64–69)
- **(a)** $x^2-2y^2+z^2+2x=0$. Con $\tilde x=x+1$: $\tilde x^2-2y^2+z^2-1=0$. Solitario $-2$ (asse $y$), $c=-1$ concorde col solitario ⇒ **iperboloide di rotazione a una falda** (sezione $\tilde x^2-2y^2=1$, $\tilde x=\pm\sqrt{1+2y^2}$). Asse di rotazione: $x+1=z=0$, retta parallela all'asse $y$ per $(-1,0,0)$.
- **(b)** $2x^2-2y^2+z^2=0$: già canonica, $c=0$, autovalori $2,-2,1$ ⇒ **cono**. L'asse è l'autospazio del solitario ($-2$): l'asse $y$. Non è di rotazione: le sezioni $y=a$ sono ellissi $2x^2+z^2=2a^2$ con semiassi in rapporto $1:\sqrt2$.
  *(Def. dell'asse di un cono: retta $\ell$ tale che le sezioni con i piani $\perp\ell$ sono ellissi centrate su $\ell$.)*
- **(c)** $4x^2+y^2-z^2+1=0$: già canonica. Con $\tilde x=2x$ diventa $\tilde x^2+y^2-z^2+1=0$: solitario $-1$, $c=+1$ discorde ⇒ **iperboloide a due falde** ($z=\pm\sqrt{1+\tilde y^2}$ ruotata attorno a $z$). Nelle coordinate originali la superficie è "schiacciata" lungo $x$: **non di rotazione**.

## 10. Caso II — autovalore nullo, quadrica a centro (parte 2, pp. 70–77)

Ci si porta nel centro e in una base di autovettori con $\lambda_3=0$:
$$\lambda_1\tilde x^2+\lambda_2\tilde y^2+c=0\qquad(*)$$
$z$ non compare: la quadrica è l'unione delle **rette parallele all'asse $\tilde z$** (direzione di $W_0$) che passano per i punti della conica $(*)$ nel piano $(\tilde x,\tilde y)$. Non si possono avere tutti e tre gli autovalori nulli (grado 1). Casi (pp. 72–73):

| Autovalori non nulli | Conica $(*)$ | Quadrica |
|---|---|---|
| $\lambda_1,\lambda_2$ stesso segno | $\emptyset$ / punto / ellisse | $\emptyset$ / **retta** $\parallel\tilde z$ / **cilindro ellittico** |
| $\lambda_1,\lambda_2$ segni opposti | iperbole / due rette | **cilindro iperbolico** / **due piani incidenti** (lungo $\tilde z$) |
| uno solo (l'altro nullo) | $\emptyset$ / retta / due rette parallele | $\emptyset$ / **piano** / **due piani paralleli** |

### Es. 6 (pp. 74–77)
Parte quadratica $(x-y)^2+z^2$: $A=\begin{bmatrix}1&-1&0\\-1&1&0\\0&0&1\end{bmatrix}$, autovalori $1,2,0$, $W_0=\ker A=\mathrm{span}\{(1,1,0)\}$.
- $(x-y)^2+z^2+1=0$: $\emptyset$. $\ (x-y)^2+z^2=0$: la retta $x-y=z=0$.
- $(x-y)^2+z^2-1=0$: $c$ discorde ⇒ **cilindro ellittico**, generatrici $\parallel(1,1,0)$.
- **(b)** $(x-y)^2-z^2+1=0$: autovalori $-1,2,0$, $c\ne0$ ⇒ **cilindro iperbolico**, generatrici $\parallel(1,1,0)$.
- **(c)** $(x-y+2z)^2=0\iff x-y+2z=0$: un **piano**.
- **(d)** $(a_1x+b_1y+c_1z+d_1)(a_2x+b_2y+c_2z+d_2)=0$: l'unione di due piani qualsiasi.

## 11. Caso III — autovalore nullo, quadrica non a centro (parte 3, pp. 78–103)

Qui **non** si prova a centrare: si passa subito alla base ortonormale di autovettori, con $\lambda_3=0$:
$$\lambda_1x^2+\lambda_2y^2+2(b_1x+b_2y+b_3z)+c=0.$$

**III.1 — $\lambda_1,\lambda_2$ non nulli, stesso segno** (pp. 79–82). Si eliminano i termini lineari in $x,y$ con $\tilde x=x+\frac{b_1}{\lambda_1}$, $\tilde y=y+\frac{b_2}{\lambda_2}$: resta $\lambda_1\tilde x^2+\lambda_2\tilde y^2+2b_3\tilde z+\tilde c=0$ con $b_3\ne0$ (altrimenti sarebbe a centro). Con un cambio affine si arriva a $\hat z=\hat x^2+\hat y^2$: **paraboloide ellittico**.
- L'**asse** è una retta parallela a $W_0$. Un suo punto si trova risolvendo $A\underline x=-\underline b'$, con $\underline b'=\underline b-\langle\underline b,\underline u_3\rangle\underline u_3$ proiezione ortogonale di $\underline b$ su $W_0^\perp$ ($\underline u_3$ versore generatore di $W_0$; il PDF a p. 82 scrive $\|\underline u_3\|=0$, è $=1$).
- Le sezioni con piani $\perp W_0$ sono ellissi con semiassi in rapporto $|\lambda_2|^{1/2}:|\lambda_1|^{1/2}$.

**III.2 — $\lambda_1,\lambda_2$ segni opposti** (p. 89). Stesso schema, ma le sezioni $\perp W_0$ sono iperboli: **paraboloide iperbolico** (a sella), es. $z=y^2-x^2$.

**Osservazione (pp. 90–91).** Anche se non è a centro, traslando si può rendere $\underline b\in W_0$ (si annulla la sua proiezione su $W_0^\perp$). Vale anche nel Caso II.

**III.3 — $\lambda=0$ doppio, non a centro** (pp. 92–94). Si può supporre $\underline b\in W_0$. Sia $\underline u_1$ generatore dell'autospazio di $\lambda_1\ne0$, $\underline u_2=\underline b/\|\underline b\|$, $\underline u_3=\underline u_1\times\underline u_2$. Nelle coordinate $\tilde x,\tilde y,\tilde z$ rispetto a $\{\underline u_1,\underline u_2,\underline u_3\}$:
$$\lambda_1\tilde x^2+2\|\underline b\|\,\tilde y+\tilde c=0$$
(il PDF scrive $\|\underline b\|\tilde y$ senza il 2; l'Es. 8 conferma il 2). È una parabola nel piano $(\tilde x,\tilde y)$ e $\tilde z$ non compare ⇒ **cilindro parabolico**, con generatrici $\parallel\tilde z$.

### Es. 7 — asse e vertice di un paraboloide (pp. 83–88)
$(x+y)^2+z^2+2(x+z)=0$.
- $A=\begin{bmatrix}1&1&0\\1&1&0\\0&0&1\end{bmatrix}$, autovalori $1,2,0$; $W_0=\mathrm{span}\{v_3\}$, $v_3=(1,-1,0)$; $\underline b=(1,0,1)$.
- $\langle\underline b,v_3\rangle=1\ne0$ ⇒ $\underline b\notin W_0^\perp=\operatorname{im}A$ ⇒ **non a centro**; i non nulli $1,2$ hanno stesso segno ⇒ **paraboloide ellittico**.
- Direzione dell'asse: $v_3$. $\underline b=\tilde{\underline b}+\underline b'$ con $\tilde{\underline b}=\frac{\langle\underline b,v_3\rangle}{\|v_3\|^2}v_3=(\frac12,-\frac12,0)$, $\underline b'=(\frac12,\frac12,1)$.
- $A\underline x=-\underline b'\iff x+y=-\frac12,\ z=-1$: questa retta è l'**asse**.
- **Vertice** = asse $\cap$ quadrica: con $x+y=-\frac12$, $z=-1$ l'equazione diventa $\frac14+1+2(x-1)=0$, cioè $\frac54+2(x-1)=0\Rightarrow x=\frac38$, poi $y=-\frac78$:
$$\boxed{V=\left(\tfrac38,-\tfrac78,-1\right)}$$

### Es. 8 — classificazione completa (pp. 94–103)
$(x+y+z)^2-12y+7=0$.
- $A=\begin{bmatrix}1&1&1\\1&1&1\\1&1&1\end{bmatrix}$ ha rango $1$ ⇒ $\dim\ker A=2$: $\lambda=0$ **doppio**, l'altro autovalore è $3$ (traccia), $W_{3}=\mathrm{span}\{(1,1,1)\}=W_0^\perp$. $\underline b=(0,-6,0)\notin W_0^\perp$ ⇒ non a centro ⇒ **cilindro parabolico**.
- Forma canonica. (1) Proiezione di $\underline b$ su $W_0^\perp$: $\underline b'=\frac{-6}{3}(1,1,1)=(-2,-2,-2)$. $\underline b'$ è autovettore di $A$ per $3$, quindi $\underline x_*=-\frac13\underline b'=(\frac23,\frac23,\frac23)$ risolve $A\underline x_*=-\underline b'$. Traslando: $(\tilde x+\tilde y+\tilde z)^2+2\langle\tilde{\underline x},\tilde{\underline b}\rangle+3=0$ con $\tilde{\underline b}=\underline b-\underline b'=(2,-4,2)\in W_0$ (e $\tilde c=p(\underline x_*)=4-8+7=3$).
- (2) Base: $u_1=\frac1{\sqrt3}(1,1,1)$, $u_2=\tilde{\underline b}/\|\tilde{\underline b}\|=\frac1{\sqrt6}(1,-2,1)$, $u_3=u_1\times u_2=\frac1{\sqrt2}(1,0,-1)$.
- (3) Nelle nuove coordinate $\hat x,\hat y,\hat z$ (il PDF a p. 101 scrive $\frac1{\tilde b}\|\tilde b\|$, è $\tilde b/\|\tilde b\|$):
$$\boxed{3\hat x^2+4\sqrt6\,\hat y+3=0}\qquad(4\sqrt6=2\|\tilde{\underline b}\|\,\text{ con }\|\tilde{\underline b}\|=2\sqrt6).$$
  Parabola nel piano $(\hat x,\hat y)$; asse della parabola: retta per $\underline x_*$ parallela a $u_2$; generatrici del cilindro $\parallel u_3$.

## 12. Riepilogo della classificazione in $\mathbb R^3$ (parte 3, pp. 104–107)

$S:\ \langle\underline x,A\underline x\rangle+2\langle\underline x,\underline b\rangle+c=0$.

| Autovalori di $A$ | Condizione | Quadrica |
|---|---|---|
| tutti $\ne0$ | — | ellissoide, iperboloide (1 o 2 falde), cono, punto, $\emptyset$ |
| $0$ presente, $\exists\,\underline u\in W_0$ con $\langle\underline u,\underline b\rangle=0$ (a centro), altri due $\ne0$ | — | ($\emptyset$ o) cilindro ellittico / iperbolico / due piani incidenti |
| $0$ **doppio** e a centro ($\underline b=0$ o autovettore dell'autovalore non nullo) | — | piano o due piani paralleli |
| $0$ **doppio**, non a centro | $\operatorname{proj}_{W_0}\underline b\ne0$ | **cilindro parabolico** |
| $0$ **semplice**, non a centro ($\langle\underline u,\underline b\rangle\ne0$) | altri due stesso segno | **paraboloide ellittico** |
| idem | altri due segni opposti | **paraboloide iperbolico** |

Nei casi dei paraboloidi, in base di autovettori la quadrica è il **grafico di una forma quadratica** $z=\alpha x^2+\beta y^2$, con $\alpha\beta>0$ (ellittico) o $\alpha\beta<0$ (iperbolico).

## 13. Piani di simmetria e assi di rotazione (parte 3, pp. 108–117)

Ogni quadrica si riduce a una di due forme canoniche metriche:
1. $\lambda_1\tilde x^2+\lambda_2\tilde y^2+\lambda_3\tilde z^2+\tilde c=0$ (quadriche a centro: tutte tranne paraboloidi e cilindri parabolici);
2. $\lambda_1\tilde x^2+\lambda_2\tilde y^2+a\tilde z=0,\ a\ne0$ (paraboloidi e cilindri parabolici).

**Forma 1.** I piani coordinati sono di simmetria. Nelle coordinate originali: **piani per il centro (o uno dei centri) ortogonali a un autovettore di $A$**. Es. 3 (ellissoide $57x^2+43y^2+48xy+50z^2=900$, centro nell'origine, autovettori $(\frac35,-\frac45,0),(0,0,1),(\frac45,\frac35,0)$): piani $3x-4y=0$, $z=0$, $4x+5y=0$.

**Forma 2.** I piani $(\tilde y,\tilde z)$ e $(\tilde z,\tilde x)$ restano di simmetria, il piano $(\tilde x,\tilde y)$ no. Quindi ogni piano di simmetria è ortogonale a un autovettore $\underline u$ con $\lambda\ne0$, oppure a un autovettore $\underline u\in W_0$ con $\langle\underline u,\underline b\rangle=0$; e passa per un punto $\underline x^*$ con $A\underline x^*=-\underline b'$ ($\underline b'$ = proiezione di $\underline b$ su $W_0^\perp$).

- **Es. 7** (paraboloide ellittico): $v_3\in W_0$ è escluso ($\langle v_3,\underline b\rangle\neq0$). La retta $\ell$: $x+y+\frac12=z+1=0$ è $\perp v_1=(0,0,1)$ e $\perp v_2=(1,1,0)$: ogni piano $\perp v_1$ o $v_2$ per un punto di $\ell$ la contiene. Esattamente **due** piani: $\Pi_1:\ z=-1$ e $\Pi_2:\ x+y=-\frac12$, con $\Pi_1\cap\Pi_2=\ell$.
- **Es. 8** (cilindro parabolico): le soluzioni di $A\underline x=-\underline b'=(2,2,2)$ formano il piano $\Pi_0:\ x+y+z=2$. Il solo piano di simmetria $\perp(1,1,1)$ è $\Pi_0$; i piani $\perp u_3$, cioè $x-z=a$ ($a\in\mathbb R$), secano tutti $\Pi_0$: **infiniti** piani di simmetria (tipico dei cilindri). *(Il PDF a p. 117 scrive $x+z=a$: per $v_3=(1,0,-1)$ è $x-z=a$.)*

## 14. Quadriche di rotazione (parte 3, pp. 118–125)

Una quadrica non vuota e non ridotta a un punto è una **superficie di rotazione** se e solo se:
- **(a)** $A$ ha un autovalore doppio non nullo (o triplo), oppure
- **(b)** $\lambda=0$ è doppio e la quadrica è a centro (piano o due piani paralleli: ogni retta $\perp W_0$ è asse).

Nel caso (a):
- autovalore **triplo** ⇒ **sfera**; ogni retta per il centro è asse;
- autovalore non nullo **doppio** ⇒ **un solo asse**: la retta per il centro nella direzione dell'autovettore dell'autovalore **semplice**. Se non è a centro, al posto del centro si prende una soluzione di $A\underline x=-\underline b'$ ($\underline b'$ = proiezione di $\underline b$ sull'autospazio dell'autovalore doppio); l'asse è esattamente la retta delle soluzioni di $A\underline x=-\underline b'$.

### Es. 9 (pp. 122–125)
- **(a)** $x^2+y^2+2z^2-1=0$: autovalori $1,1,2$, centro nell'origine ⇒ **ellissoide di rotazione**, asse $z$.
- **(b)** $x^2+z^2+2x=0\iff(x+1)^2+z^2=1$: $W_0$ = asse $y$, $\underline b=(1,0,0)\perp W_0$ ⇒ a centro ⇒ **cilindro circolare**, asse $\parallel y$. I centri formano l'asse: $A\underline x=-\underline b\iff x+1=z=0$.
- **(c)** $x^2+z^2+2x-2y=0\iff y=\frac{(x+1)^2+z^2-1}2$: $\underline b=(1,-1,0)\not\perp W_0$ ⇒ **paraboloide di rotazione**. $\underline b'=(1,0,0)$ (proiezione sul piano $(x,z)$) ⇒ asse $\ell:\ x+1=z=0$.

## 15. Mini-quiz (parte 2 e 3)

1. $x^2+y^2-z^2=1$ e $x^2+y^2-z^2=-1$: che superfici sono? *(Risposta: autovalori $1,1,-1$, solitario $-1$ (asse $z$). Prima: $c=-1$ concorde col solitario ⇒ iperboloide a **una falda**. Seconda: $c=+1$ discorde ⇒ iperboloide a **due falde**.)*
2. $A$ ha autovalori $2,-1,0$ e $\underline b\notin\operatorname{im}A$: quale quadrica? *(Risposta: $0$ semplice, non a centro, altri due di segno opposto ⇒ paraboloide iperbolico.)*
3. Come si trova l'asse di un paraboloide? *(Risposta: direzione $W_0=\ker A$; punti dalla soluzione di $A\underline x=-\underline b'$, con $\underline b'$ proiezione di $\underline b$ su $W_0^\perp$.)*
4. $\lambda=0$ doppio e $\underline b\perp W_0$, $\underline b\ne0$ autovettore del $\lambda\ne0$: che cos'è? *(Risposta: a centro, piano o due piani paralleli.)*
5. Quando una quadrica a centro è di rotazione? *(Risposta: autovalore non nullo doppio (cilindro circolare se $0$ è l'altro, ellissoide/iperboloide di rotazione altrimenti) o triplo (sfera).)*

## 16. Mini-quiz (parte 1)

1. $x^2+4y^2-2x=3$: che conica è? *(Risposta: centro $(1,0)$, $(x-1)^2+4y^2=4$: ellisse di semiassi $2$ e $1$.)*
2. Se $\det A<0$ e $\tilde c=0$? *(Risposta: due rette incidenti.)*
3. Perché la forma canonica **metrica** conserva i semiassi e quella **affine** no? *(Risposta: la metrica usa solo isometrie; l'affine riscala gli assi.)*
4. $x^2+2xy+y^2+x=0$: ha centro? *(Risposta: $A$ singolare, $A\underline x_0=-(\frac12,0)$ impossibile ⇒ no: parabola.)*
