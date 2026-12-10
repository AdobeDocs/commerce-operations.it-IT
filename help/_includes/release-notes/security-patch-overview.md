---
source-git-commit: 0fa8a885d45d7b1565461de3a74aa619f22fa988
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 0%
---
# Informazioni sulle versioni delle patch di sicurezza di Adobe Commerce

**Correzione bug di sicurezza**: modifica del codice software che risolve un problema di sicurezza identificato e fornisce i risultati previsti in un&#39;area di prodotto interessata. Queste correzioni sono generalmente compatibili con le versioni precedenti.

**Miglioramento della sicurezza**: miglioramento del software o modifica della configurazione per migliorare la sicurezza in modo proattivo all&#39;interno dell&#39;applicazione. Questi miglioramenti di sicurezza aiutano a risolvere i rischi di sicurezza che influiscono sulla postura di sicurezza dell’applicazione Adobe Commerce, ma che possono essere incompatibili con le versioni precedenti.

Con le versioni delle patch di sicurezza, è possibile proteggere il sito in modo più efficiente senza applicare ulteriori correzioni di qualità e miglioramenti contenuti in una versione completa delle patch. Alle versioni delle patch di sicurezza viene aggiunto &#39;-pN&#39;, dove N è la versione della patch incrementale che inizia con 1 (ad esempio, 2.3.5-p1). Le versioni delle patch di sicurezza possono includere anche gli hotfix necessari per risolvere i problemi critici che interessano l’applicazione Adobe Commerce.

Le versioni delle patch di sicurezza possono includere anche le modifiche relative alla conformità necessarie per garantire che l’applicazione Adobe Commerce soddisfi i requisiti di conformità. Queste modifiche possono introdurre modifiche non compatibili con le versioni precedenti e sono necessarie per garantire che tutte le linee di rilascio supportate rimangano conformi.

Ogni versione di patch di sicurezza si basa sulla versione completa precedente della patch. Contiene le correzioni di qualità e sicurezza della versione patch precedente e le correzioni di sicurezza create tra la versione patch completa precedente e la versione patch di sicurezza.

{{$include /help/_includes/release-notes/extended-support-policy-note.md}}

## Correzione di sicurezza critica isolata

Una correzione di sicurezza critica isolata è una correzione mirata e non cumulativa che contiene un singolo aggiornamento di sicurezza per una vulnerabilità critica con un punteggio CVSS (Common Vulnerability Scoring System) elevato. A partire da gennaio 2027, Adobe rilascerà queste correzioni mensilmente per le righe della versione nel supporto standard o esteso, ma solo quando tali vulnerabilità esistono. Puoi utilizzarli quando non puoi distribuire immediatamente la versione completa di `-pN`. Una correzione riguarda solo la vulnerabilità specificata e non sostituisce l&#39;aggiornamento all&#39;ultima versione cumulativa `-pN`. Si applica solo alla versione `-p` immediatamente precedente per la stessa riga di rilascio.

Durante il periodo transitorio di sola protezione, Adobe Commerce 2.4.4 e 2.4.5 ricevono invece patch di sicurezza isolate. Adobe Commerce 2.4.6 riceve le versioni di `-pN` solo per la sicurezza, senza nuove correzioni di qualità.

## Patch di sicurezza isolata

Le patch di sicurezza isolate sono file di patch autonome non cumulativi che includono correzioni solo per una o più vulnerabilità di sicurezza, senza ulteriori aggiornamenti delle funzioni o modifiche non di sicurezza.


A partire da gennaio 2027, Adobe rilascerà patch di sicurezza isolate solo per Adobe Commerce 2.4.4 e 2.4.5, dopo che ogni riga di rilascio avrà immesso il relativo [periodo transitorio di sola sicurezza](/help/release/lifecycle-policy.md#security-only-transitional-period). Le linee di rilascio nell’ambito del supporto standard o esteso riceveranno invece il rilascio mensile cumulativo delle patch di sicurezza. I dettagli sulle vulnerabilità sono forniti nel bollettino sulla sicurezza associato, che si collega a un articolo della Knowledge Base (KB) con istruzioni per l’applicazione della patch e informazioni aggiuntive.

Per applicare una patch di sicurezza isolata, i clienti devono utilizzare l&#39;ultima versione della patch di sicurezza (l&#39;ultima versione `-p`) per la propria riga di rilascio, in quanto le patch di sicurezza isolate vengono testate esclusivamente per tale versione.

Consulta [Bollettini sulla sicurezza e avvisi di Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html) per trovare gli ultimi aggiornamenti sulla sicurezza disponibili per Adobe Commerce.
