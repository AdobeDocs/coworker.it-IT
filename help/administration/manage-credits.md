---
title: Gestire i crediti in Collaboratore
description: Scopri come visualizzare l’utilizzo del credito, impostare limiti di credito mensili per gli utenti e comprendere gli avvisi in Adobe CX Enterprise Coworker. Monitora il consumo e controlla la spesa per la tua organizzazione.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: cd35d1453d12adc8412fe50d20576fe71f6fe014
workflow-type: tm+mt
source-wordcount: '1462'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# Gestire i crediti in Collaboratore {#manage-credits}

Utilizza Gestione crediti in Adobe CX Enterprise Coworker per vedere quanti crediti vengono spesi dalla tua organizzazione e da ogni utente e per impostare limiti di credito mensili per gli utenti. I limiti di credito consentono di mantenere l’utilizzo di Collaboratore all’interno della licenza.

>[!NOTE]
>
>La gestione del credito si sta sviluppando gradualmente. Se non trovi **[!UICONTROL Crediti]** nelle **[!UICONTROL Impostazioni amministratore]**, la tua organizzazione non ne dispone ancora.

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## Prima di iniziare {#before-you-begin}

Per visualizzare l’utilizzo del credito o impostare i limiti di credito, è necessario essere un amministratore del Collaboratore. Non è necessaria una licenza Adobe Experience Platform per utilizzare la gestione del credito.

* La tua organizzazione deve disporre di una licenza Collaboratore che includa crediti.
* Devi essere un **[!UICONTROL Amministratore di sistema]** per la tua organizzazione o un **[!UICONTROL Amministratore di prodotto]** di [!DNL Adobe Experience Platform] in [!DNL Adobe Admin Console]. Per ulteriori dettagli, vedere [Controllo degli accessi per Coworker](./access-control.md#add-coworker-admins).

Gli utenti che non sono amministratori non visualizzano **[!UICONTROL Impostazioni amministratore]**.

## Funzionamento della gestione del credito {#how-credits-work}

Ogni organizzazione dispone di un numero totale di crediti di licenza per il periodo di contratto. I crediti vengono utilizzati dai collaboratori. Gestione crediti offre agli amministratori i seguenti controlli:

* **Visibilità:** Visualizza i crediti concessi in licenza, utilizzati e disponibili per l&#39;organizzazione, l&#39;utilizzo nel tempo e l&#39;utilizzo per ogni utente.
* **Limiti:** Imposta un limite di credito mensile per ogni utente.
* **Avvisi:** gli utenti e gli amministratori ricevono notifiche quando l&#39;utilizzo si avvicina a un limite.
* **Imposizione:** Quando un utente raggiunge un limite, Collaboratore blocca le nuove richieste dell&#39;utente finché il limite non viene ripristinato o non viene aumentato.

I limiti sono disattivati per impostazione predefinita. Fino a quando non imposti un limite, non cambia nulla per gli utenti. I limiti di credito si applicano ai singoli utenti. I limiti per i gruppi di utenti non sono ancora disponibili.

## Gestione crediti aperta {#open-credit-management}

1. Apri l’esperienza Collaboratore. Per istruzioni, consulta [Accedi a Coworker](/help/chat/ui-guide.md#sign-in).
1. Apri il menu del profilo e fai clic su **[!UICONTROL Impostazioni amministratore]**.
1. Fare clic su **[!UICONTROL Crediti]**.

   La pagina **[!UICONTROL Crediti]** si apre con due schede: **[!UICONTROL Panoramica]** e **[!UICONTROL Utilizzo credito]**.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## Visualizza utilizzo credito {#view-credit-usage}

Utilizzare la visualizzazione Uso per monitorare il consumo per l&#39;organizzazione e per ogni utente. I dati di utilizzo si aggiornano entro quattro ore, pertanto è possibile che l’attività recente non venga ancora visualizzata.

1. [Apri Gestione crediti](#open-credit-management).

   ![Pagina Crediti che mostra l&#39;utilizzo del contratto, l&#39;utilizzo per il periodo selezionato e i grafici di utilizzo.](./assets/credits-overview.png)

1. Fare clic su **[!UICONTROL Panoramica]**.
1. Select un tipo di periodo dal primo menu a discesa, ad esempio **[!UICONTROL Mese]**.
1. Select un punto utilizzando le frecce o il secondo menu a discesa.

   Tutte le date sono in UTC. La pagina mostra la data di esecuzione dei dati.

1. Rivedi **[!UICONTROL Utilizzo contratto]**, che mostra l&#39;utilizzo per l&#39;intero periodo del contratto.

   * Una barra di avanzamento mostra i crediti utilizzati sul totale dei crediti contrattuali, ad esempio 3.297 su 40.000 crediti utilizzati (8%) e i crediti rimanenti.
   * Un indicatore di stato indica se sei entro il limite, ad esempio **[!UICONTROL Entro il limite]**.
   * L&#39;origine dati (**[!UICONTROL Utilizzo licenze]**) e la data e l&#39;ora dell&#39;ultimo aggiornamento vengono visualizzate sotto la barra di avanzamento.

1. Rivedi le schede di riepilogo per il periodo selezionato.

   * **[!UICONTROL I crediti del contratto]** mostrano i crediti inclusi nel contratto, con le date di inizio e di fine del periodo del contratto.
   * **[!UICONTROL Usato]** mostra i crediti utilizzati nel periodo selezionato, con un confronto con il periodo precedente.
   * **[!UICONTROL Rimanenti]** mostra i crediti che rimangono nel contratto, con l&#39;utilizzo medio giornaliero per il periodo selezionato.

   I crediti consumati vengono reimpostati nel giorno dell’anniversario della data di inizio della licenza. I crediti inutilizzati non vengono riportati.

1. Esaminare i grafici dell&#39;utilizzo.

   * **[!UICONTROL Utilizzo cumulativo]** mostra il totale parziale dei crediti utilizzati nel periodo selezionato.
   * **[!UICONTROL Utilizzo giornaliero]** mostra i crediti utilizzati ogni giorno nel periodo selezionato. Una linea tratteggiata mostra la media giornaliera.
   * **[!UICONTROL I totali mensili]** mostrano i crediti utilizzati in ogni mese del periodo di contratto. Select un mese per visualizzarlo. Il primo mese può coprire solo una parte del mese se il periodo di contratto inizia in parte attraverso di esso.

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. Fare clic su **[!UICONTROL Utilizzo credito]**.
1. Rivedi la tabella degli utenti.

   La pagina mostra la data di ripristino dell’utilizzo e la data e l’ora dell’ultimo aggiornamento dei limiti. La tabella contiene le colonne riportate di seguito.

   * **[!UICONTROL Utente]** mostra il nome e l&#39;indirizzo di posta elettronica di ciascun utente. Fare clic sull&#39;intestazione della colonna per ordinare la tabella.
   * **[!UICONTROL I crediti di questo mese]** mostrano i crediti utilizzati dall&#39;utente questo mese.
   * **[!UICONTROL Limite mensile]** mostra il limite dell&#39;utente o **[!UICONTROL Nessun limite]** se l&#39;utente è esente.
   * **[!UICONTROL % del limite]** mostra la percentuale del limite utilizzato dall&#39;utente, con una barra di avanzamento.
   * **[!UICONTROL Stato]** indica se l&#39;utente è **[!UICONTROL Attivo]**, **[!UICONTROL Inattivo]** o ha raggiunto il limite (**[!UICONTROL Limite raggiunto]**).

   Un contatore sopra la tabella mostra il numero di utenti elencati, ad esempio 50 su 126. Per trovare un utente, immettere un nome o un indirizzo di posta elettronica in **[!UICONTROL Ricerca]**.

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

Per passare alle impostazioni del limite, fare clic su **[!UICONTROL Gestisci limiti]** nella scheda **[!UICONTROL Panoramica]**.

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>I crediti mostrati in Collaboratore contano solo i crediti Collaboratore. Il totale dei crediti IA nell&#39;utilizzo delle licenze [!DNL Adobe Experience Platform] include anche crediti da altri agenti, ad esempio quelli in [!DNL Adobe Experience Manager]. I due numeri differiscono per questo motivo.

## Imposta limiti di credito mensili {#set-credit-limits}

Imposta un limite di credito mensile per controllare quanti crediti può spendere ogni utente. Puoi impostare i limiti per un utente, una selezione di utenti o tutti gli utenti. Limiti ripristinati all’inizio di ogni mese di calendario (UTC), indipendentemente dal periodo contrattuale. La scheda **[!UICONTROL Utilizzo credito]** mostra la data della reimpostazione successiva.

1. [Apri Gestione crediti](#open-credit-management).
1. Fare clic su **[!UICONTROL Utilizzo credito]**.

   ![Scheda Utilizzo credito che mostra la tabella degli utenti con i relativi limiti mensili e il pulsante Imposta limite per tutti gli utenti.](./assets/credit-usage.png)

   Nella tabella sono elencati gli utenti e gli account tecnici (di servizio) che hanno accesso a Collaboratore. Gli utenti che non possono accedere a Collaboratore non sono idonei e non ricevono crediti.

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select gli utenti per i quali impostare un limite.

   * Per selezionare un utente, fai clic sull’icona di modifica nella riga dell’utente.
   * Per selezionare più utenti, selezionare la casella di controllo accanto a ogni utente e quindi fare clic su **[!UICONTROL Imposta limite]**. Per trovare gli utenti, immetti un nome o un indirizzo e-mail in **[!UICONTROL Ricerca]**.
   * Per selezionare tutti gli utenti, fare clic su **[!UICONTROL Imposta limite per tutti gli utenti]**.

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. Scegliete una delle seguenti opzioni.

   * **[!UICONTROL Limite consigliato]:** Collaboratore calcola un limite mensile per ogni utente. Per ulteriori dettagli, vedere [Calcolo del limite suggerito](#suggested-limit).
   * **[!UICONTROL Limite personalizzato]:** Immetti il numero di crediti che gli utenti selezionati possono spendere ogni mese. Ad esempio, immettere 100 per limitare il numero di utenti selezionati a 100 crediti al mese ciascuno. Inserisci 0 per consentire a un utente di aprire Collaboratore, ma impedirgli di inviare le richieste.
   * **[!UICONTROL Nessun limite]:** Escludi dal limite gli utenti selezionati. Il loro utilizzo è ancora monitorato. Utilizza questa opzione per gli utenti che devono esplorare le funzionalità di Coworker, ad esempio dirigenti o amministratori.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. Rivedi il riepilogo della selezione.
1. Fare clic su **[!UICONTROL Applica]**.

   L’elenco degli utenti ora mostra il limite mensile per ogni utente selezionato. I nuovi utenti ricevono il limite predefinito dal primo utilizzo, se lo imposti.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### Come viene calcolato il limite suggerito {#suggested-limit}

Il limite suggerito divide i crediti disponibili ogni mese per il numero di utenti idonei e arrotonda il risultato ai 100 crediti più vicini. I crediti disponibili ogni mese sono i crediti rimanenti per il periodo di contratto corrente divisi per i mesi rimasti nel contratto. Gli utenti idonei sono quelli che hanno accesso a Collaborator e non sono esenti. Il collaboratore ricalcola il suggerimento al rinnovo del contratto.

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## Comprendere gli avvisi e i limiti {#alerts-and-enforcement}

Coworker avvisa gli utenti e gli amministratori quando l’utilizzo si avvicina a un limite mensile e applica il limite quando un utente lo raggiunge. Gli avvisi iniziano solo dopo aver impostato un limite.

| Utilizzo | Cosa vedono gli utenti | Cosa ricevono gli amministratori |
| --- | --- | --- |
| 80% o 90% del limite | Un avviso sopra la barra dei prompt e una notifica, una volta al mese per ogni soglia. | Quando il primo utente dell’organizzazione raggiunge l’80%, gli amministratori ricevono una notifica immediata. Gli utenti successivi vengono visualizzati in un riepilogo settimanale. |
| 100% del limite | I nuovi prompt sono bloccati. La barra dei prompt è disattivata e viene visualizzato un messaggio che indica chi contattare. | Il riepilogo settimanale include gli utenti che hanno raggiunto il limite. |

Considera quanto segue:

* Un prompt già avviato termina sempre, anche se l’utente supera il limite. Il collaboratore controlla il limite prima dell’inizio di ogni richiesta di conferma.
* Un blocco può avere effetto fino a 20 minuti dopo che un utente ha superato il limite.
* Il riepilogo settimanale viene inviato lunedì alle 09:00 UTC. Mostra il numero di utenti all’80% o più del loro limite e il numero al 100%, senza nomi singoli. Non puoi cambiare il giorno o l&#39;ora.
* Le notifiche vanno ai canali selezionati da ogni persona nelle preferenze per le notifiche. Utenti e amministratori non ricevono un’e-mail dedicata.
* Gli avvisi a livello di organizzazione, ad esempio quando l’intera organizzazione raggiunge l’80% dei crediti concessi in licenza, non sono ancora disponibili.

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

Quando un utente viene bloccato, può aprire una finestra di dialogo in cui sono elencati gli amministratori dell’organizzazione con i relativi nomi e indirizzi e-mail. Per consentire all&#39;utente di continuare, [aumentare o rimuovere il limite mensile](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## Ulteriori informazioni su questo argomento {#more-help}

* [Controllo degli accessi per il collaboratore](./access-control.md)
* [Controlla eventi di Collaboratore](./audit.md)
