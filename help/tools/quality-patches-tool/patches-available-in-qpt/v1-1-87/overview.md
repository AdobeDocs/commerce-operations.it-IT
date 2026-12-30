---
title: 'Panoramica: [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: Questa sottosezione fornisce una descrizione dettagliata dei problemi risolti dalle patch disponibili in [!DNL Quality Patches Tool] (QPT) v1.1.87.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: fd25b52e440ac2588bf5e7fb56d8bc9f3e236af4
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# Panoramica: [!DNL Quality Patches Tool] (QPT) v1.1.87

Questa sottosezione fornisce una descrizione dettagliata dei problemi risolti dalle patch disponibili in [!DNL Quality Patches Tool] (QPT) v1.1.87.

QPT v1.1.87 include le seguenti patch:

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)**: è stato risolto il problema che causava l&#39;interruzione del funzionamento delle configurazioni legacy di [!DNL Redis], [!DNL Valkey], file e cache L1/L2 dopo l&#39;aggiornamento ad Adobe Commerce 2.4.9.
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**: è stato risolto il problema che impediva l&#39;esportazione di set di dati di grandi dimensioni per il reporting avanzato.
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**: è stato risolto il problema che causava l&#39;annullamento della validità dell&#39;indicizzatore [!DNL Customer Grid] durante la distribuzione anche se la configurazione non era cambiata, causando un&#39;inutile reindicizzazione completa.
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**: è stato risolto il problema per cui il salvataggio di un prodotto per una visualizzazione archivio specifica come utente amministratore con autorizzazioni limitate può disabilitare il prodotto, anche se il suo stato è configurato nell&#39;ambito **[!UICONTROL Global]** e non è stato modificato.
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**: è stato risolto il problema che rallenta l&#39;aggiunta di un prodotto al carrello per i clienti che utilizzano cataloghi condivisi, in particolare nei negozi con cataloghi di prodotti di grandi dimensioni o con molte assegnazioni di cataloghi condivisi.
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**: è stato risolto il problema che poteva causare il mancato funzionamento degli aggiornamenti simultanei delle sottoscrizioni per la stessa tabella di database con deadlock del database o errore *trigger già esistente*.
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**: è stato risolto il problema relativo alla visualizzazione di un errore di deprecazione PHP 8.5 durante la creazione o la modifica di un&#39;aliquota fiscale.
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**: è stato risolto il problema relativo al ripristino degli attributi del cliente con valori predefiniti tramite un aggiornamento parziale dell&#39;account cliente tramite l&#39;API, anche quando tali attributi non sono inclusi nella richiesta.
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**: è stato risolto il problema per cui la mutazione di GraphQL `updateCustomerV2` richiede più tempo per rispondere all&#39;aumento del numero di indirizzi salvati di un cliente, anche quando l&#39;aggiornamento modifica solo un campo dell&#39;account.
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**: è stato risolto il problema che causava la frammentazione non necessaria di **[!UICONTROL Full Page Cache]** da parte dei visitatori guest che corrispondevano a un segmento di clienti.
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**: è stato risolto il problema che generava un errore durante la visualizzazione in anteprima di un modello e-mail con variabili.
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**: sono stati risolti i problemi relativi alla gestione degli URL delle categorie, inclusi i percorsi URL obsoleti di visualizzazione archivio dopo le modifiche della chiave URL, gli aggiornamenti del percorso URL non corretti durante la reimpostazione delle chiavi URL su **[!UICONTROL Use Default Value]**, gli errori durante lo spostamento delle categorie negli archivi con un numero elevato di riscritture URL e i ricalcoli del percorso URL mancanti per le categorie spostate e le relative sottocategorie.
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)**: è stato risolto il problema per cui se si ripristina il valore predefinito di **[!UICONTROL URL Key]** di una categoria padre per una visualizzazione archivio, i percorsi degli URL della sottocategoria vengono ignorati, anche quando corrispondono ai valori utilizzati per tutte le visualizzazioni archivio, a meno che una sottocategoria non disponga di una propria sostituzione della chiave URL.
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)**: è stato risolto il problema che causava la revoca imprevista dei token di accesso attivi del cliente su un sito Web B2B quando le informazioni relative all&#39;account di un cliente non assegnato a un&#39;azienda venivano salvate.
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**: è stato corretto il problema per cui i prezzi dei prodotti GraphQL vengono restituiti senza imposte quando **[!UICONTROL Display Product Prices in Catalog]** e **[!UICONTROL Display Shipping Amount]** sono entrambi impostati su **[!UICONTROL Including Tax]**.
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**: è stato risolto il problema che poteva causare un timeout di attesa del blocco durante l&#39;elaborazione simultanea delle autorizzazioni della categoria durante l&#39;aggiornamento di un catalogo condiviso.
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**: è stato risolto il problema che impediva ai clienti di completare l&#39;estrazione dei prodotti quando **[!UICONTROL Manage Stock]** è disabilitato durante l&#39;elaborazione di ordini simultanei.
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)**: è stato risolto il problema che causava la visualizzazione della tariffa di spedizione originale anziché dell&#39;importo di spedizione di $0,00 negoziato in **[!UICONTROL Order Summary]** per un preventivo negoziabile.
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)**: è stato risolto il problema che causava il rifiuto delle richieste di GraphQL di impostare gli indirizzi di fatturazione o spedizione in un carrello quando il numero di telefono veniva omesso, anche se **[!UICONTROL Show Telephone]** era impostato su *Facoltativo*.
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**: è stato risolto il problema che impediva il passaggio di un indicizzatore da **[!UICONTROL Update on Save]** a **[!UICONTROL Update by Schedule]** e causava l&#39;errore di mancanza di una tabella del log delle modifiche richiesta.
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)**: è stato risolto il problema che impediva alla mutazione GraphQL `updateCustomerV2` di salvare i valori degli attributi personalizzati del cliente per i clienti su siti Web non predefiniti quando l&#39;intestazione `X-Adobe-Company` è inclusa nella richiesta.
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**: è stato risolto il problema relativo alla lentezza con cui le operazioni del carrello GraphQL rispondono nei negozi che hanno molti segmenti di clienti e sconti delle regole di prezzo del carrello basati sui segmenti di clienti e non vengono aggiornati quando i prodotti qualificati vengono aggiunti o rimossi dal carrello.
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**: è stato corretto il problema per cui le virgolette persistenti scadute non vengono cancellate durante l&#39;esecuzione del processo cron `persistent_clear_expired`.
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**: è stato risolto il problema relativo a una regola del prezzo di catalogo che riduce il prezzo di un prodotto a zero quando l&#39;attributo di un prodotto è esplicitamente vuoto per la visualizzazione dello store.
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)**: è stato risolto il problema che impediva alle varianti di prodotto configurabili di ricevere tutti gli sconti corrispondenti della regola del prezzo di catalogo quando le regole hanno priorità uguali.
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**: è stato risolto il problema che impediva la cancellazione di alcune prenotazioni di magazzino in caso di errore durante l&#39;inserimento dell&#39;ordine.
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**: risolve il problema che consente di aggiungere al carrello e acquistare prodotti non assegnati al sito Web corrente.

Utilizza il menu a sinistra per passare a una pagina patch specifica.
