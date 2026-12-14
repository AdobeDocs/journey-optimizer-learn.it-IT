---
title: Testare la soluzione
description: Crea una semplice pagina web per acquisire gli eventi di impression e clic sulle offerte.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2025-07-18T00:00:00.000Z
recommendations: noDisplay, noCatalog
jira: KT-18526
exl-id: 6b6c66d3-218d-4f5b-adb0-a2eca05989ab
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
source-wordcount: '241'
ht-degree: 100%
---
# Testare la soluzione

## Implementare le risorse di esempio

Se non hai installato Node.js, scaricalo e [installalo da qui](https://nodejs.org/)

Verifica l’installazione eseguendo:

`node -v`

`npm -v`

## Configurare la cartella del progetto

Crea una nuova directory per l’app di esempio utilizzando i seguenti comandi:

`mkdir frequency-capping `

`cd frequency-capping `

## Inizializzare il progetto

`npm init -y`

## Installare i framework richiesti

`npm install express`

## Copiare i file di risorse

* Decomprimi e inserisci i contenuti di [server.zip](assets/server.zip) nella cartella `frequency-capping`.
* Estrai il contenuto di [public.zip](assets/public.zip) nella cartella “frequency-capping”

## Aggiorna l’URL della superficie nel file JavaScript

Apri `frequency-capping.js` presente in `public\scripts` e aggiorna la proprietà delle superfici in modo che corrisponda alla configurazione dei canali utilizzata nella campagna

## Avviare il server Node.js

Passa alla cartella `c:\frequency-capping`. Esegui il comando `node server.js` per avviare il server Node.js sulla porta 3000


## Aggiornare la proprietà Tag di Adobe Experience Platform

Apri il file `frequency-capping.html` presente nella cartella `public` in un editor di testo e sostituisci il tag script con il tag script della proprietà Tag di Adobe Experience Platform creata nel passaggio precedente di questo tutorial. Assicurati di salvare il file

```
<script src="https://assets.adobedtm.com/AEM_TAGS/launch-ENabcd1234.min.js" async></script>
```

## Interagire con le offerte

* Apri la [pagina web](http://localhost:3000) nel browser preferito.
* Interagire con l’offerta
* Aggiornare la pagina
* In base alle regole della quota limite, dovresti visualizzare una nuova offerta

## Visualizzare il rapporto

* Accesso a Journey Optimizer
* Passa a Gestione del percorso ->Campagne
* Fai clic sulla campagna e quindi seleziona il rapporto appropriato dal menu dei rapporti.
