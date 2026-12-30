---
title: Preparare e gestire i dati con SQL
description: Scopri come generare, visualizzare in anteprima, ottimizzare, risolvere i problemi e pianificare le query SQL in Collaboratore utilizzando Data Distiller.
keywords: Collaboratore, SQL, Data Distiller, Query Service, preparazione dati SQL, pianificazione query
solution: Experience Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '1379'
ht-degree: 1%
---
# Preparare e gestire i dati con SQL

Prepara e gestisci i dati Adobe Experience Platform con SQL utilizzando i prompt in linguaggio naturale in Adobe CX Enterprise Coworker. Utilizza l&#39;abilità Preparazione dati SQL per generare, visualizzare in anteprima, ottimizzare, risolvere i problemi e pianificare [query di Data Distiller](https://experienceleague.adobe.com/en/docs/experience-platform/query/data-distiller/overview) in una conversazione.

>[!AVAILABILITY]
>
>La preparazione dati SQL in Collaboratore è disponibile in Disponibilità limitata.

## Prerequisiti {#prerequisites}

Prima di utilizzare la preparazione dati SQL in Collaborator, verificare di disporre dei seguenti elementi:

- Adesione a Data Distiller.
- Accesso a Collaboratore.
- Accedere ai set di dati, alle query o ai modelli che si desidera utilizzare.

## Introduzione {#get-started}

Per iniziare, aprire Collaboratore e immettere una richiesta in linguaggio naturale che descriva l&#39;attività o il risultato SQL che si desidera ottenere. Puoi anche avviare una conversazione con il tuo collega direttamente dall&#39;[interfaccia utente di Query Service](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/overview).

Puoi identificare i set di dati che desideri utilizzare nella richiesta. Se sono necessarie ulteriori informazioni per completare l&#39;attività, Collaboratore può porre domande di follow-up prima di continuare.

Dopo la generazione o l&#39;aggiornamento dell&#39;istruzione SQL, è possibile continuare la conversazione per visualizzare in anteprima i risultati, perfezionare la query, salvarla o pianificarla per l&#39;esecuzione ricorrente.

Per istruzioni sull&#39;utilizzo dell&#39;interfaccia di Coworker, consulta la [Guida dell&#39;interfaccia utente di Coworker](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide).

## Funzionalità supportate {#supported-capabilities}

È possibile utilizzare la preparazione dati SQL per le seguenti attività:

| Funzionalità | Descrizione |
| --- | --- |
| **Authoring SQL** | Genera SQL da una descrizione in linguaggio naturale dell&#39;operazione dati che si desidera eseguire. |
| **Ottimizzazione SQL** | Analizza una query esistente di Data Distiller e ottimizzala per le prestazioni, mantenendo al contempo i risultati previsti. |
| **Diagnosi e correzione degli errori SQL** | Diagnosticare gli errori in una query SQL esistente, spiegare la causa principale e generare le istruzioni SQL corrette. |
| **Pianificazione query e avvisi** | Salva e pianifica le query per l’esecuzione ricorrente e configura gli avvisi di query supportati. |

## Preparare e gestire le query SQL {#work-with-sql-data-preparation}

Combina le funzionalità di preparazione dati SQL nella stessa conversazione di Collaboratore per perfezionare una query e pianificarla per l’esecuzione ricorrente.

Sarà possibile, ad esempio:

1. Descrivere il risultato desiderato e generare SQL.
2. Visualizzare l&#39;anteprima dei risultati della query.
3. Affinare la query o porre domande sull&#39;istruzione SQL generata.
4. Salva la query.
5. Pianifica la query per l’esecuzione ricorrente e configura gli avvisi.

Il collaboratore può porre domande di follow-up quando sono necessarie informazioni aggiuntive, ad esempio per identificare il set di dati appropriato o confermare il fuso orario per una pianificazione.

L’anteprima di una query restituisce fino a cinque righe. Per eseguire e utilizzare le query direttamente in Experience Platform, consulta la [Guida dell&#39;interfaccia utente di Query Editor](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/user-guide).

Per eseguire una query di sola lettura e recuperare i risultati oltre il limite di anteprima in Coworker, vedere [Eseguire query SQL di Distiller](../data-insights/sql-execution.md).

![La risposta del collaboratore mostra un&#39;anteprima a cinque righe dei risultati della query SQL e le opzioni per salvare la query come modello o pianificarla per l&#39;esecuzione ricorrente.](../../assets/sql-data-prep/query-preview.png)

### Genera SQL dal linguaggio naturale {#generate-sql}

Descrivere il risultato o la trasformazione dei dati che si desidera ottenere e chiedere a Collaboratore di generare il codice SQL corrispondente.

Per generare codice SQL dai dati corretti, è possibile identificare e convalidare i set di dati interessati. Se la richiesta non fornisce informazioni sufficienti per identificare il set di dati appropriato, Collaboratore può porre domande di follow-up prima di continuare.

Ad esempio:

> Salve! Utilizzando test_luma_web_events_1000, riepiloga il coinvolgimento del cliente per tipo di evento. Mostra il tipo di evento, gli eventi totali e i clienti univoci. Restituisci una riga per tipo di evento e ordina i risultati in base ai clienti univoci dal valore più alto a quello più basso.

Collaboratore restituisce l’SQL generato e può eseguire la query per visualizzare in anteprima i risultati.

![Risposta del collaboratore che mostra SQL generato per il riepilogo del coinvolgimento del cliente per tipo di evento, seguita da un&#39;anteprima della tabella degli eventi totali e dei clienti univoci e da un&#39;analisi dei risultati.](../../assets/sql-data-prep/authoring-result.png)

#### Rispondere al questionario di generazione SQL {#sql-questionnaire}

Quando si avvia la generazione di SQL da Query Service, Collaboratore può presentare un pannello **[!UICONTROL Domande]** per raccogliere i requisiti della query prima di generare SQL.

Le schede di input sono opzionali. Select **[!UICONTROL Avanti]** per spostarsi tra le schede oppure selezionare **[!UICONTROL Ignora questionario]** per continuare la conversazione senza completare il questionario.

| Scheda | Cosa fornire |
| --- | --- |
| **[!UICONTROL Obiettivo]** | Scegli il tipo di query da generare: **[!UICONTROL Aggrega / report]** per riepilogare i dati; **[!UICONTROL Crea un pubblico]** per preparare SQL per un pubblico di Data Distiller; **[!UICONTROL Trasforma / prepara dati]** per pulire, unire o rimodellare i dati; oppure **[!UICONTROL Esplora / ad hoc]** per analizzare o campionare i dati. |
| **[!UICONTROL Dati Source]** | Immetti uno o più nomi di set di dati o tabelle. |
| **[!UICONTROL Dettagli]** | Descrivi la logica richiesta, i filtri, l’intervallo di tempo o l’output in linguaggio semplice. |

Nella scheda **[!UICONTROL Rivedi]**, controlla le risposte prima di inviarle. Collaboratore riepiloga i requisiti e continua a lavorare sulla query. È possibile perfezionare l&#39;istruzione SQL fornendo ulteriori istruzioni nella conversazione.

### Ottimizza SQL esistente {#optimize-sql}

Per migliorare le prestazioni di una query esistente di Data Distiller senza modificarne i risultati previsti, chiedere a Collaboratore di ottimizzare l&#39;istruzione SQL. I miglioramenti delle prestazioni possono inoltre ridurre il consumo di elaborazione di Data Distiller.

Quando si avvia l’ottimizzazione da Query Service, Collaboratore risolve e convalida la query, controlla i criteri di sorveglianza applicabili e valuta l’SQL per potenziali miglioramenti delle prestazioni.

È possibile chiedere al Collaboratore di spiegare le modifiche, confrontare il linguaggio SQL originale e quello ottimizzato e fornire informazioni di convalida o di piano di query.

Ad esempio:

> Ottimizza la seguente query per le prestazioni di Data Distiller mantenendo esattamente gli stessi risultati. Spiega cosa hai modificato e perché la query ottimizzata è logicamente equivalente.
>
> ```sql
> SELECT
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status,
>         COUNT(o.order_id) AS total_orders,
>         SUM(CAST(o.order_total AS DOUBLE)) AS total_revenue
> FROM test_luma_profiles_1000 p
> INNER JOIN test_luma_orders_1000 o
>         ON p.customer_id = o.customer_id
> GROUP BY
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status
> ORDER BY total_revenue DESC;
> ```
>
> Inviami la risposta completa, in particolare l’istruzione SQL originale, l’istruzione SQL ottimizzata, la spiegazione dell’equivalenza ed eventuali risultati EXPLAIN/validation.

Se la query fornita è già ottimizzata, Collaboratore può determinare che non è necessaria alcuna modifica e spiegarne la valutazione.

![Risposta del collaboratore che analizza una query SQL esistente per l&#39;ottimizzazione e spiega che non sono necessarie modifiche, con risultati del piano di query e una valutazione dell&#39;equivalenza.](../../assets/sql-data-prep/optimize-query.png)

SQL generato tramite la funzionalità di authoring SQL è già ottimizzato. Non è necessario inviare separatamente le istruzioni SQL appena generate per l&#39;ottimizzazione.

Per la sintassi SQL e i comandi supportati, vedere il riferimento SQL [Query Service](https://experienceleague.adobe.com/en/docs/experience-platform/query/sql/overview).

### Diagnosticare e correggere gli errori SQL {#diagnose-sql-errors}

Se una query esistente non riesce, chiedere a Collaboratore di identificare la causa e correggere l&#39;istruzione SQL.

Collaboratore analizza la query, identifica la causa dell’errore, spiega il problema e fornisce istruzioni SQL corrette.

Ad esempio:

> Salve! La query seguente non riesce. Diagnosticare l’errore, spiegare la causa principale e fornire una query corretta:
>
> ```sql
> SELECT
>         o.order_id,
>         o.product_id,
>         p.product_name,
>         o.order_total
> FROM test_luma_orders_1000 o
> JOIN test_luma_product_catalog_1000 p
>         ON o.productid = p.productid;
> ```
>
> La query corretta deve utilizzare i campi ID prodotto appropriati di entrambi i set di dati.

Dopo aver corretto la query, chiedere di eseguirla e visualizzare l&#39;anteprima dei risultati.

![La risposta del collaboratore diagnostica un errore di query SQL causato da nomi di campo ID prodotto errati e fornisce istruzioni SQL corrette che utilizzano i campi product_id.](../../assets/sql-data-prep/diagnose-error.png)

### Pianificare le query e configurare gli avvisi {#schedule-queries}

Dopo aver generato, corretto o visualizzato in anteprima una query, continuare la conversazione per salvare e pianificare la query per l&#39;esecuzione ricorrente.

Ad esempio:

> Pianifica l’esecuzione di questa query ogni giorno alle 06:00. Configura un avviso se la query non riesce.

Se le informazioni richieste sono mancanti o ambigue, Collaboratore pone domande di follow-up prima di creare la pianificazione. Ad esempio, può chiedere di confermare il fuso orario associato a un orario di esecuzione richiesto.

Dopo aver confermato i dettagli di pianificazione richiesti, Collaboratore restituisce un riepilogo del modello di query salvato, della pianificazione, del fuso orario, dello stato e dell&#39;avviso di errore.

![Risposta del collaboratore che conferma una query SQL pianificata, inclusi il modello salvato, la pianificazione, il fuso orario, la data di fine, lo stato della pianificazione e l&#39;avviso di errore.](../../assets/sql-data-prep/schedule-query.png)

Per informazioni dettagliate sulle pianificazioni delle query, le impostazioni di ricorrenza, i set di dati di output e gli avvisi, vedere [Pianificazioni query](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/query-schedules).

## Passaggi successivi {#next-steps}

Per utilizzare le query SQL in altri flussi di lavoro di Collaborator, consulta le seguenti guide:

- [Eseguire la query SQL di Distiller in Coworker](../data-insights/sql-execution.md) per eseguire query SQL di sola lettura e verificare i risultati.
- [Crea un pubblico con SQL in Coworker](../audiences/create-audience.md) per definire, creare e aggiornare i tipi di pubblico utilizzando i set di dati del data lake.

Per ulteriori informazioni sulle funzionalità sottostanti di Data Distiller e Query Service, consulta le seguenti guide:

- [Panoramica di Data Distiller](https://experienceleague.adobe.com/en/docs/experience-platform/query/data-distiller/overview)
- [Guida dell’interfaccia utente di Query Editor](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/user-guide)
- [Pianificazioni query](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/query-schedules)
- [Riferimento SQL di Query Service](https://experienceleague.adobe.com/en/docs/experience-platform/query/sql/overview)
