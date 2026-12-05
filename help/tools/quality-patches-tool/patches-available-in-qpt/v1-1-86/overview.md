---
title: 'Panoramica: [!DNL Quality Patches Tool] (QPT) v1.1.86'
description: Questa sottosezione fornisce una descrizione dettagliata dei problemi risolti dalle patch disponibili in [!DNL Quality Patches Tool] (QPT) v1.1.86.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# Panoramica: [!DNL Quality Patches Tool] (QPT) v1.1.86

Questa sottosezione fornisce una descrizione dettagliata dei problemi risolti dalle patch disponibili in [!DNL Quality Patches Tool] (QPT) v1.1.86.

QPT v1.1.86 include le seguenti patch:

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**: è stato risolto il problema per cui l&#39;aggiornamento della pagina durante la creazione di un ordine nell&#39;amministratore aggiunge più volte lo stesso SKU.
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**: è stato risolto il problema che causava la mancata risposta del browser se si visualizzava o si modificava **[!UICONTROL Category Permissions]** per una categoria con molte autorizzazioni.
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**: è stato risolto il problema per cui la visualizzazione o il salvataggio di un RMA nell&#39;amministratore non comporta la visualizzazione del numero RMA nel report **[!UICONTROL Action Logs]**.
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)**: è stato corretto il problema per cui [!DNL GraphQL] query per i prodotti bundle restituiscono i prezzi delle opzioni del bundle globali anziché i prezzi specifici del sito Web quando **[!UICONTROL Catalog Price Scope]** è impostato su **[!UICONTROL Website]**.
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)**: è stato risolto il problema che rallenta notevolmente il caricamento delle pagine quando viene impostata una variabile di ambiente `MAGENTO_DC_*`.
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**: è stato risolto il problema che impediva la visualizzazione del messaggio di disponibilità delle scorte nella pagina del prodotto quando il carrello contiene già la quantità totale disponibile.
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**: è stato risolto il problema che impediva a una regola di merchandising di categoria di combinare le condizioni AND con una condizione che corrispondesse a uno qualsiasi dei diversi valori.
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**: è stato risolto il problema che causava la rimozione di un prodotto incluso in un bundle dal catalogo condiviso di un&#39;azienda e causava un errore nel carrello e durante il pagamento.
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**: è stato risolto il problema che impediva il rendering dell&#39;anteprima di [!DNL Page Builder] quando la cache di **[!UICONTROL Translations]** era disabilitata.
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**: è stato risolto il problema per cui un utente amministratore limitato a siti Web specifici non può eliminare clienti quando un cliente su un altro sito Web ha lo stesso ID dell&#39;utente amministratore.
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**: è stato risolto il problema per cui gli eventi di e-commerce inviati a Google Analytics 4 tramite Google Tag Manager utilizzano il formato Universal Analytics e omettono diversi eventi di checkout.
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**: è stato risolto il problema che causava la visualizzazione dell&#39;errore &quot;Errore di spostamento della categoria&quot; durante lo spostamento di una categoria nella struttura delle categorie oppure la riscrittura di numerosi URL nell&#39;archivio.
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**: è stato risolto il problema che determinava l&#39;accesso infinito di alcune richieste REST API quando la cache dei tipi e degli attributi EAV era disabilitata.
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**: è stato corretto il problema per cui il passaggio da **[!UICONTROL In-Store Delivery]** a un altro metodo di consegna non comporta la cancellazione dell&#39;indirizzo dell&#39;archivio associato dal carrello.
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)**: è stato risolto il problema che impediva la visualizzazione dei prodotti aggiunti a un elenco di richieste di acquisto quando un cliente apre l&#39;elenco fino a quando la cache non viene cancellata.
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)**: è stato risolto il problema per cui l&#39;indicizzatore **[!UICONTROL Catalog Product Permissions]** richiede molto più tempo se **[!UICONTROL Quick Order]** è abilitato in installazioni con molti store e gruppi di clienti.
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**: è stato risolto il problema per cui gli utenti amministratori senza l&#39;autorizzazione **[!UICONTROL Edit Product Status]** visualizzano *null come errore di deprecazione dell&#39;offset dell&#39;array* all&#39;apertura della pagina **[!UICONTROL Add Product]** in PHP 8.5.
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**: è stato risolto il problema che si verificava quando un cliente appena registrato che utilizzava lo stesso indirizzo per la spedizione e la fatturazione al primo ordine visualizzava l&#39;indirizzo elencato due volte durante il successivo pagamento.
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)**: è stato risolto il problema che impediva la creazione di un prodotto configurabile se **[!UICONTROL Enable Frontend Resize]** è impostato su **[!UICONTROL No]**.
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**: è stato risolto il problema che si verificava se i clienti riscontravano un errore durante l&#39;accesso mentre **[!UICONTROL Category Permissions]** era abilitato.
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**: è stato risolto il problema che causava la generazione dell&#39;errore *Avviso: chiave di matrice &quot;apply_to&quot;* non definita durante la creazione di numerose operazioni di importazione dei prodotti.
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)**: è stato risolto il problema che impediva la reindicizzazione del prezzo del prodotto parallelo con l&#39;errore `Fail in child process` quando viene eseguito dopo l&#39;indicizzatore **[!UICONTROL Inventory]** nello stesso processo.
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)**: è stato risolto il problema che consentiva agli utenti amministratori con accesso in sola visualizzazione alle regole di prezzo del carrello di generare o eliminare codici coupon.
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)**: è stato risolto il problema che impediva l&#39;aggiornamento di un segmento del cliente con una condizione **[!UICONTROL Total Number of Orders]** che utilizza l&#39;operatore **[!UICONTROL is not]** e un valore di uno o più errori. Errore: *Operatore sconosciuto specificato*.
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**: è stato risolto il problema che causava la ricezione di e-mail di conferma dell&#39;ordine duplicate da parte dei clienti per lo stesso ordine.

Utilizza il menu a sinistra per passare a una pagina patch specifica.
