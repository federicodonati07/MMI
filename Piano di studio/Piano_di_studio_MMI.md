# Piano di studio completo — Metodi Matematici per l'Informatica (a.a. 26/27)

*Preparato il 3 dicembre 2026 sulla base di tutta la repo `federicodonati07/MMI` (Lezioni 1–17, dispense 01a–16, fogli di esercizi, esame tipo del 12/01/2026, libro di Levin).*

---

## 0. Come usare questo piano

**Ipotesi sull'orizzonte.** Nella repo non c'è una data d'esame. L'esame tipo dell'anno scorso era il **12 gennaio**, quindi il piano assume un appello **intorno a metà gennaio 2027** e copre **6 settimane + 4 giorni di avvio** (gio 3 dic → dom 17 gen). Se la data è diversa, vedi §10 (versioni compresse a 4 e a 2 settimane).

**Punto di partenza: zero.** Ogni blocco parte dalle definizioni. Non saltare la Fase 0 anche se sembra "facile": è il linguaggio di tutto il resto.

**Struttura dell'esame** (dall'esame tipo, `esercizi/[ESAME] esame tipo mmi.pdf`):

| Parte | Esercizio | Argomento | Punti |
|---|---|---|---|
| 1 | Es. 1 | Combinatoria (scritture additive, $C'_{n,k}$) | 1+2+2 |
| 1 | Es. 2 | Funzioni (su $\mathcal P(S)$, iniettività, proprietà) | 1+2+2 |
| 1 | Es. 3 | Relazioni (vero/falso: simmetria, transitività, inversa) | 1+2+2 |
| 2 | Es. 4 | Induzione (base, passo, ipotesi induttiva) | 1+2+2 |
| 2 | Es. 5 | Logica: formalizzazione con variabili $p_{i,j}$ | 1+2+2 |
| 2 | Es. 6 | Logica: CNF e Risoluzione | 1+2+2 |

Totale 30 punti. Gli esercizi usano **i tuoi dati personali** (data di nascita, mese +3, ecc.): esercitati sempre anche con i tuoi numeri. Il docente accetta risultati non calcolati (es. $\binom{2013}{7}$ o $26^4\cdot 10^3$).

**Giornata tipo (2,5–3,5 h):**
1. **25' ripasso a spirale**: 2–3 esercizi di un blocco *precedente* (indicato nel calendario come "🔁").
2. **60–90' teoria**: leggi la dispensa ufficiale *prima*, poi gli appunti/riassunto della lezione. La trascrizione solo per i punti non chiari.
3. **60–90' esercizi**: in ordine di difficoltà ★ → ★★ → ★★★. Scrivi tutto su carta, a mano, come all'esame.
4. **5' diario**: scrivi 3 righe: cosa ho capito, cosa non mi torna, domanda da fare al tutor.

**Metodo socratico.** Gli esercizi qui **non hanno lo svolgimento**: ci sono solo *domande guida* e, in fondo (§11), i **risultati finali** per l'autoverifica. Quando ti blocchi, scrivimi nel progetto il tuo tentativo: ti rispondo con domande e correzioni, non con la soluzione pronta.

**Legenda.** ★ = base (applicare una definizione) · ★★ = medio (combinare due idee) · ★★★ = livello esame · 🔁 = ripasso a spirale · 📖 = cosa leggere.

**Nota sui materiali.** I *Riassunti* (Kiwi, generati da AI) e le trascrizioni contengono refusi; le **dispense ufficiali** sono la fonte di riferimento. I refusi noti sono elencati nei blocchi e in §12.

---

## 1. Mappa del programma e ordine logico

```
Fase 0  Insiemi, quantificatori, come si legge/scrive una dimostrazione
   │
Modulo 1  COMBINATORIA (L1–L5, disp. 01a–05)
   │        PM → disposizioni → permutazioni → combinazioni → complemento/PIE → C' e anagrammi
   │
Modulo 2  FUNZIONI (L6–L8, disp. 06–08)  →  RELAZIONI (L9–L11, disp. 09–11)
   │        le funzioni SONO relazioni particolari; contare funzioni = combinatoria
   │
Modulo 3  INDUZIONE (L12–L17, disp. 12–16)
   │        schema base/passo → formule → combinatoria/divisibilità → rinforzo → errori
   │        → induzione forte → ricorsione → induzione strutturale
   │
Modulo 4  LOGICA PROPOSIZIONALE (in corso a lezione da dicembre; Levin cap. 3)
            sintassi → tavole di verità → equivalenze → formalizzazione → CNF → Risoluzione
```

Perché quest'ordine: la combinatoria usa gli insiemi; le funzioni ti servono per "contare funzioni" (ponte con $D'_{n,k}$, $D_{n,k}$, suriezioni con PIE); le relazioni generalizzano le funzioni; l'induzione L12 parte proprio dagli ordini parziali (estensione totale) e L14 ridimostra risultati combinatori; la logica dà il linguaggio formale e chiude l'esame.

**Fuori programma.** La teoria dei grafi (presente nel Levin) e la cardinalità infinita non sono state trattate a lezione: non studiarle salvo indicazioni del docente (i *digrafi* come rappresentazione delle relazioni invece sì).

---

## 2. Calendario

| Periodo | Blocco | Obiettivo della settimana |
|---|---|---|
| gio 3 – dom 6 dic | **Fase 0** — Fondamenta | Saper leggere e scrivere $\forall,\exists,\subseteq,\cup,\cap,\setminus,\times$; doppia inclusione |
| lun 7 – dom 13 dic | **Blocco 1** — Combinatoria | Risolvere da solo il foglio di combinatoria e l'Es. 1 dell'esame tipo |
| lun 14 – dom 20 dic | **Blocco 2** — Funzioni | Dimostrare (non)iniettività/suriettività; contare funzioni; Es. 2 esame |
| lun 21 – dom 27 dic | **Blocco 3** — Relazioni | Proprietà, chiusura transitiva, equivalenze, ordini; Es. 3 esame |
| lun 28 dic – dom 3 gen | **Blocco 4** — Induzione I–II | Schema base/passo, formule, divisibilità, polletti, rinforzo, errori, forte |
| lun 4 – dom 10 gen | **Blocco 5** — Induzione III + **Blocco 6** Logica | Ricorsione, Fibonacci, strutturale; formalizzazione, CNF, Risoluzione |
| lun 11 – dom 17 gen | **Blocco 7** — Simulazioni e ripasso | 3 simulazioni complete a tempo + ripasso mirato sugli errori |

Giorni leggeri (1 h, solo 🔁): 24, 25, 26 dic, 31 dic, 1 gen. Ogni domenica: **mini-verifica** di 60' sul blocco della settimana (indicata nel blocco).

**Binario parallelo (dicembre):** a lezione Carlucci sta per iniziare la **logica**. Vai alle lezioni e, la sera stessa, dedica 20' a rileggere appunti e diario della lezione di logica: quando arriverai al Blocco 6 avrai già le basi. Ogni volta che la repo si aggiorna posso integrare il piano con le nuove lezioni.

---

## 3. Fase 0 — Fondamenta (gio 3 – dom 6 dic)

**Obiettivi.** Linguaggio degli insiemi; quantificatori e loro negazione; struttura di una dimostrazione (diretta, per assurdo, per casi, controesempio); doppia inclusione.

📖 **Leggere.** `dispensa_02` (insiemi, principio additivo e del complemento) · Lezione 2: `Appunti Lezione 2.pdf`, seconda metà (insiemi) · Levin §0.2 *Sets* e §3.2 *Proofs* (diretta, contrapposizione, assurdo, casi, controesempio).

**Concetti chiave (notazione del docente).**
- $\mathbb N=\{0,1,2,\dots\}$ in combinatoria (L2). **Attenzione:** nell'induzione Carlucci parte spesso da $\mathbb N=\{1,2,\dots\}$ (L12): leggi sempre da dove parte.
- $F_n=\{x\in\mathbb N : x<n\}=\{0,\dots,n-1\}$, $F_0=\emptyset$. Cardinalità $\#A$ o $|A|$.
- Unione disgiunta $X\sqcup Y$ (si scrive solo se $X\cap Y=\emptyset$). **Partizione** di $A$: famiglia di sottoinsiemi a due a due disgiunti (esclusività) la cui unione è $A$ (esaustività). La dispensa 2 non richiede blocchi non vuoti; nella corrispondenza equivalenze ↔ partizioni (L11) i blocchi sono non vuoti.
- Prodotto cartesiano $A\times B=\{(a,b): a\in A,\ b\in B\}$, $\#(A\times B)=\#A\cdot\#B$. Insieme potenza $\mathcal P(A)$.
- Uguaglianza tra insiemi: $A=B \iff A\subseteq B \wedge B\subseteq A$ (**doppia inclusione**).
- Negazione dei quantificatori: $\neg\forall x\,P(x)\equiv\exists x\,\neg P(x)$, $\neg\exists x\,P(x)\equiv\forall x\,\neg P(x)$.

**Calendario.**
- *Gio 3:* insiemi, operazioni, $\mathcal P(A)$, $\times$. Es. 0.1–0.2.
- *Ven 4:* quantificatori e negazioni. Es. 0.3–0.4.
- *Sab 5:* dimostrazioni: doppia inclusione, controesempio. Es. 0.5–0.6.
- *Dom 6:* mini-verifica = Es. 0.7 + rileggi le definizioni a memoria.

**Esercizi.**
- **0.1** ★ Siano $A=\{1,2,3\}$, $B=\{2,3,4\}$. Calcola $A\cup B$, $A\cap B$, $A\setminus B$, $B\setminus A$, $A\times B$, $\#(A\times B)$, $\mathcal P(A)$, $\#\mathcal P(A)$.
- **0.2** ★ Scrivi $F_1$, $F_4$ e $F_0$. Vale $F_3\subseteq F_5$? Quanto vale $\#(F_n\times F_m)$?
- **0.3** ★ Scrivi la negazione (senza usare $\neg$ davanti ai quantificatori) di: (a) $\forall x\in\mathbb N\ \exists y\in\mathbb N:\ y>x$; (b) $\exists x\in\mathbb Z\ \forall y\in\mathbb Z:\ x\le y$. Quale delle due affermazioni è vera? E le negazioni?
- **0.4** ★★ Formalizza con quantificatori, usando $S$ = studenti, $E$ = esami e $\mathrm{sup}(s,e)$: "ogni studente ha superato almeno un esame" e "c'è un esame che nessuno ha superato". Sono l'una la negazione dell'altra? *Domanda guida:* che cosa nega davvero la prima frase?
- **0.5** ★★ Dimostra per doppia inclusione: $A\setminus(B\cup C)=(A\setminus B)\cap(A\setminus C)$. *Domanda guida:* prendi $x$ nel membro sinistro: che cosa sai su $x$ rispetto a $B$ e a $C$?
- **0.6** ★★ Vero o falso? Dimostra o trova un controesempio: (a) $A\times B=B\times A$; (b) $\mathcal P(A\cap B)=\mathcal P(A)\cap\mathcal P(B)$; (c) $\mathcal P(A\cup B)=\mathcal P(A)\cup\mathcal P(B)$.
- **0.7** ★★★ Quali tra queste sono partizioni di $\{1,2,3,4\}$? $\{\{1,2\},\{3\},\{2,4\}\}$; $\{\{1\},\{2,3,4\}\}$; $\{\{1,2\},\{3\},\emptyset,\{4\}\}$; $\{\{1,3\},\{2\}\}$. Per ognuna che non lo è, indica *quale* condizione della definizione fallisce.

---

## 4. Blocco 1 — Combinatoria (lun 7 – dom 13 dic)

**Obiettivi.** Riconoscere il modello giusto (ordine conta? ripetizioni ammesse?), applicare PM, disposizioni, combinazioni, complemento, PIE, combinazioni con ripetizione e anagrammi; giustificare *perché* una formula si applica.

📖 **Leggere (in ordine).** `dispensa_01_a` (PM) → `dispensa_01_b` (disposizioni, $P_n$) → `dispensa_02` (principio additivo, complemento) → `dispensa_03` (regola del pastore, $C_{n,k}$) → `dispensa_04` (PIE, binomiale) → `dispensa_05` (caramelle, scritture additive, $C'_{n,k}$, anagrammi). Lezioni 1–5: appunti + `Diario e Lezione.txt`. Spiegazione della L3 in `/mnt/project-files/lezioni/Lezione_3_spiegazione.md`. Il tuo `Schema DPC e Principio Inclusione Esclusione.pdf`. Levin §1.1–1.4 per esempi in più.

**Concetti chiave.**
- **Principio moltiplicativo (PM):** $t$ scelte successive, la $i$-esima tra $m_i$ opzioni (indipendenti dalle precedenti nel *numero*) $\Rightarrow m_1\times\cdots\times m_t$. È la cardinalità di un prodotto cartesiano.
- **Disposizioni con ripetizione** $D'_{n,k}=n^k$ (anche $k>n$). **Semplici** $D_{n,k}=\dfrac{n!}{(n-k)!}=n(n-1)\cdots(n-k+1)$ ($k$ fattori, $1\le k\le n$). **Permutazioni** $P_n=n!=D_{n,n}$, $0!=1$.
- **Combinazioni semplici** $C_{n,k}=\binom nk=\dfrac{D_{n,k}}{P_k}=\dfrac{n!}{k!(n-k)!}$ = numero di sottoinsiemi di cardinalità $k$. "Regola del pastore": conto le disposizioni e divido per le $k!$ che danno lo stesso sottoinsieme.
- **Complemento:** $A\subseteq B\Rightarrow \#A=\#B-\#(B\setminus A)$ (tipico per "almeno uno").
- **PIE:** $\#(A\cup B)=\#A+\#B-\#(A\cap B)$; a 3: $\#(A\cup B\cup C)=\sum\#A-\sum\#(A\cap B)+\#(A\cap B\cap C)$; in generale segni alterni.
- **Combinazioni con ripetizione** $C'_{n,k}=\binom{n+k-1}{k}=\binom{n+k-1}{n-1}$ (pallini e linee). Scritture additive: soluzioni di $x_1+\dots+x_q=p$ con $x_i\ge0$: $\binom{p+q-1}{q-1}$; con $x_i\ge1$: $\binom{p-1}{q-1}$ (sottrai 1 a ogni variabile).
- **Anagrammi** con molteplicità $n_1,\dots,n_t$: $\dfrac{n!}{n_1!\cdots n_t!}$.
- **Domande da farti sempre:** (1) cosa sto contando, esattamente? (2) l'ordine conta? (3) ripetizioni sì/no? (4) conviene il complemento? (5) i casi che sommo sono disgiunti?

**Refusi da ricordare.** Kiwi usa $P(n,k)$, $C(n,k)$: non è la notazione del docente. Kiwi L5 dice che $C'$ "si ottiene dividendo per fattoriali": falso. Appunti L5 p.1, stringa ②: palline/linee invertite. Dispensa 3 "3 elementi tra 6" → tra 4. Appunti L1 "italiano primo" → $2\cdot 7!$.

**Calendario.**
- *Lun 7:* PM, $D'$, $D$, $P_n$ (disp. 01a, 01b; L1–L2). Es. 1.1–1.4. 🔁 0.5.
- *Mar 8:* combinazioni e pastore (disp. 03; L3). Es. 1.5–1.9. 🔁 1.3.
- *Mer 9:* complemento e PIE (disp. 02, 04; L4). Es. 1.10–1.14. 🔁 1.7.
- *Gio 10:* $C'_{n,k}$, scritture additive, anagrammi (disp. 05; L5). Es. 1.15–1.19. 🔁 1.12.
- *Ven 11:* foglio `esercizi_combinatoria_classe_2627.pdf` completo (Es. 1–4). 🔁 1.16.
- *Sab 12:* doppio conteggio, identità binomiali. Es. 1.20–1.22. 🔁 1.13.
- *Dom 13:* **mini-verifica**: Es. 1 dell'esame tipo con i *tuoi* dati (anno di nascita, mese + 3), 30' a tempo; poi 1.23.

**Esercizi.**
- **1.1** ★ Quanti PIN di 4 cifre esistono? Quanti con cifre tutte distinte? Esprimi entrambi con $D'$ e $D$.
- **1.2** ★ Quante parole di 5 lettere (alfabeto di 26) senza lettere ripetute iniziano con una vocale (5 vocali)?
- **1.3** ★★ Quanti numeri di 4 cifre (prima cifra $\ne0$) hanno cifre tutte distinte? *Domanda guida:* da quale posizione conviene iniziare a scegliere?
- **1.4** ★★ Quanti di questi sono **pari**? *Domanda guida:* perché il PM "semplice" non funziona direttamente, e quale caso devi separare?
- **1.5** ★ In quanti modi si sceglie un comitato di 3 persone da 10?
- **1.6** ★★ Da 6 donne e 5 uomini si forma un comitato di 4 con **almeno una donna**. Quanti? Risolvi con il complemento; poi prova a sommare i casi "esattamente $j$ donne" e verifica che torni.
- **1.7** ★★ Mani di 5 carte da un mazzo di 52 con **esattamente** 2 assi.
- **1.8** ★★ Cammini sulla griglia da $(0,0)$ a $(5,3)$ con passi "destra" o "su". *Domanda guida:* un cammino è una stringa di quante lettere? Cosa scegli?
- **1.9** ★★★ Sottoinsiemi di $\{1,\dots,10\}$ di 3 elementi con almeno un elemento pari.
- **1.10** ★ Quanti numeri in $\{1,\dots,100\}$ sono divisibili per 2 o per 3?
- **1.11** ★★ ... per 2, per 3 o per 5?
- **1.12** ★★ Stringhe binarie di lunghezza 8 che iniziano con 1 **o** finiscono con 00.
- **1.13** ★★★ Quante sono le funzioni **suriettive** da un insieme di 5 elementi a uno di 3? *Domanda guida:* definisci $A_i$ = funzioni che *non* colpiscono $i$. Cosa conta $A_1\cup A_2\cup A_3$?
- **1.14** ★★★ Permutazioni di $\{1,\dots,5\}$ senza punti fissi ($\sigma(i)\ne i$ per ogni $i$). Stessa idea con PIE.
- **1.15** ★ Anagrammi di MISSISSIPPI.
- **1.16** ★ Anagrammi di ANANAS.
- **1.17** ★★ 10 caramelle identiche a 4 bambini: in quanti modi? E se ognuno deve riceverne almeno una?
- **1.18** ★★ Soluzioni intere $\ge0$ di $x_1+x_2+x_3=12$ con $x_1\ge2$. *Domanda guida:* che sostituzione trasforma il vincolo in uno standard?
- **1.19** ★★★ (stile Es. 1 d'esame) Siano $p=2006$, $q=8$. (1) Modi di scrivere $p$ come somma (ordinata) di $q$ interi non negativi. (2) Soluzioni intere **positive** di $x_1+\dots+x_q=p$. (3) Modi di scrivere $p$ come somma di **al più** $q$ interi non negativi. *Domanda guida per (3):* è una somma su $k=1,\dots,q$ di casi disgiunti; riesci a scriverla con un solo binomiale? (Ci torni nel Blocco 4 con l'identità "della mazza da hockey".) Poi ripeti con **i tuoi** dati.
- **1.20** ★★ Dimostra **combinatoriamente** (contando la stessa cosa in due modi) che $\binom nk=\binom n{n-k}$.
- **1.21** ★★★ Dimostra combinatoriamente la formula di Stifel $\binom{n+1}{k}=\binom nk+\binom n{k-1}$. *Domanda guida:* fissa un elemento $a$: i $k$-sottoinsiemi lo contengono o no.
- **1.22** ★★★ Dimostra combinatoriamente $\sum_{k=0}^n\binom nk=2^n$.
- **1.23** ★★★ In quanti modi si divide un insieme di 6 elementi in due parti non vuote? E in due parti non vuote di uguale cardinalità? *Domanda guida:* le due parti hanno un nome ("prima" e "seconda") oppure no?

---

## 5. Blocco 2 — Funzioni (lun 14 – dom 20 dic)

**Obiettivi.** Riconoscere quando una relazione è una funzione; calcolare immagini e preimmagini; dimostrare o confutare iniettività, suriettività, biiettività; composizione; sezioni e retrazioni; principio dei cassetti; contare funzioni.

📖 **Leggere.** `dispensa_06` → `07` → `08`. Lezioni 6–8 (appunti + diario). Il tuo riassunto `/mnt/project-files/lezioni/Novita_Lezioni_6-8_funzioni.md`. Foglio `esercizi_funzioni_2627.pdf`. Levin §0.4 e §1.4 (*Counting functions*).

**Concetti chiave (notazione di Emmenegger).**
- Una **funzione** $f:X\to Y$ è una relazione $f\subseteq X\times Y$ **totale** ($\forall x\in X\ \exists y\in Y:\ (x,y)\in f$) e **a valore singolo** ($(x,y),(x,y')\in f\Rightarrow y=y'$).
- Immagine di un elemento $f(x)$; di un insieme $f[A]=\{f(x):x\in A\}$; preimmagine $f^{-1}[B]=\{x\in X: f(x)\in B\}$, $f^{-1}[y]:=f^{-1}[\{y\}]$. $\mathrm{Im}(f)=f[X]$. La preimmagine **esiste sempre**, l'inversa $f^{-1}$ solo se $f$ è biiettiva.
- **Iniettiva:** $x\ne x'\Rightarrow f(x)\ne f(x')$ (equivalente: $f(x)=f(x')\Rightarrow x=x'$). **Suriettiva:** $f[X]=Y$. **Biiettiva** ("biunivoca") = entrambe.
- Per **confutare** basta un controesempio concreto; per **dimostrare** serve un argomento per $x,x'$ generici (iniettività) o per $y$ generico (suriettività: trova $x$ in funzione di $y$ e *verifica che stia nel dominio*).
- **Composizione** $g\circ f$ ("prima $f$ poi $g$"): associativa, non commutativa, $\mathrm{id}$ è l'elemento neutro. Composta di iniettive è iniettiva; di suriettive è suriettiva. $g\circ f$ iniettiva $\Rightarrow f$ iniettiva; $g\circ f$ suriettiva $\Rightarrow g$ suriettiva.
- **Sezione** ($\exists h:\ h\circ f=\mathrm{id}_X$, iniettiva con $X\neq\emptyset$) e **retrazione** ($\exists g:\ f\circ g=\mathrm{id}_Y$, suriettiva; usa l'assioma della scelta). Funzioni per casi: partizione del dominio.
- **Ponte con la combinatoria:** funzioni $F_k\to F_n$: $D'_{n,k}=n^k$; iniettive: $D_{n,k}$; suriettive: PIE (Es. 1.13); biiettive ($k=n$): $n!$.
- **Cassetti (piccionaia):** $\#X>\#Y\Rightarrow f$ non iniettiva; generalizzato: $\#X>a\,\#Y\Rightarrow\exists y:\ \#f^{-1}[y]\ge a+1$.

**Refusi da ricordare.** Appunti L6: "$A\subseteq Y$" per l'immagine → $A\subseteq X$; il conteggio "suriezioni 8 giochi → 5 bambini $=5\binom53$" è **sbagliato** (corretto: 126000 via PIE). Appunti L7: inversa "$y-3$" → $y+3$. Appunti L8: "$h:X\to Y$" → $h:Y\to X$. Disp. 6: la definizione "a valore singolo" è scritta come l'iniettività. Foglio funzioni Es. 3.2: "$-(2n,2n+1)$" → $(2n,2n+1)$.

**Calendario.**
- *Lun 14:* definizione di funzione, $f[A]$, $f^{-1}[B]$ (disp. 06; L6). Es. 2.1–2.3. 🔁 1.9.
- *Mar 15:* iniettive/suriettive/biiettive (disp. 07). Es. 2.4–2.5 + foglio funzioni Es. 1–2. 🔁 1.14.
- *Mer 16:* composizione, funzioni per casi (L7, disp. 08). Es. 2.6–2.8 + foglio Es. 11–12. 🔁 1.18.
- *Gio 17:* sezioni, retrazioni, inversa, cassetti (L8, disp. 08). Es. 2.9–2.10 + foglio Es. 16. 🔁 1.19.
- *Ven 18:* contare funzioni; immagini e preimmagini di unioni/intersezioni. Es. 2.11–2.12 + foglio Es. 9, 10, 13, 14, 15. 🔁 1.21.
- *Sab 19:* foglio funzioni Es. 3, 4, 8, 17–21 (stile vero/falso d'esame). 🔁 1.23.
- *Dom 20:* **mini-verifica**: Es. 2 dell'esame tipo con la tua data di nascita (30') + Es. 2.13.

**Esercizi.**
- **2.1** ★ Iniettiva? Suriettiva? (a) $f:\mathbb Z\to\mathbb Z$, $n\mapsto 2n+1$; (b) $f:\mathbb N\to\mathbb N$, $n\mapsto\lfloor n/2\rfloor$; (c) $f:\mathbb R\to\mathbb R$, $x\mapsto x^2$; (d) $f:\mathbb R\to[0,+\infty)$, $x\mapsto x^2$. *Domanda guida:* cosa cambia tra (c) e (d)?
- **2.2** ★ $X=\{1,2,3,4\}$, $Y=\{a,b,c\}$, $f=\{(1,a),(2,a),(3,b),(4,c)\}$. È una funzione? Calcola $f[\{1,2\}]$, $f^{-1}[a]$, $f^{-1}[\{b,c\}]$, $\mathrm{Im}(f)$. Iniettiva? Suriettiva?
- **2.3** ★★ L'insieme $\{(x,y)\in\mathbb Z^2: x=y^2\}$ è una funzione $\mathbb Z\to\mathbb Z$? Quale delle due condizioni (totale, a valore singolo) fallisce? Entrambe?
- **2.4** ★★ Quante funzioni $\{a,b,c,d,e\}\to\{1,2,3\}$? Quante iniettive? Quante suriettive?
- **2.5** ★★ Dimostra $f[A\cup B]=f[A]\cup f[B]$. Poi dimostra $f[A\cap B]\subseteq f[A]\cap f[B]$ e trova un controesempio all'inclusione opposta. *Domanda guida:* che ipotesi su $f$ renderebbe vera l'uguaglianza?
- **2.6** ★★ Dimostra: se $g\circ f$ è iniettiva allora $f$ è iniettiva. Trova un esempio con $g\circ f$ iniettiva ma $g$ **non** iniettiva.
- **2.7** ★ Con $f(x)=x+1$, $g(x)=x^2$ su $\mathbb R$, calcola $g\circ f$ e $f\circ g$. Sono uguali?
- **2.8** ★★★ $f:\mathbb Z\to\mathbb Z$, $f(n)=n+3$ se $n$ pari, $f(n)=n-5$ se $n$ dispari. È biiettiva? Se sì, scrivi l'inversa **per casi**. *Domanda guida:* dove finiscono i pari? E i dispari?
- **2.9** ★★★ $f:\{1,2,3\}\to\{a,b\}$, $1\mapsto a,\ 2\mapsto a,\ 3\mapsto b$. Trova **tutte** le $g:\{a,b\}\to\{1,2,3\}$ con $f\circ g=\mathrm{id}$. Esiste $h$ con $h\circ f=\mathrm{id}_{\{1,2,3\}}$? Perché?
- **2.10** ★★ In un gruppo di 1000 persone, qual è il massimo $m$ per cui sei *sicuro* che almeno $m$ persone compiano gli anni lo stesso giorno (anno di 366 giorni)? Usa il principio dei cassetti generalizzato.
- **2.11** ★★★ Sia $S=\{2,0,4,1,9,7,6\}$ e $f:\mathcal P(S)\to\mathbb N$, $f(X)=\sum_{x\in X}x$. Vero o falso (con dimostrazione o controesempio)? (a) $f$ è iniettiva; (b) $X\subseteq Y\Rightarrow f(X)\le f(Y)$; (c) $f(X\cup Y)=f(X)+f(Y)-f(X\cap Y)$ per ogni $X,Y$; (d) $f$ è suriettiva su $\{0,1,\dots,29\}$.
- **2.12** ★★★ Sia $f:X\to Y$. Dimostra: $f$ suriettiva $\iff$ per ogni $B\subseteq Y$ vale $f[f^{-1}[B]]=B$. *Domanda guida:* un'inclusione vale sempre: quale?
- **2.13** ★★★ Vero o falso: se $X$ e $Y$ sono finiti con $\#X=\#Y$, allora $f:X\to Y$ è iniettiva se e solo se è suriettiva. E se $X=Y=\mathbb N$?

---

## 6. Blocco 3 — Relazioni (lun 21 – dom 27 dic)

**Obiettivi.** Rappresentare relazioni (insieme di coppie, matrice booleana, digrafo); comporre e invertire; verificare riflessività, simmetria, antisimmetria, transitività; calcolare la chiusura transitiva; equivalenze, classi e quozienti; ordini parziali, diagrammi di Hasse, minimali/minimo, ordine lessicografico, estensione lineare.

📖 **Leggere.** `dispensa_09` → `10` → `11`. Lezioni 9–11. Il tuo riassunto `/mnt/project-files/lezioni/Novita_Lezioni_9-11_relazioni.md`. Foglio `esercizi_rel_2627.pdf`.

**Concetti chiave.**
- $R\subseteq A\times B$; scriviamo $aRb$. Matrice $M_R$ (righe = primo elemento). **Composizione** $S\circ R=\{(a,c):\exists b\ (aRb\wedge bSc)\}$ ("prima $R$ poi $S$"), $M_{S\circ R}=M_R\cdot M_S$ con AND/OR. **Inversa** $R^{-1}=\{(b,a):(a,b)\in R\}$, $M_{R^{-1}}=M_R^T$.
- Su $A$: **riflessiva** $\Delta_A\subseteq R$; **simmetrica** $R^{-1}\subseteq R$ (equiv. $R=R^{-1}$); **antisimmetrica** $aRb\wedge bRa\Rightarrow a=b$; **transitiva** $R\circ R\subseteq R$.
- **Potenze e chiusura transitiva:** $R^\ell$ = cammini di lunghezza $\ell$ nel digrafo; $R^+=\bigcup_{\ell\ge1}R^\ell$, e su $n$ elementi basta arrivare a $R^n$.
- **Equivalenza** = riflessiva + simmetrica + transitiva. Classe $[a]_R=\{x:aRx\}$; classi distinte sono disgiunte; **equivalenze ↔ partizioni**. Quoziente $A/R$, proiezione $q_R$. **Nucleo** $N_f=\{(a,b):f(a)=f(b)\}$ è sempre un'equivalenza, e $R=N_{q_R}$.
- **Ordine parziale** = riflessiva + antisimmetrica + transitiva; **totale** se in più $aRb\vee bRa$ per ogni $a,b$. Hasse. **Minimale** (nessuno sta sotto) ≠ **minimo** (sta sotto tutti). Ordine lessicografico su $\Sigma^*$: $\sigma\le_{lex}\tau$ se $\sigma$ è prefisso di $\tau$, oppure al primo indice in cui differiscono $\sigma_i<\tau_i$ (prima tutti uguali). Estensione lineare: togli un minimale e ripeti.
- **Vero/falso d'esame:** per "vero" serve una dimostrazione per elementi generici; per "falso" un controesempio *esplicito* (pochi elementi!).

**Refusi da ricordare.** Trascrizione L9: "simmetrica ⇒ numero pari di coppie" è **falso** (la diagonale!). L11: "regressiva" = riflessiva; il lessicografico detto "$\sigma_i\le\tau_i$" va corretto come sopra; "tra $b$ e $bb$ niente" è falso (c'è $ba$). Disp. 9 Oss. 3: "$R\circ S$" → $S\circ R$. Disp. 10 "$(a,c)\in R^m$" → $R^{n+m}$.

**Calendario.**
- *Lun 21:* relazioni, matrici, digrafi, composizione, inversa (disp. 09; L9). Es. 3.1–3.2 + foglio rel. Es. 1. 🔁 2.5.
- *Mar 22:* potenze, chiusura transitiva (disp. 10; L10). Es. 3.3 + foglio Es. 21. 🔁 2.8.
- *Mer 23:* equivalenze, classi, quoziente, nucleo (L10–L11; disp. 11). Es. 3.4–3.6 + foglio Es. 2, 3, 14. 🔁 2.11.
- *Gio 24 – sab 26 (leggeri):* solo 🔁: 1.13, 2.9, 1.19.
- *Dom 27:* ordini, Hasse, lessicografico, estensione lineare (L11). Es. 3.7–3.10 + foglio Es. 6, 15, 16, 17, 18, 20. Mini-verifica: Es. 3 dell'esame tipo (20').

**Esercizi.**
- **3.1** ★ $A=\{1,2,3,4\}$, $R=\{(1,1),(1,2),(2,3),(3,4)\}$. Scrivi $M_R$ e il digrafo; calcola $R^{-1}$, $R\circ R$; dì quali tra le 4 proprietà valgono.
- **3.2** ★ Per ciascuna su $\mathbb Z$ (o $\mathbb N^+$) dì riflessiva/simmetrica/antisimmetrica/transitiva: (a) $a-b$ pari; (b) $a\le b$; (c) $a<b$; (d) $a\mid b$ su $\mathbb N^+$; (e) $|a-b|\le1$. Per ogni "no" dai un controesempio.
- **3.3** ★★ Calcola la chiusura transitiva di $R=\{(1,2),(2,3),(3,1),(3,4)\}$ su $\{1,2,3,4\}$, sia con i cammini sul digrafo sia con le matrici. Quante coppie ha?
- **3.4** ★★ Su $\mathbb Z$: $a\sim b\iff 3\mid(a-b)$. Dimostra che è un'equivalenza, descrivi le classi e $\mathbb Z/\!\sim$. Trova una funzione $f$ con $\sim\ =N_f$.
- **3.5** ★★ $f:\{1,\dots,6\}\to\mathbb N$, $f(n)=\lfloor n/2\rfloor$. Elenca le classi di $N_f$.
- **3.6** ★★ Quante relazioni di equivalenza ci sono su $\{1,2,3\}$? *Domanda guida:* usa la corrispondenza con le partizioni.
- **3.7** ★★ Sull'insieme $\{1,2,3,4,6,12\}$ con la divisibilità: disegna l'Hasse; trova minimali, massimali, minimo, massimo; scrivi una estensione lineare con l'algoritmo "togli un minimale".
- **3.8** ★★ Ordina con $\le_{lex}$ (con $a<b$): $\varepsilon$, $b$, $ab$, $a$, $ba$, $aab$, $bb$, $aa$.
- **3.9** ★★★ Siano $R,S$ equivalenze su $A$. Vero o falso? (a) $R\cap S$ è un'equivalenza; (b) $R\cup S$ è un'equivalenza; (c) $R\circ S$ è riflessiva. Dimostra o controesempio su $A=\{1,2,3\}$.
- **3.10** ★★★ (stile Es. 3 d'esame) Sugli intervalli aperti $(x,y)$ di $\mathbb R$ con $x<y$: $(x,y)\lhd(w,z)\iff x<w \wedge y<z$. Vero o falso? (1) $(0,2)\lhd(1,5)$; (2) $\lhd$ è riflessiva; (3) $\lhd$ è antisimmetrica; (4) $\lhd$ è transitiva; (5) l'inversa $\lhd^{-1}$ è transitiva. *Domanda guida per (5):* che legame c'è tra transitività di $R$ e di $R^{-1}$?
- **3.11** ★★★ Dimostra o confuta: (a) se $R$ è simmetrica e transitiva allora è riflessiva; (b) $R$ transitiva $\Rightarrow R\subseteq R\circ R$.

---

## 7. Blocco 4 — Induzione I–II (lun 28 dic – dom 3 gen)

**Obiettivi.** Scrivere una dimostrazione per induzione **con lo schema del docente** (base, ipotesi induttiva, passo con le "tre fasi"); applicarla a formule, disuguaglianze, divisibilità, conteggi, polletti (Frobenius), piastrellamenti; capire quando **rinforzare** l'ipotesi; **trovare l'errore** in un'induzione sbagliata; usare l'induzione **forte**.

📖 **Leggere.** `dispensa_12` (L12: estensione totale, schema) → `dispensa_13` (base generica $b$, Bernoulli, formule chiuse) → `dispensa_14` (combinatoria per induzione, divisibilità, polletti, piastrelle) → `dispensa_15` (errori di induzione, induzione forte; il file è intitolato per errore "Dispensa 16"). Lezioni 12–15. I tuoi riassunti `Novita_Lezione_12_induzione.md` e `Novita_Lezione_13_induzione_e_dispense_10-12.md` (in `/mnt/project-files/lezioni/`). Levin §2.5.

**Concetti chiave (impostazione di Carlucci).**
- **Principio di induzione da $b$:** per dimostrare $\forall n\ge b\ P(n)$ basta: **Base** $P(b)$; **Passo** per $n\ge b$ generico, $P(n)\Rightarrow P(n+1)$. Si dimostra *l'implicazione* (non è circolare). Base e passo partono dallo **stesso** valore.
- **$P(n)$ è tutto ciò che segue il $\forall n$ esterno** (es. Bernoulli: $P(n)$ = "$\forall x\ge -1:\ (1+x)^n\ge1+nx$"). Scrivi sempre esplicitamente $P(n)$ e $P(n+1)$ prima di iniziare.
- **Tre scogli del passo:** (1) **mettere in evidenza** il caso $n$ nel caso $n+1$ (es. $\sum_{i=1}^{n+1}f(i)=\sum_{i=1}^nf(i)+f(n+1)$); (2) **applicare l'IP** (unico passaggio non algebrico: va giustificato, e va controllato che sia *lecito*); (3) **"andare a rete"**: algebra fino alla tesi.
- **Principio del minimo numero** (buon ordinamento): ogni $X\subseteq\mathbb N$ non vuoto ha minimo. Equivale all'induzione; "minimo controesempio" = via duale.
- **Induzione su insiemi** (L12, L14): "per ogni $n$, per ogni insieme $A$ con $|A|=n$..." → nel passo prendi $A$ *generico* con $n+1$ elementi, togli un elemento, applica l'IP, ricostruisci.
- **Rinforzo dell'ipotesi induttiva** (piastrelle a L): se $P(n)$ è troppo debole per dimostrare $P(n+1)$, dimostra una $Q(n)$ più forte con $Q(n)\Rightarrow P(n)$; serve $Q(n)\Rightarrow Q(n+1)$, **non** $Q(n)\Rightarrow P(n+1)$.
- **Errori tipici:** (a) il passo non vale per *tutti* gli $n\ge b$ (tifosi: fallisce $P(1)\Rightarrow P(2)$); (b) l'IP è applicata fuori dal suo dominio (tutti i naturali uguali: $a-1=-1\notin\mathbb N$); (c) manca la base; (d) polletti: il passo vale da 27 ma $P(27)$ è falso.
- **Induzione forte (con basi multiple):** Base $P(k),\dots,P(\ell)$; Passo per $n\ge\ell$: $P(k)\wedge\dots\wedge P(n)\Rightarrow P(n+1)$. Si usa quando nel passo servono casi *arbitrariamente* più piccoli (fattorizzazione in primi) o casi "a distanza fissa" (polletti: $n+1-3$).
- **Esame:** spesso chiede **separatamente** caso base, passo e ipotesi induttiva (Es. 4: 1+2+2 punti) oppure di trovare gli errori in un'induzione sbagliata.

**Refusi da ricordare.** Trascr. L12: "diagrammi di asse" = Hasse; "principio del coordinamento" = buon ordinamento; "passo intuitivo" = induttivo. Appunti L12: "$\forall R^*$" → $\exists R^*$. Appunti L13: "per $n>b$" → $n\ge b$. Disp. 14: nel passo dei polletti "Sia $n\ge1$" → $n\ge36$ (poi $n\ge28$); "$(6^n-1)\cdot5$" → $(6^n-1)\cdot6$; il terzo sotto-caso con base 30 è etichettato di nuovo "2.1" → 2.3. Disp. 15: titolo "Dispensa 16" → 15. Bernoulli: a lezione $x\ge0$, nella dispensa $x\ge-1$ (classico).

**Calendario.**
- *Lun 28:* schema, minimo numero, estensione totale (disp. 12; L12). Es. 4.1–4.3 + rileggi la dimostrazione dell'estensione totale. 🔁 3.3.
- *Mar 29:* base generica, Bernoulli, $\sum$/$\prod$ ricorsive (disp. 13; L13). Es. 4.4–4.7. 🔁 3.9.
- *Mer 30:* combinatoria e divisibilità per induzione (disp. 14 §1–2; L14). Es. 4.8–4.10. 🔁 1.21.
- *Gio 31 – ven 1 (leggeri):* solo 🔁: 2.12, 3.10.
- *Sab 2:* polletti, piastrelle, rinforzo (disp. 14 §2.1–3). Es. 4.11–4.13. 🔁 1.19 (ora risolvi la parte 3 con l'identità di 4.10!).
- *Dom 3:* errori e induzione forte (disp. 15; L15). Es. 4.14–4.17. Mini-verifica: 4.18 a tempo (25').

**Esercizi.** Per ognuno scrivi esplicitamente: $P(n)$, base, IP, tesi del passo, e marca il punto in cui usi l'IP.
- **4.1** ★ $\forall n\ge1$: $1+3+5+\dots+(2n-1)=n^2$.
- **4.2** ★ $\forall n\ge1$: $\sum_{i=1}^n i^2=\dfrac{n(n+1)(2n+1)}6$.
- **4.3** ★ $\forall n\ge0$: $\sum_{i=0}^n3^i=\dfrac{3^{n+1}-1}2$.
- **4.4** ★★ $\forall n\ge5$: $n^2<2^n$. *Domanda guida:* nel passo ti serve $2n+1<n^2$: per quali $n$ vale, e perché ti basta?
- **4.5** ★★ $\forall n\ge1$: $\sum_{i=1}^n i\cdot i!=(n+1)!-1$.
- **4.6** ★★ Bernoulli: $\forall n\ge1\ \forall x\ge-1$: $(1+x)^n\ge1+nx$. *Domanda guida:* in quale passaggio usi $x\ge-1$?
- **4.7** ★★ Trova l'errore: "*Teorema:* $\forall n\ge1$, $n=n+1$. *Passo:* se $n=n+1$, sommando 1 a entrambi i membri $n+1=n+2$." Cosa manca? Cosa ti insegna sul ruolo della base?
- **4.8** ★★ $\forall n\ge1$: $7^n-1$ è divisibile per 6; $n(n^2+5)$ è divisibile per 6.
- **4.9** ★★ Ridimostra **per induzione** che un insieme con $n$ elementi ha $2^n$ sottoinsiemi (da $n=0$). Poi: $\forall n\ge1$, $\sum_{k=0}^n\binom nk=2^n$, usando Stifel e **senza** interpretazione combinatoria.
- **4.10** ★★★ "Mazza da hockey": $\forall n\ge k\ge0$: $\sum_{i=k}^n\binom ik=\binom{n+1}{k+1}$. *Domanda guida:* su quale variabile fai induzione, e quale tieni fissa? Qual è la base?
- **4.11** ★★ Per ogni $n\ge12$ esistono $a,b\ge0$ con $n=4a+5b$ (induzione semplice, due casi).
- **4.12** ★★★ Trova il più piccolo $n_0$ tale che ogni $n\ge n_0$ si scrive come $3a+7b$ ($a,b\ge0$) e dimostralo per induzione semplice. Poi rifallo con l'induzione forte: quante basi servono e perché?
- **4.13** ★★★ Piastrelle a L: spiega con parole tue perché $P(n)$ ("lasciando libera una posizione **centrale**") non basta e scrivi la dimostrazione di $Q(n)$ ("una posizione **qualunque**"). Verifica a parte, per induzione, che $3\mid 4^n-1$ (perché è coerente con il problema?).
- **4.14** ★★ Trova l'errore: "$\forall n\ge2$, $n$ rette nel piano a due a due non parallele passano tutte per uno stesso punto. Base $n=2$: due rette non parallele si incontrano. Passo: date $n+1$ rette, le prime $n$ passano per un punto $P$, le ultime $n$ per un punto $Q$; le rette comuni passano per $P$ e $Q$, quindi $P=Q$." Per quale $n$ il passo fallisce, e perché?
- **4.15** ★★ Trova l'errore in "tutti i naturali sono uguali" (disp. 15, Es. 1) **con parole tue**: quale insieme quantifica l'IP, e quale elemento ne esce?
- **4.16** ★★★ Per induzione forte: ogni $n\ge1$ si scrive come somma di potenze di 2 **distinte**. *Domanda guida:* distingui $n+1$ pari e dispari; nel caso pari, a quale numero più piccolo applichi l'IP?
- **4.17** ★★★ Per induzione forte con basi multiple: $\forall n\ge8$ esistono $a,b\ge0$ con $n=3a+5b$. Quali sono le basi, e da quale $n$ parte il passo?
- **4.18** ★★★ (mini-verifica) $\forall n\ge1$: $\sum_{i=1}^n\dfrac1{i(i+1)}=\dfrac n{n+1}$. Scrivi separatamente (1) caso base, (2) ipotesi induttiva, (3) passo.

---

## 8. Blocco 5 — Induzione III + Blocco 6 — Logica (lun 4 – dom 10 gen)

### 8.1 Induzione III: ricorsione e induzione strutturale (lun 4 – mar 5)

📖 **Leggere.** `dispensa_16` (Toblerone, definizioni ricorsive, successioni, Fibonacci). Lezione 16 e Lezione 17 (appunti + riassunti: induzione strutturale su $\Sigma^*$, espressioni parentesizzate, alberi binari pieni).

**Concetti chiave.**
- **Limiti inferiori** (Toblerone): "per ogni strategia servono almeno $f(n)$ mosse": la prima mossa la sceglie un **avversario**, poi induzione forte su entrambi i pezzi ($a+b=n+1$, $1\le a,b\le n$).
- **Definizione ricorsiva:** casi base $f(b_0),\dots,f(b_1)$ + regola per $f(n+1)$ in funzione dei valori precedenti. Fibonacci: $F_0=0$, $F_1=1$, $F_{n+1}=F_n+F_{n-1}$ per $n\ge1$.
- **Allineare basi e ricorrenza:** se il passo usa $a_n$ e $a_{n-1}$, servono **due** basi, e il passo deve partire da un $n$ per cui entrambi gli indici stanno nel range dell'IP (errore "tutti i Fibonacci sono pari": la ricorrenza non vale per $n=0$).
- **Insiemi definiti induttivamente:** elementi base + costruttori + "nient'altro". **Induzione strutturale:** dimostra $P$ sugli elementi base; per ogni costruttore, assumendo $P$ sui componenti, dimostrala sull'oggetto composto. Funzioni per ricorsione strutturale: $\ell(\varepsilon)=0$, $\ell(\sigma s)=\ell(\sigma)+1$; $\tau\cdot\varepsilon=\tau$, $\tau\cdot(\sigma s)=(\tau\cdot\sigma)s$; $\mathrm{rev}(\varepsilon)=\varepsilon$, $\mathrm{rev}(\sigma s)=s\cdot\mathrm{rev}(\sigma)$. Alberi binari pieni: $h$, $f$ (foglie), $i$ (interni), $n$ (nodi) con $h(\bullet)=0$, $h(\langle T_1,T_2\rangle)=1+\max(h(T_1),h(T_2))$, ecc.

**Refusi da ricordare (disp. 16).** Def. di ricorsione: "$f(n+1)=G(f(b_0),\dots,f(b_1))$" → $G(f(b_0),\dots,f(n))$. Es. 2: "$f(n+1)=g(n)+g(n+1)$" → $f(n)+g(n+1)$. Esercizio 1: "$c_n=7b_{n-1}-10c_{n-2}$" → $7c_{n-1}$. Es. 8: "$\varphi\le3$" → serve $\varphi\le2=F_3$; "$F_{n+1}=\varphi^{n-3}(\varphi+1)$" → $\ge$.

- *Lun 4:* Toblerone, ricorsione, successioni, Fibonacci (disp. 16; L16). Es. 5.1–5.5. 🔁 4.12.
- *Mar 5:* induzione strutturale (L16 fine, L17). Es. 5.6–5.9. 🔁 4.16.

**Esercizi.**
- **5.1** ★ $a_1=1$, $a_{n+1}=2a_n+1$. Calcola $a_1,\dots,a_5$, congettura una formula chiusa e dimostrala per induzione.
- **5.2** ★★ (disp. 16, Esercizio 1 corretto) $c_1=3$, $c_2=-9$, $c_n=7c_{n-1}-10c_{n-2}$ per $n\ge3$. Dimostra $c_n=4\cdot2^n-5^n$ per induzione forte. Perché servono due basi?
- **5.3** ★★ $\forall n\ge1$: $\sum_{i=1}^nF_{2i-1}=F_{2n}$ (somma dei Fibonacci di indice dispari).
- **5.4** ★★ $\forall n\ge1$: $\sum_{i=1}^nF_i^2=F_nF_{n+1}$. Poi: $F_n\le2^n$; quale base in più serve e perché?
- **5.5** ★★★ Toblerone 2D: una tavoletta $k\times\ell$ richiede almeno $k\ell-1$ spezzature. Su quale quantità fai induzione? Scrivi base, IP forte e passo.
- **5.6** ★★ Per induzione strutturale su $\tau$: $\ell(\sigma\cdot\tau)=\ell(\sigma)+\ell(\tau)$.
- **5.7** ★★★ Per induzione strutturale su $\tau$: $\mathrm{rev}(\sigma\cdot\tau)=\mathrm{rev}(\tau)\cdot\mathrm{rev}(\sigma)$. *Domanda guida:* nel passo $\tau=\pi s$ ti servirà l'associatività della concatenazione: dimostrala prima (anch'essa per induzione strutturale).
- **5.8** ★★★ Alberi binari pieni: (a) $f(T)=i(T)+1$; (b) $n(T)\ge2h(T)+1$; (c) $n(T)\le2^{h(T)+1}-1$.
- **5.9** ★★★ Espressioni $\mathcal E$ (base: simboli $s\in\Sigma$; costruttore $[E_1*E_2]$): ogni prefisso di $E\in\mathcal E$ ha almeno tante "[" quante "]". *Domanda guida:* perché la funzione "conta parentesi" va definita su tutto $\Sigma^*$ e non solo su $\mathcal E$?

### 8.2 Logica proposizionale (mer 6 – dom 10 gen)

**Stato a lezione.** Al 3 dicembre la logica **non è ancora stata spiegata** (L12 annuncia "un piccolo modulo di logica"). Il piano si basa su: esame tipo (Es. 5–6), Levin cap. 3.1, e verrà aggiornato con le lezioni di dicembre appena arrivano nella repo. Se Carlucci usa una notazione diversa (es. $\to$ invece di $\Rightarrow$, clausole come insiemi), **segui la sua**.

📖 **Leggere.** Appunti, diario e dispense delle lezioni di logica di dicembre (appena caricate) · Levin §3.1 *Propositional Logic* (Truth Tables, Logical Equivalence, Deductions) · Esame tipo, Es. 5 e 6.

**Concetti chiave.**
- **Sintassi:** variabili proposizionali ($p,q,\dots$ o $p_{i,j}$), connettivi $\neg,\wedge,\vee,\to,\leftrightarrow$. **Semantica:** un assegnamento $v$ dà a ogni variabile un valore in $\{0,1\}$; tavole di verità: $p\to q$ è falsa **solo** con $p=1$, $q=0$.
- **Tautologia** (vera per ogni $v$), **soddisfacibile** (vera per almeno un $v$), **insoddisfacibile** (per nessuno). $\varphi\equiv\psi$ se hanno la stessa tavola.
- Equivalenze da sapere: De Morgan $\neg(p\wedge q)\equiv\neg p\vee\neg q$, $\neg(p\vee q)\equiv\neg p\wedge\neg q$; $p\to q\equiv\neg p\vee q\equiv\neg q\to\neg p$ (contronominale); $\neg(p\to q)\equiv p\wedge\neg q$; $p\leftrightarrow q\equiv(p\to q)\wedge(q\to p)$; distributività.
- **Formalizzazione (Es. 5):** "$A$ **se** $B$" $= B\to A$; "$A$ **solo se** $B$" $= A\to B$; "$A$ **se e solo se** $B$" $=A\leftrightarrow B$; "$A$ **a meno che** $B$" $=\neg B\to A$; "**né** $A$ **né** $B$" $=\neg A\wedge\neg B$; "$A$ o $B$ ma non entrambi" $=(A\vee B)\wedge\neg(A\wedge B)$. Attenzione alla posizione del "se" nella frase italiana!
- **CNF:** congiunzione di clausole, ogni clausola è una disgiunzione di letterali ($p$ o $\neg p$). Notazione d'esame: insieme di insiemi, es. $\{\{\neg p,q\},\{p\}\}$ = $(\neg p\vee q)\wedge p$. Per convertire: elimina $\leftrightarrow$ e $\to$, porta dentro le $\neg$ (De Morgan), distribuisci $\vee$ su $\wedge$.
- **Regola di Risoluzione:** da $C_1\cup\{\ell\}$ e $C_2\cup\{\neg\ell\}$ si deriva la **risolvente** $C_1\cup C_2$. Si elimina **una sola** coppia complementare per volta (da $\{p,q\}$ e $\{\neg p,\neg q\}$ **non** si ricava $\emptyset$!). Non si può applicare se le clausole non hanno letterali complementari. Se si deriva la **clausola vuota** $\square=\emptyset$ la formula è **insoddisfacibile**; la risoluzione è corretta e (refutazionalmente) completa.
- **Soddisfacibile?** Se sì, basta **esibire un assegnamento** e verificare ogni clausola; se no, **derivare $\square$** con la risoluzione.

**Calendario.**
- *Mer 6:* sintassi, tavole di verità, classificazione. Es. 6.1–6.3. 🔁 5.2.
- *Gio 7:* equivalenze e formalizzazione (esame Es. 5). Es. 6.4–6.6. 🔁 5.8.
- *Ven 8:* CNF. Es. 6.7. 🔁 4.17.
- *Sab 9:* Risoluzione (esame Es. 6). Es. 6.8–6.11. 🔁 3.10.
- *Dom 10:* mini-verifica: Es. 5 e 6 dell'esame tipo, 30' a tempo. 🔁 4.18.

**Esercizi.**
- **6.1** ★ Tavole di verità di $p\to q$, $\neg p\vee q$, $\neg q\to\neg p$, $q\to p$. Quali sono equivalenti?
- **6.2** ★ Classifica (tautologia / soddisfacibile non tautologia / insoddisfacibile): $(p\to q)\vee(q\to p)$; $p\wedge\neg p$; $(p\to q)\wedge p\wedge\neg q$; $(p\wedge q)\to p$; $p\to(p\wedge q)$.
- **6.3** ★★ Verifica con le tavole: $\neg(p\to q)\equiv p\wedge\neg q$ e $p\to(q\to r)\equiv(p\wedge q)\to r$.
- **6.4** ★★ Formalizza con $p_{i,j}$ = "lo Stato $i$ attacca lo Stato $j$", $i,j\in\{A,B,C\}$: (a) $A$ attacca $B$ solo se $C$ attacca $A$; (b) né $A$ né $B$ attaccano $C$; (c) $A$ attacca almeno uno tra $B$ e $C$, ma non entrambi; (d) se $A$ attacca $B$ allora $B$ attacca $A$, a meno che $C$ attacchi $B$; (e) nessuno Stato attacca sé stesso.
- **6.5** ★★ Le frasi "Se $B$ non attacca $A$, $A$ non attacca $B$" e "Se $A$ attacca $B$, $B$ attacca $A$" sono equivalenti? Giustifica con la contronominale.
- **6.6** ★★★ Formalizza con $q_{i,j}$ = "$i$ invita $j$" ($i,j\in\{A,B,C\}$): "$A$ invita tutti gli altri se e solo se nessuno invita $A$". *Domanda guida:* "tutti gli altri" e "nessuno" su un insieme finito diventano $\wedge$ di quali variabili?
- **6.7** ★★ Porta in CNF (e scrivi come insieme di clausole): $(p\to q)\to r$; $p\leftrightarrow q$; $\neg(p\wedge(q\vee\neg r))$.
- **6.8** ★ Applica la risoluzione a $\{p,q\}$ e $\{\neg p,r\}$. Si può applicare a $\{p,q\}$ e $\{r,\neg s\}$? Cosa si ottiene risolvendo $\{p,q\}$ e $\{\neg p,\neg q\}$ (due possibilità)? Perché **non** è $\emptyset$?
- **6.9** ★★ Dimostra con la risoluzione che $\{\{p,q\},\{\neg p,q\},\{p,\neg q\},\{\neg p,\neg q\}\}$ è insoddisfacibile.
- **6.10** ★★★ $\{\{p,\neg q\},\{q,r\},\{\neg r,\neg p\},\{\neg q,\neg r\}\}$ è soddisfacibile? Se sì, trova un assegnamento; se no, deriva $\square$.
- **6.11** ★★★ (stile Es. 6) $\varphi=\{\{\neg p,q\},\{\neg q,r\},\{\neg r,\neg p\},\{p,s\},\{\neg s,p\}\}$. (1) Applica tre volte la risoluzione; (2) indica due clausole cui non si può applicare; (3) $\varphi$ è soddisfacibile?
- **6.12** ★★★ Dimostra con la risoluzione che $r$ è conseguenza logica di $p\to q$, $q\to r$, $p$. *Domanda guida:* quale clausola aggiungi all'insieme prima di cercare $\square$?

---

## 9. Blocco 7 — Simulazioni e ripasso (lun 11 – dom 17 gen)

**Regole delle simulazioni.** Carta e penna, niente appunti, **2 ore** (adatta se il docente comunica una durata diversa), i tuoi dati personali. Poi correggi con le dispense; per i dubbi mandami lo svolgimento e lo rivediamo insieme. Tieni un **registro errori** (argomento, tipo di errore, regola corretta).

- *Lun 11:* **Simulazione A** = esame tipo del 12/01/2026 (`esercizi/[ESAME] esame tipo mmi.pdf`) con i tuoi dati.
- *Mar 12:* correzione A + ripasso dei 2 argomenti peggiori (rifai gli esercizi ★★★ di quei blocchi).
- *Mer 13:* **Simulazione B** (sotto).
- *Gio 14:* correzione B + ripasso mirato + domande di teoria (§9.3).
- *Ven 15:* **Simulazione C** (sotto).
- *Sab 16:* correzione C + ripasso del registro errori + formulario a memoria.
- *Dom 17:* ripasso leggero (solo definizioni e schemi), riposo.

### 9.1 Simulazione B

*Parte 1*
- **B1.** Una password è una stringa di 8 caratteri su 26 lettere minuscole e 10 cifre. (1) Quante password? [1] (2) Quante contengono almeno una cifra? [2] (3) Quante contengono almeno una cifra **e** almeno una lettera? [2]
- **B2.** Sia $S=\{1,\dots,6\}$ e $g:\mathcal P(S)\to\mathbb N$, $g(X)=\#X$. Vero o falso? (1) $g$ è suriettiva su $\{0,\dots,6\}$. [1] (2) $\#g^{-1}[3]=20$. [2] (3) La funzione $c:\mathcal P(S)\to\mathcal P(S)$, $c(X)=S\setminus X$ è una biiezione e coincide con la propria inversa. [2]
- **B3.** Su $\mathbb Z$: $aRb\iff a\cdot b>0$. Vero o falso? (1) $2R5$. [1] (2) $R$ è transitiva. [2] (3) $R$ è una relazione di equivalenza su $\mathbb Z$. [2]

*Parte 2*
- **B4.** $\forall n\ge1$: $\sum_{i=1}^n i(i+1)=\dfrac{n(n+1)(n+2)}3$. (1) Caso base [1]; (2) passo induttivo [2]; (3) ipotesi induttiva [2].
- **B5.** Con $q_{i,j}$ = "$i$ invita $j$", $i,j\in\{A,B,C\}$: (1) $A$ invita $B$ ma non $C$. [1] (2) $A$ invita $C$ solo se $B$ invita $C$. [2] (3) Se nessuno invita sé stesso, allora $A$ invita qualcuno. [2]
- **B6.** $\{\{p,q\},\{\neg p,r\},\{\neg q,r\},\{\neg r,s\},\{\neg s,\neg r\}\}$. (1) Tre applicazioni della risoluzione. [1] (2) Due clausole non risolvibili. [2] (3) Soddisfacibile? [2]

### 9.2 Simulazione C

*Parte 1*
- **C1.** Una rosa di 12 giocatori. (1) Quante squadre di 5? [1] (2) Quante squadre di 5 con un capitano scelto tra i 5? [2] (3) Quante squadre di 5 se Anna e Bruno non vogliono giocare insieme? [2]
- **C2.** $f:\mathbb Z\times\mathbb Z\to\mathbb Z$, $f(a,b)=2a+3b$. Vero o falso? (1) $f$ è suriettiva. [1] (2) $f$ è iniettiva. [2] (3) $f^{-1}[0]$ è un insieme infinito. [2]
- **C3.** Su $\mathbb N^+$: $a\trianglelefteq b\iff a\mid b$. Vero o falso? (1) $3\trianglelefteq12$. [1] (2) $\trianglelefteq$ è un ordine totale. [2] (3) Ristretto a $\{2,3,4,6,12\}$, ha un minimo. [2]

*Parte 2*
- **C4.** $a_1=1$, $a_2=5$, $a_n=a_{n-1}+2a_{n-2}$ per $n\ge3$. Dimostra $\forall n\ge1$: $a_n=2^n+(-1)^n$. (1) Casi base [1]; (2) passo [2]; (3) perché serve l'induzione forte / due basi [2].
- **C5.** Con $t_{i,j}$ = "$i$ batte $j$" in un torneo tra $A,B,C$: (1) $A$ batte $B$ o $C$, ma non entrambi. [1] (2) Se $A$ batte $B$ allora $B$ non batte $A$. [2] (3) $A$ batte tutti gli altri solo se nessuno batte $A$. [2]
- **C6.** $\{\{p,\neg q,r\},\{\neg p\},\{q\},\{\neg r,s\},\{\neg s\}\}$. (1) Tre risoluzioni. [1] (2) Due clausole non risolvibili. [2] (3) Soddisfacibile? [2]

### 9.3 Domande di teoria (per l'orale o per verificare di aver capito)

1. Che differenza c'è tra $D_{n,k}$ e $C_{n,k}$? Spiega la regola del pastore su un esempio.
2. Perché le combinazioni con ripetizione sono $\binom{n+k-1}{k}$? Spiega pallini e linee.
3. Enuncia il PIE a 3 insiemi e spiega perché si somma l'intersezione tripla.
4. Definisci funzione come relazione. Differenza tra $f^{-1}[B]$ e $f^{-1}$.
5. Dimostra che la composta di due iniettive è iniettiva.
6. Sezione e retrazione: definizioni e legame con iniettività e suriettività.
7. Enuncia e dimostra il principio dei cassetti (anche per induzione, disp. 14 Es. 1).
8. Perché una relazione è transitiva se e solo se $R\circ R\subseteq R$?
9. Che cos'è la chiusura transitiva e perché su $n$ elementi basta arrivare a $R^n$?
10. Corrispondenza tra relazioni di equivalenza e partizioni. Cos'è il nucleo di una funzione?
11. Minimale vs minimo: esempio di ordine con due minimali e nessun minimo.
12. Enuncia il principio di induzione e il principio del minimo numero; perché sono equivalenti?
13. Cosa vuol dire rinforzare l'ipotesi induttiva? Esempio delle piastrelle a L.
14. Trova l'errore nella "dimostrazione" che tutti i tifosi tifano la stessa squadra.
15. Quando serve l'induzione forte? Esempio della fattorizzazione in primi.
16. Cos'è l'induzione strutturale? Esempio su $\Sigma^*$ o sugli alberi binari pieni.
17. Differenza tra tautologia, soddisfacibile, insoddisfacibile. Cos'è una CNF?
18. Enuncia la regola di risoluzione. Perché derivare $\square$ dimostra l'insoddisfacibilità?

---

## 10. Versioni compresse

**4 settimane** (se l'esame è a inizio gennaio o vuoi finire prima):
- Sett. 1: Fase 0 (1 giorno) + Combinatoria (5 giorni) + mini-verifica. Esercizi: solo ★★ e ★★★.
- Sett. 2: Funzioni (3 giorni) + Relazioni (3 giorni) + mini-verifica su Es. 2 e 3 d'esame.
- Sett. 3: Induzione I–III (6 giorni: 2 schema/formule, 1 combinatoria/polletti, 1 errori/forte, 1 ricorsione, 1 strutturale).
- Sett. 4: Logica (3 giorni) + Simulazioni A, B, C (3 giorni) + 1 giorno di ripasso.

**2 settimane** (emergenza): studia **guidato dall'esame**. Per ogni esercizio dell'esame tipo: leggi solo la dispensa che serve, fai 3 esercizi ★★★ di quel blocco, poi l'esercizio d'esame.
- Giorni 1–2 combinatoria (Es. 1); 3–4 funzioni (Es. 2); 5–6 relazioni (Es. 3); 7–9 induzione (Es. 4: schema, errori, forte, Fibonacci); 10–11 logica (Es. 5–6); 12 Sim. A; 13 Sim. B; 14 ripasso.

---

## 11. Risultati per l'autoverifica

*Solo i risultati finali, senza svolgimento: se il tuo numero non torna, mandami i passaggi e ragioniamo su dove si rompe.*

**Fase 0.** 0.3: (a) vera, (b) falsa su $\mathbb Z$ (vera su $\mathbb N$!). 0.4: no, non sono l'una la negazione dell'altra. 0.6: (a) F in generale, (b) V, (c) F. 0.7: $\{\{1\},\{2,3,4\}\}$ sì; $\{\{1,2\},\{3\},\{2,4\}\}$ no (non disgiunti); $\{\{1,3\},\{2\}\}$ no (non esaustiva); quella con $\emptyset$ lo è con la definizione della dispensa 2, non se si richiedono blocchi non vuoti.

**Combinatoria.** 1.1: $10^4=10000$; $D_{10,4}=5040$. 1.2: $1\,518\,000$. 1.3: $4536$. 1.4: $2296$. 1.5: $120$. 1.6: $325$. 1.7: $103\,776$. 1.8: $\binom83=56$. 1.9: $110$. 1.10: $67$. 1.11: $74$. 1.12: $160$. 1.13: $150$. 1.14: $44$. 1.15: $34\,650$. 1.16: $60$. 1.17: $286$; $84$. 1.18: $66$. 1.19: (1) $\binom{2013}7$; (2) $\binom{2005}7$; (3) $\binom{2014}7$. 1.23: $31$; $10$.

**Funzioni.** 2.1: (a) iniettiva, non suriettiva; (b) suriettiva, non iniettiva; (c) né l'una né l'altra; (d) suriettiva, non iniettiva. 2.2: è una funzione; non iniettiva; suriettiva. 2.3: no (fallisce la totalità; e anche il valore singolo). 2.4: $243$; $0$; $150$. 2.8: sì, biiettiva. 2.9: esattamente 2 funzioni $g$; nessuna $h$. 2.10: $m=3$. 2.11: (a) F, (b) V, (c) V, (d) V. 2.13: V nel caso finito; F per $\mathbb N$.

**Relazioni.** 3.3: 12 coppie. 3.5: $\{1\},\{2,3\},\{4,5\},\{6\}$. 3.6: 5. 3.7: minimale e minimo $1$, massimale e massimo $12$. 3.8: $\varepsilon<a<aa<aab<ab<b<ba<bb$. 3.9: (a) V, (b) F, (c) V. 3.10: (1) V, (2) F, (3) V, (4) V, (5) V. 3.11: (a) F, (b) F.

**Induzione.** 4.12: $n_0=12$ (il massimo non rappresentabile è $3\cdot7-3-7=11$); con l'induzione forte servono 3 basi (12, 13, 14). 4.14: fallisce il passaggio $n=2\to n=3$. 4.17: basi 8, 9, 10; passo per $n\ge10$.

**Logica.** 6.1: $p\to q\equiv\neg p\vee q\equiv\neg q\to\neg p$; $q\to p$ no. 6.2: tautologia; insoddisfacibile; insoddisfacibile; tautologia; soddisfacibile non tautologia. 6.5: sì (una è la contronominale dell'altra). 6.10: soddisfacibile, es. $p=0,q=0,r=1$ (oppure $p=1,q=1,r=0$). 6.11: insoddisfacibile.

**Simulazione B.** B1: $36^8$; $36^8-26^8$; $36^8-26^8-10^8$. B2: V, V, V. B3: V, V, F. B6: insoddisfacibile.

**Simulazione C.** C1: $792$; $3960$; $672$. C2: V, F, V. C3: V, F, F. C6: insoddisfacibile.

---

## 12. Refusi nei materiali nuovi (Lezioni 14–17, dispense 13–16)

| Dove | Scritto | Corretto |
|---|---|---|
| Disp. 14, polletti, Passo | "Sia $n\ge1$" | $n\ge36$ (poi $n\ge28$ con la base ottimale) |
| Disp. 14, Es. 4 ($6^n-1$) | "$(6^n-1)\cdot5$ è divisibile per 5" | $(6^n-1)\cdot6$ |
| Disp. 14, base 30 | terzo sotto-caso etichettato "Caso 2.1" | Caso 2.3 |
| Disp. 15 (file `dispensa_15`) | titolo "Dispensa 16" | Dispensa 15 |
| Disp. 16, def. ricorsione | $f(n+1)=G(f(b_0),\dots,f(b_1))$ | $G(f(b_0),\dots,f(n))$ |
| Disp. 16, Es. 2 | $f(n+1)=g(n)+g(n+1)$ | $f(n)+g(n+1)$ |
| Disp. 16, Esercizio 1 | $c_n=7b_{n-1}-10c_{n-2}$ | $7c_{n-1}-10c_{n-2}$ |
| Disp. 16, Es. 8 | "$\varphi\le3$"; "$F_{n+1}=\varphi^{n-3}(\varphi+1)$" | serve $\varphi\le2$; $F_{n+1}\ge\varphi^{n-3}(\varphi+1)$ |

I refusi delle lezioni 1–13 sono nei tuoi file `Novita_*.md` in `/mnt/project-files/lezioni/` e richiamati nei blocchi sopra.
