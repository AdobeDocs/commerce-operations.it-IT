---
title: 'ACSD-52736: [!UICONTROL Cart Price Rule] non funziona come previsto'
description: Applicare la patch ACSD-52736 per risolvere il problema di Adobe Commerce in cui un [!UICONTROL Cart Price Rule] che include i requisiti per la quantità di prodotto configurabile non funziona come previsto.
feature: Shopping Cart, Products
role: Admin, Developer
exl-id: 80c3b14e-62ce-4cfc-b1ff-968e70e3a6f8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-52736: [!UICONTROL Cart Price Rule] non funziona come previsto

La patch ACSD-52736 risolve il problema che causa il mancato funzionamento di [!UICONTROL Cart Price Rule] che include i requisiti per la quantità di prodotto configurabile. Questa patch è disponibile quando è installato [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.36. L’ID della patch è ACSD-52736. Il problema è stato risolto in Adobe Commerce 2.4.6.

## Prodotti e versioni interessati

**La patch è stata creata per la versione di Adobe Commerce:**

* Adobe Commerce (tutti i metodi di implementazione) 2.4.5-p1

**Compatibile con le versioni di Adobe Commerce:**

* Adobe Commerce (tutti i metodi di implementazione) 2.3.7 - 2.4.5-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Un [!UICONTROL Cart Price Rule] che include i requisiti per la quantità di prodotto configurabile non funziona come previsto.

<u>Passaggi da riprodurre</u>:

1. Crea una regola carrello:
   * [!UICONTROL Apply] = percentuale di sconto sul prezzo del prodotto
   * [!UICONTROL Discount Amount] = 60
   * [!UICONTROL Maximum Qty Discount is Applied to] = 1
   * [!UICONTROL Discount Qty Step (Buy X)] = 1
   * Applica la regola solo agli articoli del carrello che soddisfano le seguenti condizioni: La quantità nel carrello è 1
2. Aggiungi al carrello un prodotto con [!UICONTROL Qty] = 2.
3. Controlla i prezzi del carrello.

<u>Risultati previsti</u>:

La regola non viene applicata perché la quantità dei prodotti nel carrello è *2*.

<u>Risultati effettivi</u>:

Viene applicato lo sconto.

<u> Passaggi aggiuntivi richiesti dopo l&#39;installazione della patch</u>:

Dopo aver applicato la patch, è necessario rimuovere e aggiungere nuovamente le condizioni della regola del carrello che utilizzano l&#39;attributo *Quantità*.

## Applicare la patch

Per applicare singole patch, utilizzare i collegamenti seguenti, a seconda del metodo di distribuzione utilizzato:

* Adobe Commerce o Magento Open Source on-premise: [[!DNL Quality Patches Tool] > Utilizzo](/help/tools/quality-patches-tool/usage.md) nella guida di [!DNL Quality Patches Tool].
* Adobe Commerce su infrastruttura cloud: [Aggiornamenti e patch > Applica patch](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) nella guida Commerce su infrastruttura cloud.

## Lettura correlata

Per ulteriori informazioni su [!DNL Quality Patches Tool], vedere:

* [[!DNL Quality Patches Tool] rilasciato: nuovo strumento per la gestione automatica delle patch di qualità](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) nella Knowledge Base di supporto.
* [Verifica se la patch è disponibile per il problema di Adobe Commerce utilizzando  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) nella guida di [!UICONTROL Quality Patches Tool].


Per informazioni sulle altre patch disponibili in QPT, fare riferimento a [[!DNL Quality Patches Tool]: Cercare le patch](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=it) nella guida di [!DNL Quality Patches Tool].
