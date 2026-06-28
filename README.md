**Italiano** · [English](README.en.md)

# modernLegacy — Modernizzazione mainframe assistita da AI

**modernLegacy** è un metodo industriale per migrare applicazioni legacy z/OS
(PL/I batch, COBOL CICS online, utility ASSEMBLER) verso stack moderni basati
su Java, combinando **agenti AI**, **convention parametriche** e un livello di
**QA automatizzato** che rende il processo ripetibile, misurabile e scalabile
su portafogli di centinaia di programmi.

> **Nota** — Questo repository descrive il *metodo*. Il codice della
> piattaforma, le convention operative e i sorgenti dei clienti sono
> **proprietari** e non sono inclusi. Nessun dato o codice di clienti è
> presente in questo repository.

---

## Il problema

I sistemi core bancari e assicurativi poggiano ancora in larga parte su
applicazioni mainframe scritte decenni fa. Le riscritture manuali sono lente,
costose e rischiose; gli approcci di transpilazione automatica producono
"Java che parla COBOL", difficile da mantenere. Nel mezzo manca un metodo che
unisca la produttività dell'AI alla disciplina ingegneristica richiesta da un
ambiente bancario.

## I principi del metodo

**1. Pipeline ad agenti, non "un prompt".**
La migrazione è un processo a stadi, ognuno presidiato da un agente
specializzato: estrazione dei sorgenti, reverse engineering, trasformazione,
generazione dei test, documentazione. Ogni stadio produce artefatti
verificabili e versionati in Git.

**2. Pattern-based, guidato da convention.**
Tutta la conoscenza specifica del contesto (standard di codifica del cliente,
librerie interne, mapping tecnologici) vive in **file di convention
parametrici**, non nel codice della pipeline. La pipeline è invariante: per un
nuovo cliente o un nuovo layer si scrive una nuova convention, non nuovo
codice. È questo a rendere il metodo riusabile e i costi marginali
decrescenti.

**3. Le librerie interne standardizzate sono la leva di fattibilità.**
Quasi ogni grande installazione mainframe ha librerie interne che
standardizzano l'accesso ai dati e la gestione delle transazioni. La loro
identificazione precoce, in fase di studio, trasforma la migrazione da
redesign architetturale ad alto rischio a **trasformazione guidata da
pattern** — ed è il primo fattore da verificare in un assessment di
fattibilità.

**4. La qualità è un gate automatico, non una review.**
Ogni programma migrato attraversa una catena di gate automatizzati; la review
umana è riservata ai casi complessi o ai fail. È il QA automatico, non la
generazione di codice, il vero moltiplicatore di throughput.

**5. Stream paralleli, AI + sviluppatori.**
Batch e online viaggiano su stream paralleli, ciascuno con istanze AI dedicate
e un presidio di sviluppatori. L'AI fa il volume; le persone fanno le
decisioni.

## La pipeline

```mermaid
flowchart LR
    A[Sorgenti<br/>mainframe] --> B[Agente<br/>fetch]
    B --> C[Agente<br/>analysis<br/><i>reverse engineering</i>]
    C --> D[Agente<br/>migration]
    D --> E[Agente<br/>test-gen]
    E --> F[Agente<br/>documentation]
    G[(Convention<br/>parametriche)] -.-> C & D & E & F
    D --> H{6 gate QA}
    E --> H
    H -->|pass| I[(Git:<br/>codice + test + doc)]
    H -->|fail| J[Review umana] --> D
```

## I sei gate QA

| Gate | Verifica |
|------|----------|
| **AutoCompile** | Il codice migrato compila nello stack target |
| **StaticAnalysis** | Qualità e conformità agli standard (analisi statica) |
| **AutoTest** | I test generati passano, con soglie di copertura |
| **OutputComparator** | A parità di input, l'output coincide con il legacy |
| **BmsValidator** | Le mappe video migrate sono coerenti con le originali |
| **TrxCoverage** | Tutte le transazioni del catalogo sono coperte |

L'**OutputComparator** è il cuore della garanzia di equivalenza funzionale:
il migrato non viene "giudicato", viene **confrontato** con il comportamento
del sistema originale.

## Disciplina sugli errori del legacy

Il reverse engineering fa spesso emergere bug latenti nei sorgenti originali
(overflow su array, ordinamenti errati, righe critiche commentate). Il metodo
prevede un **inventario bug formale** (BUG-01…BUG-N): ogni anomalia è
tracciata, la decisione preservare/correggere è esplicita e la correzione è
propagata coerentemente in codice migrato, scenari di test e documentazione.

## Perimetro

Il confine contrattuale di default è il **collaudo** (acceptance testing),
non il go-live: nel contesto bancario il rilascio in produzione segue
processi e responsabilità del cliente, e un perimetro onesto è parte del
metodo.

## Stack tipico

- **Sorgente**: IBM z/OS — PL/I, COBOL/CICS, ASSEMBLER (HLASM), DB2, VSAM, JCL
- **Target**: Java 17, Spring Batch (batch), Spring MVC (online), DB2 via JDBC, DB2 SQL PL
- **QA**: build automation, analisi statica, test unitari con misura di copertura

---

*Per approfondire: [docs/metodologia.md](docs/metodologia.md)*

*© 2026 — Tutti i diritti riservati. Questo materiale descrive una
metodologia proprietaria; la sua pubblicazione non concede alcuna licenza
d'uso o riproduzione.*
