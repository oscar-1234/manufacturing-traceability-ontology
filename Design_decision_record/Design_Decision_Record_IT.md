# Design Decision Record: ontologia per la tracciabilità della produzione

Questo documento raccoglie le scelte di progettazione che hanno dato forma all'ontologia (versione 1.0), ai dati di esempio e alle regole di validazione. Per ogni scelta indica il contesto, le alternative considerate, la decisione e le sue conseguenze.

---

## Indice

| ID | Decisione | Stato |
|---|---|---|
| DDR-01 | Ambito della versione 1: tracciabilità e genealogia dei lotti | Deciso |
| DDR-02 | Ontologia costruita da zero, senza riuso iniziale di standard | Deciso |
| DDR-03 | Schema e dati in file separati | Deciso |
| DDR-04 | Lingua, identificatori e IRI | Deciso |
| DDR-05 | OWL per modellare, SHACL per validare | Deciso |
| DDR-06 | Struttura dello stabilimento come individui con relazioni padre-figlio | Deciso |
| DDR-07 | Materiale (anagrafica) distinto dal lotto | Deciso |
| DDR-08 | Un ordine di produzione genera un solo lotto | Deciso |
| DDR-09 | L'entrata merci come evento e il fornitore effettivo | Deciso |
| DDR-10 | I ruoli dei fornitori come classi definite | Deciso |
| DDR-11 | L'unità di misura appartiene al materiale | Deciso |
| DDR-12 | I versamenti come eventi, non come proprietà dell'ordine | Deciso |
| DDR-13 | Conferme a livello di ordine, non di operazione | Deciso |
| DDR-14 | Scarto, criticità e operatori sulla conferma | Deciso |
| DDR-15 | Consumi registrati per lotto, senza quantità | Deciso |
| DDR-16 | Distinta base e ciclo di lavoro: modello leggero master ed esecutivo | Deciso |
| DDR-17 | Il reparto dell'ordine si ricava dal ciclo | Deciso |
| DDR-18 | I valori degli elenchi come individui | Deciso |
| DDR-19 | Dominio e range generali, regole di tipo sulle sottoclassi | Deciso |

---

## Ambito e metodo

### DDR-01: Ambito della versione 1: tracciabilità e genealogia dei lotti

**Stato:** Deciso

**Contesto.** L'obiettivo iniziale era un digital twin di un reparto produttivo. Le domande di competenza (competency question) raccolte descrivevano però soprattutto tracciabilità: chi ha prodotto cosa, con quali materiali, su quali macchine.

**Alternative.** (a) Includere anche stato in tempo reale e sensori dei macchinari. (b) Limitarsi alla tracciabilità e alla genealogia dei lotti.

**Decisione.** La versione 1 copre la tracciabilità. Sono fuori ambito: stato in tempo reale e sensori, macchinario realmente utilizzato e tempi per operazione, quantità di distinta e consumi per lotto, acquisto e fornitore dei macchinari, tipo di macchinario, tipo di stabilimento, posizione fisica, ordine di esecuzione delle operazioni.

**Conseguenze.** Il modello è più piccolo e ogni domanda ha una risposta verificabile. Per arrivare a un vero digital twin servirà un'estensione (stato macchina, eventi dai sensori).

### DDR-02: Ontologia costruita da zero, senza riuso iniziale di standard

**Stato:** Deciso

**Contesto.** Esistono standard per il dominio manifatturiero. Per fare propri i concetti, si è scelto di implementare un modello da zero.

**Alternative.** (a) Partire da uno standard e estenderlo. (b) Costruire da zero e confrontare dopo.

**Decisione.** Costruzione da zero (scelta didattica), con confronto successivo. Il modello non riusa né mappa standard (ad esempio SAREF4INMA per il manifatturiero, la gerarchia di impianto di ISA-95, PROV-O per la derivazione).

**Conseguenze.** Il modello è coerente e compreso fino in fondo, ma oggi non è interoperabile con altri.

### DDR-03: Schema e dati in file separati

**Stato:** Deciso

**Contesto.** Servono individui di riferimento (stati, unità, motivi) e individui di uno stabilimento di esempio (reparti, macchine, ordini).

**Alternative.** (a) Tutto in un unico file. (b) Ontologia con i soli dati di riferimento, e un file dati separato che la importa.

**Decisione.** Opzione (b). I valori di riferimento stanno nell'ontologia, perché sono pochi, stabili e con significato condiviso. Reparti, centri di lavoro, macchine, ordini e operatori stanno nel file dati.

**Conseguenze.** L'ontologia resta generica e riusabile per qualunque stabilimento. Per aprire i dati in Protégé serve risolvere l'import (a questo scopo c'è il file `catalog-v001.xml`).

### DDR-04: Lingua, identificatori e IRI

**Stato:** Deciso

**Contesto.** Il progetto è un caso di studio pensato per essere condiviso pubblicamente, da un pubblico italiano e internazionale. Ogni entità ha un IRI, che ne costituisce l'identità e compare in ontologia, dati, regole di validazione e query.

**Alternative.** *Lingua:* (a) identificatori in italiano; (b) identificatori in inglese, con etichette e definizioni nelle due lingue. *IRI:* (c) un IRI stabile e raggiungibile; (d) il dominio segnaposto `example.org`, riservato alla documentazione.

**Decisione.** Identificatori in inglese e solo ASCII (niente accenti), `rdfs:label` e `rdfs:comment` in italiano e in inglese. IRI con dominio segnaposto `https://example.org/production-traceability/`, mantenuto di proposito perché il progetto è un caso di studio.

**Conseguenze.** Si evitano problemi di codifica negli strumenti. Gli IRI funzionano come identificatori ma non sono raggiungibili da un browser, e il README lo dichiara. Chi volesse riusare il modello deve sostituire il prefisso. Se il progetto diventasse un'ontologia da riusare, si sceglierebbe un IRI stabile.

### DDR-05: OWL per modellare, SHACL per validare

**Stato:** Deciso

**Contesto.** OWL assume che un dato mancante possa esistere altrove (mondo aperto) e deduce, non controlla.

**Alternative.** (a) Usare solo OWL, con vincoli di cardinalità. (b) OWL per il significato, SHACL per le regole di qualità.

**Decisione.** Opzione (b). Le regole di business (quantità non negative, scarto con motivo, ecc.) sono shape SHACL, una per regola, con messaggio in italiano e inglese.

**Conseguenze.** I dati sporchi vengono segnalati con un report leggibile. Le regole ora scritte coprono le conferme di produzione (`Batch_shapes.ttl`). **Da approfondire:** la regola R7 (una conferma con quantità buona consuma almeno un lotto) è un'ipotesi da confermare con il processo reale.

---

## Struttura dello stabilimento

### DDR-06: Struttura dello stabilimento come individui con relazioni padre-figlio

**Stato:** Deciso

**Contesto.** Stabilimento, reparto, centro di lavoro e macchinario formano una gerarchia in cui ogni elemento appartiene a un solo padre.

**Alternative.** (a) Sottoclassi per ogni reparto e centro di lavoro. (b) Classi generiche (`Plant`, `Department`, `WorkCenter`, `Machine`) con istanze nei dati, e relazioni `hasDepartment`, `hasWorkCenter`, `hasMachine` dichiarate inverse funzionali.

**Decisione.** Opzione (b). Un reparto reale è un'istanza, non un tipo. Le relazioni non sono transitive: la risalita da un macchinario allo stabilimento si fa concatenando le proprietà in SPARQL.

**Conseguenze.** Il modello vale per qualsiasi stabilimento. "Ogni macchina deve stare in un centro di lavoro" è una regola per SHACL, non per OWL. Tipo di macchinario e tipo di stabilimento, che avrebbero richiesto una classificazione, sono stati lasciati fuori (DDR-01).

---

## Materiali, lotti e fornitori

### DDR-07: Materiale (anagrafica) distinto dal lotto

**Stato:** Deciso

**Contesto.** "Lamiera 2 mm" è un articolo di anagrafica; il lotto è una quantità fisica con un identificativo.

**Alternative.** (a) Un solo concetto. (b) `Material` e `Batch` separati, collegati da `isBatchOf` (funzionale).

**Decisione.** Opzione (b). I materiali sono specializzati in materia prima, semilavorato e prodotto finito; i lotti in lotto fornitore e lotto di produzione. I tipi sono disgiunti. Il lotto fornitore riguarda solo materie prime, il lotto di produzione solo semilavorati e prodotti finiti: sono restrizioni sulle sottoclassi.

**Conseguenze.** Un errore di tipo diventa un'incoerenza verificabile dal reasoner. Si assume che ogni materiale abbia un solo tipo.

### DDR-08: Un ordine di produzione genera un solo lotto

**Stato:** Deciso

**Contesto.** Il legame tra ordine e lotto determina tutta la genealogia.

**Alternative.** (a) Un ordine può generare più lotti. (b) Relazione 1:1.

**Decisione.** Opzione (b), con `producesBatch` funzionale e inverse funzionale.

**Conseguenze.** Il modello è semplice e le query lineari. Non si rappresentano lotti divisi o lotti che nascono da più ordini.

### DDR-09: L'entrata merci come evento e il fornitore effettivo

**Stato:** Deciso

**Contesto.** Chi *può* fornire un materiale (anagrafica) è diverso da chi *ha fornito* un lotto (fatto avvenuto).

**Alternative.** (a) Collegare il lotto al fornitore di anagrafica. (b) Un evento `GoodsReceipt` con materiale, lotto, fornitore, data e quantità.

**Decisione.** Opzione (b), più la relazione `supplies` per il fornitore potenziale.

**Conseguenze.** Il percorso lotto → entrata merci → fornitore risponde a "chi ha fornito questo lotto". 

### DDR-10: I ruoli dei fornitori come classi definite

**Stato:** Deciso

**Contesto.** Un fornitore può fornire sia macchine sia materie prime.

**Alternative.** (a) Due sottoclassi disgiunte di `Supplier`. (b) Una sola classe `Supplier` e due classi *definite* per equivalenza (fornisce almeno una macchina, fornisce almeno una materia prima).

**Decisione.** Opzione (b), senza disjoint tra le due classi di ruolo.

**Conseguenze.** Il reasoner classifica da solo ogni fornitore in uno o in entrambi i ruoli. Il range di `hasSupplier` è `Supplier` e non una classe dedotta.

### DDR-11: L'unità di misura appartiene al materiale

**Stato:** Deciso

**Contesto.** Pezzi, chilogrammi, metri: l'unità dipende dall'articolo.

**Alternative.** (a) Unità su ogni quantità. (b) Unità base sul materiale, e quantità espresse in quella.

**Decisione.** Opzione (b), con `hasBaseUnit` funzionale e individui di `UnitOfMeasure` come elenco aperto.

**Conseguenze.** Nessuna ripetizione. Non sono previste conversioni né quantità in unità diverse dalla base.

---

## Produzione

### DDR-12: I versamenti come eventi, non come proprietà dell'ordine

**Stato:** Deciso

**Contesto.** Un ordine riceve più versamenti parziali, ciascuno con data, operatore e quantità. In RDF le asserzioni sono un insieme: due versamenti da 10 pezzi, attaccati allo stesso ordine come valori, si fonderebbero in uno solo.

**Alternative.** (a) Proprietà con valori numerici sull'ordine. (b) Una classe `ProductionConfirmation`, con proprietà proprie, collegata all'ordine.

**Decisione.** Opzione (b), con relazione `hasConfirmation` inverse funzionale.

**Conseguenze.** Ogni versamento mantiene data, operatore e motivi. Il totale prodotto non è memorizzato: si calcola con una somma.

### DDR-13: Conferme a livello di ordine, non di operazione

**Stato:** Deciso

**Contesto.** Alcuni sistemi registrano la produzione per ordine, altri per singola operazione.

**Alternative.** (a) Conferme per operazione, con macchina e tempi. (b) Conferme per ordine.

**Decisione.** Opzione (b).

**Conseguenze.** "Macchine coinvolte" significa: le macchine dei centri di lavoro delle operazioni *previste* dal ciclo dell'ordine, non necessariamente quelle usate. Non si gestiscono i tempi per operazione.

### DDR-14: Scarto, criticità e operatori sulla conferma

**Stato:** Deciso

**Contesto.** Scarto e criticità sono fatti legati a un versamento.

**Alternative.** (a) Classi separate per scarto e criticità. (b) Proprietà sulla conferma: quantità e motivo di scarto, gravità e motivo di criticità.

**Decisione.** Opzione (b), con una sola criticità e un solo motivo di scarto per conferma (proprietà funzionali). Gli operatori invece non sono funzionali: più persone possono registrare la stessa conferma. "Chi ha segnalato" coincide con l'operatore della conferma.

**Conseguenze.** Il modello resta piccolo. Due difetti diversi nello stesso lotto richiedono due conferme.

### DDR-15: Consumi registrati per lotto, senza quantità

**Stato:** Deciso

**Contesto.** I sistemi registrano materiale, quantità e lotto consumati. La domanda di tracciabilità ("quali componenti sono stati impiegati") chiede cosa è stato consumato, non quanto.

**Alternative.** (a) Una riga di consumo con lotto e quantità. (b) Una relazione `consumesBatch` dalla conferma ai lotti consumati.

**Decisione.** Opzione (b).

**Conseguenze.** Si ottengono genealogia e richiamo in avanti e all'indietro, anche attraverso i semilavorati, con un'unica proprietà. Le quantità consumate per lotto non sono disponibili; si potranno aggiungere con una classe di riga.

### DDR-16: Distinta base e ciclo di lavoro: modello leggero master ed esecutivo

**Stato:** Deciso

**Contesto.** Distinta e ciclo esistono a livello di materiale (master) e di ordine (versione esecutiva, derivata).

**Alternative.** (a) Classi distinte per master ed esecutivo. (b) Stessa classe, master sul materiale (`hasMasterBillOfMaterial`, `hasMasterRouting`), esecutivo sull'ordine (`hasBillOfMaterial`, `hasRouting`), legati da `isDerivedFrom`.

**Decisione.** Opzione (b). `isDerivedFrom` non ha dominio né range, perché serve a entrambi i tipi.

**Conseguenze.** Poche proprietà in più e nessuna classe nuova. Le quantità di distinta non sono modellate. La distinta su più livelli si percorre con `(hasMasterBillOfMaterial/hasComponent)+`.

### DDR-17: Il reparto dell'ordine si ricava dal ciclo

**Stato:** Deciso

**Contesto.** Per "chi ha lavorato in un reparto in una giornata" serve collegare l'ordine a un reparto. Si assume che un ordine appartenga a un solo reparto.

**Alternative.** (a) Proprietà diretta ordine → reparto. (b) Percorso ordine → ciclo → operazione → centro di lavoro → reparto.

**Decisione.** Opzione (b), per non duplicare l'informazione.

**Conseguenze.** Un ordine senza ciclo non ha un reparto.

---

## Modellazione OWL

### DDR-18: I valori degli elenchi come individui

**Stato:** Deciso

**Contesto.** Stati, gravità, livelli di automazione, categorie, unità e motivi erano modellati come sottoclassi.

**Alternative.** (a) Sottoclassi, che richiedono un individuo per ogni uso. (b) Individui di una classe: esiste un solo "Aperto", condiviso da tutti gli ordini aperti.

**Decisione.** Opzione (b). Elenchi chiusi (stato, gravità, livello di automazione): individui dichiarati diversi tra loro. Elenchi aperti (categoria, unità, motivo di scarto, motivo di criticità): senza chiusura. Le categorie sono generiche (metallo, plastica, elettronica).

**Conseguenze.** Un valore può cambiare senza cambiare il tipo. Una lista piatta di categorie non rappresenta una gerarchia; se servisse, si passerebbe a SKOS.

### DDR-19: Dominio e range generali, regole di tipo sulle sottoclassi

**Stato:** Deciso

**Contesto.** In OWL dominio e range sono regole di inferenza, non vincoli: più classi dichiarate come dominio si combinano in AND.

**Alternative.** (a) Dominio e range stretti, specifici per tipo. (b) Dominio e range generali (`isBatchOf`: `Batch` → `Material`) e regole di tipo come restrizioni sulle sottoclassi.

**Decisione.** Opzione (b), con classi di primo livello disgiunte, proprietà funzionali dichiarate esplicitamente (anche le data property) e date come `xsd:dateTime`, con orario 00:00:00 dove non è noto.

**Conseguenze.** Gli errori di tipo diventano incoerenze visibili al reasoner. Alcune proprietà (come `isDerivedFrom`) restano senza dominio e range e vanno controllate con SHACL.
