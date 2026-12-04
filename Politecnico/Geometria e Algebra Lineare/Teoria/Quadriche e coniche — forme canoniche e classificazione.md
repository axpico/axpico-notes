---
tags:
  - geometria-algebra-lineare
  - quadriche
  - coniche
  - forme-quadratiche
---
# Quadriche e coniche — forme canoniche e classificazione

Fonte: [[15 Quadriche.pdf|Lezione 15]] (manoscritto, 62 pp.; i numeri di pagina sono quelli scritti sul PDF, 1–57).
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

## 8. Mini-quiz

1. $x^2+4y^2-2x=3$: che conica è? *(Risposta: centro $(1,0)$, $(x-1)^2+4y^2=4$: ellisse di semiassi $2$ e $1$.)*
2. Se $\det A<0$ e $\tilde c=0$? *(Risposta: due rette incidenti.)*
3. Perché la forma canonica **metrica** conserva i semiassi e quella **affine** no? *(Risposta: la metrica usa solo isometrie; l'affine riscala gli assi.)*
4. $x^2+2xy+y^2+x=0$: ha centro? *(Risposta: $A$ singolare, $A\underline x_0=-(\frac12,0)$ impossibile ⇒ no: parabola.)*
