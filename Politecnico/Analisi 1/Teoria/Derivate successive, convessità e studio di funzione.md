---
tags:
  - analisi1
  - derivate
  - convessità
  - studio-di-funzione
  - politecnico
---
# Derivate successive, convessità e studio di funzione

Fonte: appunti a mano [[Drawing 2026-11-23 08.02.27.excalidraw|lezione del 23/11]].
Prosegue da [[Teoremi di Rolle e Lagrange, monotonia]]. Esercizi: [[Convessità e studio di funzione — Esercizi]].

## 0. L'idea in parole povere

- La **derivata prima** dice se $f$ **sale o scende**.
- La **derivata seconda** dice **come curva** il grafico:
  - $f''>0$: la pendenza aumenta, il grafico curva verso l'alto come una scodella $\cup$ (**convessa**);
  - $f''<0$: la pendenza diminuisce, il grafico curva verso il basso come una cupola $\cap$ (**concava**).
- Un **flesso** è un punto in cui il grafico passa da $\cup$ a $\cap$ o viceversa.

Con monotonia, convessità, limiti e asintoti si disegna il grafico: è lo **studio di funzione**.

## 1. Derivabilità di una funzione definita a tratti

$$f(x)=\begin{cases}\varphi(x)&x<x_0\\\psi(x)&x\ge x_0\end{cases}\qquad\varphi,\psi\text{ derivabili.}$$

Lontano da $x_0$, $f$ è derivabile perché lo sono $\varphi$ e $\psi$. Il problema è solo **in $x_0$**. Procedura:

1. **Continuità in $x_0$.** Controlla che
   $$\lim_{x\to x_0^-}\varphi(x)=\lim_{x\to x_0^+}\psi(x)=\psi(x_0).$$
   Se non vale, $f$ **non è derivabile** (derivabile ⇒ continua). Fine.
2. **Derivate dei pezzi.** Calcola $\varphi'(x)$ per $x<x_0$ e $\psi'(x)$ per $x>x_0$, con le regole di derivazione.
3. **Confronta i limiti delle derivate:**
   $$\lim_{x\to x_0^-}\varphi'(x)\overset?=\lim_{x\to x_0^+}\psi'(x).$$
   - Entrambi uguali a $L$ finito ⇒ $f'(x_0)=L$ (per il [[Teoremi di Rolle e Lagrange, monotonia#7. Limite della derivata|teorema del limite della derivata]], che richiede la continuità del punto 1).
   - Finiti ma diversi ⇒ **punto angoloso**, non derivabile.
   - Uno o entrambi infiniti ⇒ non derivabile (flesso a tangente verticale, cuspide o punto angoloso con un lato verticale).
   - I limiti **non esistono** ⇒ il teorema non dice nulla. Torna alla definizione e calcola il rapporto incrementale da destra e da sinistra:
     $$\lim_{h\to0^-}\frac{\varphi(x_0+h)-\psi(x_0)}h\overset?=\lim_{h\to0^+}\frac{\psi(x_0+h)-\psi(x_0)}h.$$

> [!warning] Correzione agli appunti
> Negli appunti $\psi$ e $\varphi$ sono scambiati nei limiti (il pezzo di sinistra deve andare con $x\to x_0^-$). Qui sono sistemati.

> [!example] Esempio dagli appunti
> $f(x)=0$ per $0\le x\le1$, $f(x)=1$ per $1<x\le2$. In $x=1$: limite sinistro $0$, limite destro $1$. Non è continua, quindi non è derivabile. Ci si ferma al punto 1.

> [!example] Esempio in cui serve il punto 4 (aggiunto)
> $f(x)=x^2\sin\frac1x$ per $x\ne0$, $f(0)=0$. Per $x\ne0$, $f'(x)=2x\sin\frac1x-\cos\frac1x$, che non ha limite per $x\to0$. Con la definizione: $\frac{f(h)-f(0)}h=h\sin\frac1h\to0$. Quindi $f'(0)=0$.

## 2. Derivate successive

Se $f$ è derivabile in $(a,b)$, la **funzione derivata** è $x\mapsto f'(x)$. Se a sua volta è derivabile, si ottiene la **derivata seconda**
$$f''(x)=D^2f(x)=\frac{d^2f}{dx^2}(x).$$
Iterando si ha la derivata $n$-esima $f^{(n)}(x)=D^nf(x)=\frac{d^nf}{dx^n}(x)$. $n$ è l'**ordine di derivazione**.

**Teorema (test della derivata seconda).** Sia $f$ derivabile due volte in $(a,b)$ e $x_0\in(a,b)$ **stazionario** ($f'(x_0)=0$).
- $f''(x_0)>0$ ⇒ $x_0$ è punto di **minimo relativo**.
- $f''(x_0)<0$ ⇒ $x_0$ è punto di **massimo relativo**.
- $f''(x_0)=0$ ⇒ **nessuna conclusione**: $x^4$ (minimo), $-x^4$ (massimo) e $x^3$ (flesso) hanno tutte $f'(0)=f''(0)=0$.

*Perché (aggiunto).* Se $f''(x_0)>0$, allora $f'$ è strettamente crescente "in $x_0$": per $x$ vicino a $x_0$, $\frac{f'(x)-f'(x_0)}{x-x_0}>0$. Siccome $f'(x_0)=0$, $f'(x)<0$ a sinistra e $f'(x)>0$ a destra. Quindi $f$ scende e poi sale: minimo. (È il criterio della tabella dei segni di $f'$ visto in [[Teoremi di Rolle e Lagrange, monotonia]].)

## 3. Convessità

### Definizione

Siano $x_1<x_2$ in $(a,b)$, $P_1=(x_1,f(x_1))$ e $P_2=(x_2,f(x_2))$. La retta per $P_1$ e $P_2$ (la **corda**) è
$$y=f(x_1)+\frac{f(x_2)-f(x_1)}{x_2-x_1}\,(x-x_1).$$
Per $x\in[x_1,x_2]$ il punto $(x,y)$ percorre il segmento $\overline{P_1P_2}$.

> [!warning] Correzione agli appunti
> Negli appunti l'ultimo fattore è $(x_2-x_1)$. Deve essere $(x-x_1)$: con $(x_2-x_1)$ si ottiene la costante $y=f(x_2)$, che non è una retta per $P_1$.

**Def.** $f$ è **convessa** in $(a,b)$ se per ogni $x_1,x_2\in(a,b)$ il grafico tra $P_1$ e $P_2$ sta **sotto** la corda $\overline{P_1P_2}$ (al massimo la tocca):
$$f(x)\le f(x_1)+\frac{f(x_2)-f(x_1)}{x_2-x_1}(x-x_1)\qquad\forall x_1<x_2\text{ in }(a,b),\ \forall x\in[x_1,x_2].\qquad(*)$$

**Forma equivalente con $\lambda$:**
$$f\big(\lambda x_1+(1-\lambda)x_2\big)\le\lambda f(x_1)+(1-\lambda)f(x_2)\qquad\forall\lambda\in[0,1].$$
Al variare di $\lambda$ da $1$ a $0$, $\lambda x_1+(1-\lambda)x_2$ percorre tutti i punti tra $x_1$ e $x_2$. A destra c'è l'ordinata corrispondente sulla corda. Si legge: "$f$ della media ≤ media delle $f$".

**Concava:** $f$ concava in $(a,b)$ $\iff$ $-f$ convessa. Il grafico sta **sopra** le corde, e la disuguaglianza si rovescia.

### Criteri

**Teorema (1° ordine).** Sia $f$ derivabile in $(a,b)$.
$$f\text{ convessa}\iff f(x)\ge f(x_0)+f'(x_0)(x-x_0)\qquad\forall x,x_0\in(a,b).$$
In parole: il grafico sta **sopra ogni sua retta tangente**. Per $f$ concava il grafico sta **sotto** le tangenti.

**Teorema (2° ordine).** Sia $f$ derivabile due volte in $(a,b)$.
$$f\text{ convessa in }(a,b)\iff f''(x)\ge0\quad\forall x\in(a,b);\qquad f\text{ concava}\iff f''(x)\le0.$$

> [!tip] Perché funziona il 2° ordine (aggiunto)
> $f''\ge0$ ⇔ $f'$ crescente ⇔ le pendenze delle tangenti aumentano andando verso destra ⇔ forma a scodella. È lo stesso ragionamento del test di monotonia, applicato a $f'$ invece che a $f$.

**Esempio.** $f(x)=|x|$ è convessa su $\mathbb R$ (ogni corda sta sopra il grafico), ma i due criteri non si applicano in $0$, dove $f$ non è derivabile. Morale: **convessa non richiede derivabile**; i criteri sono solo strumenti comodi.

> [!tip] Applicazione: disuguaglianze dalla tangente
> Se $f$ è concava, $f(x)\le f(x_0)+f'(x_0)(x-x_0)$. Con $f=\log(1+x)$ e $x_0=0$ si ottiene $\log(1+x)\le x$. Vedi l'esercizio 1 in [[Convessità e studio di funzione — Esercizi]].

## 4. Punti di flesso (completamento)

Gli appunti usano il termine "flesso" senza definirlo.

**Def.** Sia $f$ continua in $x_0$. $x_0$ è un **punto di flesso** se:
- il grafico ha una retta tangente in $x_0$ (anche verticale);
- $f$ cambia concavità in $x_0$: convessa da un lato e concava dall'altro, in un intorno.

**Tipi:**
- **a tangente orizzontale**: $f'(x_0)=0$, come $x^3$ in $0$;
- **a tangente obliqua**: $f'(x_0)\ne0$ finita;
- **a tangente verticale**: $f'(x)\to\pm\infty$ (stesso segno da entrambi i lati), come $\sqrt[3]x$ in $0$.

**Condizione necessaria.** Se $f$ è derivabile due volte e $x_0$ è un flesso, allora $f''(x_0)=0$.
**Non è sufficiente:** $f(x)=x^4$ ha $f''(0)=0$, ma $f''=12x^2\ge0$ non cambia segno, quindi $0$ non è un flesso (è un minimo).

> [!tip] Regola pratica
> I flessi si cercano dove $f''$ **cambia segno**. Fai la tabella dei segni di $f''$, come per $f'$.

## 5. Schema dello studio di funzione

1. **Dominio**; simmetrie (pari, dispari, periodica).
2. **Limiti** agli estremi del dominio; continuità.
3. **Segno** e intersezioni con gli assi.
4. **Asintoti:**
   - verticali: $x=x_0$ se $\lim_{x\to x_0^\pm}f=\pm\infty$;
   - orizzontali: $y=\ell$ se $\lim_{x\to\pm\infty}f=\ell$ finito;
   - obliqui: $y=mx+q$ con $m=\lim\frac{f(x)}x$ finito e non nullo, e $q=\lim(f(x)-mx)$ finito. Va controllato **separatamente** per $+\infty$ e $-\infty$.
5. **$f'$**: derivabilità (punti angolosi, cuspidi), segno di $f'$, monotonia, massimi e minimi.
6. **$f''$**: segno di $f''$, convessità, flessi.
7. **Grafico**: metti insieme tutto. Controlla la coerenza: i limiti devono concordare con la monotonia, gli asintoti con la convessità.

Esempio completo svolto: $f(x)=(2x-1)e^{2/x}$ in [[Convessità e studio di funzione — Esercizi#Studio di funzione 1|Convessità e studio di funzione — Esercizi]].
