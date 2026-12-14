---
title: Connettore esterno Genie One per Databricks
description: Scopri come configurare il connettore esterno Genie One di Databricks in CX Enterprise Coworker con l’accesso OAuth per persona e gli ambiti richiesti per l’accesso ai dati.
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="Questo connettore è in versione beta."
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 1%
---

# Connettore esterno Genie One Databricks {#databricks-genie}

Utilizza il connettore esterno [!DNL Databricks Genie One] per porre domande sui dati di [!DNL Databricks] in linguaggio semplice in Adobe CX Enterprise Coworker. [!DNL Genie One] scrive il codice SQL e restituisce le risposte in chat. Il connettore collega Collaboratore al server MCP (Model Context Protocol) [!DNL Genie One] nell&#39;area di lavoro [!DNL Databricks].

>[!AVAILABILITY]
>
>Il connettore esterno [!DNL Databricks Genie One] è in versione beta. La documentazione e le funzionalità sono soggette a modifiche.

## Configurazione del connettore {#connector-configuration}

Il processo di configurazione del connettore è costituito da due parti separate:

* **Configurazione organizzazione:** Un amministratore connette Coworker a un&#39;area di lavoro [!DNL Databricks] e configura la connessione all&#39;app OAuth.
* **Accesso membro:** ogni membro effettua l&#39;accesso con la propria identità [!DNL Databricks]. L&#39;accesso segue le autorizzazioni di tale persona.

Ogni persona effettua l’accesso con il proprio account. Il connettore utilizza l’autorizzazione utente-macchina (U2M) di OAuth. L&#39;accesso dell&#39;entità del servizio dell&#39;organizzazione non è supportato.

Collaboratore non concede ulteriori autorizzazioni [!DNL Databricks]. [!DNL Databricks] applica le autorizzazioni [!DNL Unity Catalog] a ogni richiesta utilizzando l&#39;identità della persona connessa.

## Prerequisiti {#prerequisites}

Questo connettore funziona con [!DNL Databricks Genie One]. Non supporta gli URL MCP dello spazio [!DNL Genie] legacy. Per connettere un altro server MCP [!DNL Databricks], ad esempio un server [!DNL Databricks SQL], aggiungerlo separatamente come integrazione.

Prima di iniziare, assicurati di disporre dei seguenti elementi:

* **Per la configurazione dell&#39;organizzazione:** un account con l&#39;autorizzazione per gestire i connettori dell&#39;organizzazione in Coworker.
* **Per l&#39;area di lavoro [!DNL Databricks]:** Il nome host di un&#39;area di lavoro in cui è disponibile [!DNL Genie One]. È inoltre necessario l’ID dell’area di lavoro per la connessione tramite un URL regionale personalizzato o legacy.
* **Per l&#39;accesso per persona:** Una connessione all&#39;app OAuth [!DNL Databricks] e il relativo ID client. È inoltre necessario un amministratore [!DNL Databricks] che possa registrare l&#39;URL di reindirizzamento di Collaborator.
* **Per gli ambiti OAuth:** L&#39;ambito `ai-gateway` per l&#39;accesso [!DNL Genie One] e `offline_access` per i token di aggiornamento.
* **Per l&#39;accesso [!DNL Databricks]:** Workspace, [!DNL Genie] e autorizzazioni dati per ogni membro. Il collaboratore non concede queste autorizzazioni.

>[!IMPORTANT]
>
>Non condividere mai segreti client, token di accesso o altre credenziali in schermate, chat o ticket di supporto.

Per istruzioni, vedere la seguente documentazione di [!DNL Databricks]:

* [Genie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [Abilitare o disabilitare le applicazioni OAuth partner](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [Autorizzare l’accesso degli utenti alle banche dati con OAuth](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## Configurare il connettore per l’organizzazione {#configure-organization}

Gli amministratori rendono il connettore [!DNL Databricks Genie One] disponibile a tutti gli utenti dell&#39;organizzazione. Le modifiche apportate alla pagina dell’organizzazione vengono applicate a tutti gli utenti dell’organizzazione. Solo un amministratore organizzazione può aggiungere questa connessione. I membri non possono configurarlo dalla visualizzazione **[!UICONTROL Utente]**.

1. Apri **[!UICONTROL Personalizzazioni]**, seleziona **[!UICONTROL Organizzazione]**, quindi seleziona **[!UICONTROL Connettori esterni]**. Nella scheda **[!UICONTROL Genie One]** di Databricks selezionare **[!UICONTROL Configura]**.

1. Nella finestra di dialogo **[!UICONTROL Configura Genie One]** di Databricks, completa le **[!UICONTROL impostazioni di connessione]**:

   | Impostazione | Descrizione |
   | --- | --- |
   | **[!UICONTROL Nome host Workspace]** | Obbligatorio. Il nome host dell&#39;area di lavoro, ad esempio `<workspace>.cloud.databricks.com`, `<workspace>.gcp.databricks.com` o `<workspace>.azuredatabricks.net`. |
   | **[!UICONTROL ID Workspace]** | Facoltativo per gli URL per area di lavoro. Obbligatorio per la connessione tramite un URL regionale personalizzato o legacy di [!DNL Databricks]. |

   Il collaboratore compila automaticamente **[!UICONTROL l&#39;URL del server]** dalle impostazioni dell&#39;area di lavoro. Non immettere un URL MCP dello spazio [!DNL Genie] legacy.

1. In **[!UICONTROL Autenticazione]**, immetti le credenziali per l&#39;applicazione OAuth dell&#39;area di lavoro. Ogni membro autorizza l&#39;app con la propria identità [!DNL Databricks].

   | Impostazione | Descrizione |
   | --- | --- |
   | **[!UICONTROL ID client]** | Obbligatorio. L&#39;ID client visualizzato da [!DNL Databricks] dopo la creazione della connessione all&#39;app. Il collaboratore lo utilizza per inviare ogni persona alla pagina di accesso [!DNL Databricks]. |
   | **[!UICONTROL Segreto client]** | Facoltativo. Inserisci il segreto solo se hai creato la connessione all’app come client riservato. Senza un segreto client, l’app utilizza una configurazione client pubblica. |

   Il connettore richiede l&#39;ambito `ai-gateway` per l&#39;accesso [!DNL Genie One] e `offline_access` per i token di aggiornamento. Un token con ambito `genie` restituisce HTTP 403 da [!DNL Genie One]. Non utilizzare `genie` al posto di `ai-gateway`.

   Per le istruzioni di registrazione, seleziona **[!UICONTROL Configurazione app Workspace OAuth]**. Segui il processo di approvazione dell’organizzazione per l’app OAuth e le richieste di accesso.

   ![Configura la finestra di dialogo Genie One dei databrick con un URL del server generato automaticamente, campi del nome host dell&#39;area di lavoro e dell&#39;ID dell&#39;area di lavoro, credenziali client OAuth per persona, protocollo MCP e un timeout di lettura di 300 secondi.](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. Rivedi **[!UICONTROL Dettagli connessione]**, quindi seleziona **[!UICONTROL Salva connessione]**. Il protocollo è MCP e il timeout di lettura è di 300 secondi.

1. Apri la configurazione di connessione salvata per accedere e testare i relativi strumenti.

Il connettore fornisce i seguenti strumenti:

| Strumento | Descrizione |
| --- | --- |
| `genie_ask` | Fai una domanda a [!DNL Genie]. |
| `genie_poll_response` | Controlla lo stato di una risposta ancora in corso. |
| `genie_get_query_result` | Recupera i risultati della query. |
| `genie_cancel_response` | Annulla una risposta. |

Un test riuscito non conferma che ogni membro dispone delle autorizzazioni [!DNL Databricks] richieste.

## Utilizza il connettore come membro {#use-as-member}

Dopo che un amministratore ha configurato il connettore, aprirlo dalla vista **[!UICONTROL Personalizzazioni]**. I membri possono visualizzare e verificare la connessione, ma non possono modificarla o rimuoverla.

1. Apri **[!UICONTROL Personalizzazioni]**, seleziona **[!UICONTROL Utente]**, quindi seleziona **[!UICONTROL Connettori esterni]**.

1. Trova la scheda **[!UICONTROL Genie One]** dei database. Se la tua organizzazione non ha configurato il connettore, nella scheda vengono visualizzati **[!UICONTROL Non configurato]** e **[!UICONTROL Non ancora disponibile. L&#39;amministratore deve configurarlo.]** Nessun pulsante **[!UICONTROL Configura]** per i membri, pertanto chiedere all&#39;amministratore di [configurare il connettore](#configure-organization).

1. Quando nella scheda viene visualizzato **[!UICONTROL Accesso richiesto]**, aprire il connettore, avviare l&#39;accesso e accedere a [!DNL Databricks] con l&#39;account desiderato. Completa tutti i passaggi Single Sign-On (SSO) o Multi-Factor Authentication (MFA) richiesti.

1. Dopo essere tornato in Collaborator, verificare che nel connettore sia visualizzato **[!UICONTROL Connesso]**. Rivedi gli strumenti abilitati dall&#39;amministratore e seleziona **[!UICONTROL Verifica connessione]** se necessario.

   Un test riuscito mostra **[!UICONTROL Connessione riuscita]** e il numero di strumenti disponibili.

La visualizzazione membri è di sola lettura. Mostra lo stato della connessione e gli strumenti abilitati dall’amministratore. Non inserire il segreto client OAuth dell’organizzazione né modificare la selezione dello strumento. Se la connessione non riesce, i dettagli del connettore mostrano un errore e dettagli tecnici. Copia i dettagli tecnici e condividili con l’amministratore.

Lo stato connesso non garantisce l&#39;accesso a dati specifici. Le autorizzazioni per l&#39;area di lavoro [!DNL Databricks], [!DNL Genie] e i dati sono ancora valide.

## Risolvere i problemi di accesso {#troubleshoot-access}

Se la configurazione, l’accesso o l’accesso non riescono, verifica quanto segue con il tuo amministratore:

| Problema | Cosa controllare |
| --- | --- |
| L’URL del server non viene risolto | Inserisci il nome host dell’area di lavoro corretto. Includi l’ID dell’area di lavoro quando utilizzi un URL regionale personalizzato o legacy. Il collaboratore genera l’URL del server da queste impostazioni. |
| L’accesso OAuth non riesce o l’URL di reindirizzamento non corrisponde | La connessione all&#39;app OAuth [!DNL Databricks] ha l&#39;URL di reindirizzamento registrato per l&#39;ambiente di lavoro previsto. L’ID client e, se utilizzato, il segreto client sono corretti. |
| [!DNL Genie One] restituisce HTTP 403 | Il token OAuth ha l&#39;ambito `ai-gateway`, non l&#39;ambito `genie`. Il connettore richiede anche `offline_access` per i token di aggiornamento. |
| L&#39;accesso ha esito positivo, ma [!DNL Genie] richieste non riescono | Il membro connesso dispone delle autorizzazioni necessarie per l&#39;area di lavoro, [!DNL Genie] e i dati. L’amministratore può esaminare i dettagli tecnici e gli strumenti abilitati. |
| Un membro non può visualizzare o configurare il connettore | Un amministratore deve prima configurare [!DNL Databricks Genie One] nella visualizzazione **[!UICONTROL Org]**. I membri non possono creare questa connessione. |
