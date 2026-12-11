---
title: Installazione e utilizzo
description: Scopri come utilizzare lo strumento Patch di qualità per rivedere, applicare, ripristinare e gestire le patch di qualità per Adobe Commerce.
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# Installazione e utilizzo

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT) fornisce una raccolta curata di correzioni di qualità sviluppate da Adobe e dalla community Magento Open Source. Utilizza il QPT per rivedere, applicare, ripristinare e gestire le patch per l’installazione di Adobe Commerce o Magento Open Source.

QPT integra il regolare ciclo di rilascio di Adobe Commerce distribuendo un set mirato di correzioni selezionate per un impatto ampio sulla base dei commercianti al di fuori delle versioni pianificate dei prodotti. Singole correzioni di bug potrebbero non essere disponibili tramite QPT e la disponibilità delle patch varia in base alla versione di Adobe Commerce. Se una patch non è disponibile, non indica necessariamente che il problema non è supportato.

QPT è destinato alla risoluzione mirata dei problemi, non alla manutenzione in corso. Per una strategia di correzione della qualità a lungo termine, effettua l’aggiornamento all’ultima versione supportata di Adobe Commerce. Le patch QPT risolvono i problemi di qualità e non sostituiscono gli aggiornamenti di sicurezza richiesti. Prima di applicare una patch, mantenere aggiornata l&#39;installazione con la versione della patch di sicurezza applicabile e seguire i [criteri di applicazione delle patch di sicurezza di Adobe Commerce](/help/release/security-patching-policy.md).

QPT non sostituisce gli aggiornamenti di Adobe Commerce, le procedure di aggiornamento della sicurezza o lo sviluppo personalizzato.

Guarda il [video tecnico](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=it) per scoprire come utilizzare lo strumento Patch di qualità.

>[!INFO]
>
>Consulta [Applicare singole patch](#apply-individual-patches) per istruzioni sull&#39;applicazione delle patch ai progetti Adobe Commerce.
>Vedere [[!DNL Quality Patches Tool]: Ricerca di patch](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=it) per visualizzare le patch rilasciate e le relative versioni supportate di Adobe Commerce.

>[!WARNING]
>
>L’applicazione di un numero elevato di patch può aumentare la complessità della base di codice e rendere più difficili gli aggiornamenti futuri. Quando possibile, eseguire l’aggiornamento a una versione di Adobe Commerce supportata, anziché fare affidamento su numerose singole patch.

## Installa

Per Adobe Commerce su infrastruttura cloud, il pacchetto `magento/quality-patches` è incluso nel pacchetto ECE-Tools. Per le distribuzioni locali e Magento Open Source, aggiungi il pacchetto al progetto.

Prima di installare il pacchetto in una distribuzione locale o in un progetto Magento Open Source, installare [[!DNL Git]](https://github.com/git-guides/install-git) o [Patch](https://man7.org/linux/man-pages/man1/patch.1.html). Quindi aggiungere il pacchetto Compositore `magento/quality-patches` a `composer.json`:

```shell
composer require magento/quality-patches
```

## Visualizzare singole patch

Per visualizzare le patch disponibili per la versione di Adobe Commerce in uso:

```shell
./vendor/bin/magento-patches status
```

Esempio di output:

| ID | Titolo | Tipo | Stato | Dettagli |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | FPC viene disabilitato durante le distribuzioni | Facoltativo | Non applicato | Componenti interessati:<br> - magento/module-page-cache |
| MCLOUD-5650 | Mantieni la configurazione di distribuzione dopo la lettura dal file | Facoltativo | Non applicato | Componenti interessati:<br> - magento/framework |
| MCLOUD-5684 | Paginazione non funzionante - product_list_limit=all | Facoltativo | Non applicato | Componenti interessati: - magento/module-elasticsearch |
| MCLOUD-5837 | Correggi il problema del load balancer | Obsoleto | Applicato | Sostituzione consigliata: MC-1 <br> Componenti interessati: - magento/framework |
| BUNDLE-2554 | Imposta bug informazioni pagamento | Facoltativo | Non applicato | Componenti interessati: <br>- amzn/amazon-pay-module |
| MC-1 | Correzioni del problema 1 | Facoltativo | Applicato | Componenti interessati: <br> - magento/module-cms |
| MC-2 | Correzioni del problema 2 | Facoltativo | Non applicato | Componenti interessati: <br> - magento/module-cms |
| MC-3 | Correzioni del problema 3 | Facoltativo | Non applicato | Patch richieste:<br> - MC-2 <br>Componenti interessati: <br>- magento/module-cms |
| MC-3-V2 | È stata aggiornata la correzione per il problema 3 e sostituisce la patch MC-3. | Facoltativo | N/D | Componenti interessati: <br>- magento/module-cms |

Adobe Commerce 2.3.5.

Le patch disponibili sono determinate da:
- La versione di Adobe Commerce installata.
- Versione QPT installata.
- Requisiti di compatibilità delle patch.

### Tipi di patch

| Tipo | Descrizione |
|--- |--- |
| Facoltativo | Tutte le patch del pacchetto [!DNL Quality Patches Tool] e del pacchetto [Commerce on Cloud Infrastructure Guide > Apply patches](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=it) sono facoltative per le installazioni di Adobe Commerce. |
| Obsoleto | Un cerotto che non è più raccomandato per l’uso ed è stato in genere sostituito da un cerotto alternativo. Se ha applicato la patch, si consiglia di ripristinarla. Una volta ripristinata, la patch viene rimossa dalla tabella di stato. |

### Stato patch

| Stato | Descrizione |
|--- |--- |
| Applicato | La patch è stata applicata. |
| Non applicato | La patch non è stata applicata. |
| N/D | Impossibile determinare lo stato della patch a causa di conflitti. |

### Dettagli patch

| Dettaglio | Descrizione |
|--- |--- |
| Componenti interessati | Moduli di Adobe Commerce interessati dal problema. |
| Patch richieste | Le patch che devono essere applicate prima che la patch selezionata possa funzionare correttamente. |
| Sostituzione consigliata | Un cerotto sostitutivo consigliato per un cerotto obsoleto. |

## Applicare singole patch {#apply-individual-patches}

>[!WARNING]
>
>Eseguire il test delle patch in un ambiente di sviluppo o di staging prima della distribuzione in produzione. Creare un backup prima di applicare le patch. Vedere [Eseguire il backup e il rollback del file system, del supporto e del database](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=it).

Prima di applicare una patch, esaminare la descrizione della patch per determinare se il problema influisce sull&#39;ambiente.

Per applicare una singola patch, eseguire il comando seguente dove `ACP2E-XXXX` è l&#39;ID patch specificato nella tabella di stato:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

È inoltre possibile applicare più patch separando gli ID patch con spazi:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

Dopo aver applicato una patch, pulisci la cache prima di convalidare le modifiche:

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>Dopo l’aggiornamento a una nuova versione di Adobe Commerce, riapplica le patch non incluse in tale versione. Vedi [Riapplicare le patch dopo un aggiornamento](#re-apply-patches-after-an-upgrade). Prima dell’aggiornamento, Adobe consiglia di mantenere un record delle patch applicate al progetto. Questo record consente di identificare le patch da riapplicare dopo l&#39;aggiornamento.

## Ripristinare singole patch

>[!WARNING]
>
>Prima di implementare la patch nell’ambiente di sviluppo o di staging, verifica il ripristino della patch nell’ambiente di produzione. Creare un backup prima di ripristinare le patch. Vedere [Eseguire il backup e il rollback del file system, del supporto e del database](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=it).

Per ripristinare una singola patch, eseguire il comando seguente dove `ACP2E-XXXX` è l&#39;ID patch specificato nella tabella di stato:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

Per ripristinare più patch:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

Per ripristinare tutte le patch applicate:

```shell
./vendor/bin/magento-patches revert --all
```

Dopo aver ripristinato le patch, pulisci la cache prima di convalidare le modifiche:

```shell
./bin/magento cache:clean
```

## Aggiorna QPT

Adobe rilascia periodicamente nuove patch singole. Per accedere alle patch appena rilasciate, aggiornare [!DNL Quality Patches Tool] alla versione più recente:

```shell
composer update magento/quality-patches
```

Per visualizzare le nuove patch disponibili, eseguire le operazioni riportate di seguito.

>[!TIP]
>
>Le patch aggiunte nell’ultima versione vengono visualizzate nella parte inferiore della tabella.

```shell
./vendor/bin/magento-patches status
```

## Riapplicare le patch dopo un aggiornamento {#re-apply-patches-after-an-upgrade}

Dopo aver aggiornato Adobe Commerce, riapplicare tutte le patch non incluse nella versione aggiornata.

1. Aggiorna [!DNL Quality Patches Tool]:

   ```shell
   composer update magento/quality-patches
   ```

1. Esaminare il record delle patch applicate in precedenza e mantenute prima dell&#39;aggiornamento. Consulta il consiglio in [Applicare singole patch](#apply-individual-patches).

1. Applicare le patch ancora necessarie:

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   L&#39;applicazione delle patch singolarmente può semplificare la convalida e la risoluzione dei problemi.

1. Pulisci la cache:

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >Quando si esegue il comando `status`, le patch incluse nella nuova versione non vengono più visualizzate nella tabella delle patch disponibili.

## Registrazione

[!DNL Quality Patches Tool] registra tutte le operazioni nel file `<Commerce_root>/var/log/patch.log`.
