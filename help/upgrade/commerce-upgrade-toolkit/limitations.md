---
title: Limitazioni e considerazioni su Commerce Upgrade Toolkit
description: Comprendi il supporto della piattaforma, i requisiti relativi alle prove UCT, la gestione dei dati e le operazioni controllate dagli utenti prima di utilizzare Commerce Upgrade Toolkit.
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: bf09fae20ab7661a43514c4d1a5d2fff1d1715bb
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 0%
---
# Limitazioni note e considerazioni

Rivedi questi limiti prima di [installare](installation.md) o [avviare un aggiornamento](usage.md). Il toolkit assiste gli sviluppatori. Non certifica la compatibilità, sostituisce la revisione umana o automatizza l’implementazione della produzione.

## Ambito supportato

- Commerce Upgrade Toolkit consente di aggiornare un progetto Adobe Commerce on Cloud Infrastructure (PaaS) esistente da una versione Adobe Commerce a un’altra. Non è uno strumento per lo sviluppo di estensioni Adobe Commerce as a Cloud Service (SaaS).
- Il programma di installazione richiede Node.js 22 o versione successiva e un’estrazione di Commerce scrivibile. Viene eseguito su Linux, su macOS o su Windows tramite Windows Subsystem for Linux (WSL). L&#39;installazione nativa di Windows non è supportata. Puoi eseguire la configurazione dal terminale host o all’interno del contenitore di sviluppo Linux del progetto.
- In macOS, la configurazione si basa su percorsi `/.vol` (volf) basati su inode. Se il progetto si trova su una rete o un volume esterno in cui questi percorsi non vengono risolti, la configurazione si interrompe con un errore anziché utilizzare un fallback non sicuro. Utilizzare un volume locale o il fallback temporaneo del contenitore Linux descritto nella [guida all&#39;installazione del toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container).
- Il percorso del progetto e le relative directory principali non devono contenere collegamenti simbolici. In macOS, i percorsi di sistema come `/var`, `/tmp` e `/etc` sono collegamenti simbolici. Utilizza `cd -P` per risolvere il percorso reale.
- Le versioni dei plug-in precedenti alla 1.0.9 rifiutano gli host macOS.
- La pubblicazione delle prove richiede inoltre funzionalità di file system supportate, tra cui operazioni relative alle directory e sincronizzazione delle directory. Le funzionalità non supportate bloccano il flusso di lavoro anziché utilizzare un fallback non sicuro.
- Il supporto macOS non ha avuto una revisione indipendente della sicurezza e la sua durata di sincronizzazione dei file dopo una perdita di alimentazione è più debole rispetto a Linux.
- Utilizza solo un ambiente locale o di sviluppo senza accesso alla produzione o credenziali. Non eseguire il programma di installazione come radice.

## Elementi di prova della compatibilità

Una valutazione completa richiede l’utilizzo di UCT, acquisizioni richieste con successo e normalizzazione supportata. La fase di valutazione di `/upgrade-hop` esegue un&#39;analisi UCT con `--ignore-current-version-compatibility-issues` oppure una coppia di analisi linea di base e destinazione se l&#39;analisi UCT installata non supporta tale opzione. Un probe di versione, un&#39;installazione, un elenco di attività o un report generato non è un&#39;analisi completata.

Le righe di estensione e patch di terze parti dipendono da passaggi approvati separatamente. Se si rifiuta la risoluzione del Compositore o la struttura di esecuzione a secco della patch, le righe interessate mostrano **Non valutato**. La compatibilità PHP utilizza PHPStan per la versione PHP di destinazione; Magento2 PHPCS è una porta di correzione, non lo scanner di compatibilità PHP.

Le schede di normalizzazione correnti coprono la diagnostica documentata `MC-43` per la rimozione dei metodi e `W-083` per la deprecazione delle classi. Altri schemi o strumenti diagnostici richiedono il supporto di adattatori con supporto per dispositivi umani e fissaggi. I record messi in quarantena rimangono bloccanti conteggiati, non una bella bolletta della salute. Quando si utilizza una versione diversa del toolkit, verificare le [istruzioni di protezione correnti](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) del toolkit.

Se UCT non è stato eseguito, il report mostra **UCT: non tentato** invece di un errore. I report incompleti devono identificare le prove non disponibili come **Non valutate**, mantenere i conteggi non disponibili come `null` anziché zero e mantenere i blocchi di quarantena noti. L’evidenza non riuscita o non supportata non contrassegna un hop analizzato, completo o pronto per l’esecuzione.

## Approvazioni e operazioni controllate dall&#39;uomo

- Esaminare l&#39;ambiente, la valutazione, il target successivo e l&#39;ambito di scansione prima dell&#39;analisi. Il toolkit consiglia una destinazione, ma non ne seleziona mai una.
- Approva separatamente le modifiche esatte prima dell’esecuzione. Né un report né una precedente approvazione di pianificazione concedono l&#39;autorizzazione per applicare le correzioni. Una richiesta in linguaggio semplice non è un’approvazione. Le modifiche sensibili richiedono una frase `APPROVE` digitata immessa dall&#39;utente.
- Eseguire il backup del database locale e del file `app/etc/env.php`, inclusa la chiave di crittografia, prima di ogni hop.
- Le modifiche principali e del fornitore vengono contrassegnate e non applicate come correzione automatica. L&#39;analisi front-end produce un elenco di controllo di revisione anziché modifiche automatiche del tema.
- L&#39;installazione di produzione, le modifiche all&#39;infrastruttura e le operazioni basate su chiavi di crittografia rimangono controllate dall&#39;uomo.
- Completa e convalida un hop approvato prima di analizzare il successivo. La fase di distribuzione di `/upgrade-hop-execute` richiede hop completati e elementi differiti risolti o disconnessi.

## Analisi del gate di sicurezza e dell’origine

- Il gate di sicurezza analizza le modifiche al codice proposte con [!DNL Semgrep] regole. Queste regole corrispondono ai pattern di codice, pertanto non rilevano quanto segue:

  - Dati che scorrono tra i file.
  - Controlli di accesso mancanti nelle dichiarazioni GraphQL o solo SOAP.
  - Manca `ADMIN_RESOURCE`.

  Il toolkit non configura l&#39;analisi delle tinte [!DNL Psalm], che tiene traccia dell&#39;input non attendibile nel codice. Per utilizzarlo, configurare [!DNL Psalm]. Vedi [Analisi della sicurezza in Salmo](https://psalm.dev/docs/security_analysis/).

- Il gate analizza i file proposti, non il progetto circostante. Uno scanner, un PHPCS o un PHPUnit mancante non vengono mai conteggiati come passati.
- I risultati già esistenti su righe identiche prima di una modifica vengono visualizzati come preesistenti e non bloccano una modifica non correlata. Il codice nuovo o modificato è sempre selezionato.
- I record di approvazione vengono memorizzati nel progetto. Il gate rifiuta i record incompleti, ma non può provare che siano stati digitati da un utente. Mantenere l&#39;accesso in scrittura dell&#39;agente lontano dai record del gate di sicurezza.
- Il toolkit non esegue il provisioning di un server MCP. Legge e cerca direttamente i file di progetto. Rivedi le tue impostazioni MCP globali e IDE, perché il toolkit non legge né modifica mai la configurazione della home directory.

## Credenziali sviluppatore in ambienti Docker

Warden, Markshust e DDEV possono montare il Compositore host `auth.json` e un agente SSH inoltrato nel contenitore PHP. Queste sono credenziali di sviluppo. Un codice che viene eseguito nel contenitore, come i plug-in UCT, PHPCS, PHPUnit e Composer, può tecnicamente raggiungerli. Il toolkit non legge, elenca o stampa mai questi mount e utilizza query Compositore di sola lettura fisse.

Utilizza un’istanza locale o di sviluppo e ometti le chiavi con capacità di produzione dall’agente SSH ad essa inoltrato. Se non riesci ad accettare questo rischio, esegui i passaggi autonomamente utilizzando il runbook di [aggiornamento](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md).

## Gestione dei dati e rapporti

I report sono file locali nel progetto Commerce, non un servizio di valutazione ospitato. Esaminarne il contenuto prima di condividerlo o aggiungerlo al controllo del codice sorgente. Esci da problemi e documentazione pubblica da codice cliente, credenziali, dati personali, acquisizioni non elaborate e configurazione riservata.

Il rapporto di valutazione è disponibile solo in HTML. La conversione a PDF o DOCX è ad uso umano. Il toolkit registra inoltre un registro di controllo di percorsi e hash, mai codice sorgente, in `.commerce-upgrade/audit-log.jsonl`. Scansioni e rapporti corretti non stabiliscono sicurezza, compatibilità o idoneità alla produzione.

La pubblicazione di file non è una transazione tra tutti gli artifact. Dopo la scrittura di alcuni file può verificarsi un errore. Analizzare l&#39;area di lavoro e seguire le [indicazioni per il ripristino](troubleshooting.md#interrupted-updates-or-publication) anziché utilizzare prove non aggiornate o miste.

## Licenze e supporto

Il toolkit è concesso in licenza in [Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE). La licenza non copre Adobe Commerce o i servizi di intelligenza artificiale esterni e non stabilisce termini per il servizio in hosting o impegni di supporto.

Per informazioni sul comportamento corrente e specifiche sulla versione, consultare l&#39;[archivio toolkit](https://github.com/adobe/commerce-upgrade-toolkit).
