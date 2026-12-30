---
title: 'MDVA-38827: i clienti ricevono un errore di spedizione ordine tramite e-mail'
description: 'La patch di MDVA-38827 risolve il problema relativo alla ricezione da parte dei clienti di un''e-mail di spedizione dell''ordine contenente il seguente messaggio di errore: *Si è verificato un errore durante la generazione di questo contenuto*. Questa patch è disponibile quando è installato [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/it/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.0. L''ID della patch è MDVA-38827. Il problema è pianificato per essere risolto in Adobe Commerce 2.4.4.'
feature: Communications, Marketing Tools, Orders, Shipping/Delivery
role: Admin
exl-id: ab522c9c-2983-4c2f-b341-4487bdbee34d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '513'
ht-degree: 0%
---
# MDVA-38827: i clienti ricevono un errore di spedizione ordine tramite e-mail

La patch di MDVA-38827 risolve il problema relativo alla ricezione da parte dei clienti di un&#39;e-mail di spedizione dell&#39;ordine contenente il seguente messaggio di errore: *Si è verificato un errore durante la generazione del contenuto*. Questa patch è disponibile quando è installato [QPT (Quality Patches Tool)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.0. L&#39;ID della patch è MDVA-38827. Il problema è pianificato per essere risolto in Adobe Commerce 2.4.4.

## Prodotti e versioni interessati

**La patch è stata creata per la versione di Adobe Commerce:**

Adobe Commerce sull’infrastruttura cloud 2.4.2-p1

**Compatibile con le versioni di Adobe Commerce:**

Adobe Commerce (tutti i metodi di implementazione) 2.3.3-p1 - 2.4.2-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Quando è selezionata l&#39;opzione Notifica ai clienti tramite posta elettronica per la spedizione, i clienti ricevono un&#39;e-mail contenente il seguente messaggio di errore: *Si è verificato un errore durante la generazione del contenuto*.

<u>Passaggi da riprodurre</u>:

1. Vai a **Marketing** > **Comunicazioni** > **Modelli e-mail** e seleziona **Aggiungi nuovo modello**.
   * Select **Vendite Magento** > **Nuova Spedizione**.
   * Fai clic su **Carica modello**.
   * Aggiungi un nome modello (ad esempio, Modello di spedizione principale) e fai clic su **Salva**.
1. Vai a **Store** > Impostazioni > **Configurazione** > **Vendite** > **E-mail vendite**:
   * Abilita **Commenti spedizione**.
   * Select **Modello di spedizione principale** (fare riferimento alla parte &quot;Aggiungere un nome di modello&quot; del passaggio 1) in Modello e-mail commento spedizione e Modello e-mail commento spedizione per l&#39;ospite.
1. Effettua un ordine. Vai al pannello di amministrazione > **Vendite** > **Ordine**, fai clic su **Visualizza** e spedisci l&#39;ordine.
1. Lo stato dell’ordine passerà da In sospeso a In elaborazione.
1. Fai clic su **Spedizioni** nel menu della barra laterale a sinistra, quindi fai clic su **Visualizza** per visualizzare l&#39;ordine.
1. Aggiungi un commento in **Testo commento** sotto **Cronologia spedizione** e seleziona la casella di controllo **Notifica al cliente via e-mail**.
1. Fare clic su **Invia commento**.

<u>Risultati previsti</u>:

Viene generato un messaggio e-mail di vendita con commenti sulla spedizione.

<u>Risultati effettivi</u>:

Nell&#39;e-mail è stato ricevuto il seguente messaggio di errore: *Si è verificato un errore durante la generazione del contenuto.*

## Applicare la patch

Per applicare singole patch, utilizzare i collegamenti seguenti, a seconda del metodo di distribuzione utilizzato:

* Adobe Commerce o Magento Open Source on-premise: [[!DNL Quality Patches Tool] > Utilizzo](/help/tools/quality-patches-tool/usage.md) nella guida di [!DNL Quality Patches Tool].
* Adobe Commerce su infrastruttura cloud: [Aggiornamenti e patch > Applica patch](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) nella guida Commerce su infrastruttura cloud.

## Lettura correlata

Per ulteriori informazioni sullo strumento Patch di qualità, vedere:

* [È stato rilasciato lo strumento di gestione delle patch di qualità: un nuovo strumento per la gestione automatica delle patch di qualità](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) nella Knowledge Base di supporto.
* [Verifica se la patch è disponibile per il problema di Adobe Commerce utilizzando lo strumento Patch di qualità](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) nella guida di [!DNL Quality Patches Tool].

Per informazioni sulle altre patch disponibili in QPT, fare riferimento a [[!DNL Quality Patches Tool]: Cercare le patch](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=it) nella guida di [!DNL Quality Patches Tool].
