**Italiano** · [English](methodology.md)

# La metodologia in dettaglio

Questo documento approfondisce il metodo **modernLegacy** descritto nel
[README](../README.md). Descrive il *come concettuale*; le implementazioni
(codice della piattaforma, convention operative, prompt degli agenti) sono
proprietarie e non pubblicate.

## 1. Le fasi

**Fase di studio (assessment di fattibilità).**
Prima di qualsiasi impegno su tempi e volumi, si studia il portafoglio
applicativo con tre domande: quali tecnologie e quanti programmi per tipo;
quali librerie interne standardizzano accesso ai dati e gestione delle
transazioni, e con quale pervasività; quali rischi architetturali restano
aperti. L'esito non è un "sì/no" ma una mappa: cosa è trasformabile a
pattern, cosa richiede redesign, cosa conviene non migrare.

**Costruzione delle convention.**
Per ogni layer standardizzato individuato si costruisce una convention
parametrica che descrive il mapping legacy→target: come i pattern del
codice sorgente si traducono in pattern dello stack moderno. La convention è
l'unico artefatto specifico del cliente: la pipeline che la consuma resta
identica.

**Migrazione massiva.**
I programmi fluiscono nella pipeline a stream paralleli (tipicamente batch e
online separati). Ogni programma produce un pacchetto completo: codice
migrato, test, documentazione tecnica, esito dei gate.

**Collaudo.**
Il pacchetto entra nel processo di accettazione del cliente. Il confronto
output-su-output con il legacy è l'evidenza principale portata al collaudo.

## 2. Perché le convention cambiano l'economia

In un approccio caso-per-caso, ogni programma è un piccolo progetto: il costo
è lineare nel numero di programmi e la qualità dipende da chi ci lavora. Con
le convention il costo si sposta a monte, una volta sola per layer: la
singola migrazione diventa applicazione ripetuta di pattern verificati. Le
conseguenze pratiche:

- la **varianza** di qualità tra programmi crolla, perché la traduzione non è
  reinventata ogni volta;
- la pipeline **scala orizzontalmente**: più istanze AI in parallelo sugli
  stessi pattern;
- il know-how si **accumula** in un artefatto riusabile invece che nelle
  teste delle persone;
- dal secondo portafoglio in poi gran parte del lavoro a monte è già fatto.

## 3. Il ruolo delle librerie interne

L'ostacolo classico della migrazione CICS è che ogni programma online integra
logica di business, gestione dello schermo e orchestrazione della
transazione in modo idiosincratico. Quando però il cliente ha una libreria
interna che standardizza questi aspetti, l'idiosincrasia è apparente: sotto
c'è un numero finito di pattern. La fase di studio serve esattamente a
verificare quanto questa standardizzazione copre — accesso ai dati,
flusso schermate, entrambi — perché da questo dipendono approccio, rischio e
tempi. È il singolo fattore con più impatto sulla fattibilità.

## 4. I gate come moltiplicatore

La generazione AI di codice è veloce; il collo di bottiglia è la verifica.
Per questo il metodo investe più sui gate che sulla generazione:

1. **AutoCompile** — elimina subito gli errori sintattici e di dipendenze;
2. **StaticAnalysis** — impone standard uniformi prima di qualunque occhio umano;
3. **AutoTest** — esegue i test generati con soglie minime di copertura;
4. **OutputComparator** — riesegue scenari con gli stessi input del legacy e
   confronta gli output byte-su-byte o campo-su-campo;
5. **BmsValidator** — per l'online, verifica la coerenza delle mappe video
   migrate con le originali;
6. **TrxCoverage** — verifica che il catalogo transazioni sia interamente
   coperto dalla migrazione.

La review umana interviene **per eccezione**: programmi ad alta complessità o
gate in fail. Questo riduce di un ordine di grandezza il tempo di review per
programma ed è ciò che rende sostenibile il throughput giornaliero.

## 5. Gli errori del legacy sono un deliverable

Un effetto collaterale prezioso del reverse engineering sistematico è che i
bug latenti del sorgente emergono: accessi fuori dai limiti di un array,
scambi di campi, righe critiche commentate anni prima. Il metodo li tratta
come deliverable:

- ogni anomalia entra in un **inventario formale** (BUG-01…BUG-N);
- per ciascuna si decide esplicitamente se **preservare** il comportamento
  (quando il sistema a valle vi si è adattato) o **correggere**;
- la decisione è propagata in modo coerente su codice, test e documentazione,
  così il collaudo non scopre divergenze "misteriose".

## 6. Cosa il metodo non promette

- Non promette il **go-live**: il perimetro standard è il collaudo, perché il
  rilascio in produzione appartiene ai processi del cliente.
- Non promette di migrare **tutto**: la fase di studio può concludere che
  parti del portafoglio convengano dismesse o reingegnerizzate a parte.
- Non sostituisce gli **sviluppatori**: ridistribuisce il loro tempo dalle
  traduzioni ripetitive alle decisioni che contano.

---

*© 2026 — Tutti i diritti riservati.*
