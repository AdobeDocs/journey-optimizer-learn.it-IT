---
title: Abilitare la quota limite per una campagna AJO
description: In Adobe Journey Optimizer, la quota limite viene applicata a livello di singola offerta e si basa sull’acquisizione di eventi sia di impression sia di clic sulle offerte. Questo richiede il tracciamento degli eventi decisioning.propositionDisplay e decisioning.propositionInteract tramite Adobe Web SDK e la rispettiva mappatura su uno schema Experience Event di XDM aggiornato in Adobe Experience Platform.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: 34027499-0037-4ea1-813b-51be15eafe24
product_v2:
  - id: cb954087-f4fc-4456-afb9-e939cabcdc79
    internal-label: Journey Optimizer
feature_v2:
  - id: a984631b-2bae-4860-9b15-69c41a799dcb
    internal-label: APIs and SDKs
subfeature_v2:
  - id: a7a194a0-75e2-4913-8a83-14714fbf68e6
    internal-label: Decisioning API
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: d4f3ee0d644b4f962763e6807f014efe132a9a05
workflow-type: ht
source-wordcount: '230'
ht-degree: 100%
---
# Abilitare la quota limite per una campagna AJO

Per applicare la quota limite alle offerte, completa i passaggi seguenti:

## Aggiornare lo schema dell’evento

* Aggiornare lo schema evento esistente aggiungendo il gruppo di campi come mostrato
* ![event-schema](assets/schema.png)

## Aggiornare la quota limite per l’offerta


* ![offerta](assets/offer-capping.png)

## Aggiungere il token di tracciamento all’offerta

Modificare il criterio di decisione utilizzato nella campagna aggiungendo un’offerta di fallback
![fallback](assets/fallback.png)

Puoi aggiungere trackingToken e ItemID facendo clic sull’icona Criterio di decisione nella navigazione a sinistra ed eseguendo un drill-down nell’albero decisionale per selezionare itemID e trackingToken.

Aggiungere l’ID articolo e il token di tracciamento all’elemento div contenente l’offerta come mostrato di seguito
![id-and-tracking-token](assets/id-and-tracking-token.png)

Questo garantisce che ogni offerta sottoposta a rendering includa un data-tracking-token, essenziale per il tracciamento accurato degli eventi di impression e clic.


Attivare la campagna modificata.


## Inviare eventi di impression e tracciamento

Modifica il codice JavaScript esistente per acquisire e inviare gli eventi di impression e interazione dell’offerta ad Adobe Experience Platform utilizzando Adobe Web SDK. Fai riferimento al [codice di esempio fornito qui.](capture-impression-click-events.md)
