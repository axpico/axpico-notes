---
tags:
  - analisi1
  - derivate
  - de-lhopital
  - taylor
  - limiti
  - politecnico
---
# Teorema di de L'Hôpital e formula di Taylor

Fonte: appunti a mano [[Drawing 2026-11-27 15.13.33.excalidraw|lezione del 27/11]].
Prerequisiti: [[Derivate]], [[Teoremi di Rolle e Lagrange, monotonia]], [[Confronti e stime asintotiche]] (o-piccolo, $\sim$).
Prosegue da [[Derivate successive, convessità e studio di funzione]].

## 0. L'idea in parole povere

- **de L'Hôpital.** Per una forma $\frac00$ o $\frac\infty\infty$ puoi sostituire $\frac fg$ con $\frac{f'}{g'}$. Vicino a $x_0$ due funzioni che tendono a 0 si comportano come le loro rette tangenti, e il rapporto delle tangenti è il rapporto delle pendenze.
- **Taylor.** Ogni funzione abbastanza derivabile, vicino a $x_0$, è **quasi un polinomio**. La tangente è l'approssimazione di grado 1. Aggiungendo termini con $f'',f''',\dots$ l'approssimazione migliora, e l'errore diventa "più piccolo di $(x-x_0)^n$".
- **Perché servono.** Molti limiti, come $\frac{x-\sin x}{x^3}$, non si risolvono con i limiti notevoli al primo ordine: $\sin x\sim x$ dà $x-x=0$ e si perde tutto. Taylor dice **cosa resta** dopo la cancellazione.

## 1. Teorema di de L'Hôpital

**Teorema.** Siano $f,g$ derivabili in $(a,b)\setminus\{x_0\}$, con
$$\lim_{x\to x_0}f(x)=\lim_{x\to x_0}g(x)=0,$$
e $g'(x)\ne0$ in $(a,b)\setminus\{x_0\}$. **Se esiste**
$$\lim_{x\to x_0}\frac{f'(x)}{g'(x)}=L\quad(L\in\mathbb R\cup\{\pm\infty\}),$$
allora esiste anche $\lim_{x\to x_0}\frac{f(x)}{g(x)}$ e vale $L$.

**Vale anche:**
1. per $f,g\to\pm\infty$ (forma $\frac\infty\infty$), anche con segni diversi;
2. per i limiti destro e sinistro, $x\to x_0^\pm$;
3. per $x\to+\infty$, con $f,g$ derivabili in $(a,+\infty)$;
4. per $x\to-\infty$, con $f,g$ derivabili in $(-\infty,a)$.

> [!warning] È una condizione **sufficiente**
> Il teorema dice: se $\lim\frac{f'}{g'}$ esiste, allora $\lim\frac fg$ è uguale. Se $\lim\frac{f'}{g'}$ **non esiste**, non puoi concludere nulla: $\lim\frac fg$ può esistere lo stesso (Esempio 3).
> Prima di applicarlo, verifica **sempre** che sia davvero $\frac00$ o $\frac\infty\infty$. Su $\frac{x+1}{x+2}$ per $x\to0$, che non è indeterminata, darebbe $1$ invece di $\frac12$.

> [!tip] Come scriverlo correttamente
> Quando applichi H più volte di fila, ogni uguaglianza è giustificata solo **a posteriori**, cioè dopo aver trovato l'ultimo limite. Scrivi la catena con "$\overset H=$" e verifica che l'ultimo limite esista.

### Esempio 1
$$\lim_{x\to0}\frac{x-\sin x}{x^3}\qquad\left[\tfrac00\right]$$
Tentativo con gli o-piccoli: $\sin x=x+o(x)$ dà $\frac{o(x)}{x^3}$, che è ancora indeterminato. Il primo ordine non basta.

Con H, $f=x-\sin x$ e $g=x^3$:
$$\lim_{x\to0}\frac{x-\sin x}{x^3}\overset H=\lim_{x\to0}\frac{1-\cos x}{3x^2}\overset H=\lim_{x\to0}\frac{\sin x}{6x}\overset H=\lim_{x\to0}\frac{\cos x}{6}=\frac16.$$
L'ultimo limite esiste, quindi tutte le uguaglianze della catena valgono.
(Il secondo passaggio si può chiudere anche col limite notevole $\frac{1-\cos x}{x^2}\to\frac12$, che dà $\frac12\cdot\frac13=\frac16$.)

> [!warning] Correzione agli appunti
> $g'(x)=3x^2$, non $2x^2$ come nella prima riga.

### Gerarchia degli infiniti
Per $\alpha>0$, $a>1$:
$$\lim_{x\to+\infty}\frac{\log_ax}{x^\alpha}\overset H=\lim_{x\to+\infty}\frac{\frac{1}{x\ln a}}{\alpha x^{\alpha-1}}=\lim_{x\to+\infty}\frac{1}{\alpha\ln a\cdot x^\alpha}=0.$$
$$\lim_{x\to+\infty}\frac{x^\alpha}{a^x}\overset H=\lim_{x\to+\infty}\frac{\alpha x^{\alpha-1}}{a^x\ln a}\overset H=\dots=0.$$
Ogni applicazione abbassa di 1 l'esponente di $x$ e lascia $a^x$ al denominatore. Dopo $k=\lceil\alpha\rceil$ passaggi l'esponente $\alpha-k$ è $\le0$, quindi il numeratore è limitato e il denominatore tende a $+\infty$.
(Gli appunti scrivono $\frac{\alpha!}{a^x(\ln a)^\alpha}$: vale solo per $\alpha$ intero.)
Ricorda che $\frac{d}{dx}\log_ax=\frac{1}{x\ln a}=\frac{\log_ae}{x}$.

**Morale:** $\log\ll$ potenze $\ll$ esponenziali, per $x\to+\infty$.

### Altre forme indeterminate
**$0\cdot\infty$.** Se $f\to0$ e $g\to\infty$, riscrivi il prodotto come quoziente:
$$fg=\frac{f}{1/g}\ \left[\tfrac00\right]\qquad\text{oppure}\qquad fg=\frac{g}{1/f}\ \left[\tfrac\infty\infty\right].$$
Scegli la forma in cui le derivate vengono più semplici. Di solito conviene lasciare il logaritmo al numeratore.

**Esempio 2** (negli appunti "da fare"). Per $a>1$, $\alpha>0$:
$$\lim_{x\to0^+}x^\alpha\log_ax=\lim_{x\to0^+}\frac{\log_ax}{x^{-\alpha}}\ \left[\tfrac{-\infty}{+\infty}\right]\overset H=\lim_{x\to0^+}\frac{\frac1{x\ln a}}{-\alpha x^{-\alpha-1}}=\lim_{x\to0^+}\frac{-x^\alpha}{\alpha\ln a}=0.$$

**$\infty-\infty$, $1^\infty$, $0^0$, $\infty^0$ (completamento).**
- $\infty-\infty$: raccogli o fai denominatore comune per arrivare a $\frac00$ o $\frac\infty\infty$.
- Esponenziali: $f^g=e^{g\ln f}$. Calcola il limite dell'esponente $g\ln f$, che è una forma $0\cdot\infty$. Esempio: $x^x=e^{x\ln x}\to e^0=1$ per $x\to0^+$ (Esempio 2 con $\alpha=1$).

### Esempio 3 — H non si applica, ma il limite esiste
$$\lim_{x\to+\infty}\frac{x+\sin(x^2)}{1+x^2}\qquad\left[\tfrac\infty\infty\right]$$
Con H: $\frac{1+2x\cos(x^2)}{2x}=\frac1{2x}+\cos(x^2)$, che oscilla tra $-1$ e $1$: il limite **non esiste**. Il teorema non dice nulla.
Con il confronto, sapendo $-1\le\sin(x^2)\le1$:
$$\frac{x-1}{1+x^2}\le\frac{x+\sin(x^2)}{1+x^2}\le\frac{x+1}{1+x^2},$$
e i due estremi tendono a $0$. Quindi il limite vale $0$.
(Gli appunti usano $-\frac{1+x}{1+x^2}$ come minorante: funziona anche quello, ma è meno stretto.)

### Esempio 4 — H gira in tondo
$$\lim_{x\to+\infty}\frac{\sqrt{1+x^2}}{x}\qquad\left[\tfrac\infty\infty\right]$$
H dà $\frac{x/\sqrt{1+x^2}}{1}=\frac{x}{\sqrt{1+x^2}}$, cioè il **reciproco** della funzione di partenza. Riapplicandolo si torna all'inizio. Niente da fare.
Calcolo diretto: per $x>0$, $\sqrt{1+x^2}=|x|\sqrt{1+\frac1{x^2}}=x\sqrt{1+\frac1{x^2}}$, quindi
$$\frac{\sqrt{1+x^2}}{x}=\sqrt{1+\tfrac1{x^2}}\to1.$$
(Per $x\to-\infty$, $|x|=-x$ e il limite vale $-1$.)

## 2. Polinomio e formula di Taylor

**Def.** Sia $f$ derivabile $n$ volte in $x_0$. Il **polinomio di Taylor** di ordine $n$ centrato in $x_0$ è
$$P_n(x;x_0)=f(x_0)+f'(x_0)(x-x_0)+\frac{f''(x_0)}{2!}(x-x_0)^2+\dots+\frac{f^{(n)}(x_0)}{n!}(x-x_0)^n=\sum_{k=0}^n\frac{f^{(k)}(x_0)}{k!}(x-x_0)^k.$$
È l'unico polinomio di grado $\le n$ che ha in $x_0$ **lo stesso valore e le stesse prime $n$ derivate** di $f$.
- $P_1$ è la retta tangente.
- $P_2$ è la parabola che "copia" anche la curvatura.

Il **resto $n$-esimo** è l'errore commesso: $R_n(x;x_0)=f(x)-P_n(x;x_0)$.

**Teorema (formula di Taylor con resto di Peano).** Sia $f$ derivabile $n$ volte in $x_0\in(a,b)$. Allora
$$\boxed{f(x)=P_n(x;x_0)+o\big((x-x_0)^n\big)\quad\text{per }x\to x_0}$$
cioè $\lim_{x\to x_0}\frac{R_n(x)}{(x-x_0)^n}=0$. L'errore va a zero **più in fretta** di $(x-x_0)^n$.

**Dimostrazione (caso $n=3$).** Va mostrato che $\lim_{x\to x_0}\frac{f(x)-P_3(x)}{(x-x_0)^3}=0$.
Numeratore e denominatore tendono a $0$. Applico H due volte:
$$\lim_{x\to x_0}\frac{f(x)-P_3(x)}{(x-x_0)^3}\overset H=\lim_{x\to x_0}\frac{f'(x)-f'(x_0)-f''(x_0)(x-x_0)-\frac{f'''(x_0)}2(x-x_0)^2}{3(x-x_0)^2}$$
$$\overset H=\lim_{x\to x_0}\frac{f''(x)-f''(x_0)-f'''(x_0)(x-x_0)}{6(x-x_0)}.$$
Qui **non** applico H una terza volta: servirebbe $f'''$ vicino a $x_0$, che non è nelle ipotesi. Spezzo invece la frazione:
$$=\frac16\left[\lim_{x\to x_0}\frac{f''(x)-f''(x_0)}{x-x_0}-f'''(x_0)\right]=\frac16\big[f'''(x_0)-f'''(x_0)\big]=0.$$
Il limite rimasto è il rapporto incrementale di $f''$, cioè per definizione $f'''(x_0)$. Siccome l'ultimo limite esiste, i passaggi con H sono giustificati. Per $n$ generico: H $n-1$ volte, poi la definizione di $f^{(n)}(x_0)$. $\blacksquare$

> [!warning] Correzioni agli appunti
> Dopo il primo H, il denominatore è $3(x-x_0)^2$ (negli appunti $3(x-x_0)$) e il coefficiente nel numeratore è $\frac{f'''(x_0)}2$ (negli appunti $\frac{f''(x_0)}2$).
> Nota anche: per usare H servono $f',\dots,f^{(n-1)}$ definite in un **intorno** di $x_0$. Se $f^{(n)}(x_0)$ esiste, questo è automatico.

**Formula di Taylor con resto di Lagrange.** Sia $f$ derivabile $n+1$ volte in $(a,b)$. Allora per ogni $x$ esiste $\xi$ tra $x_0$ e $x$ tale che
$$f(x)=P_n(x;x_0)+\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-x_0)^{n+1}.$$
- Per $n=0$: $f(x)=f(x_0)+f'(\xi)(x-x_0)$, cioè il **teorema di Lagrange**. Taylor-Lagrange ne è la generalizzazione.
- Peano dice **come** va a zero l'errore (serve per i limiti). Lagrange dà una **stima numerica** dell'errore (serve per le approssimazioni: se $|f^{(n+1)}|\le M$, allora $|R_n|\le\frac{M}{(n+1)!}|x-x_0|^{n+1}$).

**Mac-Laurin.** Si chiama così la formula di Taylor con centro $x_0=0$.

## 3. Sviluppi di Mac-Laurin da sapere

| $f(x)$ | Sviluppo per $x\to0$ |
|---|---|
| $e^x$ | $1+x+\frac{x^2}{2}+\frac{x^3}{3!}+\dots+\frac{x^n}{n!}+o(x^n)$ |
| $\sin x$ | $x-\frac{x^3}{3!}+\frac{x^5}{5!}-\dots+(-1)^n\frac{x^{2n+1}}{(2n+1)!}+o(x^{2n+2})$ |
| $\cos x$ | $1-\frac{x^2}{2}+\frac{x^4}{4!}-\dots+(-1)^n\frac{x^{2n}}{(2n)!}+o(x^{2n+1})$ |
| $\frac1{1-x}$ | $1+x+x^2+\dots+x^n+o(x^n)$ |
| $\log(1+x)$ | $x-\frac{x^2}2+\frac{x^3}3-\dots+(-1)^{n+1}\frac{x^n}n+o(x^n)$ |
| $(1+x)^\alpha$ *(aggiunto)* | $1+\alpha x+\binom\alpha2x^2+\dots+\binom\alpha nx^n+o(x^n)$, con $\binom\alpha k=\frac{\alpha(\alpha-1)\cdots(\alpha-k+1)}{k!}$ |
| $\arctan x$ *(aggiunto)* | $x-\frac{x^3}3+\frac{x^5}5-\dots+(-1)^n\frac{x^{2n+1}}{2n+1}+o(x^{2n+2})$ |

> [!warning] Correzione agli appunti
> In $\log(1+x)$ il segno del termine $n$-esimo è $(-1)^{n+1}$, non $(-1)^n$. Verifica con $n=1$: il primo termine è $+x$.

**Da dove vengono (esempio $\sin x$).** Le derivate si ripetono ogni 4: $\sin,\cos,-\sin,-\cos$. In $0$ valgono $0,1,0,-1$. I termini pari sono nulli, i dispari alternano il segno.

> [!tip] Perché $\sin x$ ha resto $o(x^{2n+2})$
> Il termine successivo a $\frac{x^{2n+1}}{(2n+1)!}$ di grado pari ha coefficiente $0$. Quindi il resto è più piccolo anche di $x^{2n+2}$. Esempio: $\sin x=x-\frac{x^3}6+o(x^4)$. Lo stesso vale per $\cos x$ con $o(x^{2n+1})$.

## 4. Taylor per calcolare i limiti

**Ricetta.**
1. Sviluppa ogni funzione **fino all'ordine del denominatore** (o del primo termine che non si cancella).
2. Semplifica: i termini uguali si cancellano, gli o-piccoli si sommano ($o(x^n)\pm o(x^n)=o(x^n)$).
3. Dividi: $\frac{o(x^n)}{x^n}\to0$.

**Esempio 1 rifatto con Taylor.** $\sin x=x-\frac{x^3}6+o(x^4)$:
$$\frac{x-\sin x}{x^3}=\frac{x-x+\frac{x^3}6+o(x^4)}{x^3}=\frac16+\frac{o(x^4)}{x^3}\to\frac16.$$
(Bastava anche $o(x^3)$.) Molto più rapido di tre H.

**Esempio 5 — scegliere l'ordine giusto.**
$$\lim_{x\to0}\frac{x-\sin x-\frac{x^3}6}{x^4}$$
- Con $\sin x=x-\frac{x^3}6+o(x^3)$ si ottiene $\frac{o(x^3)}{x^4}$, che è **indeterminato**: l'ordine non basta.
- Con $\sin x=x-\frac{x^3}6+o(x^4)$ (lecito, vedi il tip sopra) si ottiene $\frac{o(x^4)}{x^4}\to0$.

Per controllo, all'ordine 5: $x-\sin x-\frac{x^3}6=-\frac{x^5}{120}+o(x^6)$, quindi il rapporto si comporta come $-\frac{x}{120}\to0$ ✓.

> [!warning] Errore tipico
> Fermarsi a un ordine troppo basso e ottenere $\frac{o(x^k)}{x^n}$ con $k<n$. Non è $0$: vuol dire "devo sviluppare di più".

## 5. Mini-quiz

1. $\lim_{x\to0}\frac{e^x-1-x}{x^2}$? <br>→ $e^x=1+x+\frac{x^2}2+o(x^2)$, quindi $\frac12$.
2. Si può applicare H a $\lim_{x\to+\infty}\frac{x+\cos x}{x}$? <br>→ $\frac{1-\sin x}{1}$ non ha limite: H non si applica. Il limite vale $1$, perché $\frac{\cos x}x\to0$.
3. $P_2$ di $\cos x$ in $0$? <br>→ $1-\frac{x^2}2$.
4. $\lim_{x\to0}\frac{\log(1+x)-x}{x^2}$? <br>→ $-\frac12$.
