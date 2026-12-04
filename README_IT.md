## 1. Dominio

L'ontologia rappresenta il dominio della **produzione manifatturiera discreta**, con particolare attenzione alla tracciabilità dei materiali e alla genealogia dei lotti all'interno di uno stabilimento produttivo.

Il modello collega la struttura fisica e organizzativa dello stabilimento, i dati anagrafici di produzione e gli eventi esecutivi. In particolare, rappresenta stabilimenti, reparti, centri di lavoro e macchinari; materiali e relativi lotti; distinte base e cicli di lavoro; ordini e conferme di produzione; operatori, fornitori, entrate merci, consumi, scarti e criticità.

Il livello di dettaglio è quello necessario a ricostruire il percorso produttivo di un lotto, dalla ricezione delle materie prime alla produzione di semilavorati e prodotti finiti.

## 2. Scopo e casi d'uso

L'ontologia ha lo scopo di fornire un modello semantico condiviso e interrogabile per applicazioni che supportano la **tracciabilità della produzione e la genealogia dei lotti**.

In particolare, il modello deve consentire di:

- individuare l'origine di un lotto di materia prima, collegandolo al fornitore e all'entrata merci;
- identificare i lotti consumati per produrre uno specifico lotto di semilavorato o prodotto finito;
- risalire dagli output produttivi agli ordini e alle conferme che li hanno generati;
- conoscere operatori, date, quantità buone, quantità di scarto, motivi di scarto e criticità registrati durante la produzione;
- collegare un ordine alla distinta base e al ciclo di lavoro utilizzati in esecuzione;
- individuare i centri di lavoro, i macchinari e le attrezzature potenzialmente coinvolti nella produzione;
- recuperare la documentazione tecnica associata ai cicli di lavoro.

Il modello è concepito come base per applicazioni di interrogazione, analisi, tracciabilità e integrazione dei dati produttivi. Non rappresenta l'implementazione di uno specifico sistema gestionale o di esecuzione della produzione.

## 3. Perimetro dell'ontologia

L'ontologia comprende cinque aree principali.

### 3.1 Struttura dello stabilimento

Rappresentazione della struttura gerarchica composta da:

- stabilimento;
- reparto;
- centro di lavoro;
- macchinario;
- attrezzatura richiesta dal centro di lavoro;
- livello di automazione del macchinario.

### 3.2 Materiali, lotti e approvvigionamento

Rappresentazione di:

- materie prime, semilavorati e prodotti finiti;
- unità di misura base e categoria merceologica del materiale;
- lotti di fornitura e lotti di produzione interna;
- fornitori di materie prime e macchinari;
- entrate merci, con fornitore, materiale, lotto, quantità e data di ricevimento.

### 3.3 Dati anagrafici di produzione

Rappresentazione di:

- distinta base master associata al materiale;
- componenti della distinta base;
- ciclo di lavoro master associato al materiale;
- operazioni del ciclo;
- centro di lavoro in cui è prevista l'esecuzione di ogni operazione;
- documentazione tecnica associata al ciclo.

### 3.4 Esecuzione della produzione

Rappresentazione di:

- ordine di produzione;
- materiale e lotto prodotti dall'ordine;
- stato, data di inizio e data di fine dell'ordine;
- distinta base e ciclo di lavoro esecutivi associati all'ordine;
- derivazione della distinta e del ciclo esecutivi dalle rispettive versioni master;
- conferme di produzione registrate sull'ordine;
- operatore e data della conferma;
- quantità buona e quantità di scarto;
- motivo dello scarto;
- lotti consumati durante la produzione;
- criticità registrate, con motivo e livello di gravità.

### 3.5 Tracciabilità e genealogia

L'ontologia permette di ricostruire i collegamenti tra:

- lotto ricevuto, entrata merci e fornitore;
- lotto consumato e conferma di produzione;
- conferma e ordine di produzione;
- ordine e lotto prodotto;
- lotto e relativo materiale;
- prodotto finito, semilavorati e materie prime utilizzati lungo più livelli produttivi.

La genealogia è quindi ricostruita attraverso la sequenza:

**lotto prodotto → ordine di produzione → conferme → lotti consumati**

Applicando ricorsivamente questo percorso, è possibile risalire dai lotti di prodotto finito ai lotti di semilavorato e, infine, ai lotti di materia prima ricevuti dai fornitori.

## 4. Utenti e soggetti coinvolti

L'ontologia è destinata principalmente a:

- sviluppatori di applicazioni di tracciabilità e analisi della produzione;
- data engineer e knowledge engineer che devono integrare dati provenienti da sistemi produttivi;
- analisti di processo e specialisti di produzione che devono interrogare la genealogia dei lotti;
- responsabili della qualità interessati a ricostruire consumi, scarti e criticità;
- manutentori dell'ontologia incaricati di estendere il modello o adattarlo a nuovi casi d'uso.

La terminologia e le descrizioni sono disponibili in italiano e inglese per rendere il modello comprensibile e riutilizzabile in contesti multilingua.

## 5. Assunzioni e semplificazioni di modellazione

Per mantenere il modello sufficientemente leggero rispetto ai casi d'uso considerati, sono state adottate le seguenti semplificazioni:

- le conferme di produzione sono registrate a livello di ordine e non a livello di singola operazione;
- ogni ordine di produzione genera un solo lotto di produzione;
- ogni lotto appartiene a un solo materiale;
- ogni centro di lavoro appartiene a un solo reparto e ogni reparto appartiene a un solo stabilimento;
- distinta base e ciclo di lavoro sono rappresentati mediante le stesse classi sia nella versione master sia nella versione esecutiva;
- la versione master è associata al materiale, mentre la versione esecutiva è associata all'ordine di produzione;
- la relazione `isDerivedFrom` collega la versione esecutiva alla corrispondente versione master;
- i consumi sono registrati come collegamenti tra una conferma di produzione e i lotti consumati;
- le quantità consumate per lotto non sono rappresentate;
- i componenti della distinta base sono rappresentati senza quantità, posizione, validità temporale o unità di misura specifica;
- le quantità ricevute, prodotte e scartate sono espresse nell'unità di misura base del materiale;
- i macchinari associati ai centri di lavoro rappresentano i macchinari potenzialmente disponibili per le operazioni, non necessariamente quelli effettivamente utilizzati;
- per ogni conferma può essere indicato al massimo un motivo di scarto e una criticità; situazioni differenti richiedono conferme separate.

Queste assunzioni costituiscono decisioni deliberate di modellazione e non affermazioni generali sul funzionamento di tutti i sistemi produttivi.

## 6. Elementi fuori ambito

La versione attuale dell'ontologia non rappresenta:

- la pianificazione della produzione e la schedulazione degli ordini;
- i fabbisogni MRP e le proposte di approvvigionamento;
- le quantità dei componenti nelle distinte base;
- le quantità consumate per ciascun lotto;
- le scorte e i movimenti di magazzino diversi dall'entrata merci;
- le ubicazioni fisiche di magazzino;
- la tracciabilità delle singole unità mediante numeri di serie;
- le conferme e i consumi a livello di singola operazione;
- i tempi di setup, lavorazione, attesa o movimentazione;
- la sequenza esplicita delle operazioni del ciclo;
- le versioni, alternative e validità temporali di distinte base e cicli;
- l'assegnazione puntuale di uno specifico macchinario a una conferma;
- la manutenzione, disponibilità e stato operativo dei macchinari;
- i controlli qualità, le caratteristiche misurate e i risultati delle ispezioni;
- i costi di produzione;
- il personale, i turni, le competenze e le autorizzazioni degli operatori;
- gli ordini di acquisto, i contratti e le condizioni commerciali dei fornitori;
- la logistica distributiva successiva alla produzione del prodotto finito.

Questi elementi potranno essere introdotti in versioni successive qualora siano necessari per rispondere a nuove competency questions.

## 7. Competency questions

Le competency questions utilizzate per definire e verificare il perimetro dell’ontologia sono raccolte nel file `Competency_questions_IT.csv`.

Per ciascuna competency question, il file riporta:

- un identificativo univoco;
- l’area tematica di appartenenza;
- la domanda espressa in linguaggio naturale;
- il percorso concettuale attraverso il modello;
- una query SPARQL di esempio per verificare la capacità dell’ontologia di rispondere alla domanda utilizzando i dati di prova.

Nella formulazione delle competency questions sono utilizzati i seguenti segnaposto:

- **L** = lotto;
- **O** = ordine di produzione;
- **M** = materiale;
- **C** = ciclo di lavoro;
- **D** = reparto;
- **X** = macchinario;
- **G** = giorno.

Sono inoltre utilizzate le seguenti abbreviazioni:

- **PF** = prodotto finito;
- **SL** = semilavorato;
- **MP** = materia prima.

## 9. Politica relativa allo spazio dei nomi e alla lingua

Le entità dell’ontologia utilizzano **identificatori in inglese composti esclusivamente da caratteri ASCII**, per garantire coerenza tra l’ontologia, i dati di esempio, le regole di validazione e le query SPARQL, nonché per evitare problemi di codifica tra strumenti differenti.

I nomi e le definizioni destinati alla lettura sono forniti sia in italiano sia in inglese tramite annotazioni multilingua `rdfs:label` e `rdfs:comment`.

L’ontologia utilizza il seguente spazio dei nomi:

`https://example.org/production-traceability/`

Il dominio `example.org` viene utilizzato intenzionalmente come segnaposto, poiché questo progetto è un caso di studio. Gli IRI risultanti fungono da identificatori coerenti all’interno dell’ontologia e dei file correlati, ma non sono destinati a rimandare a risorse Web raggiungibili.

Chiunque intenda riutilizzare o pubblicare l’ontologia in un altro contesto dovrebbe sostituire questo spazio dei nomi con un IRI stabile, controllato e preferibilmente risolvibile. Se il progetto evolverà in un’ontologia destinata a un riuso più ampio, verrà scelto uno spazio dei nomi permanente.

## 9. File disponibili nel repository

Il repository contiene i file dell’ontologia, i dati di esempio e la documentazione utilizzata per definirne e verificarne l’ambito.

| File | Descrizione |
|---|---|
| `README_IT.md` | Documentazione in italiano dell’ontologia, comprendente dominio, scopo, perimetro, assunzioni di modellazione e descrizione dei concetti principali. |
| `Batches.ttl` | Ontologia OWL per la rappresentazione della tracciabilità dei lotti e della produzione. |
| `Batches_data.ttl` | Dati fittizi di esempio utilizzati per popolare e verificare l’ontologia. |
| `Batches_shapes.ttl` | Shapes SHACL per la validazione dei dati rispetto ai vincoli e alle regole di integrità definiti per l’ontologia. |
| `Competency_questions_IT.csv` | Competency questions in italiano, con percorso nel modello e relative query SPARQL. |
| `Competency_questions_EN.csv` | Competency questions in inglese, con percorso nel modello e relative query SPARQL. |
| `Design_Decision_Record_IT.md` | Design Decision Record in italiano che documenta il contesto, le alternative considerate, le decisioni di modellazione adottate e le relative conseguenze. |
| `Design_Decision_Record_EN.md` | Design Decision Record in inglese che documenta il contesto, le alternative considerate, le decisioni di modellazione adottate e le relative conseguenze. |