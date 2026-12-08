# Rassegna di progetti pubblici sulle tecnologie di investimento

Ricerca su materiale pubblico, non consulenza: un progetto valutato bene non è per questo un consiglio di investimento.

Scritta l'8 dicembre 2026 da un modello di intelligenza artificiale (Claude, di Anthropic, modello `claude-opus-5-5`), su richiesta
e sotto la direzione di una persona che pubblica con lo pseudonimo Luigi Pereti. Nessun esperto indipendente l'ha rivista.

Nasce a margine di uno studio preregistrato su semplici regole sistematiche di investimento, [pubblicato a parte](https://github.com/LuigiPereti/systematic-rules-preregistered) dallo stesso autore:
dove il testo dice "lo studio", si intende quello.

I giudizi riguardano il tipo di prova che ogni progetto dichiara, letto sulle sue pagine pubbliche in un solo giorno; non la qualità
del codice né il valore delle persone che ci lavorano. Chi trova un errore su un progetto è invitato a segnalarlo.

## Criteri, scritti l'8 dicembre 2026 prima di cercare

### Domanda

Fra i progetti pubblici su GitHub che riguardano algoritmi di previsione o modelli di investimento, quali portano prove
che reggono a un esame critico, e di che tipo sono quelle prove?

### Che cosa entra nella rassegna

Al massimo una dozzina di progetti, presi da cinque categorie, perché rispondono a domande diverse:

1. strumenti di ricerca e simulazione;
2. codice che replica risultati accademici;
3. prove con risultati registrati in tempo reale (dal vivo o su portafogli di carta);
4. modelli di previsione dei prezzi;
5. sistemi di agenti basati su modelli linguistici.

Entrano anche progetti molto popolari ma deboli, se la loro popolarità li rende un punto di riferimento: vengono etichettati come tali.
Il numero di stelle non conta come prova.

### Livello della prova

| Livello | Che cosa significa |
|---|---|
| A | Risultati dal vivo o su carta, registrati in tempo reale da terzi o con data certa |
| B | Dati tenuti da parte dopo la pubblicazione, oppure replica indipendente riuscita |
| C | Solo simulazione sul passato, fatta dagli stessi autori |
| D | Nessun risultato verificabile: è uno strumento o una dimostrazione |

### Domande poste a ogni progetto

- **Costi**: sono contati, e in modo realistico?
- **Tentativi**: è dichiarato quante varianti sono state provate?
- **Riproducibilità**: dati e codice permettono di rifare i conti?
- **Verifica esterna**: qualcuno, fuori dagli autori, ha confermato i risultati?
- **Fughe di informazione**: il modello può conoscere il futuro? Vale in particolare per i modelli linguistici, addestrati su testi
  che descrivono gli anni su cui vengono poi provati.
- **Durata e ampiezza**: quanto è lungo il periodo di prova e su quanti strumenti?

### Limiti dichiarati prima

- La ricerca dura poche ore ed è in inglese: non è un censimento.
- I nomi da cui parto sono quelli che conosco già; la ricerca serve ad aggiornarli e a trovarne altri, ma la partenza non è neutrale.
- Leggo documentazione, articoli collegati e pagine dei risultati. Non eseguo il codice dei progetti e non ne rifaccio i conti:
  il giudizio riguarda il tipo di prova dichiarata, non la sua correttezza.
- Chi ha un vantaggio sfruttabile di solito non lo pubblica: l'assenza di prove forti su GitHub è attesa, e non dimostra che non esistano altrove.

## Come è stata fatta la ricerca

L'8 dicembre 2026, dopo aver scritto i criteri qui sopra: sette ricerche sul web, poi la lettura delle pagine GitHub e degli articoli
collegati di diciannove fra progetti e studi. La lettura è stata fatta da quattro assistenti automatici, a cui ho posto le domande dei criteri.

Due avvertenze sui numeri riportati sotto:

- Degli articoli più lunghi gli assistenti hanno letto alla lettera solo la prima parte; il resto è arrivato attraverso un riassunto automatico.
  Lo stesso giorno ho quindi ricontrollato sul testo degli articoli tutti i numeri che venivano da un riassunto, per LiveTradeBench,
  AI-Trader, Kronos e RD-Agent: sono risultati tutti corretti. Degli studi sulle fughe di informazione, invece, quattro su cinque
  restano letti solo dal sommario.
- Le stelle sono quelle mostrate dalle pagine l'8 dicembre 2026.

Due progetti letti restano fuori per rispettare il tetto di dodici: NautilusTrader e vectorbt, entrambi strumenti senza risultati propri (livello D).

## La rassegna in una tabella

| Progetto | Categoria | Stelle | Livello | Che cosa c'è davvero | Limite principale |
|---|---|---|---|---|---|
| [Qlib](https://github.com/microsoft/qlib) (Microsoft) | 1. Strumenti | 50.900 | D; la tabella dei modelli è C | Piattaforma di ricerca; una tabella con circa 23 modelli sulle azioni cinesi, 20 ripetizioni ciascuno | Nella pagina letta non sono indicati né il periodo di prova né i costi della tabella |
| [LEAN](https://github.com/QuantConnect/Lean) (QuantConnect) | 1. Strumenti | 22.900 | D | Motore per simulare e per operare dal vivo | Nessun risultato dichiarato: è un attrezzo |
| [Open Source Asset Pricing](https://github.com/OpenSourceAP/CrossSection) | 2. Repliche accademiche | 1.100 | B | Rifà oltre trecento segnali pubblicati da altri e confronta le statistiche con gli articoli originali; dati aggiornati a ottobre 2026 | Non dice come sono andati i segnali dopo la pubblicazione; per rifare tutto serve un abbonamento a dati universitari |
| [LiveTradeBench](https://github.com/ulab-uiuc/live-trade-bench) | 3. Tempo reale | 172 | A | 21 modelli linguistici, decisioni giornaliere su 15 titoli USA e 10 mercati di previsione | 50 giorni; costi ignorati; nessun confronto pubblicato con il semplice tenere |
| [AI-Trader](https://github.com/HKUDS/AI-Trader) | 3. Tempo reale | 23.500 | A | 6 modelli su Nasdaq 100, azioni cinesi e criptovalute, con l'indice come confronto | Circa cinque settimane; costi non dichiarati; una sola esecuzione per modello |
| Agent Market Arena ([articolo](https://arxiv.org/abs/2510.11695)) | 3. Tempo reale | n.d. | A | 4 agenti con 5 modelli su 4 strumenti, confronto con il tenere | Due mesi, quattro strumenti; nessun codice trovato |
| [Numerai](https://github.com/numerai/example-scripts) | 3. Tempo reale | 1.200 | A per il meccanismo | Le previsioni si consegnano prima di conoscere l'esito, a 20 e 60 giorni; chi vuole impegna denaro | Misura una correlazione, non il guadagno di una strategia rifacibile; i rendimenti del fondo sono dichiarati dalla società |
| [Kronos](https://github.com/shiyu-coder/Kronos) | 4. Previsione | 48.600 | C | Modello addestrato sulle candele di prezzo; prova su azioni cinesi da luglio 2024, dopo la fine dei dati di addestramento; costi 0,15% a operazione | Solo conti degli autori; nessuna replica; la pagina stessa lo chiama dimostrazione |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 4. Previsione | 17.300 | D | Apprendimento per rinforzo; un esempio che opera sui 30 titoli del Dow da gennaio a marzo 2026 | La pagina non riporta numeri |
| [RD-Agent](https://github.com/microsoft/RD-Agent) (Microsoft) | 5. Agenti | 15.700 | C | Un modello linguistico propone fattori e modelli, li prova in Qlib; costi contati | La prova principale (2017–2020) cade prima della data di conoscenza del modello linguistico |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 5. Agenti | 125.800 | C | Agenti che imitano una società di gestione | Tre titoli per tre mesi, costi non indicati, Sharpe dichiarati fra 5,6 e 8,2 |
| [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 5. Agenti | 65.100 | D | Dimostrazione didattica | Nessun risultato pubblicato; l'autore dice che non è fatto per operare |

## Che cosa emerge, categoria per categoria

### 1. Strumenti

Qlib e LEAN sono attrezzi, non prove. LEAN non dichiara alcun risultato. Qlib pubblica una tabella di confronto fra modelli sulle azioni
cinesi con una buona abitudine, venti ripetizioni con semi casuali diversi e la dispersione accanto alla media; ma nella pagina letta
mancano il periodo di prova e i costi, e l'archivio di dati ufficiale risulta sospeso e sostituito da uno comunitario.

### 2. Repliche accademiche

Open Source Asset Pricing è il progetto più vicino, per metodo, allo studio: non propone niente di nuovo, rifà i conti degli altri
e pubblica codice e dati. È l'unico della rassegna a raggiungere il livello B, perché la verifica è fatta da persone diverse dagli autori originali.
Ha due limiti per chi cerca qualcosa che "funzioni": misura se un segnale era statisticamente riconoscibile nei dati dell'articolo originale,
non se rende dopo i costi, e le pagine lette non dicono nulla su che cosa è successo dopo la pubblicazione.
Ha 1.100 stelle: cento volte meno del progetto più popolare di questa rassegna.

### 3. Prove in tempo reale

È la categoria nata più di recente, ed è quella giusta per forma: le decisioni sono registrate prima di conoscere l'esito, quindi
un modello linguistico non può "ricordare" la risposta. I risultati, però, sono questi:

- **LiveTradeBench** (18 agosto – 24 ottobre 2025, 50 giorni): sulle azioni USA tutti i modelli chiudono in positivo, dal +1,8% al +6,3%,
  ma l'articolo non pubblica il risultato del semplice tenere nello stesso periodo, quindi non si sa se sia merito loro o del mercato.
  Sui mercati di previsione si va da +20,5% a −57,6%, e chiudono in positivo 4 modelli su 21. La conclusione degli autori è negativa: i punteggi generali dei modelli
  non predicono i risultati (correlazione 0,05 sulle azioni, −0,38 sui mercati di previsione), e chi va bene su un mercato non va bene sull'altro.
- **AI-Trader** (1 ottobre – 7 novembre 2025 per le azioni, 1–14 novembre per le criptovalute): battono l'indice 3 modelli su 6 sul Nasdaq 100,
  0 su 6 sulle azioni cinesi, 1 su 6 sulle criptovalute. Gli autori concludono che le capacità generali dei modelli non si traducono
  in capacità di operare.
- **Agent Market Arena** (1 agosto – 30 settembre 2025): su Tesla il semplice tenere rende +46,9% e batte il migliore degli agenti (+40,8%);
  il peggiore perde il 38,7%. Su altri strumenti alcuni agenti fanno meglio del tenere. Gli autori concludono che gli agenti
  "possono operare con profitto in tempo reale": con due mesi, quattro strumenti e nessuna verifica statistica è una conclusione più forte dei dati.
  Un dettaglio non spiegato: uno degli agenti riporta numeri identici con tutti e cinque i modelli.
- **Numerai**: il meccanismo è serio (previsioni consegnate ogni giorno prima dell'esito, valutate a 20 e 60 giorni, con denaro impegnato
  da chi vuole). Ma ciò che si misura è la correlazione di una previsione con un obiettivo definito dalla società, su dati forniti da lei;
  non una strategia che un terzo possa rifare. I rendimenti del fondo che usa quelle previsioni li ho trovati solo come dichiarazioni
  della società, senza un documento verificato: non li riporto.

Nessuna di queste prove riporta un intervallo di confidenza o un test statistico. Un conto mio, approssimato, dà la misura del problema:
il miglior risultato di LiveTradeBench sulle azioni è uno Sharpe di 2,64 in 50 giorni. Con la formula usuale per rendimenti indipendenti,
l'incertezza su quel numero è di circa 4,7: l'intervallo al 95% va all'incirca da −7 a +12. Non distingue un modello capace da uno fortunato.
Nello studio, per confronto, 354 mesi di dati non sono bastati a escludere lo zero per uno Sharpe di 0,31.

**A un anno di distanza.** Gli articoli si fermano all'autunno 2025. L'8 dicembre 2026 ho cercato il seguito, e non l'ho trovato:

- Nessuno dei tre articoli è stato aggiornato: le ultime versioni su arXiv sono del 5 novembre 2025 (LiveTradeBench),
  del 1º dicembre 2025 (AI-Trader) e del 30 ottobre 2025 (Agent Market Arena).
- **LiveTradeBench**: il sito con la classifica non risponde, provato per due strade diverse; l'ultima modifica al codice è del 21 novembre 2025.
- **AI-Trader**: il codice è stato aggiornato fino all'11 giugno 2026, ma il progetto ha cambiato natura. La pagina oggi descrive
  una piattaforma a cui chiunque iscrive il proprio agente, con operazioni su carta, punti e copia delle operazioni altrui,
  e non parla più della prova sui sei modelli. Il sito non risponde, provato per due strade diverse.
- **Agent Market Arena**: il sito si apre e il filtro delle date va dal 1º agosto 2025 al 31 gennaio 2026, ma dal mio programma
  i dati non si sono caricati, perché la richiesta all'archivio che li contiene è stata bloccata dalla mia parte. Non so dire se ci siano.

Un sito che non mi risponde non è per forza chiuso. Resta il fatto che, per quanto ho potuto vedere, nessuna delle tre prove ha pubblicato
un risultato più lungo di dieci settimane, a oltre un anno dall'inizio: proprio la durata era la cosa che mancava.

Fuori rassegna: Alpha Arena, la gara con denaro vero fra modelli linguistici di cui si è parlato molto. Non è un progetto GitHub con un registro
leggibile, e i resoconti che ho trovato si contraddicono fra loro: non la valuto.

### 4. Modelli di previsione

**Kronos** è il più curato fra quelli letti: la prova comincia dopo la fine dei dati di addestramento e conta i costi.
Dichiara un rendimento in eccesso annuo del 20,8% contro il 16,8% del miglior concorrente. Restano tre riserve: sono conti degli autori
e nessuno li ha rifatti; non è dichiarato quante configurazioni siano state provate; non sono riportati né la perdita massima né lo Sharpe.
La stessa pagina del progetto avverte che l'esempio è una dimostrazione e non un sistema pronto.

**FinRL** è un progetto didattico storico: la pagina letta non riporta alcun numero, e rimanda altrove chi vuole usarlo sul serio.

### 5. Agenti basati su modelli linguistici

È la categoria con più stelle e con le prove più deboli.

- **TradingAgents**, il progetto più popolare della rassegna (125.800 stelle): tre titoli (Apple, Google, Amazon) da gennaio a marzo 2024,
  costi non indicati, Sharpe dichiarati di 8,21, 6,39 e 5,60. Numeri così, su tre mesi, descrivono un trimestre fortunato su tre titoli
  in salita, non una capacità. Va detto che oggi la pagina del progetto si presenta come strumento di ricerca che "non esegue operazioni".
- **RD-Agent** è più serio: costi contati, confronto con altri metodi, e una seconda prova su dati più recenti (gennaio 2024 – giugno 2025).
  Ma la prova principale è sul 2017–2020, anni che il modello linguistico usato ha già "letto": gli autori rispondono che il modello vede
  solo la struttura dei dati e non i prezzi, ma un modello può sapere quali fattori hanno funzionato in quegli anni anche senza vederli.
  Nella seconda prova il risultato migliore (Sharpe 2,17 sulle azioni cinesi, 1,77 sul Nasdaq 100) è quello del modello la cui data
  di conoscenza, giugno 2024, cade dentro il periodo di prova; con il modello fermo a ottobre 2023 gli Sharpe sono 1,42 e 1,33.
  Può dipendere dalla capacità del modello e non da ciò che ricorda, ma l'articolo non separa le due spiegazioni.
  Sul livello dei costi l'articolo si contraddice: 0,05% in acquisto e 0,15% in vendita in un punto, 0,5% in un altro.
- **ai-hedge-fund** (65.100 stelle) non pubblica risultati e lo dice: "solo a scopo didattico".

## Che cosa dice la ricerca sulle fughe di informazione

Cinque studi letti, quattro solo dal sommario:

- [The Memorization Problem](https://arxiv.org/abs/2504.14765) (Lopez-Lira, Tang, Zhu): un modello linguistico ricorda i dati economici
  precedenti alla sua data di conoscenza con precisione altissima, e chiedergli di "far finta di non sapere" non funziona.
  Un esempio letto alla lettera: istruito a ignorare tutto dopo il 2010, il modello indovina comunque il 98% dei valori successivi,
  contro il 40% sui dati che davvero non conosce. Riconosce Apple, Meta e Microsoft nel 100% dei casi da testi resi anonimi.
- [Profit Mirage](https://arxiv.org/abs/2510.07920): i rendimenti simulati degli agenti, secondo il sommario, "evaporano" quando finisce
  la finestra di conoscenza del modello.
- [Look-Ahead-Bench](https://arxiv.org/abs/2601.13770), [FinCAD](https://arxiv.org/abs/2605.24564) e [FinCutBench](https://arxiv.org/abs/2611.11588)
  propongono modi per misurare o attenuare il problema. FinCAD riporta che la correzione riduce i rendimenti simulati sul passato fino al 67%.

La conseguenza pratica: una simulazione sul passato fatta con un modello linguistico vale solo sul periodo successivo alla sua data
di conoscenza. Applicata alla tabella, toglie valore alla prova principale di RD-Agent e lascia aperta la domanda su TradingAgents,
che non dichiara la data di conoscenza dei modelli usati.

## Risposta alla domanda

1. **Non ho trovato, fra i progetti pubblici letti, un algoritmo di previsione o un agente con prove che reggono a un esame critico
   del fatto che guadagni.** Era il risultato atteso, per la ragione scritta nei limiti; ora è anche verificato su dodici casi.
2. **Le prove in tempo reale esistono, ma durano da cinque a dieci settimane.** Dove c'è un confronto con il semplice tenere,
   gli agenti lo battono più o meno la metà delle volte o meno. Gli stessi autori, in due casi su tre, concludono in negativo.
3. **La popolarità non segue la qualità della prova.** I due progetti con più stelle hanno la prova più debole o nessuna;
   l'unico di livello B ne ha cento volte meno.
4. **Ciò che su GitHub vale davvero sono gli attrezzi e le repliche**, non i risultati: motori di simulazione, dati rifatti e verificati,
   e l'infrastruttura per registrare le decisioni in tempo reale.

## Un limite dei miei criteri, emerso dopo

La scala da A a D misura il tipo di prova, non quanto pesa. Tre progetti hanno il livello A e una prova che, per durata, pesa meno
di una lunga simulazione di livello C. Avrei dovuto prevedere una seconda misura, la durata. Non cambio la scala a risultati visti:
lo dichiaro, e la colonna "Limite principale" della tabella serve a questo.

## Che cosa ne ricavo per lo studio

- **Le regole non cambiano** e da questa rassegna non nasce nessuna prova nuova.
- **Il monitoraggio dello studio ha la stessa forma delle prove di livello A**: regole fissate, registro datato, e, una volta caricato
  su GitHub, una data certa. Gli manca ciò che manca a loro, il tempo, e i conti dicono che ne servirà molto.
- **La fuga di informazione riguarda anche lo studio, in una forma più mite.** Le regole sono meccaniche e non interrogano alcun modello;
  ma sono state scelte da un modello linguistico che ha letto la letteratura sugli stessi dati. È il motivo per cui contano i dati tenuti
  da parte e il monitoraggio, più dei risultati sul passato.
- **Una prova possibile, non decisa**: usare i dati di Open Source Asset Pricing per misurare come sono andati i segnali pubblicati
  dopo la data di pubblicazione. Richiederebbe un protocollo scritto prima e il permesso di scaricare i dati.
  (Nota aggiunta a fine giornata: questa prova è stata poi fatta, come lavoro a sé, [pubblicato a parte](https://github.com/LuigiPereti/published-signals-after-publication).)

## Che cosa non ho fatto

- Non ho eseguito il codice di nessun progetto e non ne ho rifatto i conti.
- Non ho letto gli articoli per intero: ho ricontrollato sul testo i numeri riportati qui, non tutto il resto.
- Non sono riuscito a leggere le classifiche aggiornate delle prove in tempo reale: due siti non rispondevano e il terzo non ha caricato
  i dati. Può darsi che le prove siano proseguite e che io non l'abbia visto.
- Non ho cercato in altre lingue, né fuori da GitHub e arXiv.
