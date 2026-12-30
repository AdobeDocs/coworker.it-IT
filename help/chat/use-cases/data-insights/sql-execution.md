---
title: Eseguire query SQL di Distiller in Collaborator
description: Scopri come eseguire query Distiller SQL di sola lettura in Collaborator, comprendere i limiti di esecuzione e risolvere problemi, risultati ed errori delle query.
keywords: Collaboratore, Esegui query, SQL, Query Service, query di sola lettura
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 1%
---
# Eseguire query SQL di Distiller in Collaborator

>[!AVAILABILITY]
>
>Esegui query SQL Distiller è disponibile in capacità limitata fino al 1° febbraio 2027. Se hai bisogno di accedervi prima di allora, contatta il team del tuo account.

Per rispondere a una domanda sui dati di Adobe Experience Platform, chiedi ad Adobe CX Enterprise Coworker. È possibile esaminare l&#39;istruzione SQL e utilizzare Esegui query SQL di Distiller per ottenere la risposta nella stessa conversazione. Esegui query SQL Distiller esegue query di sola lettura in Query Service.

Ad esempio, chiedere &quot;Quanti record ci sono nel set di dati `web_events`?&quot; Rivedi il codice SQL generato da Collaborator, quindi chiedi a Collaborator di eseguirlo. La query restituisce una riga contenente il numero totale di record nel set di dati.

## Istruzioni supportate {#read-only}

Esegui query SQL Distiller accetta una singola istruzione `SELECT` o `WITH ... SELECT` per richiesta. Rifiuta le istruzioni che scrivono o modificano dati e le richieste che contengono più di un’istruzione.

| Dichiarazione | Supportato |
| --- | --- |
| `SELECT` | Sì |
| `WITH` (espressione di tabella comune) seguito da `SELECT` | Sì |
| `INSERT` | No |
| `CREATE TABLE AS SELECT` (CTA) | No |
| `DROP` | No |
| Altre istruzioni che scrivono o modificano dati | No |
| Più istruzioni in una richiesta | No |

L&#39;esecuzione di query SQL di Distiller non supporta operazioni di scrittura o esportazioni di grandi dimensioni. Per salvare i risultati della query come set di dati di Experience Platform, vedere [Generare set di dati di output dai risultati della query](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets).

## Limiti {#limits}

I limiti seguenti si applicano all&#39;esecuzione di query SQL di Distiller.

### Runtime {#runtime}

Il collaboratore attende fino a 10 minuti per ottenere un risultato della query. Se la query raggiunge tale timeout, Collaboratore chiude la connessione senza restituire alcun risultato. Il timeout da solo non conferma se Query Service ha annullato la query.

Per ridurre la fase di esecuzione, aggiungi dei filtri, restringi l’intervallo di date o seleziona solo le colonne necessarie.

Eseguire Distiller SQL Query viene eseguito su un cluster interattivo caldo di Query Service a un costo trascurabile. La creazione di un pubblico e l’esecuzione di ogni aggiornamento pianificato del pubblico utilizzano le ore di calcolo di Data Distiller.

### Dimensione risultato {#result-size}

Quando si perfeziona una query, l&#39;abilità [Preparazione dati SQL](../data-management/sql-data-prep.md) può visualizzare in anteprima fino a cinque righe. Quando si esegue la query con Esegui query SQL di Distiller, al risultato si applicano i seguenti limiti.

| Impostazione | Valore |
| --- | --- |
| Limite righe predefinito | 1.000 righe |
| Limite massimo righe | 10.000 righe |

Se la query produce un numero di righe di risultati superiore a quello consentito dal limite, Collaboratore restituisce solo le righe fino a tale limite. Un risultato con un numero di righe pari al limite può ancora essere completato.

Se hai bisogno del numero totale di record corrispondenti, chiedi a Collaboratore di eseguire una query `COUNT(*)` con gli stessi filtri. Per visualizzare i totali per categoria, aggregare i dati con `GROUP BY`. Per esaminare singoli record, restringere la query con un filtro. Per salvare i risultati della query come set di dati, vedere [Generare set di dati di output dai risultati della query](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets).

### Concorrenza {#concurrency}

Esegui query SQL di Distiller e l’interfaccia utente di Query Service condividono il pool di sessioni interattive per la sandbox. Le query da entrambe le interfacce possono utilizzare tutte le sessioni disponibili.

Se il pool è pieno, il collega attende e tenta una volta automaticamente.

## Accesso ai dati e autorizzazioni {#data-access}

Puoi eseguire query solo sui dati per i quali disponi già delle autorizzazioni di accesso in Adobe Experience Platform.

## Risoluzione dei problemi di esecuzione SQL {#troubleshoot}

Utilizzare questa tabella se la query ha esito negativo o restituisce un numero di righe inferiore al previsto.

| Problema | Causa | Cosa fare |
| --- | --- | --- |
| Il collaboratore rifiuta l&#39;istruzione SQL | La richiesta contiene più istruzioni o un’istruzione non supportata. | Riscrivere la query come singola istruzione `SELECT` o `WITH ... SELECT`. Vedi [Istruzioni supportate](#read-only). |
| Il collega va in timeout dopo 10 minuti senza restituire un risultato | Il collega ha raggiunto il limite di attesa e ha chiuso la connessione. | Aggiungi filtri, restringi l’intervallo di date o seleziona un numero inferiore di colonne prima di eseguire la query rivista. |
| Ricevi meno righe del previsto | È possibile che la query abbia prodotto più righe di quelle consentite dal [limite di risultati](#result-size). | Chiedere al collaboratore di contare i record corrispondenti con `COUNT(*)` e gli stessi filtri. Per esaminare singoli record, restringere la query. |
| La query non riesce perché il pool di sessioni è pieno | Tutte le sessioni interattive sono in uso. | Esegui di nuovo la query in un secondo momento. |

## Informazioni correlate {#related-information}

Per i relativi flussi di lavoro di Collaboratore, consulta le seguenti guide:

- [Preparare e gestire i dati con SQL](../data-management/sql-data-prep.md)
- [Creare un pubblico con SQL in Collaborator](../audiences/create-audience.md)
