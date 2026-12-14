---
title: Acquisire gli eventi di impression e di interazione
description: Acquisisci gli eventi di impression e di interazione e prepara i dati per il reporting in Journey Optimizer.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
recommendations: noDisplay, noCatalog
last-substantial-update: 2025-07-18T00:00:00.000Z
jira: KT-18526
exl-id: 7e6014b5-c5a6-467b-8e31-58c5d966464c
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
source-wordcount: '472'
ht-degree: 100%
---
# Acquisire gli eventi di impression e di interazione

Per abilitare il reporting sulle impression e sui clic delle offerte provenienti dalla funzione Decisioni di AJO, è necessario configurare i seguenti componenti:
>[!NOTE]
>
> Questi prerequisiti sono già stati completati nella sezione Crea schema e set di dati del [tutorial precedente](https://experienceleague.adobe.com/it/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/create-schema-and-dataset)

## &#x200B;1. Set di dati in Adobe Experience Platform (AEP)

- Un set di dati basato su uno schema **XDM ExperienceEvent**.

Lo schema deve includere il gruppo di campi `Web Details` che acquisisce l’URL della pagina, il referrer, ecc.

## &#x200B;2. Configurazione dello stream di dati

- È necessario creare uno **stream di dati** in Adobe Experience Platform.
- Questo stream di dati deve essere collegato al set di dati configurato in precedenza per garantire che tutti gli eventi Web SDK vengano acquisiti in modo appropriato nella destinazione corretta.

## &#x200B;3. Proprietà tag di Adobe Experience Platform

- Estensione AEP Web SDK configurata per utilizzare lo stream di dati creato nel passaggio precedente.
- Servizio Experience Cloud ID configurato
- Un elemento dati denominato ECID viene aggiunto alla proprietà
- Implementato sul sito in cui viene eseguito il rendering delle offerte.


Per abilitare il reporting sulle performance delle offerte, il primo passaggio consiste nell’acquisire quando le offerte vengono visualizzate (impression) e quando viene fatto clic su di esse (interazioni). Questi eventi forniscono le basi per misurare il coinvolgimento, calcolare i tassi di click-through e analizzare l’efficacia dell’offerta in Adobe Experience Platform.

La funzione alloy(&quot;sendEvent&quot;) viene utilizzata per registrare le interazioni dell’utente con le offerte restituite da Adobe Journey Optimizer (AJO).

Il payload sendEvent acquisisce le interazioni con l’offerta includendo il tipo di evento (decisioning.propositionDisplay per le impression o decisioning.propositionInteract per i clic), un ID evento univoco, la marca temporale e l’identità utente (identityMap). Include inoltre l’elenco delle offerte (proposte) visualizzate o su cui è stato fatto clic, insieme ai token di tracciamento per garantire un’attribuzione accurata. Questa struttura consente il reporting e l’ottimizzazione delle prestazioni delle offerte personalizzate in Adobe Journey Optimizer.

Vengono acquisiti due tipi di eventi di interazione:

## Evento di impression

Un’impression si verifica quando viene eseguito il rendering di un’offerta sulla pagina e diventa visibile all’utente. L’evento viene tracciato utilizzando il tipo di evento decisioning.propositionDisplay.


```javascript
 alloy("sendEvent", {
            xdm: {
              _id: generateUUID(),
              timestamp: new Date().toISOString(),
              eventType: "decisioning.propositionDisplay",
              identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "authenticated",
                      primary: true
                    }]
                  },
              _experience: {
                decisioning: {
                  propositionEventType: {
                    display: 1
                  },
                    propositionAction: {
                            id: offerId,
                            tokens: [trackingToken]
                  },
                  
                   propositions: window.latestPropositions
                  
                }
              }
            }
          });
        }
```

## Interazione con l’offerta

Un’interazione viene registrata quando un utente fa clic su un invito all’azione (CTA) all’interno dell’offerta di cui è stato eseguito il rendering. L’evento viene tracciato utilizzando il tipo di evento decisioning.propositionInteract.

```javascript
alloy("sendEvent", {
                xdm: {
                  _id: generateUUID(),
                  timestamp: new Date().toISOString(),
                  eventType: "decisioning.propositionInteract",
                  identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "ambiguous",
                      primary: true
                    }]
                  },
                  _experience: {
                    decisioning: {
                      propositionEventType: {
                        interact: 1
                      },
                      propositionAction: {
                        id: offerId,
                        tokens: [trackingToken]
                      },
                       propositions: window.latestPropositions
                    }
                  }
                }
              })
```

L’inclusione di proposte negli eventi di clic e impression è essenziale per un reporting accurato sulle offerte in Adobe Journey Optimizer. Queste proposte rappresentano le offerte esatte che sono state presentate all’utente, consentendo ad Adobe di attribuire le interazioni dell’utente (ad esempio, impression o clic) alle specifiche decisioni prese dal sistema.

Ogni offerta all’interno di una proposta include un token di tracciamento, che è un identificatore univoco generato da Adobe. Questo token deve essere trasmesso esattamente come ricevuto, senza modifiche, nell’evento di clic o impression corrispondente. La corrispondenza dei token di tracciamento garantisce che Adobe possa associare con precisione l’azione dell’utente alla decisione di offerta corretta, consentendo il reporting a valle e l’ottimizzazione basata sull’IA.
