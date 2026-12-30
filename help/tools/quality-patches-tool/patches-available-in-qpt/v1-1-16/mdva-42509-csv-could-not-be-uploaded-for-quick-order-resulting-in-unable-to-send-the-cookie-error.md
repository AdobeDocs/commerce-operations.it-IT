---
title: 'MDVA-42509: impossibile caricare il file CSV per l’ordine rapido. Errore "Impossibile inviare il cookie"'
description: La patch MDVA-42509 risolve il problema che impediva il caricamento di un file CSV per l'ordine rapido, causando l'errore *Impossibile inviare il cookie*. Questa patch è disponibile quando è installato [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/it/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.16. L'ID della patch è MDVA-42509. Il problema è pianificato per essere risolto in Adobe Commerce 2.4.5.
feature: B2B, Orders
role: Admin
exl-id: 6319931b-9cf1-4004-b302-737863c53ff8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '417'
ht-degree: 0%
---
# MDVA-42509: impossibile caricare il file CSV per l’ordine rapido. Errore &quot;Impossibile inviare il cookie&quot;

La patch MDVA-42509 risolve il problema che impediva il caricamento di un file CSV per l&#39;ordine rapido, causando l&#39;errore *Impossibile inviare il cookie*. Questa patch è disponibile quando è installato [QPT (Quality Patches Tool)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.16. L&#39;ID della patch è MDVA-42509. Il problema è pianificato per essere risolto in Adobe Commerce 2.4.5.

## Prodotti e versioni interessati

**La patch è stata creata per la versione di Adobe Commerce:**

* Adobe Commerce (tutti i metodi di implementazione) 2.4.1

**Compatibile con le versioni di Adobe Commerce:**

* Adobe Commerce (tutti i metodi di implementazione) 2.3.3 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Se si crea un ordine rapido con un numero elevato di prodotti utilizzando un file CSV, viene visualizzato un errore di cookie: *Impossibile inviare il cookie*

<u>Passaggi da riprodurre</u>:

1. Abilita Ordine rapido passando a **Archivi** > **Impostazioni** > **Configurazioni** > **Generale** > **Caratteristiche B2B**.
1. Crea un account cliente e passa a **Ordine rapido** dal collegamento superiore.
1. Prova a creare un ordine rapido utilizzando un file CSV con più di 100 SKU.

<u>Risultati previsti</u>:

Puoi creare un ordine rapido con un numero elevato di SKU.

<u>Risultati effettivi</u>:

Viene visualizzato un messaggio di errore relativo alla dimensione del cookie.

## Applicare la patch

Per applicare singole patch, utilizzare i collegamenti seguenti, a seconda del metodo di distribuzione utilizzato:

* Adobe Commerce o Magento Open Source on-premise: [[!DNL Quality Patches Tool] > Utilizzo](/help/tools/quality-patches-tool/usage.md) nella guida di [!DNL Quality Patches Tool].
* Adobe Commerce su infrastruttura cloud: [Aggiornamenti e patch > Applica patch](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) nella guida Commerce su infrastruttura cloud.

## Lettura correlata

Per ulteriori informazioni sullo strumento Patch di qualità, vedere:

* [È stato rilasciato lo strumento di gestione delle patch di qualità: un nuovo strumento per la gestione automatica delle patch di qualità](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) nella Knowledge Base di supporto.
* [Verifica se la patch è disponibile per il problema di Adobe Commerce utilizzando lo strumento Patch di qualità](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) nella guida di [!DNL Quality Patches Tool].

Per informazioni sulle altre patch disponibili in QPT, fare riferimento a [[!DNL Quality Patches Tool]: Cercare le patch](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=it) nella guida di [!DNL Quality Patches Tool].
