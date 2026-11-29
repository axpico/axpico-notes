---
tags:
  - geometria-algebra-lineare
  - isometrie
  - orientazione
  - complemento-ortogonale
  - prodotto-vettoriale
---
# Isometrie, orientazione, complemento ortogonale e prodotto vettoriale

Fonte: Lezione 14 (PDF manoscritto, 46 pp.). I numeri di pagina sono quelli del PDF.
Prerequisiti: [[Gram-Schmidt, matrici ortogonali e teorema spettrale]] (matrici ortogonali, proiezione su un sottospazio), [[Cambio di base e matrice di passaggio]], [[Applicazioni dei determinanti — Binet, inversa, Cramer, Kronecker]] (Binet).
Collegamenti: il complemento ortogonale compariva già in [[Intersezione, somma e somma diretta di sottospazi — formula di Grassmann]]; rette e piani in [[Rette e piani — equazioni parametriche e cartesiane]].

## 0. L'idea in parole povere

Quattro argomenti, legati da un filo: **cosa resta uguale** quando trasformi lo spazio.
1. **Isometrie**: mappe che non deformano nulla. Lunghezze, distanze e angoli restano uguali. In matrice sono esattamente le **matrici ortogonali**.
2. **Orientazione**: tra le isometrie del piano, rotazione e riflessione si distinguono dal **segno del determinante**. La riflessione "ribalta" lo spazio come uno specchio, la rotazione no.
3. **Complemento ortogonale** $W^\perp$: tutti i vettori perpendicolari a un sottospazio $W$. Esempio: il complemento di un piano per l'origine in $\mathbb R^3$ è la sua retta normale.
4. **Prodotto vettoriale**: in $\mathbb R^3$, dati due vettori, costruisce un vettore perpendicolare a entrambi. È il modo più rapido di calcolare un $W^\perp$ quando $W$ è un piano.

## 1. Isomorfismi e isometrie (pp. 2–11)

**Isomorfismo di spazi vettoriali.** Una mappa $L:V\to U$ **lineare e biiettiva**.

Tra spazi euclidei "isomorfismo" potrebbe voler dire anche "preserva il prodotto scalare". **Convenzione del corso:** "isomorfismo" significa solo lineare e biiettiva. Se in più preserva il prodotto scalare, si chiama isometria.

**Def. (isometria).** Siano $V,U$ spazi euclidei. Un isomorfismo $L:V\to U$ è un'**isometria di $V$ su $U$** se
$$\langle L(\underline v_1),L(\underline v_2)\rangle_U=\langle\underline v_1,\underline v_2\rangle_V\qquad\forall\,\underline v_1,\underline v_2\in V.$$
"Su" vuol dire che $L$ è anche suriettiva.

**Proposizione 1 (pp. 6–7).** Siano $V,U$ euclidei con $\dim V=\dim U<\infty$, $\mathcal B,\mathcal C$ basi **ortonormali** di $V$ e $U$, e $L:V\to U$ lineare. Sono equivalenti:
1. $L$ **preserva le lunghezze**: $\|L(\underline v)\|=\|\underline v\|$ per ogni $\underline v$;
2. $L$ **preserva il prodotto scalare**: $\langle L(\underline v_1),L(\underline v_2)\rangle=\langle\underline v_1,\underline v_2\rangle$;
3. la matrice $Q$ di $L$ rispetto a $\mathcal B,\mathcal C$ è **ortogonale**: $Q^TQ=I$.

**Perché si chiama "isometria".** Da 1 e dalla linearità, $L$ conserva anche le **distanze**:
$$\|L(\underline v_2)-L(\underline v_1)\|=\|L(\underline v_2-\underline v_1)\|=\|\underline v_2-\underline v_1\|.$$

> [!note] Dimostrazione (non nel PDF, aggiunta)
> - **2 ⇒ 1.** Prendi $\underline v_1=\underline v_2=\underline v$: $\|L\underline v\|^2=\|\underline v\|^2$.
> - **1 ⇒ 2.** Il prodotto scalare si ricava dalle norme (**identità di polarizzazione**):
>   $$\langle\underline v,\underline w\rangle=\tfrac12\big(\|\underline v+\underline w\|^2-\|\underline v\|^2-\|\underline w\|^2\big).$$
>   Se $L$ conserva tutte le norme, conserva anche il membro destro, cioè il prodotto scalare. (Usa $L(\underline v+\underline w)=L\underline v+L\underline w$.)
> - **2 ⇔ 3.** In basi ortonormali il prodotto scalare diventa quello standard delle coordinate. Se $\underline x,\underline y$ sono le coordinate di $\underline v_1,\underline v_2$:
>   $$\langle L\underline v_1,L\underline v_2\rangle=(Q\underline x)^T(Q\underline y)=\underline x^T(Q^TQ)\underline y.$$
>   Questo vale $\underline x^T\underline y$ per ogni $\underline x,\underline y$ esattamente quando $Q^TQ=I$.
>
> Le basi devono essere **ortonormali**: con basi qualsiasi la 3 non vale.

> [!tip] Un'isometria è automaticamente iniettiva
> Se $L\underline v=\underline0$, allora $\|\underline v\|=\|L\underline v\|=0$, quindi $\underline v=\underline0$. Con $\dim V=\dim U$ è anche suriettiva.

**Esempio 1 — rotazione di angolo $\theta$ (pp. 8–10).**
$$A_\theta=\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix},\qquad A_\theta^TA_\theta=\begin{bmatrix}\cos^2\theta+\sin^2\theta&0\\0&\sin^2\theta+\cos^2\theta\end{bmatrix}=I.$$
Ortogonale: è un'isometria.

**Esempio 2 — riflessione rispetto all'asse $y$ (pp. 10–11).** $(x,y)\mapsto(-x,y)$:
$$Q=\begin{bmatrix}-1&0\\0&1\end{bmatrix}.$$
Le colonne $(-1,0)$ e $(0,1)$ sono una base ortonormale: ortogonale, quindi isometria.

## 2. Orientazione (pp. 12–21)

Le due isometrie degli esempi differiscono per il **segno del determinante**: $\det A_\theta=\cos^2\theta+\sin^2\theta=1$, mentre $\det Q=-1$.

D'ora in poi si parla di **endomorfismi** ($L:V\to V$) di spazi di dimensione finita.

**Automorfismo.** Un isomorfismo $L:V\to V$, cioè un endomorfismo biiettivo. La sua matrice $A$ ha $\det A\ne0$: se fosse $\det A=0$, il nucleo sarebbe non banale e $L$ non sarebbe iniettiva.

**Determinante di un endomorfismo.** Matrici dello stesso endomorfismo in basi diverse sono **simili** ($\tilde A=S^{-1}AS$), quindi hanno lo stesso determinante (Binet: $\det\tilde A=\det S^{-1}\det A\det S=\det A$). Questo numero si chiama $\det L$ e **non dipende dalla base**.

**Def.** Un automorfismo $L$ **preserva l'orientazione** se $\det L>0$. Se $\det L<0$, la **inverte**.

**Figura (p. 15).** Prendi $\vec u$ e $\vec v$, con $\vec v$ ottenuto ruotando $\vec u$ di un angolo $\alpha$ in senso antiorario.
- **Rotazione:** anche $L(\vec v)$ si ottiene ruotando $L(\vec u)$ in senso **antiorario**. Orientazione preservata.
- **Riflessione:** $L(\vec v)$ si ottiene ruotando $L(\vec u)$ in senso **orario**. Orientazione invertita, come la mano destra allo specchio che diventa una sinistra.

**Def. (orientazione di basi).** Due basi $\mathcal B,\tilde{\mathcal B}$ di $V$ hanno la **stessa orientazione** se la matrice di passaggio $S$ da $\mathcal B$ a $\tilde{\mathcal B}$ ha $\det S>0$. Se $\det S<0$, hanno **orientazioni contrarie**.

**Esempio: mano destra e mano sinistra (pp. 17–19).** $Oxyz$ è destrorso, con base $\{\vec\imath,\vec\jmath,\vec k\}$. Scambiando gli assi $x$ e $y$ si ottiene il sistema sinistrorso $\{\vec\jmath,\vec\imath,\vec k\}$.
$$S=\begin{bmatrix}0&1&0\\1&0&0\\0&0&1\end{bmatrix},\qquad\det S=-\det I=-1$$
(scambiare due colonne cambia il segno del determinante). Le due basi hanno quindi orientazioni contrarie.

> [!tip] Regola pratica (aggiunta)
> Scambiare due vettori della base inverte l'orientazione. Cambiare segno a un vettore la inverte. Una permutazione ciclica $(\vec\imath,\vec\jmath,\vec k)\to(\vec\jmath,\vec k,\vec\imath)$ la conserva, perché sono due scambi.

**Osservazione (pp. 20–21).** Se $L:V\to V$ è un endomorfismo **isometrico**, allora
$$\boxed{\det L=\pm1}.$$
*Dimostrazione.* In una base ortonormale la matrice $Q$ di $L$ è ortogonale (Prop. 1). Per Binet, $1=\det I=\det(Q^TQ)=\det Q^T\det Q=(\det Q)^2$. Quindi $\det L=\det Q=\pm1$. $\blacksquare$

Inoltre ogni autovalore $\lambda$ di una matrice ortogonale ha $|\lambda|=1$ (anche quelli complessi).
*Dimostrazione nel caso reale (aggiunta):* se $Q\underline v=\lambda\underline v$ con $\underline v\ne\underline0$, allora $\|\underline v\|=\|Q\underline v\|=|\lambda|\,\|\underline v\|$, quindi $|\lambda|=1$, cioè $\lambda=\pm1$.

> [!warning] Il viceversa è falso
> $\det A=\pm1$ **non** implica che $A$ sia ortogonale. Esempio: $\begin{bmatrix}1&1\\0&1\end{bmatrix}$ ha determinante $1$, ma deforma i quadrati in parallelogrammi.

## 3. Complemento ortogonale (pp. 22–40)

$V$ euclideo, $W\subseteq V$ sottospazio.

**Def.**
$$W^\perp:=\{\underline v\in V:\ \langle\underline v,\underline w\rangle=0\ \ \forall\underline w\in W\}.$$

**Esempi (pp. 22–23).**
1. $W=\{\underline0\}$ ⇒ $W^\perp=V$.
2. $W=V$ ⇒ $W^\perp=\{\underline0\}$.
3. In $\mathbb R^3$, $W$ = piano $xy$ ⇒ $W^\perp$ = asse $z$.
4. In $\mathbb R^3$, $W$ = asse $x$ ⇒ $W^\perp$ = piano $yz$. (Il PDF scrive "$W$ è il piano $(y,z)$": è un refuso, intende $W^\perp$.)

**Proposizione 2 (pp. 23–25).** $V$ euclideo di dimensione finita, $W\subseteq V$ sottospazio. Allora:
1. $W^\perp$ è un **sottospazio**;
2. $(W^\perp)^\perp=W$;
3. $V=W\oplus W^\perp$; in particolare $\dim W^\perp=\dim V-\dim W$;
4. l'unione di una base ortogonale (ortonormale) di $W$ e di una di $W^\perp$ è una base ortogonale (ortonormale) di $V$.

**Dim. di 1.** Siano $\underline u,\underline v\in W^\perp$ e $\alpha,\beta\in\mathbb R$. Per ogni $\underline w\in W$:
$$\langle\alpha\underline u+\beta\underline v,\underline w\rangle=\alpha\langle\underline u,\underline w\rangle+\beta\langle\underline v,\underline w\rangle=0.$$
Quindi $W^\perp$ è chiuso per combinazioni lineari. $\blacksquare$

**Dim. di 3.** Va mostrato che ogni $\underline v$ si scrive in **un solo** modo come $\underline v=\underline w+\underline w^\perp$, con $\underline w\in W$ e $\underline w^\perp\in W^\perp$.
- **Esistenza.** $\underline w$ = proiezione ortogonale di $\underline v$ su $W$, e $\underline w^\perp:=\underline v-\underline w$. Il "resto" della proiezione è ortogonale a tutto $W$, quindi $\underline w^\perp\in W^\perp$.
- **Unicità.** Se $\underline w+\underline w^\perp=\tilde{\underline w}+\tilde{\underline w}^\perp$, allora
  $$\underbrace{\tilde{\underline w}-\underline w}_{\in W}=\underbrace{\underline w^\perp-\tilde{\underline w}^\perp}_{\in W^\perp}.$$
  Un vettore che sta sia in $W$ sia in $W^\perp$ è ortogonale **a se stesso**: $\langle\underline z,\underline z\rangle=\|\underline z\|^2=0$, quindi $\underline z=\underline0$. Così $W\cap W^\perp=\{\underline0\}$ (è la "domanda al pubblico" lasciata aperta nel PDF). Ne segue $\tilde{\underline w}=\underline w$ e $\tilde{\underline w}^\perp=\underline w^\perp$. $\blacksquare$

> [!note] Dimostrazioni di 2 e 4 (non nel PDF, aggiunte)
> - **2.** Ogni $\underline w\in W$ è ortogonale a tutti i vettori di $W^\perp$, quindi $W\subseteq(W^\perp)^\perp$. Per la 3 applicata due volte, $\dim(W^\perp)^\perp=n-(n-\dim W)=\dim W$. Un sottospazio contenuto in un altro della stessa dimensione coincide con esso.
> - **4.** I vettori della base di $W$ sono ortogonali tra loro, quelli della base di $W^\perp$ anche, e ogni vettore della prima è ortogonale a ogni vettore della seconda. In totale sono $\dim W+\dim W^\perp=\dim V$ vettori ortogonali non nulli, quindi indipendenti: formano una base.

### Come calcolare $W^\perp$

**Caso 1: $W$ dato da equazioni cartesiane (pp. 29–30).** Se $W=\{\underline x:A\underline x=\underline0\}=\ker A$, ogni equazione dice "$\underline x$ è ortogonale alla riga $i$ di $A$". Quindi $W$ è l'insieme dei vettori ortogonali allo spazio delle righe $\mathrm{Row}(A)$:
$$W=\ker A=\mathrm{Row}(A)^\perp\quad\Longrightarrow\quad\boxed{W^\perp=\mathrm{Row}(A)}.$$
In pratica: **i coefficienti delle equazioni generano $W^\perp$**. Esempio: il piano $ax+by+cz=0$ ha $W^\perp=\mathrm{span}\{(a,b,c)\}$, la normale.

**Caso 2: $W$ dato da generatori (Proposizione 3, p. 38).** Se $W=\mathrm{span}\{\underline w_1,\dots,\underline w_m\}$:
$$W^\perp=\{\underline v:\langle\underline v,\underline w_1\rangle=\dots=\langle\underline v,\underline w_m\rangle=0\}=\ker A,\qquad A=\begin{bmatrix}\underline w_1^T\\\vdots\\\underline w_m^T\end{bmatrix}.$$
In pratica: **metti i generatori in riga e risolvi il sistema omogeneo**.
*Perché (aggiunto):* se $\underline v$ è ortogonale a ogni generatore, per linearità è ortogonale a ogni loro combinazione, cioè a tutto $W$.

> [!tip] I due casi sono uno lo specchio dell'altro
> Equazioni di $W$ ⟶ generatori di $W^\perp$ (le righe). Generatori di $W$ ⟶ equazioni di $W^\perp$ (generatori in riga).

### Esempio (pp. 30–37): autospazi di una simmetrica tramite $W^\perp$

$$A=\begin{bmatrix}2&1&1\\1&2&-1\\1&-1&2\end{bmatrix}.$$
Richieste: (1) $\ker A$; (2) una base ortonormale di $\mathbb R^3$ fatta di autovettori di $A$.

**(1)** Riduzione: porta la riga $(1,-1,2)$ in cima ($R_1\leftrightarrow R_3$). Poi elimina la prima colonna: le altre due righe diventano entrambe $(0,3,-3)$. Dividi per 3 e sottrai:
$$U=\begin{bmatrix}1&-1&2\\0&1&-1\\0&0&0\end{bmatrix}.$$
Sistema: $y=z$ e $x=y-2z=-z$. Quindi $\ker A=\mathrm{span}\{\underline v_1\}$, $\underline v_1=(-1,1,1)$.

**(2)** $A$ è simmetrica, quindi la base esiste (teorema spettrale). $\ker A\ne\{\underline0\}$, quindi $\lambda=0$ è autovalore con $W_0=\ker A$.
$p_A(\lambda)=-\lambda(\lambda-3)^2$: l'altro autovalore è $\lambda=3$, con $m_a=2$. $A$ è diagonalizzabile, quindi $\dim W_3=2$.

**Trucco: niente sistema per $W_3$.** Gli autospazi di una simmetrica sono ortogonali e la loro somma è tutto $\mathbb R^3$. Quindi
$$W_3=W_0^\perp=(\ker U)^\perp=\mathrm{Row}(U)=\mathrm{span}\{\underline v_2,\underline v_3\},\qquad\underline v_2=(1,-1,2),\ \underline v_3=(0,1,-1).$$

**Gram-Schmidt dentro $W_3$** (partendo da $\underline v_3$):
$$\underline w_3=\underline v_3=(0,1,-1),\qquad\underline w_2=\underline v_2-\frac{\langle\underline v_2,\underline w_3\rangle}{\|\underline w_3\|^2}\underline w_3=(1,-1,2)-\frac{-3}{2}(0,1,-1)=\left(1,\tfrac12,\tfrac12\right).$$

**Normalizzazione:**
$$\underline u_1=\tfrac1{\sqrt3}(-1,1,1),\qquad\underline u_2=\tfrac1{\sqrt6}(2,1,1),\qquad\underline u_3=\tfrac1{\sqrt2}(0,1,-1).$$
$Q=[\underline u_1|\underline u_2|\underline u_3]$ e $D=\mathrm{diag}(0,3,3)$.
Verifica (aggiunta): $A(2,1,1)^T=(6,3,3)^T=3\,(2,1,1)^T$ ✓ e $A(0,1,-1)^T=(0,3,-3)^T$ ✓.

### Esempio A (pp. 39–40): retta perpendicolare a un piano

Equazioni cartesiane della retta $\ell$ per $P_0(1,2,3)$, ortogonale al piano $W=\mathrm{span}\{(1,0,1),(2,1,0)\}$.

- La retta parallela a $\ell$ per l'origine è $\ell_0=W^\perp$.
- Caso 2: $W^\perp=\ker\begin{bmatrix}1&0&1\\2&1&0\end{bmatrix}$, cioè $\ell_0:\ x+z=0,\ 2x+y=0$.
- $\ell$ è parallela a $\ell_0$: stessi coefficienti, con termini noti scelti in modo che passi per $P_0$. $x+z=1+3=4$ e $2x+y=2+2=4$.

$$\ell:\ \begin{cases}x+z-4=0\\2x+y-4=0\end{cases}$$

## 4. Prodotto vettoriale (pp. 41–46)

**Def. geometrica.** Per $\vec u,\vec v$ vettori liberi dello spazio, $\vec w=\vec u\times\vec v$ è l'unico vettore tale che:
1. $\|\vec w\|=\|\vec u\|\,\|\vec v\|\sin\theta$, dove $\theta$ è l'angolo tra $\vec u$ e $\vec v$. È l'**area del parallelogramma** di lati $\vec u,\vec v$.
2. $\vec w\perp\vec u$ e $\vec w\perp\vec v$.
3. Se $\vec u,\vec v$ sono indipendenti ($\vec w\ne\vec 0$), $\{\vec u,\vec v,\vec w\}$ è una base **destrorsa** (regola della mano destra).

**Formula in coordinate** (riferimento destrorso):
$$\vec u\times\vec v=\begin{vmatrix}\vec\imath&\vec\jmath&\vec k\\x_1&y_1&z_1\\x_2&y_2&z_2\end{vmatrix}=\begin{vmatrix}y_1&z_1\\y_2&z_2\end{vmatrix}\vec\imath-\begin{vmatrix}x_1&z_1\\x_2&z_2\end{vmatrix}\vec\jmath+\begin{vmatrix}x_1&y_1\\x_2&y_2\end{vmatrix}\vec k.$$
È un determinante "simbolico": la prima riga contiene versori, non numeri. Si sviluppa lungo la prima riga (Laplace).

> [!warning] Il segno meno sulla $\vec\jmath$
> È l'errore più comune. In alternativa usa la forma "ciclica", senza segni da ricordare:
> $$\vec u\times\vec v=(y_1z_2-z_1y_2,\ \ z_1x_2-x_1z_2,\ \ x_1y_2-y_1x_2).$$

**Proprietà (aggiunte, utili per gli esercizi).**
- $\vec v\times\vec u=-\,\vec u\times\vec v$ (**anticommutativo**, non commutativo);
- $\vec u\times\vec u=\vec0$; più in generale $\vec u\times\vec v=\vec0$ $\iff$ $\vec u,\vec v$ paralleli (dipendenti);
- lineare in ciascun argomento: $(\alpha\vec u+\beta\vec u')\times\vec v=\alpha\,\vec u\times\vec v+\beta\,\vec u'\times\vec v$;
- $\vec\imath\times\vec\jmath=\vec k$, $\vec\jmath\times\vec k=\vec\imath$, $\vec k\times\vec\imath=\vec\jmath$;
- **non** è associativo: $(\vec\imath\times\vec\imath)\times\vec\jmath=\vec0$, ma $\vec\imath\times(\vec\imath\times\vec\jmath)=\vec\imath\times\vec k=-\vec\jmath$.

**Esempio B (pp. 44–46).** Equazione parametrica della retta $\ell$ dell'Esempio A.
La direzione di $\ell$ è perpendicolare a $\vec w_1=(1,0,1)$ e $\vec w_2=(2,1,0)$, quindi si può prendere $\vec w=\vec w_1\times\vec w_2$:
$$\vec w_1\times\vec w_2=\begin{vmatrix}\vec\imath&\vec\jmath&\vec k\\1&0&1\\2&1&0\end{vmatrix}=(0\cdot0-1\cdot1)\vec\imath-(1\cdot0-1\cdot2)\vec\jmath+(1\cdot1-0\cdot2)\vec k=(-1,2,1).$$
$$\ell:\ \vec r=(1,2,3)+t(-1,2,1),\quad t\in\mathbb R.$$
Verifica (aggiunta): $(-1,2,1)\cdot(1,0,1)=0$ ✓ e $(-1,2,1)\cdot(2,1,0)=0$ ✓. Inoltre soddisfa $x+z=0$ e $2x+y=0$, come la direzione trovata nell'Esempio A ✓.

**Esempio C (p. 46).** Area del triangolo di lati $\vec w_1,\vec w_2$:
$$\text{parallelogramma}=\|\vec w_1\times\vec w_2\|=\sqrt{1+4+1}=\sqrt6,\qquad\text{triangolo}=\frac{\sqrt6}2.$$

> [!tip] Quando usarlo
> - Normale a un piano dato da due direzioni: $\vec n=\vec u\times\vec v$. Per il piano per $P_0$: $\vec n\cdot(P-P_0)=0$.
> - Direzione di una retta data come intersezione di due piani: prodotto vettoriale delle due normali.
> - Aree di parallelogrammi e triangoli in $\mathbb R^3$.
> - Test di parallelismo: $\vec u\times\vec v=\vec0$.

## 5. Riepilogo

| Concetto | Fatto chiave |
|---|---|
| Isometria | preserva $\langle\cdot,\cdot\rangle$ $\iff$ preserva le norme $\iff$ matrice ortogonale (in basi ortonormali) |
| $\det$ di un'isometria | $\pm1$ ($+1$ preserva l'orientazione, $-1$ la inverte) |
| Stessa orientazione | $\det S>0$ ($S$ matrice di passaggio) |
| $W^\perp$ | sottospazio; $V=W\oplus W^\perp$; $\dim W^\perp=n-\dim W$; $(W^\perp)^\perp=W$ |
| $W=\ker A$ | $W^\perp=\mathrm{Row}(A)$ |
| $W=\mathrm{span}\{\underline w_i\}$ | $W^\perp=\ker[\underline w_i\text{ in riga}]$ |
| $\vec u\times\vec v$ | $\perp$ a entrambi, norma = area del parallelogramma, base destrorsa |

## 6. Mini-quiz

1. $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ è un'isometria? Preserva l'orientazione? <br>→ Sì, è ortogonale. $\det=-1$: la inverte (è la riflessione rispetto alla retta $y=x$).
2. $W=\{x+y+z=0\}\subset\mathbb R^3$: chi è $W^\perp$? <br>→ $\mathrm{span}\{(1,1,1)\}$.
3. $W=\mathrm{span}\{(1,1,0,0),(0,0,1,1)\}\subset\mathbb R^4$: equazioni di $W^\perp$? <br>→ $x_1+x_2=0$, $x_3+x_4=0$; $\dim W^\perp=2$.
4. $(1,2,3)\times(2,4,6)$? <br>→ $\vec0$: i vettori sono paralleli.
5. Base di $\mathbb R^3$ $\{\vec k,\vec\jmath,\vec\imath\}$: stessa orientazione di quella canonica? <br>→ No: è uno scambio ($\vec\imath\leftrightarrow\vec k$), $\det=-1$.
