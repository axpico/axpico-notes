---
tags:
  - analisi1
  - convessità
  - studio-di-funzione
  - esercizi
  - politecnico
---
# Convessità e studio di funzione — Esercizi

Fonti: appunti a mano [[Drawing 2026-11-23 08.02.27.excalidraw|lezione del 23/11]] (esercizio A1 e studio 1) e [[Drawing 2026-11-25 10.27.25.excalidraw|esercitazione del 25/11]] (esercizi B1–B6).
Teoria: [[Derivate successive, convessità e studio di funzione]] · [[Teoremi di Rolle e Lagrange, monotonia]].

I punti segnati con ⚠ correggono o completano gli appunti.

## A. Lezione del 23/11

### A1. Convessità di $x^2e^x$
Intervalli di convessità e concavità di $f(x)=x^2e^x$ su $\mathbb R$.

> [!success]- Soluzione
> - $f'(x)=2xe^x+x^2e^x=e^x(x^2+2x)$
> - $f''(x)=e^x(2x+2)+e^x(x^2+2x)=e^x(x^2+4x+2)$
> - $e^x>0$, quindi il segno di $f''$ è quello di $x^2+4x+2$, che ha radici $x=-2\pm\sqrt2$.
>
> | | $(-\infty,-2-\sqrt2)$ | $(-2-\sqrt2,-2+\sqrt2)$ | $(-2+\sqrt2,+\infty)$ |
> |---|---|---|---|
> | $f''$ | $+$ | $-$ | $+$ |
> | $f$ | $\cup$ convessa | $\cap$ concava | $\cup$ convessa |
>
> $f''$ cambia segno in $x=-2\pm\sqrt2$: due **punti di flesso**.

### Studio di funzione 1
$$f(x)=(2x-1)\,e^{2/x}$$

> [!success]- Soluzione
> **1) Dominio e limiti.** $D=\mathbb R\setminus\{0\}$; $f$ è continua in $D$.
> - $x\to\pm\infty$: $e^{2/x}\to1$, quindi $f\to\pm\infty$.
> - $x\to0^-$: $\frac2x\to-\infty$ e $e^{2/x}\to0$, quindi $f\to(-1)\cdot0=0$.
> - $x\to0^+$: $\frac2x\to+\infty$, quindi $f\to(-1)\cdot(+\infty)=-\infty$.
>
> **2) Segno.** $e^{2/x}>0$, quindi $f$ ha il segno di $2x-1$: $f>0$ per $x>\frac12$, $f(\frac12)=0$, $f<0$ per $x<\frac12$ (con $x\ne0$).
>
> **3) Asintoti.**
> - $x=0$ è asintoto verticale **solo da destra**. Da sinistra $f\to0$.
> - Obliquo per $x\to+\infty$:
>   $m=\lim\frac{f(x)}x=\lim\left(2-\frac1x\right)e^{2/x}=2$.
>   $q=\lim\big[(2x-1)e^{2/x}-2x\big]=\lim\big[2x(e^{2/x}-1)-e^{2/x}\big]$.
>   Con $e^t-1\sim t$ per $t=\frac2x\to0$: $2x(e^{2/x}-1)\to2x\cdot\frac2x=4$. Quindi $q=4-1=3$.
> - Gli stessi passaggi valgono per $x\to-\infty$.
>
> $y=2x+3$ è asintoto obliquo **sia a $+\infty$ sia a $-\infty$**.
> *Aggiunta:* da $e^{2/x}=1+\frac2x+\frac2{x^2}+o(\frac1{x^2})$ si ottiene $f(x)-(2x+3)=\frac2x+o(\frac1x)$. Il grafico sta **sopra** l'asintoto per $x\to+\infty$ e **sotto** per $x\to-\infty$.
>
> **4) Monotonia.**
> $$f'(x)=2e^{2/x}+(2x-1)e^{2/x}\left(-\frac2{x^2}\right)=\frac{2e^{2/x}}{x^2}\big(x^2-2x+1\big)=\frac{2e^{2/x}(x-1)^2}{x^2}.$$
> $f'\ge0$ ovunque in $D$, e $f'=0$ solo in $x=1$. Quindi $f$ è **crescente** in $(-\infty,0)$ e in $(0,+\infty)$.
> $x=1$ è stazionario ma non estremo ($f'$ non cambia segno): è un **flesso a tangente orizzontale**, con $f(1)=e^2$.
> ⚠ Gli appunti scrivono $(-\infty,0]$, ma $0\notin D$: l'intervallo va aperto.
>
> **5) Convessità.**
> $$f''(x)=\frac{4e^{2/x}(x-1)}{x^4}.$$
> ⚠ Negli appunti c'è $x^6$ al denominatore. Il valore corretto è $x^4$. Il segno non cambia, quindi le conclusioni restano valide.
> *Verifica:* scrivi $f'=2e^{2/x}\left(1-\frac1x\right)^2$. Allora
> $$f''=2e^{2/x}\left[-\frac2{x^2}\left(1-\frac1x\right)^2+2\left(1-\frac1x\right)\frac1{x^2}\right]=\frac{4e^{2/x}}{x^2}\left(1-\frac1x\right)\cdot\frac1x=\frac{4e^{2/x}(x-1)}{x^4}.$$
> $x^4>0$, quindi il segno di $f''$ è quello di $x-1$. $f$ è **concava** in $(-\infty,0)$ e in $(0,1)$, **convessa** in $(1,+\infty)$. In $x=1$ c'è il flesso.
>
> **6) Grafico.**
> - Per $x<0$: sale da $-\infty$ restando sotto l'asintoto $y=2x+3$, concava, e arriva a $0$ per $x\to0^-$ (punto escluso).
> - Per $x>0$: parte da $-\infty$ lungo l'asse $y$ e sale. Taglia l'asse $x$ in $\frac12$. Ha il flesso orizzontale in $(1,e^2)$, poi diventa convessa e si avvicina all'asintoto da sopra.

## B. Esercitazione del 25/11

### B1. Disuguaglianze dalla convessità
Dimostra:
1. $\log(1+x)\le x$ per ogni $x>-1$;
2. $(1+x)^\alpha\ge1+\alpha x$ per ogni $\alpha\ge1$ e $x>-1$ (**disuguaglianza di Bernoulli**).

⚠ Negli appunti il testo del punto 2 dice "$x\ge1$", ma la soluzione vale per $x>-1$.

> [!success]- Soluzione
> **Idea:** una funzione concava sta sotto le sue tangenti, una convessa sopra. La disuguaglianza da dimostrare è proprio "funzione vs tangente in $0$".
>
> **1.** $f(x)=\log(1+x)$ su $(-1,+\infty)$: $f'=\frac1{1+x}$, $f''=-\frac1{(1+x)^2}<0$. $f$ è concava, quindi
> $$\log(1+x)\le f(0)+f'(0)(x-0)=0+1\cdot x=x.$$
> **2.** $g(x)=(1+x)^\alpha$ su $(-1,+\infty)$: $g'=\alpha(1+x)^{\alpha-1}$, $g''=\alpha(\alpha-1)(1+x)^{\alpha-2}\ge0$ per $\alpha\ge1$. $g$ è convessa, quindi
> $$(1+x)^\alpha\ge g(0)+g'(0)x=1+\alpha x.$$

### B2. Concavità con logaritmo
Intervalli di concavità e convessità di $f(x)=\frac x2+\log\frac{x-1}{x-2}$.

> [!success]- Soluzione
> **Dominio:** $\frac{x-1}{x-2}>0$ $\iff$ $x<1$ oppure $x>2$. $D=(-\infty,1)\cup(2,+\infty)$.
> $$f'(x)=\frac12+\frac{x-2}{x-1}\cdot\frac{(x-2)-(x-1)}{(x-2)^2}=\frac12-\frac1{(x-1)(x-2)}=\frac12-\frac1{x^2-3x+2}.$$
> $$f''(x)=\frac{(x^2-3x+2)'}{(x^2-3x+2)^2}=\frac{2x-3}{(x-1)^2(x-2)^2}.$$
> Il denominatore è $>0$, quindi il segno è quello di $2x-3$, che si annulla in $\frac32\notin D$.
> - In $(-\infty,1)$: $2x-3<0$, **concava**.
> - In $(2,+\infty)$: $2x-3>0$, **convessa**.
>
> Nessun flesso: il cambio di segno cade fuori dal dominio.
> ⚠ Negli appunti c'è "concava se $x<-1$": è $x<1$.

### B3. Convessità con parametro
Per quali $\alpha$ la funzione $f(x)=e^x-\frac\alpha{20}x^5$ è convessa in $(0,+\infty)$?

> [!success]- Soluzione
> $f'=e^x-\frac\alpha4x^4$ e $f''=e^x-\alpha x^3$. Serve $f''(x)\ge0$ per ogni $x>0$.
> - Se $\alpha\le0$: $f''=e^x+|\alpha|x^3>0$. Sempre convessa.
> - Se $\alpha>0$: $e^x\ge\alpha x^3$ $\iff$ $g(x):=\frac{e^x}{x^3}\ge\alpha$ per ogni $x>0$, cioè $\alpha\le\min_{(0,+\infty)}g$.
>   $$g'(x)=\frac{e^xx^3-3x^2e^x}{x^6}=\frac{e^x(x-3)}{x^4}.$$
>   $g$ decresce in $(0,3)$ e cresce in $(3,+\infty)$: minimo assoluto in $x=3$, con $g(3)=\frac{e^3}{27}$.
>
> **Risposta:** $\alpha\le\frac{e^3}{27}$.
> ⚠ Gli appunti scrivono $0<\alpha<\frac{e^3}{27}$. L'estremo va **incluso**: con $\alpha=\frac{e^3}{27}$, $f''\ge0$ e si annulla solo in $x=3$. Anche gli $\alpha\le0$ vanno bene.

### B4. Flessi di una razionale
Punti di flesso e intervalli di convessità di $f(x)=\dfrac{x^3+9x}{x^2+1}$.

> [!success]- Soluzione
> **Trucco:** con la divisione tra polinomi, $f(x)=x+\frac{8x}{x^2+1}$. Le derivate vengono più semplici.
> $$f'(x)=\frac{(3x^2+9)(x^2+1)-(x^3+9x)2x}{(x^2+1)^2}=\frac{x^4-6x^2+9}{(x^2+1)^2}=\frac{(x^2-3)^2}{(x^2+1)^2}\ge0.$$
> $f$ è crescente su $\mathbb R$; $x=\pm\sqrt3$ sono stazionari ma non estremi.
> $$f''(x)=2\,\frac{x^2-3}{x^2+1}\cdot\frac{2x(x^2+1)-(x^2-3)2x}{(x^2+1)^2}=\frac{16x(x^2-3)}{(x^2+1)^3}.$$
>
> | | $(-\infty,-\sqrt3)$ | $(-\sqrt3,0)$ | $(0,\sqrt3)$ | $(\sqrt3,+\infty)$ |
> |---|---|---|---|---|
> | $x$ | $-$ | $-$ | $+$ | $+$ |
> | $x^2-3$ | $+$ | $-$ | $-$ | $+$ |
> | $f''$ | $-$ $\cap$ | $+$ $\cup$ | $-$ $\cap$ | $+$ $\cup$ |
>
> **Flessi** in $x=-\sqrt3,\ 0,\ \sqrt3$. Quelli in $\pm\sqrt3$ sono **a tangente orizzontale** ($f'=0$). Quello in $0$ è a tangente obliqua, con $f'(0)=9$.

### B5. Studio di $f(x)=e^{\arctan|x^2-1|}$

> [!success]- Soluzione
> **1) Dominio e simmetria.** $D=\mathbb R$. $f$ è **pari**: si studia per $x\ge0$ e si ribalta. $f>0$ ovunque.
>
> **2) Limiti e asintoti.** Per $x\to\pm\infty$, $|x^2-1|\to+\infty$ e $\arctan\to\frac\pi2$. Quindi $f\to e^{\pi/2}$: **asintoto orizzontale** $y=e^{\pi/2}$. Nessun asintoto verticale o obliquo.
>
> **3) Togliere il modulo.** Per $x\ge0$:
> - $x\in[0,1]$: $f=e^{\arctan(1-x^2)}$;
> - $x\ge1$: $f=e^{\arctan(x^2-1)}$.
>
> **4) Derivata e monotonia.**
> - $x\in(0,1)$: $f'(x)=e^{\arctan(1-x^2)}\cdot\frac{-2x}{1+(1-x^2)^2}<0$. Decrescente.
> - $x>1$: $f'(x)=e^{\arctan(x^2-1)}\cdot\frac{2x}{1+(x^2-1)^2}>0$. Crescente.
>   ⚠ Negli appunti, in questo caso, l'esponente è scritto $\arctan(1-x^2)$: è $\arctan(x^2-1)$.
>
> **5) Punti speciali.**
> - $x=0$: vicino a $0$ vale $f=e^{\arctan(1-x^2)}$, che è derivabile, con $f'(0)=0$. Per la parità $f$ decresce a destra e cresce a sinistra: **massimo relativo**, $f(0)=e^{\pi/4}$.
> - $x=1$: $\lim_{x\to1^-}f'=e^0\cdot\frac{-2}{1}=-2$ e $\lim_{x\to1^+}f'=+2$. Limiti finiti e diversi: **punto angoloso**, non derivabile.
>   $f(\pm1)=e^0=1$ è il **minimo assoluto** (l'esponente $\arctan|\cdot|\ge0$ vale $0$ solo lì).
> - Nessun massimo assoluto: $\sup f=e^{\pi/2}$ non viene raggiunto.
>
> **6) Convessità** (calcoli completati; negli appunti ci sono i puntini).
> Poniamo $u=x^2-1$ per $x>1$, oppure $u=1-x^2$ per $x\in[0,1)$. In entrambi i casi $f=e^{\arctan u}$ e
> $$f''=\frac{e^{\arctan u}}{(1+u^2)^2}\Big[(u')^2+u''(1+u^2)-2u(u')^2\Big].$$
> - $x\in[0,1)$, $u=1-x^2$, $u'=-2x$, $u''=-2$. La parentesi vale $4x^2-2(1+u^2)-8x^2u=6x^4-4$. Quindi $f''\ge0$ $\iff$ $3x^4-2\ge0$ $\iff$ $x\ge\sqrt[4]{2/3}\approx0{,}904$.
> - $x>1$, $u=x^2-1$, $u'=2x$, $u''=2$. La parentesi vale $4x^2+2(1+u^2)-8x^2u=-6x^4+8x^2+4$. Quindi $f''\ge0$ $\iff$ $3x^4-4x^2-2\le0$ $\iff$ $x^2\le\frac{2+\sqrt{10}}3$ $\iff$ $x\le\sqrt{\frac{2+\sqrt{10}}3}\approx1{,}312$.
>
> Le due disuguaglianze degli appunti ($3x^4-2\ge0$ e $3x^4-4x^2-2\le0$) sono corrette.
>
> | Intervallo ($x\ge0$) | $f$ |
> |---|---|
> | $[0,\sqrt[4]{2/3})$ | concava |
> | $(\sqrt[4]{2/3},1)$ | convessa |
> | $(1,\sqrt{(2+\sqrt{10})/3})$ | convessa |
> | $(\sqrt{(2+\sqrt{10})/3},+\infty)$ | concava |
>
> **Flessi** in $x=\pm\sqrt[4]{2/3}$ e $x=\pm\sqrt{(2+\sqrt{10})/3}$.
>
> **7) Grafico.** Forma a "W" smussata:
> - massimo locale $e^{\pi/4}\approx2{,}19$ in $x=0$;
> - scende fino ai due spigoli $(\pm1,1)$;
> - risale verso l'asintoto $y=e^{\pi/2}\approx4{,}81$ senza raggiungerlo;
> - simmetrica rispetto all'asse $y$.

### B6. Studio di $f(x)=\dfrac{x^3-3x+2}{x^2-1}$
(Negli appunti c'è solo il testo. Lo svolgimento è completato qui.)

> [!success]- Soluzione
> **0) Semplifica.** $x=1$ è radice del numeratore: $x^3-3x+2=(x-1)^2(x+2)$. Per $x\ne\pm1$:
> $$f(x)=\frac{(x-1)^2(x+2)}{(x-1)(x+1)}=\frac{(x-1)(x+2)}{x+1}=x-\frac2{x+1}.$$
> **1) Dominio:** $D=\mathbb R\setminus\{-1,1\}$.
> - In $x=1$: $\lim f=\frac{0\cdot3}{2}=0$. È una **discontinuità eliminabile**: nel grafico c'è un "buco" in $(1,0)$.
> - In $x=-1$: $\lim_{x\to-1^-}f=+\infty$ e $\lim_{x\to-1^+}f=-\infty$ (da $-\frac2{x+1}$). **Asintoto verticale** $x=-1$.
>
> **2) Asintoto obliquo.** $f(x)-x=-\frac2{x+1}\to0$: $y=x$ è asintoto per $x\to\pm\infty$. Il grafico sta sopra l'asintoto per $x<-1$ e sotto per $x>-1$.
>
> **3) Segno e intersezioni.** $f=\frac{(x-1)(x+2)}{x+1}$, quindi $f>0$ in $(-2,-1)\cup(1,+\infty)$ e $f<0$ in $(-\infty,-2)\cup(-1,1)$. Si annulla in $x=-2$ (il punto $x=1$ è escluso). $f(0)=-2$.
>
> **4) Monotonia.** $f'(x)=1+\frac2{(x+1)^2}>0$: $f$ è crescente su ogni intervallo del dominio. Niente massimi né minimi.
>
> **5) Convessità.** $f''(x)=-\frac4{(x+1)^3}$: **convessa** per $x<-1$, **concava** per $x>-1$. Niente flessi, perché $-1\notin D$.
>
> **6) Grafico.** È un'iperbole "storta" con asintoti $x=-1$ e $y=x$:
> - ramo sinistro: sale da $-\infty$, taglia l'asse $x$ in $-2$ e va a $+\infty$ vicino a $x=-1$;
> - ramo destro: sale da $-\infty$, passa per $(0,-2)$ e per il buco in $(1,0)$, e segue $y=x$ da sotto.
