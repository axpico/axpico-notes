---
tags:
  - geometria-algebra-lineare
  - dimostrazioni
  - esame
---
# Dimostrazioni da sapere — GAL 2026

Fonte: *Elenco dei teoremi le cui dimostrazioni sono chieste all'esame* (GAL 2026). Sono 11 teoremi. Nell'elenco ufficiale manca il numero 8: la numerazione salta da 7 a 9.

Per ogni teorema trovi: **enunciato → idea in una riga → dimostrazione → nota di teoria**. Indice generale: [[Politecnico/Geometria e Algebra Lineare/Indice|Indice GAL]]

| # | Lezione | Teorema | Ingrediente chiave |
|---|---|---|---|
| 1 | L2 T3 | Unicità dell'inversa | associatività |
| 2 | L2 T4 | Condizioni di invertibilità | rango, Rouché-Capelli, Cramer |
| 3 | L3 T1 | Invertibilità del prodotto | T4: basta un'inversa da un lato |
| 4 | L4 T1 | Linearità della composta | linearità di $f$ poi di $g$ |
| 5 | L4 T2 | Struttura delle controimmagini | doppia inclusione, $\mathbf v-\mathbf v_0\in\ker$ |
| 6 | L5 T2 | Cambio di base della matrice rappresentativa | $\mathbf c=S\tilde{\mathbf c}$ |
| 7 | L9.3 T4 | Determinante di matrici simili | Binet |
| 9 | L10.2 T2 | Invarianza del polinomio caratteristico | $\lambda I=S^{-1}\lambda IS$ + Binet |
| 10 | L11 T1 | Pitagora e Carnot | bilinearità + simmetria |
| 11 | L11 T4 | Coordinate in base ortogonale | prodotto scalare con $\mathbf v_j$ |
| 12 | L12bis T4 | Segno di una forma quadratica e autovalori | teorema spettrale |

---

## 1. Lezione 2, Teorema 3 — Unicità dell'inversa

> [!important] Enunciato
> Ogni matrice quadrata ammette **al più un'inversa**.

**Idea.** Calcolo $B_2AB_1$ raggruppando in due modi diversi.

**Dimostrazione.** Sia $A$ di ordine $n$ e siano $B_1,B_2$ due inverse di $A$:
$$AB_1=B_1A=I_n,\qquad AB_2=B_2A=I_n.$$
Calcolo $(B_2A)B_1$ in due modi:
- poiché $B_2A=I_n$: $(B_2A)B_1=I_nB_1=B_1$;
- per l'associatività e poiché $AB_1=I_n$: $(B_2A)B_1=B_2(AB_1)=B_2I_n=B_2$.

Quindi $B_1=B_2$. $\blacksquare$

Per questo si può parlare de **l'**inversa $A^{-1}$.

Teoria: [[Matrici quadrate e matrice inversa]]

---

## 2. Lezione 2, Teorema 4 — Condizioni di invertibilità

> [!important] Enunciato
> Sia $A$ quadrata di ordine $n$. Sono equivalenti:
> 1. (i) $A$ è invertibile;
> 2. (ii) esiste $B$ con $AB=I_n$ (inversa destra);
> 3. (iii) esiste $C$ con $CA=I_n$ (inversa sinistra);
> 4. (iv) $r(A)=n$;
> 5. (v) per ogni $\mathbf b\in\mathbb R^n$ il sistema $A\mathbf x=\mathbf b$ ha una e una sola soluzione;
> 6. (vi) il sistema omogeneo $A\mathbf x=\mathbf 0$ ha solo la soluzione banale;
> 7. (vii) esiste almeno un $\mathbf b$ per cui $A\mathbf x=\mathbf b$ ha un'unica soluzione.

**Idea.** Le condizioni sui sistemi (iv)–(vii) sono tutte "$r(A)=n$" lette con Rouché-Capelli. Poi si collegano le inverse: da (v) si costruisce un'inversa destra colonna per colonna, e un'inversa da un lato diventa inversa vera.

**Dimostrazione.**

**Blocco dei sistemi: (iv) ⇔ (v) ⇔ (vi) ⇔ (vii).** Per Rouché-Capelli, un sistema compatibile $A\mathbf x=\mathbf b$ ha soluzione unica se e solo se $r(A)=n$ (numero di incognite). Il rango $r(A)$ non dipende da $\mathbf b$.
- (iv) ⇒ (v): se $r(A)=n$, la matrice completa $[A\mid\mathbf b]$ ha $n$ righe, quindi anche rango $n$. Il sistema è compatibile con soluzione unica (Cramer), per ogni $\mathbf b$.
- (v) ⇒ (vi): caso particolare $\mathbf b=\mathbf 0$. La soluzione $\mathbf x=\mathbf 0$ esiste sempre, quindi è l'unica.
- (vi) ⇒ (vii): si prende $\mathbf b=\mathbf 0$.
- (vii) ⇒ (iv): se per un $\mathbf b$ la soluzione è unica, Rouché-Capelli dà $r(A)=n$.

**(i) ⇒ (ii) e (iii).** Si prende $B=C=A^{-1}$.

**(ii) ⇒ (iv).** Se $AB=I_n$, allora $n=r(I_n)=r(AB)\le r(A)\le n$, quindi $r(A)=n$.

**(iii) ⇒ (vi).** Se $CA=I_n$ e $A\mathbf x=\mathbf 0$, allora $\mathbf x=I_n\mathbf x=C(A\mathbf x)=C\mathbf 0=\mathbf 0$.

**(v) ⇒ (ii): costruzione dell'inversa destra.** Siano $\mathbf e_1,\dots,\mathbf e_n$ le colonne di $I_n$. Per (v), ogni sistema $A\mathbf x=\mathbf e_j$ ha una soluzione $\mathbf u_j$. Pongo
$$B:=[\,\mathbf u_1\mid\mathbf u_2\mid\cdots\mid\mathbf u_n\,].$$
Il prodotto si fa colonna per colonna:
$$AB=[\,A\mathbf u_1\mid\cdots\mid A\mathbf u_n\,]=[\,\mathbf e_1\mid\cdots\mid\mathbf e_n\,]=I_n.$$

A questo punto (ii), (iii), (iv), (v), (vi), (vii) sono tutte equivalenti tra loro. Resta da arrivare a (i).

**(ii) ⇒ (i).** Sia $AB=I_n$. Allora $n=r(AB)\le r(B)$, quindi $r(B)=n$. Applico a $B$ quanto già provato, (iv) ⇒ (ii): esiste $D$ con $BD=I_n$. Allora
$$A=AI_n=A(BD)=(AB)D=I_nD=D.$$
Quindi $BA=BD=I_n$. Insieme ad $AB=I_n$, $B$ è l'inversa di $A$. $\blacksquare$

> [!tip] Cosa portarsi via
> Per una matrice **quadrata** basta un'inversa da **un solo lato**: è automaticamente l'inversa. Per matrici non quadrate è falso.
> Bonus utile: (i) ⇒ (v) diretto. $\mathbf x=A^{-1}\mathbf b$ è soluzione; se $A\mathbf x=\mathbf b$, moltiplico a sinistra per $A^{-1}$ e ottengo $\mathbf x=A^{-1}\mathbf b$.

> [!note] Le lezioni 2–5 non sono nel vault in PDF. Questa catena è autosufficiente. Se il prof usa un ordine diverso, i passaggi restano gli stessi.

Teoria: [[Matrici quadrate e matrice inversa]] · [[Sistemi lineari e teorema di Rouché-Capelli]] · [[Sistemi lineari quadrati e teorema di Cramer]]

---

## 3. Lezione 3, Teorema 1 — Invertibilità del prodotto

> [!important] Enunciato
> Siano $A,B$ quadrate di ordine $n$. $AB$ è invertibile **se e solo se** $A$ e $B$ sono entrambe invertibili. In tal caso
> $$(AB)^{-1}=B^{-1}A^{-1}.$$

**Idea.** Associatività più "basta un'inversa da un lato" (Teorema 4).

**Dimostrazione.**

**(⇒)** Sia $AB$ invertibile e $C:=(AB)^{-1}$.
- $I_n=(AB)C=A(BC)$: $BC$ è inversa destra di $A$. Per T4 (ii) ⇒ (i), $A$ è invertibile.
- $I_n=C(AB)=(CA)B$: $CA$ è inversa sinistra di $B$. Per T4 (iii) ⇒ (i), $B$ è invertibile.

**(⇐)** Siano $A,B$ invertibili. Per l'associatività
$$(B^{-1}A^{-1})(AB)=B^{-1}(A^{-1}A)B=B^{-1}I_nB=B^{-1}B=I_n,$$
$$(AB)(B^{-1}A^{-1})=A(BB^{-1})A^{-1}=AA^{-1}=I_n.$$
Quindi $AB$ è invertibile. Per l'unicità dell'inversa (T3), $(AB)^{-1}=B^{-1}A^{-1}$. $\blacksquare$

> [!warning] L'ordine si inverte
> $(AB)^{-1}=B^{-1}A^{-1}$, **non** $A^{-1}B^{-1}$: il prodotto non è commutativo. L'ipotesi "quadrate" serve: $[1\ \ 0]\begin{bmatrix}1\\0\end{bmatrix}=[1]$ è invertibile, ma i fattori non sono quadrati.

Teoria: [[Matrici quadrate e matrice inversa]]

---

## 4. Lezione 4, Teorema 1 — Linearità della mappa composta

> [!important] Enunciato
> Se $f:U\to V$ e $g:V\to W$ sono lineari, allora $g\circ f:U\to W$ è lineare.

**Idea.** Uso la linearità prima di $f$, poi di $g$.

**Dimostrazione.** Siano $\mathbf u,\mathbf v\in U$ e $\lambda$ uno scalare.
- **Additività:**
$$(g\circ f)(\mathbf u+\mathbf v)=g\big(f(\mathbf u+\mathbf v)\big)\overset{f\text{ lin.}}{=}g\big(f(\mathbf u)+f(\mathbf v)\big)\overset{g\text{ lin.}}{=}g(f(\mathbf u))+g(f(\mathbf v)).$$
- **Omogeneità:**
$$(g\circ f)(\lambda\mathbf u)=g\big(f(\lambda\mathbf u)\big)\overset{f\text{ lin.}}{=}g\big(\lambda f(\mathbf u)\big)\overset{g\text{ lin.}}{=}\lambda\,g(f(\mathbf u)).\ \blacksquare$$

> [!tip] Collegamento
> Con le matrici: $\ell_B\circ\ell_A=\ell_{BA}$, perché $B(A\mathbf x)=(BA)\mathbf x$. Per questo il prodotto di matrici è definito "righe per colonne" e non è commutativo.

Teoria: [[Applicazioni lineari, nucleo e immagine]]

---

## 5. Lezione 4, Teorema 2 — Struttura delle controimmagini

> [!important] Enunciato
> Sia $\ell:V\to W$ lineare e $\mathbf w_0\in\operatorname{im}\ell$, con $\ell(\mathbf v_0)=\mathbf w_0$. Allora
> $$\ell^{-1}(\mathbf w_0)=\mathbf v_0+\ker\ell=\{\mathbf v_0+\mathbf u:\ \mathbf u\in\ker\ell\}.$$
> Se invece $\mathbf w_0\notin\operatorname{im}\ell$, allora $\ell^{-1}(\mathbf w_0)=\varnothing$.

**Idea.** Due soluzioni differiscono per un elemento del nucleo. "Soluzione generale = particolare + omogenea."

**Dimostrazione.** Doppia inclusione.

**(⊆)** Sia $\mathbf v\in\ell^{-1}(\mathbf w_0)$, cioè $\ell(\mathbf v)=\mathbf w_0$. Per linearità
$$\ell(\mathbf v-\mathbf v_0)=\ell(\mathbf v)-\ell(\mathbf v_0)=\mathbf w_0-\mathbf w_0=\mathbf 0.$$
Quindi $\mathbf u:=\mathbf v-\mathbf v_0\in\ker\ell$ e $\mathbf v=\mathbf v_0+\mathbf u\in\mathbf v_0+\ker\ell$.

**(⊇)** Sia $\mathbf u\in\ker\ell$. Allora
$$\ell(\mathbf v_0+\mathbf u)=\ell(\mathbf v_0)+\ell(\mathbf u)=\mathbf w_0+\mathbf 0=\mathbf w_0,$$
quindi $\mathbf v_0+\mathbf u\in\ell^{-1}(\mathbf w_0)$. $\blacksquare$

> [!tip] Conseguenze
> - Geometricamente $\ell^{-1}(\mathbf w_0)$ è il nucleo **traslato** di $\mathbf v_0$ (sottospazio affine).
> - Corollario: $\ell$ iniettiva $\iff\ker\ell=\{\mathbf 0\}$.
> - Per i sistemi: le soluzioni di $A\mathbf x=\mathbf b$ sono $\mathbf x_0+\ker A$.

Teoria: [[Applicazioni lineari, nucleo e immagine]]

---

## 6. Lezione 5, Teorema 2 — Matrice rappresentativa e cambio di basi

> [!important] Enunciato
> Sia $\ell:V\to W$ lineare. Siano $\mathcal B,\widetilde{\mathcal B}$ basi di $V$ e $\mathcal C,\widetilde{\mathcal C}$ basi di $W$. Siano $A=M^{\mathcal B}_{\mathcal C}(\ell)$ e $\widetilde A=M^{\widetilde{\mathcal B}}_{\widetilde{\mathcal C}}(\ell)$. Allora
> $$\boxed{\widetilde A=S_W^{-1}\,A\,S_V}$$
> dove $S_V$ è la matrice di passaggio da $\mathcal B$ a $\widetilde{\mathcal B}$ e $S_W$ quella da $\mathcal C$ a $\widetilde{\mathcal C}$.
> Caso endomorfismo ($V=W$, stesse basi in partenza e arrivo): $\widetilde A=S^{-1}AS$, cioè le due matrici sono **simili**.

**Idea.** Nuove coordinate in $V$ → vecchie ($S_V$) → applico $A$ → vecchie coordinate in $W$ → nuove ($S_W^{-1}$). Si legge da destra a sinistra.

**Lemma usato (Lezione 5, Teorema 1).** Se $\mathbf c=[\mathbf v]_{\mathcal B}$ e $\tilde{\mathbf c}=[\mathbf v]_{\widetilde{\mathcal B}}$, allora $\mathbf c=S\tilde{\mathbf c}$, con $S$ invertibile.
*Dim. veloce.* Per definizione di $S$: $\tilde{\mathbf v}_j=\sum_iS_{ij}\mathbf v_i$. Allora
$$\mathbf v=\sum_j\tilde c_j\tilde{\mathbf v}_j=\sum_i\Big(\sum_jS_{ij}\tilde c_j\Big)\mathbf v_i.$$
Per l'unicità delle coordinate, $c_i=\sum_jS_{ij}\tilde c_j$, cioè $\mathbf c=S\tilde{\mathbf c}$. Se $S\tilde{\mathbf c}=\mathbf 0$, allora $\mathbf v=\mathbf 0$, quindi $\tilde{\mathbf c}=\mathbf 0$. Dunque $\ker S=\{\mathbf 0\}$ e $S$ è invertibile.

**Dimostrazione.** Fisso $\mathbf v\in V$ e pongo
$$\mathbf b=[\mathbf v]_{\mathcal B},\quad\tilde{\mathbf b}=[\mathbf v]_{\widetilde{\mathcal B}},\quad\mathbf c=[\ell(\mathbf v)]_{\mathcal C},\quad\tilde{\mathbf c}=[\ell(\mathbf v)]_{\widetilde{\mathcal C}}.$$
Per il teorema di rappresentazione:
$$\mathbf c=A\mathbf b,\qquad\tilde{\mathbf c}=\widetilde A\tilde{\mathbf b}.$$
Per il lemma:
$$\mathbf b=S_V\tilde{\mathbf b},\qquad\mathbf c=S_W\tilde{\mathbf c}\ \Rightarrow\ \tilde{\mathbf c}=S_W^{-1}\mathbf c.$$
Quindi
$$\tilde{\mathbf c}=S_W^{-1}\mathbf c=S_W^{-1}A\mathbf b=S_W^{-1}AS_V\tilde{\mathbf b}.$$
Confrontando con $\tilde{\mathbf c}=\widetilde A\tilde{\mathbf b}$:
$$\widetilde A\tilde{\mathbf b}=(S_W^{-1}AS_V)\tilde{\mathbf b}\quad\text{per ogni }\tilde{\mathbf b}\in\mathbb K^n,$$
perché $\mathbf v$ è arbitrario e le sue coordinate coprono tutto $\mathbb K^n$. Prendendo $\tilde{\mathbf b}=\mathbf e_j$ le colonne coincidono una per una, quindi $\widetilde A=S_W^{-1}AS_V$. $\blacksquare$

> [!warning] Errore tipico
> Sbagliare l'ordine. È $S_W^{-1}AS_V$, **non** $S_VAS_W^{-1}$. $S$ ha per colonne la base **nuova** in coordinate **vecchie** e manda coordinate nuove in vecchie.

Teoria: [[Cambio di base e matrice di passaggio]] · [[Teorema di rappresentazione e matrice rappresentativa]]

---

## 7. Lezione 9 (parte 3), Teorema 4 — Determinante di matrici simili

> [!important] Enunciato
> Se $A$ e $B$ sono simili, cioè $B=S^{-1}AS$ con $S$ invertibile, allora $\det A=\det B$.

**Idea.** Binet, e $\det(S^{-1})=1/\det S$.

**Dimostrazione.** Da $SS^{-1}=I$ e Binet: $\det S\cdot\det(S^{-1})=\det I=1$, quindi $\det(S^{-1})=\dfrac1{\det S}$ (con $\det S\ne0$). Allora
$$\det B=\det(S^{-1}AS)\overset{\text{Binet}}{=}\det(S^{-1})\,\det A\,\det S=\frac1{\det S}\,\det A\,\det S=\det A.\ \blacksquare$$

> [!tip] Conseguenza
> Il determinante di un endomorfismo $L$ non dipende dalla base: le sue matrici in basi diverse sono simili (punto 6).

Teoria: [[Similitudine, potenze e interpretazione geometrica del determinante]] · [[Applicazioni dei determinanti — Binet, inversa, Cramer, Kronecker]]

---

## 9. Lezione 10 (parte 2), Teorema 2 — Invarianza del polinomio caratteristico

> [!important] Enunciato
> Se $A$ e $B$ sono simili, allora $p_A(\lambda)=p_B(\lambda)$, dove $p_A(\lambda)=\det(A-\lambda I)$.

**Idea.** Anche $\lambda I$ si scrive come $S^{-1}(\lambda I)S$. Raccolgo e applico il punto 7.

**Dimostrazione.** Sia $B=S^{-1}AS$. Poiché $\lambda I$ commuta con tutto,
$$S^{-1}(\lambda I)S=\lambda S^{-1}S=\lambda I.$$
Quindi
$$B-\lambda I=S^{-1}AS-S^{-1}(\lambda I)S=S^{-1}(A-\lambda I)S.$$
Allora $B-\lambda I$ è simile ad $A-\lambda I$. Per Binet (o per il punto 7):
$$p_B(\lambda)=\det\big(S^{-1}(A-\lambda I)S\big)=\det(S^{-1})\det(A-\lambda I)\det S=\det(A-\lambda I)=p_A(\lambda).\ \blacksquare$$

> [!tip] Conseguenze
> - Matrici simili hanno gli stessi autovalori, con le stesse molteplicità algebriche, e stessi traccia e determinante.
> - Ha senso il polinomio caratteristico di un endomorfismo, indipendente dalla base.
> - **Il viceversa è falso**: $\begin{bmatrix}1&1\\0&1\end{bmatrix}$ e $I_2$ hanno lo stesso $p$ ma non sono simili ($I_2$ è simile solo a se stessa).

Teoria: [[Criterio di diagonalizzabilità e invarianza del polinomio caratteristico]]

---

## 10. Lezione 11, Teorema 1 — Teoremi di Carnot e Pitagora

> [!important] Enunciato
> Sia $V$ uno spazio euclideo e $\mathbf u,\mathbf v\in V$. Allora:
> - (i) **Carnot:** $\|\mathbf u+\mathbf v\|^2=\|\mathbf u\|^2+\|\mathbf v\|^2+2\langle\mathbf u,\mathbf v\rangle$;
> - (ii) **Pitagora:** se $\mathbf u\perp\mathbf v$, allora $\|\mathbf u+\mathbf v\|^2=\|\mathbf u\|^2+\|\mathbf v\|^2$.

**Idea.** È il quadrato di un binomio $(a+b)^2=a^2+2ab+b^2$, fatto con il prodotto scalare.

**Dimostrazione.** (i) Per definizione di norma e per la bilinearità (prima nel primo argomento, poi nel secondo):
$$\|\mathbf u+\mathbf v\|^2=\langle\mathbf u+\mathbf v,\mathbf u+\mathbf v\rangle=\langle\mathbf u,\mathbf u\rangle+\langle\mathbf u,\mathbf v\rangle+\langle\mathbf v,\mathbf u\rangle+\langle\mathbf v,\mathbf v\rangle.$$
Per la simmetria $\langle\mathbf v,\mathbf u\rangle=\langle\mathbf u,\mathbf v\rangle$. Inoltre $\langle\mathbf u,\mathbf u\rangle=\|\mathbf u\|^2$ e $\langle\mathbf v,\mathbf v\rangle=\|\mathbf v\|^2$. Quindi
$$\|\mathbf u+\mathbf v\|^2=\|\mathbf u\|^2+\|\mathbf v\|^2+2\langle\mathbf u,\mathbf v\rangle.$$
(ii) Se $\mathbf u\perp\mathbf v$, allora $\langle\mathbf u,\mathbf v\rangle=0$ e (i) diventa Pitagora. $\blacksquare$

> [!tip] Perché si chiamano così
> - Triangolo rettangolo con cateti $\mathbf u,\mathbf v$ e ipotenusa $\mathbf u+\mathbf v$: (ii) dà $c^2=a^2+b^2$.
> - Triangolo con lati $\mathbf u,\mathbf v$ e angolo $\alpha$ tra loro; terzo lato $\mathbf v-\mathbf u$. Carnot con $-\mathbf u$ dà $c^2=a^2+b^2-2ab\cos\alpha$ (teorema del coseno), perché nel piano $\langle\mathbf u,\mathbf v\rangle=\|\mathbf u\|\|\mathbf v\|\cos\alpha$.
> - Vale anche il viceversa di Pitagora: se $\|\mathbf u+\mathbf v\|^2=\|\mathbf u\|^2+\|\mathbf v\|^2$, Carnot dà $\langle\mathbf u,\mathbf v\rangle=0$.

Teoria: [[Prodotti scalari, spazi euclidei e basi ortonormali]]

---

## 11. Lezione 11, Teorema 4 — Coordinate rispetto a una base ortogonale

> [!important] Enunciato
> Sia $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ una base **ortogonale** di $V$ euclideo. Le coordinate $(c_1,\dots,c_n)$ di $\mathbf v\in V$ rispetto a $\mathcal B$ sono i **coefficienti di Fourier**:
> $$c_j=\frac{\langle\mathbf v,\mathbf v_j\rangle}{\|\mathbf v_j\|^2}.$$
> Se $\mathcal B$ è **ortonormale**: $c_j=\langle\mathbf v,\mathbf v_j\rangle$.

**Idea.** Faccio il prodotto scalare con $\mathbf v_j$: per ortogonalità sopravvive solo il termine $j$-esimo.

**Dimostrazione.** Sia $\mathbf v=\sum_{i=1}^nc_i\mathbf v_i$. Fisso $j$. Per la linearità nel primo argomento:
$$\langle\mathbf v,\mathbf v_j\rangle=\Big\langle\sum_{i=1}^nc_i\mathbf v_i,\mathbf v_j\Big\rangle=\sum_{i=1}^nc_i\langle\mathbf v_i,\mathbf v_j\rangle.$$
Per l'ortogonalità $\langle\mathbf v_i,\mathbf v_j\rangle=0$ se $i\ne j$. Resta solo $i=j$:
$$\langle\mathbf v,\mathbf v_j\rangle=c_j\langle\mathbf v_j,\mathbf v_j\rangle=c_j\|\mathbf v_j\|^2.$$
Un vettore di una base non è nullo, quindi $\|\mathbf v_j\|\ne0$ e posso dividere:
$$c_j=\frac{\langle\mathbf v,\mathbf v_j\rangle}{\|\mathbf v_j\|^2}.$$
Se la base è ortonormale, $\|\mathbf v_j\|=1$ e $c_j=\langle\mathbf v,\mathbf v_j\rangle$. $\blacksquare$

> [!example] Esempio lampo
> $\mathbf v=(3,2)$, base ortogonale $\{(1,1),(1,-1)\}$: $c_1=\frac{3+2}{2}=\frac52$, $c_2=\frac{3-2}{2}=\frac12$. Nessun sistema da risolvere.

> [!warning]
> La formula vale **solo** per basi ortogonali. Con base ortogonale non normalizzata non dimenticare $\|\mathbf v_j\|^2$ al denominatore (al quadrato).

Teoria: [[Prodotti scalari, spazi euclidei e basi ortonormali]]

---

## 12. Lezione 12bis, Teorema 4 — Segno di una forma quadratica e autovalori

> [!important] Enunciato
> Sia $A$ simmetrica reale di ordine $n$, con autovalori $\lambda_1,\dots,\lambda_n$ (reali per il teorema spettrale). Sia $Q(\mathbf x)=\langle A\mathbf x,\mathbf x\rangle=\mathbf x^TA\mathbf x$. Allora:
> - $A$ definita positiva (negativa) $\iff$ $\lambda_j>0$ ($\lambda_j<0$) per ogni $j$;
> - $A$ semidefinita positiva (negativa) $\iff$ $\lambda_j\ge0$ ($\lambda_j\le0$) per ogni $j$;
> - $A$ indefinita $\iff$ esiste un autovalore $>0$ e uno $<0$.

**Idea.** Nella base ortonormale di autovettori, $Q$ diventa $\lambda_1y_1^2+\dots+\lambda_ny_n^2$. Il segno di una somma di quadrati si legge dai pesi.

**Dimostrazione.**
1. **Teorema spettrale:** esiste $S$ ortogonale ($S^{-1}=S^T$) con $A=SDS^T$, $D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$.
2. **Spostare $S$:** per ogni matrice $S$, $\langle S\mathbf a,\mathbf b\rangle=\mathbf b^TS\mathbf a=(S^T\mathbf b)^T\mathbf a=\langle\mathbf a,S^T\mathbf b\rangle$.
3. Quindi, posto $\mathbf y:=S^T\mathbf x$:
$$Q(\mathbf x)=\langle SDS^T\mathbf x,\mathbf x\rangle=\langle DS^T\mathbf x,S^T\mathbf x\rangle=\langle D\mathbf y,\mathbf y\rangle=\lambda_1y_1^2+\dots+\lambda_ny_n^2=:Q_0(\mathbf y).$$
4. **$Q$ e $Q_0$ hanno lo stesso segno.** La mappa $\mathbf x\mapsto\mathbf y=S^T\mathbf x$ è biiettiva ($S^T$ invertibile) e $\mathbf x=\mathbf 0\iff\mathbf y=\mathbf 0$. Quindi $Q$ su $\mathbf x\ne\mathbf 0$ e $Q_0$ su $\mathbf y\ne\mathbf 0$ assumono gli stessi valori.
5. **Segno di $Q_0$.** Basta verificare ogni caso su $Q_0$.
   - Tutti $\lambda_j>0$ e $\mathbf y\ne\mathbf 0$: almeno un $y_j^2>0$, gli altri addendi sono $\ge0$, quindi $Q_0(\mathbf y)>0$. Viceversa, se $Q_0>0$ su $\mathbf y\ne\mathbf 0$, allora $Q_0(\mathbf e_j)=\lambda_j>0$ per ogni $j$.
   - Tutti $\lambda_j\ge0$: ogni addendo è $\ge0$, quindi $Q_0\ge0$. Viceversa, $Q_0(\mathbf e_j)=\lambda_j\ge0$.
   - $\lambda_h>0$ e $\lambda_k<0$: $Q_0(\mathbf e_h)=\lambda_h>0$ e $Q_0(\mathbf e_k)=\lambda_k<0$, quindi indefinita. Viceversa, se non c'è un autovalore per segno, tutti sono $\ge0$ o tutti $\le0$, e $Q_0$ è semidefinita, non indefinita.
   - I casi negativi seguono applicando quanto sopra a $-A$ (autovalori $-\lambda_j$). $\blacksquare$

> [!tip] Lettura geometrica
> $\mathbf y=S^T\mathbf x$ sono le coordinate di $\mathbf x$ nella base ortonormale di autovettori (assi principali). In quegli assi non ci sono termini misti $y_iy_j$.
> Caso $n=2$: $\det A<0$ ⇒ indefinita; $\det A=0$ ⇒ semidefinita non definita; $\det A>0$ ⇒ definita, con il segno di $a_{11}$.

Teoria: [[Forme quadratiche e criterio di Sylvester]] · [[Gram-Schmidt, matrici ortogonali e teorema spettrale]]
