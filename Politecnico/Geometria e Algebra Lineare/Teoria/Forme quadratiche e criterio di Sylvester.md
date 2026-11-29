---
tags:
  - geometria-algebra-lineare
  - forme-quadratiche
  - criterio-di-sylvester
  - matrici-simmetriche
---
# Forme quadratiche e criterio di Sylvester

Fonte: Lezione 12bis "Forme quadratiche" (PDF manoscritto, 16 pp., slide n. 26–34 e 44–50) e Lezione 12tres "Criterio di Sylvester" (12 pp.: pp. 1–10 a mano, pp. 11–12 articolo facoltativo di Prussing, 1986).
Prerequisiti: [[Gram-Schmidt, matrici ortogonali e teorema spettrale]] (teorema spettrale, $A=SDS^T$), [[Determinante — definizione, proprietà e sviluppi di Laplace]].

## 0. L'idea in parole povere

Una **forma quadratica** è un polinomio in cui ogni termine ha grado esattamente 2: $x^2$, $xy$, $z^2$… Niente termini di grado 1, niente costanti.

La domanda della lezione è sempre la stessa: **che segno ha $Q$?**
- sempre $>0$ (tranne nell'origine)? → **definita positiva**, la "scodella" $x^2+y^2$;
- sempre $<0$? → **definita negativa**, la scodella rovesciata;
- $\ge0$ ma con zeri fuori dall'origine? → **semidefinita**, una "grondaia" come $(x+y)^2$;
- a volte $>0$ e a volte $<0$? → **indefinita**, la "sella" $x^2-y^2$.

**Perché interessa.** In Analisi 1 il segno di $f''(x_0)$ dice se un punto stazionario è un minimo o un massimo. In più variabili il ruolo di $f''$ lo fa la **matrice hessiana**, e il suo "segno" è il segno della forma quadratica associata (§6).

**Tre strumenti per decidere il segno:**
1. a mano, scrivendo $Q$ come somma di quadrati (va bene per esempi semplici);
2. **autovalori** di $A$ (Teorema 4, funziona sempre);
3. **minori di testa** (criterio di Sylvester, niente autovalori, ma non decide sempre).

## 1. Definizione e matrice associata (slide 26–28)

**Def.** Una **forma quadratica** in $\mathbb R^n$ è un polinomio omogeneo di secondo grado $Q:\mathbb R^n\to\mathbb R$.

**Da matrice a forma.** Ogni matrice **simmetrica** $A=[a_{jk}]$ di ordine $n$ definisce
$$\boxed{Q(\underline x)=\sum_{j,k=1}^n a_{jk}x_jx_k=\langle A\underline x,\underline x\rangle=\underline x^TA\underline x}\qquad(1)$$

**Da forma a matrice.** Per ogni forma quadratica $Q$ esiste **un'unica** matrice simmetrica $A$ che verifica (1). La ricetta per costruirla:
- sulla **diagonale**, $a_{jj}$ = coefficiente di $x_j^2$;
- **fuori diagonale**, $a_{jk}=a_{kj}$ = **metà** del coefficiente di $x_jx_k$.

Il "metà" viene dal fatto che in (1) il termine $x_jx_k$ compare due volte, come $a_{jk}x_jx_k$ e come $a_{kj}x_kx_j$.

**Esempio $n=2$.**
$$Q(x,y)=ax^2+by^2+cxy=\left\langle\begin{bmatrix}a&c/2\\c/2&b\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix},\begin{bmatrix}x\\y\end{bmatrix}\right\rangle.$$

> [!note] Perché proprio simmetrica (spiegazione aggiunta)
> Anche una matrice non simmetrica $M$ dà una forma quadratica $\underline x^TM\underline x$. Però dà la stessa forma della matrice simmetrica $\tfrac12(M+M^T)$. Esempio: $\begin{bmatrix}0&1\\0&0\end{bmatrix}$ e $\begin{bmatrix}0&1/2\\1/2&0\end{bmatrix}$ danno entrambe $Q=xy$. Scegliendo sempre la versione simmetrica la matrice diventa unica, e si può usare il teorema spettrale.

> [!warning] Errore tipico
> Mettere fuori diagonale il coefficiente intero invece della metà. Per $Q=x^2+4xy+2y^2$ la matrice è $\begin{bmatrix}1&2\\2&2\end{bmatrix}$, **non** $\begin{bmatrix}1&4\\4&2\end{bmatrix}$.

## 2. Classificazione del segno (slide 29)

$A$ simmetrica $n\times n$ e $Q(\underline x)=\langle A\underline x,\underline x\rangle$ si dicono:

| Nome | Condizione |
|---|---|
| definita positiva | $Q(\underline x)>0$ per ogni $\underline x\ne\underline 0$ |
| definita negativa | $Q(\underline x)<0$ per ogni $\underline x\ne\underline 0$ |
| semidefinita positiva | $Q(\underline x)\ge0$ per ogni $\underline x$ |
| semidefinita negativa | $Q(\underline x)\le0$ per ogni $\underline x$ |
| indefinita | esistono $\underline x',\underline x''$ con $Q(\underline x')>0$ e $Q(\underline x'')<0$ |

Note:
- $Q(\underline 0)=0$ sempre, per questo nella definita si esclude l'origine.
- Definita positiva ⇒ semidefinita positiva. Per dire che una forma è "semidefinita **ma non** definita" serve un $\underline x\ne\underline0$ con $Q(\underline x)=0$.
- **Osservazione (slide 34):** $Q$ definita negativa $\iff$ $-Q$ definita positiva. Basta quindi saper riconoscere le positive.

## 3. Esempi della lezione (slide 30–33)

1. $A_1=\mathrm{diag}(1,2,3)$, $Q_1=x^2+2y^2+3z^2$: **definita positiva**. Se almeno una variabile è $\ne0$, almeno un addendo è $>0$.
2. $A_2=\mathrm{diag}(2,0,3)$, $Q_2=2x^2+3z^2$: **semidefinita positiva, non definita**. $Q_2\ge0$, ma $Q_2(0,1,0)=0$.
3. $A_3=\begin{bmatrix}1&1\\1&1\end{bmatrix}$, $Q_3=x^2+2xy+y^2=(x+y)^2$: **semidefinita positiva, non definita**. Si annulla su tutta la retta $x+y=0$, ad esempio in $(1,-1)$.
   > [!warning] Correzione al PDF (slide 32)
   > Il PDF indica come zero il punto $(1,1)$, ma $Q_3(1,1)=(1+1)^2=4$. Il punto giusto è ad esempio $(1,-1)$.
4. $A_4=\begin{bmatrix}1&1\\1&2\end{bmatrix}$, $Q_4=x^2+2xy+2y^2=(x+y)^2+y^2$: **definita positiva**.
   Chiaramente $Q_4\ge0$. Per passare da "semidefinita" a "definita" basta mostrare che si annulla **solo** nell'origine:
   $$Q_4=0\iff(x+y)^2+y^2=0\iff\begin{cases}x+y=0\\y=0\end{cases}\iff(x,y)=(0,0).$$
5. Tre forme **indefinite**. Il PDF non mostra i punti; li aggiungo io:
   - $A_5=\mathrm{diag}(1,-1,2)$, $Q_5=x^2-y^2+2z^2$: $Q_5(1,0,0)=1>0$, $Q_5(0,1,0)=-1<0$.
   - $A_6=\begin{bmatrix}0&1/2\\1/2&0\end{bmatrix}$, $Q_6=xy$: $Q_6(1,1)=1>0$, $Q_6(1,-1)=-1<0$.
   - $A_7=\begin{bmatrix}1&2\\2&2\end{bmatrix}$, $Q_7=x^2+4xy+2y^2=(x+2y)^2-2y^2$: $Q_7(1,0)=1>0$; sulla retta $x=-2y$ resta $-2y^2$, quindi $Q_7(-2,1)=-2<0$.

> [!tip] Il trucco del completamento del quadrato
> Raccogli tutti i termini con $x$ in un quadrato: $x^2+2bxy=(x+by)^2-b^2y^2$. Se alla fine hai solo quadrati con segno $+$ e il sistema "tutti i quadrati $=0$" ha solo la soluzione nulla, la forma è definita positiva. Se compaiono quadrati con segni opposti, è indefinita.

## 4. Segno tramite autovalori (Teorema 4, slide 44–48)

**Teorema 4.** Sia $A$ simmetrica reale di ordine $n$, con autovalori $\lambda_1,\dots,\lambda_n$ (reali per il teorema spettrale). Allora:
- $A$ definita positiva (negativa) $\iff$ $\lambda_j>0$ ($\lambda_j<0$) per ogni $j$;
- $A$ semidefinita positiva (negativa) $\iff$ $\lambda_j\ge0$ ($\lambda_j\le0$) per ogni $j$;
- $A$ indefinita $\iff$ c'è almeno un autovalore $>0$ e almeno uno $<0$.

**Idea della dimostrazione.** In una base ortonormale di autovettori la forma diventa "diagonale", cioè una somma di quadrati pesati dagli autovalori. Il segno di una somma di quadrati si legge dai pesi.

**Dimostrazione.**
1. Teorema spettrale: esiste $S$ ortogonale con $A=SDS^T$, $D=\mathrm{diag}(\lambda_1,\dots,\lambda_n)$. Ricorda $S^{-1}=S^T$.
2. Per ogni matrice $S$ vale $\langle S\underline a,\underline b\rangle=\underline b^TS\underline a=(S^T\underline b)^T\underline a=\langle\underline a,S^T\underline b\rangle$ ("sposto $S$ dall'altra parte trasponendola").
3. Quindi
$$Q(\underline x)=\langle SDS^T\underline x,\underline x\rangle=\langle DS^T\underline x,S^T\underline x\rangle=Q_0(S^T\underline x),$$
dove
$$Q_0(\underline y)=\langle D\underline y,\underline y\rangle=\lambda_1y_1^2+\lambda_2y_2^2+\dots+\lambda_ny_n^2.$$
4. Il segno di $Q_0$ si legge subito dai coefficienti $\lambda_j$. Esempio: se tutti $\lambda_j>0$ e $\underline y\ne\underline0$, almeno un $y_j^2>0$, quindi $Q_0>0$.
5. $Q$ e $Q_0$ hanno lo stesso segno: $\underline x\mapsto\underline y=S^T\underline x$ è biiettiva ($S^T$ invertibile) e manda $\underline0$ in $\underline0$. Quindi $Q$ e $Q_0$ assumono esattamente gli stessi valori. $\blacksquare$

> [!tip] Lettura geometrica
> $\underline y=S^T\underline x$ sono le coordinate di $\underline x$ nella base ortonormale di autovettori. In quegli assi ("assi principali") la forma non ha più termini misti $y_iy_j$.

**Esempio (aggiunto).** $Q_3=(x+y)^2$, $A_3=\begin{bmatrix}1&1\\1&1\end{bmatrix}$: $p(\lambda)=\lambda(\lambda-2)$, autovalori $0$ e $2$, entrambi $\ge0$ e uno nullo. Quindi semidefinita positiva, non definita. ✓

## 5. Il caso $n=2$: basta $\det$ e traccia (slide 49–50)

$A=\begin{bmatrix}a&c\\c&b\end{bmatrix}$, con $\det A=ab-c^2=\lambda_1\lambda_2$ e $\mathrm{tr}A=a+b=\lambda_1+\lambda_2$.

| Condizione | Conclusione | Perché |
|---|---|---|
| $\det A<0$ | **indefinita** | autovalori di segno opposto |
| $\det A=0$ | **semidefinita, non definita** | un autovalore è $0$ |
| $\det A>0$, $a>0$ | **definita positiva** | autovalori stesso segno e somma $>0$ |
| $\det A>0$, $a<0$ | **definita negativa** | autovalori stesso segno e somma $<0$ |

Perché basta guardare $a$: se $\det A=ab-c^2>0$ allora $ab>c^2\ge0$, quindi $a$ e $b$ hanno lo stesso segno, e $\mathrm{tr}A=a+b$ ha il segno di $a$.

Con $\det A=0$ si distingue con la traccia: $\mathrm{tr}>0$ semidefinita positiva, $\mathrm{tr}<0$ semidefinita negativa, $\mathrm{tr}=0$ vuol dire $A=0$.

**Verifica sugli esempi:** $A_4$: $\det=1>0$, $a=1>0$, definita positiva ✓. $A_7$: $\det=2-4=-2<0$, indefinita ✓. $A_3$: $\det=0$, $\mathrm{tr}=2$, semidefinita positiva ✓.

## 6. Collegamento con l'hessiana (completamento)

La slide 34 annuncia "il teorema che esplicita il ruolo della matrice hessiana", ma nel PDF quelle slide (35–43) mancano. Ecco l'enunciato standard, che vedrai in Analisi 2.

**Teorema (condizione del secondo ordine).** Sia $f:A\subseteq\mathbb R^n\to\mathbb R$ di classe $C^2$ sull'aperto $A$, e sia $\underline x_0$ un punto critico ($\nabla f(\underline x_0)=\underline0$). Sia $H=H_f(\underline x_0)$ la matrice hessiana (simmetrica, per il teorema di Schwarz).
- $H$ definita positiva ⇒ $\underline x_0$ è un punto di **minimo locale** stretto.
- $H$ definita negativa ⇒ $\underline x_0$ è un punto di **massimo locale** stretto.
- $H$ indefinita ⇒ $\underline x_0$ è un **punto di sella** (né massimo né minimo).
- $H$ semidefinita, non definita ⇒ **nessuna conclusione**: serve un'analisi diversa.

È l'analogo di "$f''(x_0)>0$ ⇒ minimo, $f''(x_0)<0$ ⇒ massimo, $f''(x_0)=0$ ⇒ non so".

## 7. Criterio di Sylvester (Lezione 12tres)

Per $n>2$ calcolare gli autovalori è faticoso. Sylvester permette di **evitarli**.

**Def.** Il **minore di testa** (o **di nord-ovest**, in inglese *leading principal minor*) $\Delta_k$ è il determinante della sottomatrice formata dalle **prime $k$ righe e prime $k$ colonne** di $A$.

Per $A$ di ordine 3:
$$\Delta_1=a_{11},\qquad\Delta_2=\begin{vmatrix}a_{11}&a_{12}\\a_{21}&a_{22}\end{vmatrix},\qquad\Delta_3=\det A.$$

**Teorema 3 (criterio di Sylvester, senza dimostrazione).** Sia $A$ simmetrica di ordine $n$ con minori di testa $\Delta_1,\dots,\Delta_n$.
- **(a)** $A$ definita positiva $\iff$ $\Delta_k>0$ per ogni $k$. Segni: $+,+,+,+,\dots$
- **(b)** $A$ definita negativa $\iff$ $(-1)^k\Delta_k>0$ per ogni $k$. Segni **alternati**, partendo da $-$: $-,+,-,+,\dots$
- **(c)** Se tutti i $\Delta_k\ne0$ ma non vale né (a) né (b), allora $A$ è **indefinita**.

> [!tip] Perché i segni si alternano nella (b)
> $A$ definita negativa $\iff$ $-A$ definita positiva. Il minore di testa $k$-esimo di $-A$ vale $(-1)^k\Delta_k$, perché cambiare segno a $k$ righe moltiplica il determinante per $(-1)^k$. Applica (a) a $-A$ e ottieni (b).

> [!tip] Intuizione su (a) (aggiunta)
> Se $A$ è definita positiva, lo è anche ogni blocco in alto a sinistra: basta usare vettori con le ultime $n-k$ componenti nulle. Un blocco definito positivo ha autovalori tutti positivi, quindi determinante positivo: $\Delta_k>0$. La parte difficile del teorema è il viceversa.

**Osservazione (p. 4).** Dal teorema: se $A$ è **semidefinita ma non definita**, almeno un $\Delta_k$ è nullo. Il **viceversa è falso**. Controesempio:
$$A=\begin{bmatrix}1&1&0\\1&1&0\\0&0&-1\end{bmatrix},\qquad Q=(x+y)^2-z^2,$$
con $\Delta_1=1$, $\Delta_2=0$, $\Delta_3=0$, eppure $Q$ è **indefinita**: $Q(1,0,0)=1$, $Q(0,0,1)=-1$.

> [!warning] Quando Sylvester non decide
> Se qualche $\Delta_k=0$, Sylvester dice solo che la forma **non è definita**. Per distinguere tra semidefinita e indefinita, usa gli **autovalori** (Teorema 4) oppure i minori principali (§9).

## 8. Esempi di Sylvester (pp. 5–9)

**Esempio 1.** $Q_1=x^2+y^2+z^2+xy+2yz$.
$$A=\begin{bmatrix}1&1/2&0\\1/2&1&1\\0&1&1\end{bmatrix}.$$
- $\Delta_1=1>0$
- $\Delta_2=1-\tfrac14=\tfrac34>0$
- $\Delta_3$, sviluppo lungo la 3ª riga: $\Delta_3=-1\cdot\begin{vmatrix}1&0\\1/2&1\end{vmatrix}+1\cdot\begin{vmatrix}1&1/2\\1/2&1\end{vmatrix}=-1+\tfrac34=-\tfrac14<0$

Segni $+,+,-$: tutti non nulli, ma non è né $+,+,+$ né $-,+,-$. Per (c), **indefinita**.
Verifica (aggiunta): $Q_1(1,0,0)=1>0$ e $Q_1(1,-2,2)=1+4+4-2-8=-1<0$ ✓.

**Esempio 2.** $Q_2=-x^2-y^2-2z^2+xy+2yz$.
$$A=\begin{bmatrix}-1&1/2&0\\1/2&-1&1\\0&1&-2\end{bmatrix}.$$
- $\Delta_1=-1<0$
- $\Delta_2=1-\tfrac14=\tfrac34>0$
- $\Delta_3$, sviluppo lungo la 3ª riga: $-1\cdot\begin{vmatrix}-1&0\\1/2&1\end{vmatrix}+(-2)\cdot\tfrac34=-1\cdot(-1)-\tfrac32=-\tfrac12<0$

Segni $-,+,-$: per (b), **definita negativa**.

**Esempio 3** ($n=4$). $Q_3=x^2+2y^2+3z^2+4w^2-2xy+4zw$.
$$A=\begin{bmatrix}1&-1&0&0\\-1&2&0&0\\0&0&3&2\\0&0&2&4\end{bmatrix}.$$
- $\Delta_1=1>0$
- $\Delta_2=2-1=1>0$ (nel manoscritto c'è scritto "$2+1$": svista, il valore giusto è $1$, comunque $>0$)
- $\Delta_3=3\cdot\Delta_2=3>0$
- $\Delta_4=\det A$: la matrice è **a blocchi** diagonali, quindi $\det A=\begin{vmatrix}1&-1\\-1&2\end{vmatrix}\cdot\begin{vmatrix}3&2\\2&4\end{vmatrix}=1\cdot(12-4)=8>0$

Tutti positivi: **definita positiva**.

> [!tip] Matrici a blocchi
> Se $A=\begin{bmatrix}B&0\\0&C\end{bmatrix}$, allora $Q$ si spezza in due forme indipendenti, e $\det A=\det B\cdot\det C$. Qui $Q_3=(x-y)^2+y^2+3z^2+4zw+4w^2$: entrambi i pezzi sono definiti positivi.

## 9. Approfondimento facoltativo: semidefinite (articolo di Prussing, pp. 11–12)

Errore diffuso (presente anche in alcuni libri): "$A$ semidefinita positiva $\iff$ tutti i $\Delta_k\ge0$". È **falso**.
- $A=\begin{bmatrix}0&0\\0&-1\end{bmatrix}$: $\Delta_1=\Delta_2=0\ge0$, ma l'autovalore $-1$ la rende semidefinita **negativa**.
- $A=\begin{bmatrix}1&1&1\\1&1&1\\1&1&a\end{bmatrix}$: $\Delta_1=1$, $\Delta_2=\Delta_3=0$ per ogni $a$. Però $Q=(x_1+x_2+x_3)^2+(a-1)x_3^2$ è semidefinita positiva solo se $a\ge1$.

**Criterio corretto.** Un **minore principale** di ordine $k$ si ottiene cancellando $n-k$ righe **qualsiasi** e le **stesse** colonne (non solo le ultime). Allora:
$$A\text{ semidefinita positiva}\iff\text{tutti i minori principali sono }\ge0.$$
Per la semidefinita negativa applica il criterio a $-A$: i minori principali di ordine $k$ devono avere segno $(-1)^k$ oppure essere nulli.

I minori principali sono $\sum_k\binom nk=2^n-1$: $3$ per $n=2$, $7$ per $n=3$, $15$ per $n=4$. Molto più lavoro che con i soli $n$ minori di testa.
Nel primo controesempio, cancellando la prima riga e colonna resta $D_1=-1<0$: il criterio corretto la scarta. Nel secondo, $D_1=a$ e $D_2=a-1$ richiedono $a\ge1$.

## 10. Ricetta d'esame

1. Scrivi la matrice **simmetrica** $A$ (fuori diagonale: **metà** del coefficiente).
2. $n=2$: usa $\det$ e $a_{11}$ (tabella §5).
3. $n\ge3$: calcola i minori di testa.
   - $+,+,+,\dots$ → definita positiva.
   - $-,+,-,\dots$ → definita negativa.
   - Tutti $\ne0$ ma altri segni → indefinita.
   - Qualche $\Delta_k=0$ → **non definita**: passa agli autovalori.
4. Autovalori (sempre validi): tutti $>0$, tutti $<0$, tutti $\ge0$, tutti $\le0$, oppure segni misti.
5. Scorciatoia: se trovi due vettori con $Q>0$ e $Q<0$, è indefinita. Se c'è un $a_{jj}\le0$, non può essere definita positiva, perché $Q(\underline e_j)=a_{jj}$.

## 11. Mini-quiz

1. Matrice di $Q=3x^2-2xy+y^2$? <br>→ $\begin{bmatrix}3&-1\\-1&1\end{bmatrix}$; $\det=2>0$, $a=3>0$: definita positiva.
2. $Q=x^2+y^2-z^2+2xz$: segno? <br>→ $A=\begin{bmatrix}1&0&1\\0&1&0\\1&0&-1\end{bmatrix}$, $\Delta_1=1$, $\Delta_2=1$, $\Delta_3=-1-1=-2$: indefinita.
3. Se $\Delta_1>0,\Delta_2=0$ cosa posso dire? <br>→ Solo che **non** è definita. Servono gli autovalori.
4. Perché $\det A<0$ con $n=2$ dà subito indefinita? <br>→ $\lambda_1\lambda_2<0$: un autovalore positivo e uno negativo.
