---
title: Memoria del collaboratore
description: Scopri le preferenze supportate nella memoria del collaboratore e il loro utilizzo nelle conversazioni. Esplora i valori predefiniti di lavoro, gli stili di risposta e i limiti dell’ambito della memoria.
role: User, Developer
level: Beginner, Intermediate
last-substantial-update: 2026-09-22
jira: KT-22451
source-git-commit: 9efe06fee621cfb7c86ba6c05a12ba40803671b7
workflow-type: tm+mt
source-wordcount: '677'
ht-degree: 0%
---

# Memoria in Collaboratore

Utilizza la memoria in Adobe CX Enterprise Coworker per salvare le preferenze professionali supportate e i valori predefiniti di lavoro nelle conversazioni. Chiedi esplicitamente al collega di ricordare una preferenza in modo da non doverla ripetere.

Il collaboratore applica automaticamente le preferenze salvate quando sono rilevanti per una conversazione successiva. Non crea automaticamente i ricordi dalle abitudini dedotte o dalle conversazioni ordinarie.

<!-- Publication review: Target release is December 16, 2026, for all Coworker customers. Coordinate publication with the release. Capacity limits remain unconfirmed. -->

## Preferenze supportate {#understanding-memory}

Salva le preferenze in questi quattro gruppi. Ogni esempio richiede esplicitamente una preferenza per un utilizzo futuro.

| Gruppo di preferenze | Contenuto supportato | Richiesta di esempio |
| --- | --- | --- |
| Ruolo e identità | Ruolo professionale, qualifica, team o nome preferito. | Ricorda che sono uno stratega del marketing. |
| Contesto di lavoro / Impostazioni predefinite | Area di lavoro, sandbox, set di dati, visualizzazione dati, suite di rapporti, ambiente o fuso orario predefiniti, oltre alle preferenze di reporting. | Ricorda che il mio fuso orario predefinito è America/Denver. |
| Stile di risposta/interazione | Tono, brevità, dettagli della spiegazione o struttura della risposta. | Fammi sempre una breve panoramica prima della spiegazione dettagliata. |
| Formattazione di output e artifact | Formato di consegna preferito, ad esempio tabella, grafico o file. | Ricorda che preferisco i risultati in un tavolo. |

Il ruolo e l’identità si riferiscono al contesto professionale e non alle informazioni personali illimitate.

## Salvare una preferenza {#storing-preferences-in-memory}

Dichiara la preferenza che desideri che sia mantenuta da Collaboratore, anziché presupporre che possa imparare da un commento di passaggio.

1. Chiedi a Collaboratore di ricordare una preferenza supportata, ad esempio la sandbox predefinita o il formato di output preferito.
1. Rivedi la scheda di conferma o la notifica in chat quando Collaboratore salva, aggiorna o rimuove una memoria.

Il collaboratore valuta se una preferenza richiesta è valida prima di salvarla.

## Contenuto di memoria non supportato {#unsupported-memory-content}

Una richiesta esplicita non espande ciò che la memoria supporta. Il seguente contenuto esula dall’ambito di memoria di questa versione:

| Contenuti | Esempio |
| --- | --- |
| Regole di business o logica | Una definizione aziendale di abbandono consiste in 90 giorni di inattività. |
| Mappature di glossario o terminologia | Mappatura da ordini online a una particolare metrica di analisi. |
| Flussi di lavoro o procedure riutilizzabili | Procedura permanente per la preparazione e la pubblicazione di un rapporto di campagna. |

Mantenere i valori predefiniti operativi separati dal significato aziendale. Una visualizzazione dati predefinita identifica la posizione in cui si lavora abitualmente. Non definisce una metrica, un calcolo o una mappatura terminologica.

## Preferenze salvate nelle conversazioni {#saved-preferences-in-conversations}

Il collaboratore applica le preferenze salvate quando sono pertinenti. Non tutte le preferenze influiscono su ogni risposta.

Ad esempio, salvare la visualizzazione dati predefinita e la preferenza per le tabelle. In una successiva conversazione su Analytics, è possibile utilizzare tali preferenze quando si seleziona il contesto di lavoro e si presentano i risultati.

Questo esempio descrive il formato predefinito e di presentazione della visualizzazione dati, non un calcolo aziendale o una definizione di metrica salvata.

Puoi anche richiedere preferenze di reporting per set di dati, suite di rapporti, dimensioni e filtri. Il collaboratore valuta se ogni preferenza richiesta è valida. Queste preferenze non espandono l&#39;ambito della memoria alle regole di business o alle mappature terminologiche.

## Gestione dei ricordi {#managing-memory}

Gestire i ricordi a livello di utente. Vai a **[!UICONTROL Personalizzazioni]** > **[!UICONTROL Memoria]** per visualizzare le memorie salvate, eliminarle o disabilitare la memoria.

Per modificare una preferenza salvata, chiedi a Collaboratore di aggiornarla in chat. Ad esempio, è consigliabile ricordare che ora si preferisce utilizzare le tabelle anziché i grafici.

Rivedi la scheda di conferma o la notifica in chat quando Collaboratore aggiorna o rimuove una memoria.

<!-- Draft review: Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->

## Memoria e cronologia delle conversazioni {#memory-vs-conversation-history}

Utilizza la cronologia delle conversazioni per tornare a una chat precedente e rivedere ciò che è successo. Utilizza la memoria per trasferire le preferenze selezionate nelle conversazioni successive.

La memoria non è un record di ogni conversazione. Il salvataggio di una preferenza non mantiene un intero rapporto, analisi o flusso di lavoro della campagna per un’esecuzione successiva.

## Memoria e contesto di business {#memory-vs-business-context}

Utilizza la memoria per le preferenze supportate e i valori predefiniti di lavoro. Il contesto di business riguarda il significato organizzativo condiviso anziché le preferenze di risposta individuale.

La memoria non sostituisce le origini dati, le autorizzazioni o i controlli di governance dell’organizzazione. Non utilizzarlo come knowledge base organizzativa.

## Limiti di memoria {#important-considerations}

Considera la memoria come una personalizzazione, non come un sistema di record. Non fare affidamento su di esso come fonte autorevole per i dati dei clienti, le prestazioni della campagna, i requisiti legali o le decisioni sulla sicurezza.

Le memorie salvate non scadono per impostazione predefinita.

Un’impostazione predefinita salvata non concede l’accesso a prodotti o dati Adobe, non fornisce autorizzazioni aggiuntive o non sostituisce i controlli di governance. Segui i criteri e le indicazioni dell’amministratore della tua organizzazione.
