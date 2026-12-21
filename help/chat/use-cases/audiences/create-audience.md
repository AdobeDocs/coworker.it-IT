---
title: Creare un pubblico con SQL in Collaborator
description: Scopri come definire e ridimensionare un pubblico SQL in Collaborator, confermare la creazione di una build di Data Distiller e pianificare gli aggiornamenti del pubblico.
keywords: Collaboratore, Crea pubblico, SQL, Data Distiller, aggiornamento pubblico
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 69cece8cc09f3233b13d8ece6227f7777f98f473
workflow-type: tm+mt
source-wordcount: '1699'
ht-degree: 1%
---
# Creare un pubblico con SQL in Collaborator

>[!AVAILABILITY]
>
>Crea pubblico è disponibile in capacità limitata fino al 1° febbraio 2027. Se hai bisogno di accedervi prima di allora, contatta il team del tuo account.

Trasforma i dati dei clienti nel tuo data lake in un pubblico Adobe Experience Platform per una campagna. In Adobe CX Enterprise Coworker, descrivere chi deve qualificare o fornire il proprio codice SQL. Puoi controllare i criteri di iscrizione e le dimensioni stimate del pubblico senza consumare ore di calcolo di Data Distiller prima di [creare il pubblico](#create-an-audience).

Per mantenere aggiornati i membri quando i clienti si qualificano o abbandonano, [pianifica aggiornamenti ricorrenti](#keep-updated).

## Prerequisiti {#prerequisites}

Prima di creare un pubblico, conferma quanto segue:

- La tua organizzazione deve disporre sia di un diritto Data Distiller che di un accesso alla creazione di tipi di pubblico SQL in Collaborator.
- I campi utilizzati per definire l’iscrizione al pubblico devono essere presenti in uno o più set di dati del data lake su cui è possibile eseguire query con Query Service. Un campo disponibile solo in Real-Time Customer Profile non può essere utilizzato nella query.
- L&#39;output `SELECT` deve includere l&#39;identità come colonna di stringa a livello di radice. Un campo di origine nidificato può fungere da identità se la query lo proietta in un alias di stringa a livello di radice. Collaboratore inserisce automaticamente gli ID numerici nella stringa.

## Quando utilizzare Crea pubblico {#when-to-use}

Utilizza Crea pubblico per le seguenti attività.

### Creare una logica complessa

Utilizza SQL per definire l’appartenenza tra set di dati e calcoli. Ad esempio:

- Trova i clienti il cui valore medio degli ordini negli ultimi sei mesi è nel primo 10% della loro area geografica (funzioni finestra e percentili).
- Trova i clienti che hanno acquistato nella categoria A ma non mai nella categoria B, in due set di dati di transazione separati (join di più set di dati con un anti-join).
- Trova famiglie in cui due o più membri hanno effettuato ciascuno un acquisto (aggregazione in una chiave che non è il profilo).

### Creare tipi di pubblico da dati non elaborati nel data lake

I dati delle transazioni importati dai sistemi ERP (Enterprise Resource Planning) o POS (Point-of-Sale) possono aiutare a identificare gli acquirenti inattivi. Per identificare i visitatori del negozio, unisciti ai dati della visita del negozio con i record dei clienti del tuo sistema di gestione delle relazioni con i clienti (CRM). Puoi anche creare tipi di pubblico in base alle date imminenti, ad esempio i proprietari di veicoli con un appuntamento di servizio o i proprietari di animali domestici con animali da compagnia che devono essere trattati entro un determinato intervallo di date.

### Mantieni corrente un pubblico ricorrente

Scegli la frequenza con cui aggiornare l’iscrizione al pubblico. Ad esempio, aggiorna ogni giorno per identificare i clienti che hanno compiuto i compleanni nei successivi sette giorni o gli acquirenti che hanno abbandonato un carrello del valore di più di 100 dollari nelle ultime 48 ore. Aggiorna mensilmente per identificare i membri fedeltà che hanno abbandonato un livello in quel mese.

## Quando non utilizzare Crea pubblico {#not-a-fit}

Utilizzare la tabella per vedere quali attività richiedono un flusso di lavoro diverso e quali possono essere gestite modificando la query o aggiornando la pianificazione.

| Necessità | Perché non si adatta | Alternativa |
| --- | --- | --- |
| Pubblico in tempo reale o in streaming | Le build sono batch e richiedono minuti, non secondi. | Utilizza lo streaming o la segmentazione Edge nel Generatore di segmenti. |
| Modificare la definizione di un pubblico esistente dalla chat | Il collaboratore non può modificare una definizione esistente. | Ricrea il pubblico con un nuovo nome. |
| Eliminare un pubblico dalla chat | L’eliminazione dei tipi di pubblico non è disponibile in Collaboratore. | Elimina il pubblico nell&#39;interfaccia utente di **[!UICONTROL Tipi di pubblico]**. |
| Aggiungi membri in modo incrementale | Ogni aggiornamento sostituisce l’iscrizione completa al pubblico con il risultato della query. | Scrivi la query per restituire tutti gli utenti che dovrebbero appartenere al pubblico dopo l’aggiornamento. |
| Identità che rimane nidificata nell&#39;output `SELECT` | La piattaforma richiede una colonna di stringa a livello di radice nell’output. | Proietta il campo di origine nidificato in un alias stringa a livello di radice. Collaboratore inserisce automaticamente gli ID numerici nella stringa. |
| Aggiorna più di una volta all&#39;ora | Gli aggiornamenti suborari non sono supportati. | Scegli una cadenza supportata, ad esempio giornaliera, settimanale o mensile. |
| Tipi di pubblico basati su regole per gli attributi del profilo | Queste vengono create con un’abilità separata. | Utilizza l’abilità di creazione di un pubblico basata su regole, che funziona tramite Segment Builder. |

## Creazione di un pubblico {#create-an-audience}

Puoi rivedere i criteri di pubblico prima di confermare le ore di calcolo di Data Distiller. Collaboratore avvia la creazione del pubblico solo dopo la conferma.

1. In Coworker, descrivi il pubblico da creare. Ad esempio:

   > Crea un pubblico di clienti che hanno acquistato un prodotto nella categoria Cibi per cani negli ultimi 90 giorni, ma che non hanno effettuato acquisti negli ultimi 30 giorni. Utilizza l’e-mail come identità.

   Collaboratore identifica i set di dati rilevanti e ti chiede di confermare quale intendi se un nome di set di dati è ambiguo. Prima di utilizzarle nella query, controlla quali colonne contengono dati.

   Se disponi già di un&#39;istruzione `SELECT` che definisce l&#39;appartenenza al pubblico, incollala nella conversazione.

1. Rivedi il filtro appartenenze e il conteggio stimato.

   Verifica che il filtro corrisponda alla richiesta. Se una colonna utilizzata dal filtro è scarsamente popolata, Collaboratore segnala quante righe contengono un valore. Questo può aiutare a spiegare un conteggio inferiore a quello previsto. Se il filtro non corrisponde alla richiesta, chiedi a Collaboratore di rivederlo prima di continuare.

   Collaboratore convalida la sintassi SQL con Query Service e utilizza `DISTINCT` o `GROUP BY` per restituire una riga per identità. Applica il filtro finale e utilizza `COUNT(DISTINCT identity)` per stimare il numero di identità distinte idonee. Questa stima non utilizza le ore di calcolo di Data Distiller.

1. Fornisci i dettagli del pubblico.

   Il collaboratore richiede tutti i dettagli richiesti nella tabella seguente che non hai già fornito. Puoi anche specificare uno schema esistente.

   | Dettaglio | Descrizione |
   | --- | --- |
   | Nome del pubblico | Inizia con una lettera o un trattino basso. Utilizzare solo lettere, cifre e caratteri di sottolineatura dopo il primo carattere. I nomi del pubblico sono univoci e non distinguono tra maiuscole e minuscole nella sandbox. |
   | Colonna di identità primaria | Colonna stringa a livello di radice nell&#39;output `SELECT` che identifica una persona, ad esempio e-mail, ID CRM, ECID, telefono o ID cliente. Per un campo di origine nidificato, utilizza il relativo alias di output. |
   | Spazio dei nomi identità | Conferma lo spazio dei nomi che corrisponde alla colonna di identità, ad esempio E-mail, ECID, CRMID, Telefono o uno spazio dei nomi personalizzato definito dalla tua organizzazione. |
   | Schema (facoltativo) | Titolo di uno schema XDM esistente a cui associare il pubblico. Se non viene specificato alcun valore, la piattaforma genera automaticamente uno schema ad hoc. |

1. Conferma di voler creare il pubblico in Collaboratore.

   Controlla il nome del pubblico, le impostazioni di identità, il filtro di appartenenza e il conteggio stimato. Se in Collaboratore viene segnalato che l&#39;istruzione SQL restringe i criteri, esaminare la differenza e chiedere eventuali modifiche prima di confermare.

   La creazione del pubblico consuma le ore di calcolo di Data Distiller e inizia solo dopo la conferma. Gli aggiornamenti ricorrenti richiedono un&#39;approvazione separata.

   Collaboratore restituisce un ID query ed esegue la richiesta in background in un cluster Data Distiller dedicato. La richiesta richiede in genere da 5 a 15 minuti, ma può richiedere fino a circa 30 minuti. Puoi controllare l’avanzamento della conversazione, tornare in un secondo momento per un aggiornamento o inviare in parallelo altre richieste di pubblico.

1. Rivedi il risultato in Collaboratore.

   Se il pubblico viene creato correttamente, viene segnalato il nome del pubblico e l’ID del set di dati creato. Per trovare il pubblico in Adobe Experience Platform, apri **[!UICONTROL Tipi di pubblico]**, filtra in base all&#39;origine **[!UICONTROL Data Distiller]** e cerca il nome del pubblico riportato da Coworker.

   Se la richiesta non riesce, Collaboratore visualizza il messaggio di errore originale, spiega cosa modificare e offre di riprovare. Correggi il problema prima di riprovare. Per informazioni sugli errori comuni, vedere [Risoluzione dei problemi](#troubleshoot).

## Mantenere aggiornato un pubblico {#keep-updated}

Se per la tua organizzazione sono abilitati aggiornamenti pianificati, puoi chiedere a Collaboratore di aggiornare il pubblico dopo la build iniziale. Ad esempio, &quot;Aggiorna il pubblico ogni giorno alle 06:00 UTC&quot;. L&#39;istruzione di aggiornamento viene salvata come modello di Query Service.

Rivedi la frequenza di aggiornamento (ad esempio, giornaliera, settimanale o mensile) e l’ora pianificata in UTC. Ogni esecuzione consuma le ore di calcolo di Data Distiller e sostituisce l’iscrizione completa al pubblico con il risultato della query corrente. Vengono aggiunti nuovi membri qualificati e vengono rimossi i membri non più idonei.

Il collaboratore richiede un’approvazione separata prima di eseguire l’aggiornamento della pianificazione. Se si sceglie una pianificazione senza data di fine, confermare che si desidera eseguirla fino a quando non viene interrotta.

È possibile chiedere al Collaboratore di elencare le pianificazioni, mettere in pausa una pianificazione, modificarne la frequenza, eliminarla o abbonarsi agli avvisi di errore. L’eliminazione di una pianificazione interrompe gli aggiornamenti futuri. Il pubblico stesso rimane disponibile.

## Risoluzione dei problemi {#troubleshoot}

Utilizzare questa tabella per identificare e risolvere i problemi più comuni relativi ai tipi di pubblico SQL in Collaborator.

| Problema | Causa | Cosa fare |
| --- | --- | --- |
| Il conteggio stimato è inferiore al previsto | Alcuni record potrebbero non contenere alcun valore in una colonna utilizzata dal filtro. | Verifica la presenza di un avviso relativo ai valori mancanti. Se il filtro esclude i record che si prevede di includere, chiedere al collaboratore di rivederlo. |
| La build non riesce e appare la scritta &quot;column not found&quot; (Colonna non trovata) | La query fa riferimento a una colonna non inclusa nel set di dati. | Aggiorna la richiesta o SQL per utilizzare una colonna confermata da Collaboratore nei dati. |
| La build non riesce con un nome di pubblico duplicato | Un altro pubblico nella sandbox utilizza già il nome. Nei nomi non viene fatta distinzione tra maiuscole e minuscole. | Utilizza un nome di pubblico diverso. |
| La compilazione non riesce a causa della colonna Identity | La colonna Identity non è una colonna stringa a livello di radice nell&#39;output `SELECT`. | Proietta l’identità in un alias di stringa a livello di radice nell’output, anche se il campo sorgente è nidificato. Collaboratore inserisce automaticamente gli ID numerici nella stringa. |
| È necessario modificare la definizione di un pubblico | Il collaboratore non può modificare una definizione esistente. | Ricrea il pubblico con un nuovo nome. |
| È necessario eliminare un pubblico | Collaboratore non elimina i tipi di pubblico. | Elimina il pubblico nell&#39;interfaccia utente di **[!UICONTROL Tipi di pubblico]**. |
| Impossibile avviare la creazione o l’aggiornamento del pubblico | La tua organizzazione potrebbe non disporre dei diritti necessari per Data Distiller. | Rivedi l’errore in Collaboratore. Se non sei sicuro se la tua organizzazione dispone dei diritti necessari, chiedi all’amministratore Adobe di verificarli. |
| Non è possibile creare tipi di pubblico SQL in Collaborator | La tua organizzazione potrebbe avere un diritto a Data Distiller, ma deve comunque accedere alla creazione di tipi di pubblico SQL in Collaborator. | Durante il rilascio limitato, contatta il team del tuo account Adobe per richiedere l’accesso. |

## Informazioni correlate {#related-information}

Utilizza queste guide per preparare e controllare la query che definisce il pubblico:

- [SQL Data Preparation in Coworker](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep) mostra come scrivere, visualizzare in anteprima e perfezionare il codice SQL.
- [Esegui query in Coworker](../data-insights/sql-execution.md) mostra come eseguire una query di sola lettura e controllare i risultati prima di creare il pubblico.
