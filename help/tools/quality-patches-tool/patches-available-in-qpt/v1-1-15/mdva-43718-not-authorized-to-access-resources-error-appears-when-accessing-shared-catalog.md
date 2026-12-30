---
title: 'MDVA-43718: errore "consumer is not authorized to access resources" (Il consumatore non è autorizzato ad accedere alle risorse) durante l’accesso al catalogo condiviso'
description: La patch MDVA-43718 risolve il problema per cui l'errore *consumer non è autorizzato ad accedere a %resources.* viene visualizzato quando si accede a un catalogo condiviso da un'integrazione personalizzata. Questa patch è disponibile quando è installato [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/it/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.15. L'ID della patch è MDVA-43718. Il problema è pianificato per essere risolto in Adobe Commerce 2.4.5.
feature: Catalog Management
role: Admin
exl-id: 2ced2177-aeff-4c36-8d34-6028539b66bd
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 0%
---
# MDVA-43718: errore &quot;consumer is not authorized to access resources&quot; (Il consumatore non è autorizzato ad accedere alle risorse) durante l’accesso al catalogo condiviso

La patch MDVA-43718 risolve il problema per cui l&#39;utente *non è autorizzato ad accedere a %resources.* viene visualizzato quando si accede a un catalogo condiviso da un’integrazione personalizzata. Questa patch è disponibile quando è installato [QPT (Quality Patches Tool)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.15. L&#39;ID della patch è MDVA-43718. Il problema è pianificato per essere risolto in Adobe Commerce 2.4.5.

## Prodotti e versioni interessati

**La patch è stata creata per la versione di Adobe Commerce:**

* Adobe Commerce (tutti i metodi di implementazione) 2.4.1

**Compatibile con le versioni di Adobe Commerce:**

* Adobe Commerce (tutti i metodi di implementazione) 2.3.0 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Durante l&#39;accesso a un catalogo condiviso da un&#39;integrazione personalizzata viene visualizzato l&#39;errore seguente: *Il consumatore non è autorizzato ad accedere a %resources*.

<u>Passaggi da riprodurre</u>:

1. Crea una nuova integrazione da Admin > **System** > **Integration** > **Add Integration**.
1. Aggiungi l’accesso alle seguenti risorse e attiva l’integrazione:

   * Magento_SharedCatalog::elenco
   * Magento_SharedCatalog::gestisci
   * Magento_Catalog::catalogo

1. Utilizzo dell&#39;accesso all&#39;integrazione: `rest/default/V1/sharedCatalog/1`

<u>Risultati previsti</u>:

Vengono restituiti i dettagli del catalogo condiviso.

<u>Risultati effettivi</u>:

Viene restituito il seguente errore:

```JSON
"message": "The consumer isn't authorized to access %resources.",
"resources": "Magento_SharedCatalog::sharedCatalog"
```

## Applicare la patch

Per applicare singole patch, utilizzare i collegamenti seguenti, a seconda del metodo di distribuzione utilizzato:

* Adobe Commerce o Magento Open Source on-premise: [[!DNL Quality Patches Tool] > Utilizzo](/help/tools/quality-patches-tool/usage.md) nella guida di [!DNL Quality Patches Tool].
* Adobe Commerce su infrastruttura cloud: [Aggiornamenti e patch > Applica patch](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) nella guida Commerce su infrastruttura cloud.

## Lettura correlata

Per ulteriori informazioni sullo strumento Patch di qualità, vedere:

* [È stato rilasciato lo strumento di gestione delle patch di qualità: un nuovo strumento per la gestione automatica delle patch di qualità](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) nella Knowledge Base di supporto.
* [Verifica se la patch è disponibile per il problema di Adobe Commerce utilizzando lo strumento Patch di qualità](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) nella guida di [!DNL Quality Patches Tool].

Per informazioni sulle altre patch disponibili in QPT, fare riferimento a [[!DNL Quality Patches Tool]: Cercare le patch](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=it) nella guida di [!DNL Quality Patches Tool].
