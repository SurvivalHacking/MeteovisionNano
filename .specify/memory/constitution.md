# MeteovisionNano Constitution

MeteovisionNano è in questo repository un fork del progetto MeteovisionNano di Davide Gatti
(survivalhacking.it). Il fork evolve esclusivamente il software.

## Core Principles

### I. Interventi solo sul software

- Le modifiche al prodotto MUST riguardare esclusivamente il codice sorgente software.
- Hardware, BOM (`BOM.txt` e distinta nel README), pinout, schemi (`Schema-Schematic.pdf`) e
  modelli 3D (`3D/`) MUST restare invariati.
- Nessuna soluzione MUST richiedere componenti aggiunti o sostituiti, modifiche al cablaggio o
  nuove stampe come prerequisito, esplicito o implicito.
- La documentazione del lavoro svolto (specifiche, piani, esiti dei test, note di release) è
  consentita quando accompagna un intervento software.

Motivazione: chi ha già costruito il dispositivo deve poter aggiornare solo il firmware.

### II. Compatibilità con la configurazione hardware originale

- Ogni versione del firmware MUST funzionare sulla configurazione originale: ESP32-C3 con display
  OLED 72x40 (controller SSD1306), anello NeoPixel da 12 LED, cinque LED meteo e un pulsante.
- Il riferimento per l'assegnazione dei pin è il firmware originale:

  | Funzione | GPIO |
  |----------|------|
  | Pulsante (`INPUT_PULLUP`) | 2 |
  | Anello NeoPixel | 3 |
  | LED sole | 4 |
  | Display SDA / SCL | 5 / 6 |
  | LED nuvole | 7 |
  | LED pioggia | 8 |
  | LED temporale | 9 |
  | LED luna | 10 |

- Nuove dipendenze o aggiornamenti di librerie MUST essere motivati e compatibili con l'ESP32-C3.
- Una modifica che altera il formato o il significato della configurazione salvata sul
  dispositivo MUST dichiarare l'impatto e il comportamento all'aggiornamento.

Motivazione: la tabella deriva dalla lettura del sorgente, non da misure sul dispositivo; in caso
di discrepanza con lo schema si MUST chiedere chiarimento prima di intervenire.

### III. Perimetro di release e backlog

- GitHub Issues del repository del fork è la fonte di verità per backlog e roadmap.
- Ogni intervento sul prodotto MUST essere riconducibile a una issue e a una release.
- Le attività metodologiche autorizzate (per esempio Constitution, configurazione e template di
  Spec Kit) possono essere gestite separatamente, senza issue o release. MUST NOT includere
  modifiche al prodotto. Questa precisazione definisce l'ambito del collegamento alle issue
  richiesto dai principi comuni.
- Ogni release MUST contenere solo quanto previsto nel proprio perimetro approvato.
- Difetti o idee emersi fuori perimetro MUST essere segnalati al responsabile del progetto e non
  implementati. La creazione o modifica della relativa issue richiede autorizzazione.

### IV. Prima le correzioni funzionali, poi il refactoring

- Le correzioni funzionali MUST avere priorità sul refactoring.
- Il refactoring MUST rientrare nel perimetro della release ed essere necessario a un obiettivo
  identificato; SHOULD essere separato dalle correzioni per facilitare verifica e revisione.
- Ogni correzione SHOULD essere la modifica più piccola che risolve il problema, coerente con
  struttura e stile del codice esistente.
- Un refactoring MUST NOT cambiare il comportamento osservabile.

Motivazione: modifiche piccole rendono riconoscibili le regressioni e il confronto con l'upstream.

### V. Evidenze e verifica documentata

- Ogni intervento MUST definire criteri di accettazione osservabili e le regressioni da
  controllare.
- Il resoconto MUST distinguere analisi statica, compilazione e prove sul dispositivo, e
  riportare per ciascuna cosa è stato eseguito e con quale esito.
- Una verifica non eseguita MUST essere dichiarata come tale, con il motivo e il rischio residuo.
- Le deduzioni tecniche motivate sono consentite. MUST essere identificate come tali, indicare le
  basi su cui poggiano ed essere distinguibili da fatti e risultati verificati.
- Una deduzione MUST NOT essere presentata come verifica, misura o risultato di un test. Se
  l'incertezza è determinante, si MUST verificare o chiedere chiarimento prima di procedere.
- Risultati e misure MUST NOT essere inventati.
- Per i principi comuni, il divieto di inferire significa non trattare una deduzione come fatto
  accertato.
- La compilazione riuscita MUST NOT essere presentata come prova di funzionamento.

## Vincoli di progetto

- **Codice di riferimento**: sketch Arduino in `MeteoVisionNano/`.
- **Licenza**: il README dichiara CC BY-NC 4.0. L'attribuzione a Davide Gatti MUST essere
  conservata e l'uso MUST restare non commerciale.
- **Segreti**: API key, SSID e password reali MUST NOT essere inseriti in commit, issue, log
  allegati o documentazione. `secret.h` e `wifi_config.h` sono tracciati da Git e MUST essere
  controllati prima di ogni commit.
- **Upstream**: il repository di Davide Gatti MUST NOT essere modificato. Sono vietati push,
  pull request, issue e commenti verso l'upstream senza consenso esplicito.
- **Applicabilità dei principi comuni**: le attività CAD, meccaniche e di modifica hardware non
  sono applicabili. Le verifiche RF diventano pertinenti solo se una modifica software altera i
  parametri radio; non sono previste altrimenti. Non sono previste funzioni basate su modelli
  generativi.

## Flusso di lavoro e controlli di qualità

1. **Prima di iniziare**: identificare il perimetro e, per gli interventi sul prodotto, issue e
   release.
2. **Specifica e piano**: indicare file coinvolti, criteri di accettazione, rischi di
   compatibilità e verifiche previste.
3. **Implementazione**: limitarsi al perimetro concordato.
4. **Verifica**: eseguire i controlli possibili e registrare ambiente, esiti, limitazioni e
   problemi aperti.
5. **Consegna**: presentare le modifiche per la revisione.

**Autorizzazioni**: commit, push, merge, tag, release, apertura di pull request e qualsiasi
modifica alle issue (creazione, commento, etichette, chiusura) MUST ricevere autorizzazione
esplicita. Un'autorizzazione vale solo per l'azione richiesta.

## Governance

- Questa Constitution prevale su specifiche, piani, task e altre prassi del progetto. I vincoli
  specifici del progetto prevalgono sui principi comuni quando sono più restrittivi.
- **Emendamenti**: ogni modifica MUST essere proposta con motivazione e impatto, e approvata
  esplicitamente dal responsabile del fork.
- **Versionamento del prodotto**: il fork MUST adottare un versionamento semantico
  (MAJOR.MINOR.PATCH) indipendente da quello dell'upstream, a partire dalla release 0.1.0.
- **Versionamento della Constitution** (semantico, distinto da quello del prodotto): MAJOR per
  rimozione o ridefinizione incompatibile di principi; MINOR per nuovi principi, sezioni o
  ampliamenti sostanziali; PATCH per chiarimenti.
- **Conformità**: ogni specifica, piano e revisione MUST verificare il rispetto dei principi.
  Un conflitto MUST essere segnalato prima di procedere; non può essere risolto aggirando la
  Constitution.

## Principi comuni Napo Elettronica (v0.1.0)

Questi principi derivano da ELETTRONICA_GUIDELINES_v1.0.md. Applicarli alla Constitution del singolo progetto; specificare i vincoli reali del repository senza inventare requisiti.

1. **Rigore ed evidenze.** Distinguere fatti verificati, ipotesi e proposte. Usare documentazione ufficiale, datasheet e misure effettive; non inferire pinout, dimensioni, revisioni, compatibilità o risultati. Chiedere chiarimenti se l'incertezza è determinante.
2. **Semplicità e incrementi verificabili.** Privilegiare soluzioni pratiche, modulari, manutenibili e replicabili. Valutare recupero dei materiali, strumenti già disponibili e costi. Evitare complessità, dipendenze e acquisti non necessari.
3. **Rispetto del perimetro.** Le issue e le decisioni approvate del repository delimitano la release. Le idee future non sono requisiti. Non cambiare hardware, firmware, CAD, configurazione o documentazione fuori dal perimetro concordato. Ogni estensione richiede approvazione esplicita.
4. **Sicurezza e compatibilità.** Dove pertinente, verificare identificazione e revisione dei componenti, alimentazioni, correnti, livelli logici, pin riservati, bus, condizioni di avvio, protezioni, dissipazione, consumo, failsafe e comportamento in caso di guasto. Verificare le normative RF applicabili in Svizzera. Per i progetti solo software, usare l'hardware esistente come vincolo e non proporne modifiche come prerequisito implicito.
5. **Firmware e comunicazioni.** Preservare compatibilità approvate; privilegiare codice leggibile e modulare, gestione errori e diagnostica proporzionate, commenti nei passaggi complessi e dipendenze verificate. Per IoT valutare affidabilità, sicurezza, latenza e autonomia; preferire soluzioni locali quando ragionevole. Non delegare funzioni critiche di sicurezza a modelli generativi.
6. **Verifica e collaudo.** Definire criteri osservabili, test e regressioni secondo il rischio. Distinguere analisi statica, compilazione, simulazione e prove sul dispositivo. Non dichiarare misure o test mai eseguiti. Registrare esiti, limitazioni e problemi aperti. Per modifiche meccaniche, verificare quote reali, tolleranze e materiali.
7. **Governance e continuità.** Il singolo repository GitHub è la fonte di verità tecnica. Collegare il lavoro alle issue e alla release; non introdurre nuove funzionalità senza approvazione. Non inserire segreti o dettagli di macchine personali. GitHub, commit, push, merge, tag e release richiedono autorizzazione esplicita; non aprire modifiche verso repository upstream senza consenso. Mantenere allineati codice, documentazione, test e artefatti pertinenti.

La Constitution di progetto può aggiungere vincoli specifici più restrittivi. I controlli hardware, RF, CAD o AI non applicabili al progetto sono dichiarati tali, non diventano attività aggiuntive.

**Version**: 1.0.0 | **Ratified**: 2027-01-01 | **Last Amended**: 2027-01-01
