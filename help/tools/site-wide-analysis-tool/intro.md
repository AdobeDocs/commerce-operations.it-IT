---
title: '[!DNL Site-Wide Analysis Tool]'
description: Scopri lo strumento [!DNL Site-Wide Analysis], i suoi utilizzi, il processo di installazione e come accedervi
exl-id: 32774040-d322-43d6-9c26-c340a0ab58a9
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 10f9c85ddd73e1ddb8e24c709c4587ad41d3712f
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 2%
---
# [!DNL Site-Wide Analysis Tool]

>[!IMPORTANT]
>
>A decorrere dal 23 aprile 2024, le autorizzazioni di [!DNL Site-Wide Analysis Tool] verranno rimosse per tutti i clienti Adobe Commerce on-premise.

Questa guida fornisce una panoramica olistica di [!DNL Site-Wide Analysis Tool]. Descrive gli utilizzi, le istruzioni dettagliate per l’installazione e le modalità di accesso allo strumento.

## Cos&#39;è [!DNL Site-Wide Analysis Tool]?

[!DNL Site-Wide Analysis Tool] è uno strumento proattivo self-service e un archivio centrale che include informazioni dettagliate sul sistema e raccomandazioni per garantire la sicurezza e l&#39;operabilità dell&#39;installazione di Adobe Commerce. Fornisce monitoraggio delle prestazioni in tempo reale, report e consigli 24 ore su 24, 7 giorni su 7 per identificare potenziali problemi e migliorare la visibilità delle configurazioni di salute, sicurezza e applicazioni del sito. Consente di ridurre i tempi di risoluzione e di migliorare la stabilità e le prestazioni del sito.

>[!NOTE]
>
>Dopo aver applicato un consiglio, potrebbero essere necessari alcuni giorni per aggiornarlo nel dashboard o nel rapporto generato dello strumento di analisi a livello di sito.
>
>[!DNL Site-Wide Analysis Tool] segnala i dati a livello di sistema. Per i report su prodotti Adobe Commerce, vendite, marketing e altri dati di applicazioni commerce, consulta [Rapporti Adobe Commerce](https://experienceleague.adobe.com/it/docs/commerce-admin/start/reporting/reports-menu).

![Dashboard dello strumento di analisi a livello di sito](../../assets/tools/swat-dashboard.png){width="700" zoomable="yes"}

Per ulteriori informazioni, guarda questo [video introduttivo](https://www.youtube.com/watch?v=KW2R8ki_RG4).

## Panoramica dello strumento

- **Dashboard**
  - Mostra lo stato generale del sistema, con notifiche dei problemi rilevati e raccomandazioni specifiche per priorità.<br>
    Include anche un grafico cronologico per monitorare come cambia lo stato di salute del sito web nel tempo.
  - Mostra **[!UICONTROL Security Center Widget]** che fornisce collegamenti alle risorse seguenti:
    - [Conformità Tech [!DNL Stack] versione con [!DNL end of life (EOL)]](/help/installation/system-requirements.md)
    - [Bollettino sulla sicurezza di Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
    - [Consigli da  [!DNL Security Scan Tool]](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/security/security-scan)
    - [[!DNL Site-Wide Analysis Tool] raccomandazioni per la sicurezza delle best practice](/help/tools/site-wide-analysis-tool/recommendations.md)

- **Informazioni** - Fornisce informazioni di contatto del cliente e un riepilogo dei ticket correnti, con informazioni dettagliate su ciascun prodotto Adobe Commerce installato.

- **Recommendations** - Fornisce un [punteggio SWAT Health Index](swat-health-index.md) per tenere traccia dello stato di integrità del sito ed elenca i consigli basati sulle best practice per risolvere i problemi rilevati sul sito:
  - Per le modifiche che richiedono un aggiornamento dell’infrastruttura, invia una richiesta di supporto.
  - Per le modifiche che richiedono un aggiornamento dell’applicazione, apporta le modifiche autonomamente.
  - Per le modifiche che richiedono un intervento manuale, ad esempio una [distribuzione del codice](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/architecture/pro-develop-deploy-workflow#deployment-workflow), richiedere assistenza all&#39;amministratore di sistema o agli sviluppatori.

- **Eccezioni** - Elenca gli errori generati dall&#39;applicazione causati da condizioni anomale senza un gestore degli errori.

- **Estensioni** - Elenca tutte le estensioni di terze parti e le librerie di terze parti.

- **Patch** - Integrato con [!DNL Quality Patches Tool], fornisce un elenco di tutte le patch disponibili specifiche per la tua istanza Adobe Commerce.

## Integrazioni con altri strumenti di supporto Adobe Commerce

Visualizza informazioni importanti sul tuo sito in un’unica posizione. [!DNL Site-Wide Analysis Tool] consente di ottenere l&#39;accesso diretto alle informazioni e da [!UICONTROL Security Center Widget], [!DNL Upgrade Compatibility Tool] e [!DNL Managed Alerts].

- **[!UICONTROL Security Center Widget]** - Visualizza informazioni sulla sicurezza per il sito.<br>
Le informazioni sulla sicurezza includono [Tech [!DNL Stack] Conformità versione con [!DNL end of life (EOL)]](/help/installation/system-requirements.md), [Adobe Security Bulletin](https://www.adobe.com/trust/security/bulletins-and-advisories.html), [Recommendations from the [!DNL Security Scan Tool]](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/security/security-scan), and [[!DNL Site-Wide Analysis Tool] Consigli sulla sicurezza delle best practice](/help/tools/site-wide-analysis-tool/recommendations.md).

  [[!DNL Security Scan Tool]](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/security/security-scan) fornisce ai clienti di Adobe Commerce e Magento Open-Source informazioni in tempo reale sulla postura di sicurezza del proprio archivio rilevando in modo proattivo il malware e avvisandoli se il loro archivio è compromesso.

- **[[!DNL Upgrade Compatibility Tool]](../../upgrade/upgrade-compatibility-tool/overview.md)** - Controlla l&#39;istanza di Adobe Commerce rispetto alla versione di aggiornamento e segnala i problemi critici, gli errori e gli avvisi da correggere prima dell&#39;aggiornamento. Risolvere questi problemi semplifica il processo di aggiornamento.&quot;

- **[[!DNL Managed Alerts]](/help/tools/managed-alerts-for-adobe-commerce/managed-alerts-for-magento-commerce.md)** - Monitora le metriche chiave (CPU, prestazioni delle applicazioni, stato del disco, della memoria e del database) e fornisce chiari passaggi per la risoluzione dei problemi in modo da aiutare i commercianti a stare al passo con i problemi ed evitare tempi di inattività.

## A chi serve questa guida?

Commercianti e partner che desiderano avere maggiore visibilità sui loro siti web Adobe Commerce. Consente ai commercianti di migliorare l’esperienza dei clienti e di allinearsi maggiormente sulle best practice consigliate e sulle questioni fondamentali.

## Demo di [!DNL Site-Wide Analysis Tool]

Guarda questo video per saperne di più su [!DNL Site-Wide Analysis Tool]:

>[!VIDEO](https://video.tv.adobe.com/v/3410778?captions=ita&quality=12)
