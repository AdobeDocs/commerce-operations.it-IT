---
title: Note sulla versione dello strumento Patch di qualità v1.0.3-1.0.26
description: Scopri le patch disponibili per Adobe Commerce e i problemi che risolvono.
type: Troubleshooting
autotag-review: '2026-05-29T17:40:45.034Z'
TQID: 'https://experienceleague.adobe.com/HHiR-UPHRK-dZCKE9L6H1bfm4hykrOgYsBm-XJv8zyE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 869b216eb9aa41d61dccc2c4cfa2cb65e24212dc
workflow-type: tm+mt
source-wordcount: '5402'
ht-degree: 0%
---
# Note sulla versione dello strumento Patch di qualità v1.0.3-1.0.26

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) distribuisce singole patch sviluppate da Adobe e dalla community Magento Open Source. Consente di applicare, ripristinare e visualizzare informazioni generali su tutte le singole patch disponibili per la versione installata di Adobe Commerce. Puoi applicare patch ai progetti Adobe Commerce e Magento Open Source indipendentemente da chi ha sviluppato la patch. Ad esempio, puoi applicare ai progetti Adobe Commerce una patch sviluppata dalla community.

>[!INFO]
>
>Per istruzioni sull&#39;applicazione di patch ai progetti Adobe Commerce, consulta [Applicare patch](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=it#apply-individual-patches). Vedere [[!DNL Quality Patches Tool]: Cercare le patch](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=it) nella Guida all&#39;aggiornamento software per esaminare l&#39;elenco completo delle patch rilasciate.

>[!INFO]
>
>Per informazioni su [!DNL quality patches] creato dalla community per Magento Open Source, consulta le [note sulla versione](https://github.com/magento/quality-patches/blob/master/community-release-notes.md).

## v1.0.26 {#v1-0-26}

* **MDVA-38468** (*per Adobe Commerce >=2.3.2 &lt;=2.3.5-p2*) - Corregge l&#39;errore durante il salvataggio delle pagine CMS: *Esiste già un elemento con lo stesso ID PAGE_ID*.
* **MDVA-34680** (*per Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;2.4.3*) - Corregge il problema per cui l’ora di creazione dell’account cliente non viene filtrata correttamente nella griglia clienti.
* **MDVA-37068** (*per Adobe Commerce >=2.3.1 &lt;2.4.4*) - Corregge il problema di visualizzazione dell&#39;aliquota non corretta quando il carrello contiene solo prodotti virtuali.
* **MDVA-38608** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge il problema se le tabelle temporanee non vengono eliminate quando la reindicizzazione non viene completata correttamente.
* **MDVA-38308** (*per Adobe Commerce >=2.3.5 &lt;=2.3.6-p1 || >=2,4,0 &lt;=2,4,1-p1 || >=2.4.2 &lt;2.4.4*) - Corregge i problemi relativi all&#39;aggiunta di [!DNL Vimeo] video ai prodotti.

## v1.0.25 {#v1-0-25}

* **MDVA-37916** (*per Adobe Commerce >=2.3.6 &lt;2.4.3*) - Corregge il problema per cui il cliente non viene portato alla pagina di conferma del pagamento quando si utilizza il metodo [!DNL Paypal Payment Advanced].
* **MDVA-37082** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Risolve il problema durante il salvataggio delle scorte personalizzate di prodotti raggruppati causando la visualizzazione del prodotto esaurito nel front-end.
* **MDVA-36572** (*per Adobe Commerce >=2.3.5 &lt;2.4.3*) - Corregge il problema se gli aggiornamenti delle note di credito non causano più aggiornamenti duplicati della prenotazione prodotti nel database.
* **MDVA-38132** (*per Adobe Commerce >=2.3.3 &lt;2.4.3*) - Corregge il problema quando il pannello di amministrazione non è raggiungibile a causa di un errore *di troppi reindirizzamenti*.
* **MDVA-38270** (*per Adobe Commerce >=2.4.1 &lt;2.4.3*) - Risolve il problema relativo alle informazioni mancanti sulla gift card nel totale dell&#39;ordine in GraphQL.

## v1.0.24 {#v1-0-24}

* **MDVA-37779** (*per Adobe Commerce >=2.4.2 &lt;=2.4.4*): è stato risolto il problema relativo all&#39;aggiunta di un prodotto configurabile al carrello tramite GraphQL quando l&#39;ID del sito Web non coincide con l&#39;ID dello store.
* **MDVA-36832** (*per Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*) - Risolve il problema relativo alla presenza di immagini duplicate nelle pagine con larghezza di visualizzazione di 768 px.
* **MDVA-37874** (*per Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;=2.4.2-p1*) - Corregge il problema per cui *L&#39;importo dello sconto fisso per l&#39;intero carrello* non viene applicato correttamente a un prodotto bundle contenente più di un&#39;opzione.
* **MDVA-37913** (*per Adobe Commerce >=2.3.0 &lt;=2.4.0-p1*) - Corregge il problema della scomparsa dei collegamenti scaricabili se il prodotto scaricabile viene aggiornato tramite API.
* **MDVA-34330** (*per Adobe Commerce >=2.3.1 &lt;=2.4.2-p1*) - Corregge il problema per cui gli ordini nella griglia Ordini non vengono filtrati in base al fuso orario dell&#39;amministratore.

## v1.0.23 {#v1-0-23}

* **MDVA-37478** (*per Adobe Commerce >=2.3.0 &lt;=2.3.7*) - Corregge il problema a causa del quale Adobe Commerce genera un errore durante la creazione di una fattura parziale per gli ordini effettuati con il metodo di pagamento *Pagamento in conto* tramite API REST.
* **MDVA-37362** (*per Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*) - Corregge il problema per cui i valori delle opzioni di prodotto configurabili e gli attributi della variante erano vuoti nella risposta di GraphQL.
* **MDVA-37288** (*per Adobe Commerce 2.4.2*) - Corregge il problema relativo alla restituzione di prezzi di livello errati dopo la richiesta GraphQL.
* **MDVA-37225** (*per Adobe Commerce >=2.4.1 &lt;=2.4.2-p1*) - Corregge il problema di blocco del processo di caricamento durante la creazione rapida degli ordini quando è presente un valore intero negli SKU importati.
* **MDVA-37224** (*per Adobe Commerce >=2.3.3 &lt;=2.4.2-p1*) - Corregge il problema che impedisce ai clienti di pagare un preventivo negoziabile con [!DNL PayFlow Pro] con un altro prodotto nel carrello.
* **MDVA-36286** (*per Adobe Commerce >=2.3.6 &lt;=2.4.2-p1*) - Corregge il problema relativo all&#39;interruzione dell&#39;anteprima del widget prodotti Page Builder se lo stesso SKU ha una posizione diversa nelle sottocategorie.
* **MDVA-30186** (*per Adobe Commerce >=2.3.4 &lt;=2.3.5-p2, >=2.4.0 &lt;=2.4.0-p1, >=2.4.2 &lt;=2.4.2-p1*) - Corregge il problema in cui le opzioni attributo sono ordinate in base al valore dell&#39;opzione invece del conteggio degli elementi attributo nella risposta di GraphQL.

## v1.0.22 {#v1-0-22}

* **MDVA-36718** (*per Adobe Commerce >=2.3.0 &lt;=2.4.2*) - Corregge il problema se le vecchie opzioni personalizzate rimangono dopo essere state modificate tramite API.
* **MDVA-35773** (*per Adobe Commerce >=2.3.6 &lt;=2.3.6-p1 || >=2.4.1 &lt;=2.4.2*) - Risolve il problema che impediva la visualizzazione del totale complessivo come zero sulla fattura per gli ordini con sconto del 100%.
* **MDVA-36833** (*per Adobe Commerce 2.4.2*): è stato risolto il problema che causava la visualizzazione di numeri casuali di prodotti per pagina nei risultati di ricerca dopo l&#39;esclusione di alcuni prodotti dal catalogo condiviso.
* **MDVA-37182** (*per Adobe Commerce >=2.4.1 &lt;=2.4.2*) - Corregge il problema relativo all&#39;ottenimento di risultati di ricerca non corretti in [!DNL Elasticsearch] versione 6 e versione 7.
* **MDVA-36253** (*per Adobe Commerce >=2.4.0 &lt;=2.4.1-p1*) - Corregge il problema di visualizzazione del subtotale errato nel mini carrello dopo l&#39;eliminazione dell&#39;elemento.
* **MDVA-36853** (*per Adobe Commerce 2.4.2*) - Corregge il problema senza che vengano visualizzate immagini durante il caricamento di raccolte multimediali di grandi dimensioni.

## v1.0.21 {#v1-0-21}

* **MDVA-34665** (*per Adobe Commerce >=2.3.4 &lt;=2.3.4-p2*) - Corregge il problema relativo a prodotti in bundle mancanti nelle pagine delle categorie.
* **MDVA-36615** (*per Adobe Commerce 2.4.2*) - Corregge il problema relativo al numero di prodotti errato nella griglia di prodotti Admin.
* **MDVA-36464** (*per Adobe Commerce >=2.4.0 &lt;=2.4.2*): è stato risolto il problema che impediva il funzionamento della configurazione della notifica e-mail a livello di visualizzazione archivio.
* **MDVA-36138** (*per Adobe Commerce ^2.3.2*) - Corregge il problema che causa la mancata rettifica del prezzo di spedizione e la visualizzazione del prezzo di spedizione completo ai clienti se non tutti gli articoli nel carrello sono idonei per la regola del carrello di spedizione gratuito.
* **MDVA-36424** (*per Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 || >=2.0.0 &lt;2.2.0*) - Corregge il problema per cui le immagini multimediali allegate agli elementi del Page Builder scompaiono quando il contenuto viene modificato ripetutamente, se l’URL di base del back-end è diverso dall’URL di base della vetrina.
* **MDVA-35984** (*per Adobe Commerce ^2.4.0*) - Corregge il problema relativo alla quantità di prodotto e alla quantità vendibile errate dopo la creazione di più spedizioni simultanee per lo stesso prodotto.

## v1.0.20 {#v1-0-20}

* **MDVA-36170** (*per Adobe Commerce >=2.3.4 &lt;2.4.2*) - Questo risolve il problema se la query GraphQL non viene memorizzata in cache utilizzando il tag cache delle categorie.
* **MDVA-33168** (*per Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corregge il problema quando si aggiorna un attributo di prodotto tramite API. Tutti gli altri attributi vengono modificati in un valore vuoto.
* **MDVA-19640** (*per Adobe Commerce >=2.3.0*) - Corregge il problema se [!DNL Advanced Reporting] non visualizza alcun dato.
* **MDVA-11189** (*per Adobe Commerce >=2.3.0 &lt;2.3.5*) - Risolve il problema quando, dopo l&#39;importazione di un file CSV per aggiornare le scorte di prodotto, le righe della tabella `cataloginventory_stock` vengono eliminate.
* **MDVA-26639** (*per Adobe Commerce >=2.3.3-p1 &lt;2.3.6*) - Corregge il problema per cui se viene creato un nuovo modello e-mail di conferma dell&#39;ordine, gli elementi dell&#39;ordine non sono presenti nell&#39;e-mail dell&#39;ordine.
* **MDVA-15546** (*per Adobe Commerce >=2.3.0*) - Corregge il problema per cui dopo la creazione di un ordine nel registro eccezioni viene visualizzato un errore *Column entity_id where clause is ambiguous*.
* **MDVA-21095** (*per Adobe Commerce >=2.3.0 &lt;2.3.5*) - Corregge il problema quando una query `INSERT INTO search_tmp` non termina dopo l&#39;aggiornamento di massa del valore dell&#39;attributo.
* **MDVA-23845** (*per Adobe Commerce >=2.3.2-p2 &lt;2.3.5*) - Corregge il problema che impedisce la visualizzazione in anteprima dei modelli di posta elettronica dopo l&#39;abilitazione della minimizzazione di JavaScript.
* **MDVA-22026** (*per Adobe Commerce >=2.3.2 &lt;2.3.4*) - Risolve il problema che impediva l&#39;importazione di prodotti da file CSV, incluse immagini da URL esterni.
* **MDVA-22383** (*per Adobe Commerce >=2.3.0 &lt;2.3.4*) - Corregge il problema relativo ai tempi lunghi per il salvataggio di un prodotto e alle interruzioni di pagina.
* **MC-41359** (*per Adobe Commerce >=2.3.6-p1 &lt;2.3.7, >=2.4.2 &lt;2.4.3*) - Corregge il problema delle impostazioni errate dei parametri dei cookie SameSite.

## v1.0.19 {#v1-0-19}

* **MDVA-33614** (*per Adobe Commerce 2.4.1*) - Corregge il problema che causa il seguente errore: *Si è verificato un errore durante l&#39;avvio di Page Builder. Contattare il supporto tecnico.*
* **MDVA-35356** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge il problema relativo alla restituzione del credito dell&#39;archivio non corretta dopo l&#39;annullamento dell&#39;ordine parzialmente fatturato.
* **MDVA-33289** (*per Adobe Commerce >=2.4.0 &lt;2.4.3*) - Corregge il problema di visualizzazione del codice JavaScript non elaborato nell&#39;interfaccia utente degli indirizzi di fatturazione durante l&#39;estrazione se [!DNL Google Tag Manager] è abilitato.
* **MDVA-35982** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge il problema per cui gli utenti amministratori limitati a un sito Web specifico non possono creare una spedizione per l&#39;ordine effettuato sullo stesso sito Web.
* **MDVA-35155** (*per Adobe Commerce >=2.3.0 &lt;2.3.6*) - Corregge il problema relativo all&#39;impossibilità di acquistare un prodotto bundle se il titolo dell&#39;opzione è stato modificato.
* **MDVA-35910** (*per Adobe Commerce >=2.4.1 &lt;2.4.3*): è stato risolto il problema che impediva la creazione di un nuovo account cliente dopo la disattivazione della funzionalità Accesso come cliente.
* **MDVA-34474** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge il problema relativo all&#39;aggiunta di un prodotto all&#39;elenco delle richieste di acquisto tramite l&#39;API.
* **MDVA-34591** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Risolve il problema con un calcolo errato dello sconto della regola del carrello per *Sconto Qtà massimo applicato a* e *Passaggio Qtà sconto (Acquista X)*.
* **MDVA-33704** (*per Adobe Commerce >=2.4.0 &lt;2.4.3*) - Risolve il problema che impediva la visualizzazione dell&#39;opzione di spedizione *In store pickup*, anche se configurata per essere disponibile.
* **MDVA-34928** (*per Adobe Commerce >=2.3.5 &lt;2.3.5-p2*) - Corregge il problema della visualizzazione indefinita del caricatore di pagine dopo la rimozione del credito del negozio dal pagamento.
* **MDVA-35254** (*per Adobe Commerce >=2.3.1 &lt;2.4.3*) - Corregge i problemi con CAPTCHA durante l&#39;estrazione.
* **MDVA-35569** (*per Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corregge il problema per cui il campo *imposte sui prodotti fisse* non viene popolato nella risposta di GraphQL quando viene specificato lo stato.
* **MDVA-35847** (*per Adobe Commerce >=2.4.1 &lt;2.4.3*) - Corregge il problema B2B, in cui il modulo Utenti società non funziona se viene utilizzato un attributo cliente personalizzato.
* **MDVA-31307** (*per Adobe Commerce >=2.4.0 &lt;2.4.2*) - Corregge il problema di *memoria insufficiente* in alcune categorie a causa di problemi con l&#39;inserimento di CSP dinamici nella whitelist per i blocchi memorizzati nella cache.

## v1.0.18 {#v1-0-18}

* **MDVA-32655** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge lo stato errato del messaggio *in corso* nel messaggio *completo* corretto per il consumatore `quoteItemCleaner` dopo l&#39;eliminazione di diversi prodotti.
* **MDVA-34102** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge se la quantità di scorte predefinite è zero per i prodotti disabilitati nella griglia di prodotto e nelle pagine Modifica prodotto nell&#39;area Amministrazione.
* **MDVA-35286** (*per Adobe Commerce >=2.4.0 &lt;2.4.2*) - Corregge il problema relativo a un errore che si verifica se un cliente ha raggruppato prodotti nel carrello e passa dal pagamento di più indirizzi al pagamento di Onepage.
* **MDVA-35312** (*per Adobe Commerce >=2.4.1-p1 &lt;2.4.2*) - Corregge il codice di risposta 500 quando una richiesta GraphQL vuota.
* **MDVA-34189** (*per Adobe Commerce >=2.3.4 &lt;2.4.3*) - Corregge il timeout di 503 primi byte nelle query [!DNL Visual Merchandiser] durante il caricamento della pagina Categoria amministratore.
* **MDVA-34695** (*per Adobe Commerce >=2.3.0 &lt;2.4.1*) - Corregge i valori negativi `children_count` dopo l&#39;eliminazione delle categorie.

## v1.0.17 {#v1-0-17}

* **MDVA-34012** (*per Adobe Commerce >=2.3.1 &lt;2.4.3*) - Corregge il problema per cui la casella di controllo *Usa valore predefinito* viene deselezionata dopo l&#39;applicazione delle modifiche pianificate. Il problema viene visualizzato quando le modifiche pianificate non sono più in vigore.
* **MDVA-35064** (*per Adobe Commerce >=2.3.3 &lt;2.4.3*) - Corregge il problema per cui non vengono generate riscritture URL per prodotti configurabili creati tramite API.
* **MDVA-34943** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema in cui l&#39;ordine rapido memorizza nella cache gli SKU immessi in precedenza.
* **MDVA-35197** (*per Adobe Commerce >=2.3.5 &lt;2.4.0*) - Risolve il problema relativo alla presenza di un errore durante l&#39;aggiunta al carrello con GraphQL se i prodotti aggiunti in precedenza non sono più disponibili.
* **MDVA-34850** (*per Adobe Commerce >=2.3.1 &lt;2.4.0*) - Corregge il problema per cui le opzioni esaurite di un prodotto configurabile non vengono visualizzate invece di essere visualizzate come barrate.
* **MDVA-34867** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge il problema che impedisce il salvataggio dei valori per un campo condizione impostato per un aggiornamento pianificato.
* **MDVA-35092** (*per Adobe Commerce >=2.3.5 &lt;2.4.3*) - Corregge il problema che impediva agli utenti di aggiungere [!DNL Vimeo] video a causa dell&#39;API [!DNL Vimeo] obsoleta.

## v1.0.16 {#v1-0-16}

* **MDVA-33453** (*per Adobe Commerce >=2.3.6 &lt;2.4.3*) - Corregge il problema relativo all&#39;anteprima del tipo di contenuto Prodotti Page Builder se i prodotti corrispondenti hanno prezzi diversi per ciascun sito Web.
* **MDVA-32634** (*per Adobe Commerce ^2.3.1*) - Corregge il problema per cui `url_path` della categoria assegnata a tutti gli archivi rimane invariato dopo lo spostamento della categoria nella gerarchia.
* **MDVA-33344** (*per Adobe Commerce ^2.3.0*): è stato risolto il problema che causava l&#39;utilizzo dell&#39;ID del set di attributi predefiniti dell&#39;entità `rma_item` hardcoded invece del valore del database.
* **MDVA-34192** (*per Adobe Commerce >=2.3.4 &lt;2.4.3*) - Risolve il problema dell&#39;impossibilità di modificare o specificare la data di nascita del cliente nel formato gg/mm/aaaa.
* **MDVA-34847** (*per Adobe Commerce ^2.3.0*) - Corregge la conversione del tipo ID archivio in numero intero per la condizione SQL nelle raccolte amministratore per l&#39;utente amministratore con autorizzazioni personalizzate.
* **MDVA-34886** (*per Adobe Commerce ^2.3.2*) - Corregge il problema per cui la ricerca non restituisce risultati se l&#39;attributo di prodotto *weight* è configurato come ricercabile.

## v1.0.15 {#v1-0-15}

* **MDVA-33559** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge il problema del pagamento [!DNL PayPal Payflow Pro] non riuscito con errore di formato dell&#39;elenco di parametri di reindirizzamento.
* **MDVA-34023** (*per Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corregge il problema per cui l&#39;errore *Nessuna entità con addressId* viene visualizzata in modo casuale nei browser dei visitatori.
* **MDVA-32759** (*per Adobe Commerce >=2.3.1 &lt;2.4.3 con estensione B2B*) - Corregge il problema di eliminazione dei prezzi dei livelli esistenti nei cataloghi condivisi.
* **MDVA-33482** (*per Adobe Commerce ^2.3.5*) - Corregge il problema per cui la generazione di una nota di accredito a fronte di una fattura parziale determina l&#39;applicazione di un&#39;imposta per l&#39;ordine totale anziché l&#39;imposta per la fattura parziale.
* **MDVA-33393** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge l&#39;errore *Il countryId fornito non esiste*.
* **MDVA-33632** (*per Adobe Commerce >=2.3.0 &lt;2.3.7*) - Corregge l&#39;errore relativo al messaggio di eccezione *Il prodotto è esaurito* che viene ora visualizzato a un utente amministratore quando tenta di riordinare un prodotto esaurito.
* **MDVA-34469** (*per Adobe Commerce >=2.4.1 &lt;2.4.2*) - Corregge il problema di errore delle mutazioni GraphQL nel carrello di un cliente quando si utilizzano più visualizzazioni archivio.
* **MDVA-33976** (*per Adobe Commerce >=2.3.0 &lt;2.3.7*): è stato risolto il problema che causava la visualizzazione esaurita del prodotto bundle nella vetrina dopo la rimozione della seconda opzione dal prodotto bundle.
* **MDVA-33894** (*per Adobe Commerce >=2.4.0 &lt;2.4.1 con estensione B2B*): sono stati risolti diversi problemi relativi alla funzionalità Ordine rapido, tra cui l&#39;aggiunta e la rimozione di più prodotti e la distinzione tra maiuscole e minuscole per gli SKU.
* **MDVA-27664** (*per Adobe Commerce >=2.3.4 &lt;2.3.6*) - Corregge il problema nel modulo di registrazione del cliente causando la visualizzazione di un errore: *ERRORE - La data di nascita non deve essere successiva alla data odierna.*
* **MDVA-33970** (*per Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corregge il problema relativo al segno di valuta errato nella nota di credito quando l&#39;ambito dell&#39;attributo price è impostato su sito Web.
* **MDVA-33992** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema della visualizzazione errata dei prezzi speciali B2B durante il pagamento.
* **MDVA-34100** (*per Adobe Commerce >=2.3.4 &lt;2.4.2 con estensione B2B*) - Risolve il problema che impediva la creazione di un account aziendale dalla pagina della struttura della società.

## v1.0.14 {#v1-0-14}

* **MDVA-31969** (*per Adobe Commerce >=2.3.3 &lt;2.3.5, >=2.4.0 &lt;2.4.2*) - Risolve il problema relativo alle immagini duplicate dopo l&#39;importazione del prodotto da un file CSV.
* **MDVA-33382** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*): sono stati risolti i problemi di invalidazione degli indicizzatori dopo la rimozione dei prodotti da una categoria.
* **MDVA-28511** (*per Adobe Commerce >=2.3.5 &lt;2.3.6*) - Corregge il problema per cui non è possibile completare l&#39;estrazione di [!DNL PayPal] se il campo Nome contiene determinati caratteri (ad esempio lettere maiuscole accentate).
* **MDVA-31519** (*per Adobe Commerce >=2.3.5 &lt;2.3.6*) - Corregge il problema dei timeout di attesa durante il pagamento quando viene utilizzata una regola di vendita a livello di sito.
* **MDVA-33281** (*per Adobe Commerce >=2.3.4 &lt;2.3.6*) - Corregge il problema relativo a un errore irreversibile in `inventory:reservation:list-inconsistencies` a causa di un tipo di parametro SKU errato.
* **MDVA-24201** (*per Adobe Commerce >=2.3.0 &lt;2.3.5*) - Corregge il problema per cui i prezzi non riflettono la regola del prezzo del carrello pianificato fino alla reindicizzazione manuale.
* **MDVA-32694** (*per Adobe Commerce >=2.3.0 &lt;2.3.6 || >= 2.4.0 &lt;2.4.2*) - Corregge il problema per cui un utente amministratore non può aggiungere un prodotto a un preventivo negoziabile se è correlato a un archivio non predefinito.
* **MDVA-33516** (*per Adobe Commerce >=2.3.0 &lt;2.3.6*) - Risolve il problema che causava un errore durante la modifica di un prodotto bundle in un elenco di richieste di acquisto.
* **MDVA-33975** (*per Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corregge diversi problemi relativi al calcolo dei prezzi nelle richieste GraphQL.

## v1.0.13 {#v1-0-13}

* **MDVA-30858** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema con [!DNL PayPal] rapporti di liquidazione non disponibili in **Rapporti** > **Vendite** > **[!DNL PayPal]** liquidazione come previsto.
* **MCP-87** (*per Adobe Commerce >=2.3.1 &lt;2.4.2*) - È stato migliorato il tempo di indicizzazione per gli indicizzatori di prodotti e azioni per i profili di grandi dimensioni.
* **MDVA-33106** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema di cancellazione delle modifiche del prodotto ripianificate dopo l&#39;esecuzione del comando cron `run`.
* **MDVA-19391** (*per Adobe Commerce >=2.3.0 &lt;2.3.5*) - Corregge il problema per cui `analytics_collect_data` genera un errore a causa di record di descrizione NULL nella tabella `catalog_category_entity_text`.
* **MDVA-20376** (*per Adobe Commerce >=2.3.2 &lt;2.3.4*) - Corregge il problema con *Nessuna entità di questo tipo con customerId = 1* errore in `exception.log` per i clienti connessi dopo il posizionamento dell&#39;ordine.
* **MDVA-23764** (*per Adobe Commerce >=2.3.2 &lt;2.3.5*) - Corregge il bug in `JsFooterPlugin.php` che influisce sulla visualizzazione dei blocchi dinamici.
* **MDVA-13203** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui dopo una reindicizzazione completa viene visualizzato l&#39;errore *Violazione del vincolo di integrità search_tmp_ table*.
* **MDVA-23426** (*per Adobe Commerce >=2.3.3 &lt;2.3.5*) - Corregge il problema per cui le e-mail di notifica inviate da Adobe Commerce contengono un corpo vuoto e il contenuto viene aggiunto come allegato.
* **MDVA-22150** (*per Adobe Commerce >=2.3.1 &lt;2.3.4*) - Corregge il problema per cui i clienti con un prodotto configurabile nel carrello e un coupon applicato non possono accedere se tale prodotto configurabile è disabilitato in Amministrazione.
* **MDVA-32545** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui le fatture non vengono inviate automaticamente durante la creazione di ordini dall&#39;amministratore.
* **MDVA-32714** (*per Adobe Commerce >=2.3.4 &lt;2.4.1*) - Corregge il problema per cui il prezzo del gruppo di clienti non funziona nella query del prodotto GraphQL.

## v1.0.12 {#v1-0-12}

* **MDVA-31399** (*per Adobe Commerce >=2.3.2 &lt;2.4.2*) - Aggiunge il *Subtotale (incluso Imposta)* opzione per le condizioni della regola di prezzo.
* **MDVA-31236** (*per Adobe Commerce >=2.4.0 &lt;2.4.2*) - Corregge il problema per cui gli amministratori con accesso alle risorse personalizzate non sono in grado di configurare 2FA o di accedere.
* **MDVA-30845** (*per Adobe Commerce >=2.3.5 &lt;2.3.7*) - Corregge il problema per cui *Non sono disponibili preventivi per questo ordine al momento* viene visualizzato un errore se non si riesce a connettersi a UPS XML/USPS/DHL e non è disponibile alcun altro metodo di spedizione.
* **MDVA-32133** (*per Adobe Commerce >=2.4.0 &lt;2.4.1*) - Corregge il problema di mancato caricamento della raccolta multimediale da Page Builder in alcuni casi.
* **MDVA-12304** (*per Adobe Commerce >=2.3.0*) - Aumenta il numero massimo di cookie da 50 a 200.
* **MDVA-32632** (*per Adobe Commerce >=2.3.2 &lt;2.3.5*) - Corregge il problema per cui gli ordini vengono visualizzati nel sistema di pagamento, ma non in Adobe Commerce.
* **MDVA-32449** (*per Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || >=2.4.1 &lt;2.4.2 con estensione B2B*) - Risolve il problema relativo al caricamento molto lento della cronologia degli ordini o al mancato caricamento di tale cronologia.
* **MDVA-32739** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui l&#39;attivazione delle notifiche e-mail asincrone invia le e-mail di vendita precedenti.

## v1.0.11 {#v1-0-11}

* **MC-38509** (*per Adobe Commerce 2.3.6, 2.4.1*) - Corregge il problema per cui il pulsante *Crea account* rimane disabilitato dopo la correzione di dati non validi nel modulo *Crea nuovo account cliente*.
* **MDVA-31006** (*per Adobe Commerce 2.3.0, 2.3.1*): è stato risolto il problema relativo alla visualizzazione di ordini duplicati dopo l&#39;invio di un ordine tramite il pagamento di [!DNL Paypal Express].
* **MDVA-25602** (*per Adobe Commerce 2.3.0*) - È stato risolto un problema con il metodo di pagamento [!DNL PayPal Payflow Pro] e i cookie vengono trattati come `SameSite=Lax` per impostazione predefinita nel browser Chrome 80 e la risposta API viene reindirizzata alla pagina di accesso del cliente.

## v1.0.10 {#v1-0-10}

Correzioni minori per le versioni patch

## v1.0.9 {#v1-0-9}

* **MDVA-31363** (*per Adobe Commerce >=2.3.2 &lt;2.4.2*) - Corregge il problema per cui la regola prezzo carrello con coupon non viene applicata tramite GraphQL quando viene utilizzata l&#39;azione *Sconto importo fisso per intero carrello*.
* **MDVA-30889** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema relativo a un errore che si verifica dopo la fatturazione di un bundle con prodotti virtuali e semplici come opzioni.
* **MDVA-31791** (*per Adobe Commerce >=2.3.4 &lt;2.3.5*) - Migliora le prestazioni della pagina di prodotto nei casi in cui vengono utilizzati regole di destinazione o prodotti collegati.
* **MDVA-31168** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*): è stato risolto il problema che impediva la visualizzazione del file CSV di esportazione del prodotto e causava un errore di allocazione della memoria.
* **MDVA-32313** (*per Adobe Commerce >=2.3.0 &lt;2.3.4*) - Corregge il problema relativo all&#39;aggiunta di prodotti configurabili alla lista dei desideri con opzioni di configurazione errate.
* **MDVA-31759** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui i prodotti non vengono aggiornati con i valori degli attributi *dropdown* e *textarea* durante l&#39;importazione CSV.
* **MDVA-32012** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui i codici postali in Corea e Argentina non possono essere convalidati.
* **MDVA-31640** (*per Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) - Risolve il problema che impediva l’aggiornamento di un prezzo speciale tramite l’API REST.
* **MDVA-28651** (*per Adobe Commerce >=2.3.0 &lt;2.3.6 || >2.4.0 con estensione B2B*) - Corregge il problema relativo alle prestazioni in caso di problemi nel caricamento di preventivi negoziabili tramite API REST.

## v1.0.8 {#v1-0-8}

* **MDVA-31242** (*per Adobe Commerce >=2.3.0 &lt;2.4.1 con estensione B2B*) - Corregge il problema di visualizzazione del segno di valuta errato nella griglia della nota di credito.
* **MDVA-31295** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui i punti premio non vengono calcolati al completamento di un ordine parziale e gli elementi vengono tassati.
* **MDVA-30112** (*per Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corregge il problema per cui se il numero di ordini supera il valore *bunch-size*, Adobe Commerce considera incoerenze gli ordini con stato *pending*.
* **MDVA-31150** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui i saldi delle carte di credito e delle carte regalo del negozio non vengono restituiti dalla chiamata API Rest fattura GET, quando la fattura è stata registrata dalla chiamata API Rest e l&#39;ordine è stato parzialmente pagato dai conti carte di credito e gift card del negozio.
* **MDVA-30963** (*per Adobe Commerce >=2.3.2 &lt;2.4.2*) - Corregge il problema per cui i risultati del filtro dei prodotti impostati in modo da contenere solo i valori specificati per l&#39;ambito *Tutte le visualizzazioni archivio* nell&#39;amministratore, includono i prodotti con valori sovrascritti a livello di visualizzazione archivio.
* **MDVA-29954** (*per Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || 2.4.2 con estensione B2B*) - Corregge il problema per cui le *nuove richieste di registrazione società* e *ti hanno collegato a una società* e-mail vengono inviate dall&#39;indirizzo errato.
* **MDVA-28357** (*per Adobe Commerce >=2.3.2 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) - Sostituisce l&#39;analizzatore standard con un analizzatore personalizzato con un tokenizzatore di parole chiave per il campo SKU nell&#39;indice [!DNL ElasticSearch] per far funzionare le query di ricerca con caratteri jolly con SKU contenenti un trattino (&quot;-&quot;).

## v1.0.7 {#v1-0-7}

* **MDVA-30972** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per cui lo stato dell&#39;ordine personalizzato è stato modificato in *Elaborazione* dopo la creazione parziale della spedizione tramite WebApi.
* **MDVA-30428** (*per Adobe Commerce >=2.3.4 &lt;2.3.5*) - Risolve il problema che impediva ai clienti di aggiungere un prodotto alla lista dei desideri se il prodotto è assegnato a un&#39;origine inventario personalizzata.
* **MDVA-30594** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema che impediva il salvataggio di un ordine con più indirizzi durante l&#39;estrazione durante la configurazione di FPT.
* **MDVA-29148** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Risolve il problema durante la creazione di un prodotto tramite una chiamata API. L&#39;attributo personalizzato del prodotto di tipo `\Magento\Eav\Model\Entity\Attribute\Backend\ArrayBackend` (come Multiselect) non utilizza il valore predefinito se nel payload non è stato fornito alcun valore.
* **MDVA-30837** (*per Adobe Commerce >=2.3.1 &lt;2.3.5*) - Aggiunta di un&#39;impostazione di configurazione *Includi imposta nell&#39;importo: sì/no* nella configurazione del metodo di spedizione gratuita. Quando *Includi imposta in importo* è impostato su *Sì*, l&#39;importo minimo dell&#39;ordine viene calcolato come Subtotale + Imposta. Quando *Includi imposta in importo* è impostato su *No*, l&#39;importo minimo dell&#39;ordine viene calcolato come Subtotale
* **MDVA-25028** (*per Adobe Commerce >=2.3.2 &lt;2.3.3 || >=2.3.5 &lt;2.3.6*) - Corregge il problema che si verifica quando gli ordini effettuati utilizzando [!DNL PayPal Payflow Pro] non vengono impostati sullo stato Sospetto di frode quando vengono attivati i filtri antifrode.
* **MDVA-31224** (*per Adobe Commerce >=2.3.3 &lt;2.3.5*) - Migliora le prestazioni dell&#39;operazione di reindicizzazione `catalog_product_price` per i prodotti bundle.
* **MDVA-31321** (*per Adobe Commerce >=2.3.2 &lt;2.3.5*) - Corregge una pagina vuota (errore) quando si seleziona *Mostra tutto*. [!DNL Elasticsearch] restituisce un elenco esteso di ID prodotto. In questo scenario la clausola order by viene convertita in un formato SQL non corretto.
* **MDVA-30815** (*per Adobe Commerce >=2.3.2 &lt;2.3.4*) - Corregge il problema per cui quando si modifica il numero di risultati da visualizzare nella pagina dei risultati di ricerca, Adobe Commerce visualizza una pagina vuota. [!DNL Elasticsearch] visualizza ora correttamente i risultati delle pagine delle categorie quando si modifica il numero di risultati di ricerca visualizzati per pagina.
* **MDVA-30782** (*per Adobe Commerce >=2.3.5 &lt;2.4.2*) - Corregge il problema di visualizzazione del blocco dinamico indipendentemente dalla regola del carrello.
* **MDVA-31021** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema di presenza di problemi di prestazioni in `module-catalog-import-export/Model/Import/Product/Option.php`. Se nella tabella `catalog_product_option` sono presenti più di ~100.000 record, la convalida di un nuovo file CSV con un singolo prodotto richiede meno di 10 secondi.
* **MDVA-31007** (*per Adobe Commerce >=2.4.0 &lt;2.4.1*) - Corregge il problema per cui gli attributi degli indirizzi personalizzati non vengono visualizzati correttamente nella pagina dei dettagli dell&#39;ordine nell&#39;area Il mio account e nel backend.
* **MDVA-29389** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema relativo ai report avanzati in cui il cronjob `analytics_collect_data` afferma: *La porta deve essere configurata all&#39;interno del parametro host (come localhost:3306)*.
* **MDVA-31343** (*per Adobe Commerce >=2.3.4 &lt;2.3.6*) - Corregge il problema relativo alla classe body rimossa `page-layout-category-full-width` quando viene pianificata una categoria.
* **MDVA-30945** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema per il quale viene visualizzato un messaggio di errore irreversibile durante l&#39;aggiornamento dei carrelli `Call to a member function getValue() on null in module-configurable-product CartItemProcessor.php`.

## v1.0.6 {#v1-0-6}

* **MDVA-28993** (*per Adobe Commerce >=2.3.4 &lt;2.4.0*) - Implementa la funzionalità *Minimum deve corrispondere* e la ricerca parziale per il motore [!DNL Elasticsearch]. Risolve i problemi relativi ai trattini nelle query di ricerca.
* **MDVA-30102** (*per Adobe Commerce >=2.3.2 &lt;=2.4.0*): è stato risolto il problema della rapida espansione della cache Redis, poiché il TTL non è disponibile nelle cache di layout.
* **MDVA-30599** (*per Adobe Commerce >=2.3.4 &lt;=2.4.0*) - Corregge il problema per cui le virgolette dei guest create utilizzando l&#39;API non vengono contrassegnate correttamente come virgolette per i clienti connessi.
* **MDVA-29446** (*per Adobe Commerce >=2.3.3 &lt;=2.4.0*) - Corregge il problema per cui il prezzo del metodo di spedizione non applicabile viene visualizzato come zero durante il pagamento.
* **MDVA-30357** (*per Adobe Commerce >=2.3.2 &lt;=2.4.0*) - Corregge il problema della creazione di URL di immagine errati durante la generazione di una mappa del sito da parte di cron.
* **MDVA-30565** (*per Adobe Commerce >=2.3.2 &lt;=2.3.3-p1*) - Corregge il problema per cui *Nessuna entità con cartid = 0* viene visualizzato l&#39;errore per il cliente ospite all&#39;estrazione in vetrina se il carrello acquisti persistente è abilitato.
* **MDVA-29787** (*per Adobe Commerce >=2.3.0 &lt;=2.4.0*) - Corregge il problema per cui la regola di destinazione per i prodotti correlati non funziona quando *è una delle* condizioni utilizzate per definire i prodotti da visualizzare.
* **MDVA-30977** (*per Adobe Commerce >=2.3.4 &lt;=2.3.5-p2*) - Corregge il problema di mancanza di prodotti casuali nelle categorie dopo la reindicizzazione.
* **MDVA-28202** (*per Adobe Commerce >=2.3.4 &lt;=2.4.2*) - Corregge il problema per cui la navigazione a livelli non filtra correttamente i prodotti configurabili quando viene utilizzato MSI.
* **MDVA-28300** (*per Adobe Commerce >=2.3.0 &lt;2.3.6*) - Corregge il problema per cui la richiesta GQL non riflette le modifiche di prezzo dalle regole di prezzo del catalogo.
* **MDVA-31006** (*per Adobe Commerce >=2.3.2 &lt;=2.4.2*) - Corregge il problema relativo alla visualizzazione di ordini duplicati dopo l&#39;invio di un ordine tramite il pagamento [!DNL Paypal Express].

## v1.0.5 {#v1-0-5}

* **MDVA-30841** (*per Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - È stato risolto il problema relativo alla navigazione su più livelli, in cui il valore *No* per gli attributi di prodotto di tipo booleano non veniva incluso nella navigazione su più livelli se [!DNL Elasticsearch] veniva utilizzato come motore di ricerca.
* **MDVA-28191** (*per Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corregge il problema per cui non vengono caricati metodi di pagamento durante la creazione dell&#39;ordine tramite l&#39;amministratore.
* **MDVA-29959** (*per Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 con estensione B2B*) - Corregge il problema per cui l&#39;utente amministratore con restrizioni con autorizzazioni *Aziende* non è autorizzato a eliminare l&#39;account della società.
* **MDVA-30265** (*per Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corregge il problema di interruzione del funzionamento del collegamento di registrazione della spedizione dopo la creazione della fattura.
* **MDVA-28409** (*per Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - È stato risolto il problema che causava un errore di *memoria insufficiente* nel processo cron `sales_clean_quotes` quando il numero di virgolette scadute nel database era molto elevato.
* **MDVA-30593** (*per Adobe Commerce >=2.3.0 &lt;2.3.4*) - Corregge il problema per cui le virgolette scadute in base all&#39;impostazione della durata delle virgolette non vengono pulite.
* **MDVA-30107** (*per Adobe Commerce >=2.3.0 &lt;2.3.6*) - Corregge il problema per cui il commutatore dell&#39;archivio non funziona come previsto se vengono utilizzati URL di base diversi per le visualizzazioni dell&#39;archivio.
* **MDVA-28763** (*per Adobe Commerce >=2.3.2 &lt;2.3.4*) - Corregge il problema di duplicazione dell&#39;immagine del prodotto dopo l&#39;aggiornamento delle informazioni sul prodotto tramite l&#39;API REST più di una volta.
* **MDVA-30284** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema in cui l&#39;indicizzatore di Ricerca nel catalogo non riesce a causa del seguente errore *[!DNL Elasticsearch]: è stato superato il limite dei campi totali nell&#39;indice.*
* **MDVA-29042** (*per Adobe Commerce >=2.3.3 &lt;=2.3.4-p2 con estensione B2B*) - Corregge il problema per cui le autorizzazioni del catalogo sono state modificate in *Consenti* automaticamente dopo l&#39;aggiunta di un nuovo prodotto al catalogo condiviso.
* **MDVA-30428** (*per Adobe Commerce >=2.3.3 &lt;2.4.2*) - Risolve il problema che impediva ai clienti di aggiungere un prodotto alla lista dei desideri se il prodotto è assegnato a un&#39;origine inventario personalizzata.
* **MDVA-28661** (*per Adobe Commerce >=2.3.0 &lt;2.4.2 con estensione B2B*) - Corregge il problema che causa un errore nella sezione dell&#39;account aziendale Utenti dopo la modifica dell&#39;amministratore della società.

## v1.0.4 {#v1-0-4}

* **MDVA-30195** (*per Adobe Commerce 2.3.1 - 2.3.4-p2*) - Corregge il problema che causa l&#39;errore dei processi cron se il nome del database è troppo lungo, con conseguente mancato aggiornamento delle categorie sul front-end.
* **MDVA-30106** (*per Adobe Commerce ^2.3.0*) - Corregge un problema a causa del quale durante l&#39;estrazione i pagamenti non vengono caricati con *Impossibile leggere la proprietà &#39;length&#39; di null* errore nella console JS.
* **MDVA-28656** (*per Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.2*) - Corregge il problema per cui se un ordine è stato effettuato senza che fossero richieste informazioni sul pagamento (ad esempio, con uno sconto del 100%) ed è stata creata una fattura per l&#39;ordine, lo stato dell&#39;ordine cambia in *Chiuso* anziché Completo.
* **MDVA-30209** (*per Adobe Commerce 2.3.0 - 2.3.3-p1*) - Corregge il problema relativo al passaggio del gruppo di clienti al gruppo predefinito se il cliente ha aggiornato le informazioni sul proprio account.
* **MDVA-30123** (*per Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corregge il problema di mancata traduzione delle etichette di opzione degli attributi per le query GraphQL.
* **MDVA-29996** (*per Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corregge il problema per cui dopo l&#39;abilitazione dell&#39;autorizzazione per la categoria, la pagina della categoria non viene memorizzata nella cache dalla cache di pagina intera.
* **MDVA-30164** (*per Adobe Commerce >=2.3.1 &lt;2.4.2*) - Corregge il problema per cui i record dei clienti non possono essere esportati dalla griglia Clienti se sono presenti attributi cliente personalizzati.
* **MDVA-30444** (*per Adobe Commerce >=2.3.0 &lt;2.4.1*) - Corregge il problema per cui non viene inviata alcuna e-mail di conferma per gli ordini effettuati tramite GraphQL.
* **MDVA-30490** (*per Adobe Commerce 2.3.4 - 2.3.5-p2*) - Corregge il problema per cui il confronto dei prodotti genera la pagina di errore 500 se uno dei prodotti presenta una descrizione breve vuota.
* **MDVA-30232** (*per Adobe Commerce >=2.3.1 &lt;2.4.1*) - Corregge il problema se l&#39;ordine originale contiene una gift card e non è possibile riordinarlo.
* **MDVA-29965** (*per Adobe Commerce >=2.3.3 &lt;2.4.0*) - Corregge il problema relativo all&#39;errore di chiave del modulo non valida durante l&#39;aggiunta di un prodotto al carrello.
* **MDVA-30008** (*per Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corregge il problema B2B che non consente di effettuare ordini tramite Admin API per un prodotto presente in un catalogo pubblico.
* **MDVA-22469** (*per Adobe Commerce 2.3.2-p2 - 2.3.3-p1*) - Corregge il problema per cui dopo l&#39;aggiornamento ad Adobe Commerce 2.3.3, Page Builder non funziona nel pannello di amministrazione e alcuni file JS e CSS non vengono caricati.
* **MC-35984** (*per Adobe Commerce >=2.4.0 &lt;2.4.1*) - Corregge il problema che impediva ai commercianti di interagire con gli elementi della pagina Restituzioni dopo aver creato un&#39;etichetta di spedizione per un&#39;autorizzazione di restituzione merce (RMA).

## v1.0.3 {#v1-0-3}

* **MDVA-25602** (*per Adobe Commerce 2.3.0 - 2.3.4*) - Corregge il problema relativo al metodo di pagamento [!DNL PayPal Payflow Pro] e considera i cookie come `SameSite=Lax` per impostazione predefinita nel browser Chrome 80 e la risposta API viene reindirizzata alla pagina di accesso del cliente.
* **MDVA-26694** (*per Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0*) - Corregge il problema con le cache di prodotti e cataloghi che scadono ogni giorno, anche se con una pianificazione diversa.
* **MDVA-27825** (*per Adobe Commerce >=2.3.0 &lt;2.4.1*): è stato risolto un problema che impediva l&#39;esportazione di grandi quantità di dati a causa di perdite di memoria.
* **MDVA-29085** (*per Adobe Commerce >=2.3.0 &lt;=2.3.5-p1*) - Corregge il problema B2B che non richiede l&#39;invio di e-mail di nuove società se queste vengono create tramite API.
* **MDVA-29344** (*per Adobe Commerce >=2.3.5 &lt;=2.4.0-p1*) - Corregge il problema di blocco di Page Builder dopo la copia di testo da un elemento intestazione a un elemento testo.
* **MDVA-29835** (*per Adobe Commerce >2.3.1 &lt;2.4.2*) - Corregge il problema per cui gli ordini di gift card contenevano due codici invece di uno.
* **MDVA-30052** (*per Adobe Commerce >=2.3.2-p2 &lt;2.3.5*): è stato risolto il problema che impediva il corretto popolamento del contenuto privato (archiviazione locale), causando problemi di prestazioni.
* **MDVA-30131** (*per Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - È stato risolto il problema relativo alla navigazione su più livelli, in cui il valore *No* per gli attributi di prodotto di tipo booleano non veniva incluso nella navigazione su più livelli se [!DNL Elasticsearch] veniva utilizzato come motore di ricerca.
* **MDVA-35514** (*per Adobe Commerce >=2.4.0 &lt;2.4.1*) - Risolve il problema relativo alla creazione di un&#39;etichetta di spedizione e all&#39;aggiunta di prodotti ordinati a un pacchetto nella finestra modale Crea pacchetti.
