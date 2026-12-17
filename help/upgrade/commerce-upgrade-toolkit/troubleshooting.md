---
title: Risoluzione dei problemi relativi a Commerce Upgrade Toolkit
description: Risoluzione dei problemi di installazione, ambiente di sviluppo, acquisizione, normalizzazione e aggiornamento interrotto di Commerce Upgrade Toolkit.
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
source-git-commit: 9e9d39d6578dfa0d72f54bbd1d124a283857ddcb
workflow-type: tm+mt
source-wordcount: '1624'
ht-degree: 0%
---
# Risoluzione dei problemi

Risolvi gli errori segnalati prima di riavviare un flusso di lavoro. Una configurazione, scansione o normalizzazione non riuscita non rappresenta una valutazione corretta e non deve essere sostituita con rapporti non aggiornati.

## Problemi relativi all’installazione e all’ambiente

Gli strumenti installati nel computer host non sono disponibili in un contenitore Docker e gli strumenti installati per un utente non sono disponibili per un altro utente. Esegui ogni controllo nello stesso ambiente e come lo stesso utente utilizzato per la configurazione:

Se l&#39;installazione è stata eseguita in un contenitore, eseguirne i controlli.

Se si esegue la configurazione sull&#39;host, eseguire i controlli nello stesso terminale host, macOS, Linux o [!DNL Windows Subsystem for Linux] (WSL).

| Sintomo | Recupero |
| --- | --- |
| `aio: command not found` all&#39;interno di Docker | Installare Adobe I/O CLI per l&#39;utente di sviluppo del contenitore e aggiungere `$HOME/.local/bin` a `PATH`. L&#39;installazione host non la installa nel contenitore. |
| CLI o plug-in scompare dopo la ricreazione del contenitore | Mantenere la home dell’utente di sviluppo o installare gli strumenti nell’immagine di sviluppo utilizzando la configurazione supportata dell’ambiente. In caso contrario, reinstallare. |
| npm report `EACCES` | Utilizza il prefisso di installazione di proprietà dell&#39;utente descritto in [installazione](installation.md). Chiedere al gestore dell’ambiente di risolvere i problemi di proprietà della home page o della cache non corretti. Non eseguire il programma di installazione come radice. |
| Node.js è mancante o più vecchio di 22 | Aggiorna Node.js alla versione 22 o successiva nell’ambiente in cui esegui la configurazione. Per la configurazione dell&#39;host, aggiornare Node.js nell&#39;host o nella shell WSL, quindi eseguire `node --version`. Per la configurazione del contenitore, aggiornare l&#39;immagine di sviluppo, ricreare e immettere nuovamente il contenitore, quindi eseguire `node --version`. Se utilizzi [!DNL Warden], vedi [Aggiornare Node.js in Warden](#update-nodejs-in-warden).<br>Le modifiche di runtime dell&#39;host non aggiornano il contenitore. |
| Comando di installazione non riconosciuto | Installa o aggiorna `@adobe/commerce-upgrade-toolkit` per lo stesso utente. Eseguire quindi `aio commerce upgrade tools-setup --help` per verificare che il comando sia disponibile. Non è necessario un plug-in CLI [!DNL Commerce] separato. |
| La configurazione segnala che macOS non è supportato | Le versioni dei plug-in precedenti alla 1.0.9 non supportano gli host macOS. Eseguire `aio plugins:update` per aggiornare il plug-in, quindi eseguire nuovamente il comando di installazione. |
| `getaddrinfo ENOTFOUND registry.npmjs.org` o un altro errore di rete | L’ambiente non è in grado di raggiungere il registro npm. Se esegui la configurazione all’interno di un contenitore, esegui invece la configurazione dal terminale host. |
| npm download restituisce `403` o `404` | Verificare la disponibilità del Registro di sistema e del pacchetto. Se l’accesso al pacchetto configurato richiede l’autenticazione, utilizza le autorizzazioni npm appropriate. Non confermare mai le credenziali. |
| Il percorso del progetto non può essere utilizzato per le scritture di file protette | Il percorso o una directory padre contiene un collegamento simbolico oppure il file system non supporta le scritture protette. Utilizzare il percorso reale, ad esempio `cd -P /path/to/project`, spostare il progetto in un volume locale oppure utilizzare il [fallback temporaneo del contenitore Linux del toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container). L&#39;installazione nativa di Windows non è supportata. Utilizzare WSL. |
| `node`, `php` o uno scanner è segnalato come non disponibile, ad esempio `scanner-unavailable` o `php-tokenizer-unavailable` | Lo strumento non si trova in `PATH` della shell che esegue gli helper del toolkit. Gli strumenti installati con Homebrew si trovano in `/opt/homebrew/bin` (Apple Silicon) o `/usr/local/bin` per i Mac Intel. Aggiungere la directory a `PATH` ed eseguire di nuovo. Il toolkit segnala `PATH` ricercati, ma non esegue mai una copia trovata altrove. |
| Manca `composer.json` o `bin/magento` | Passa alla directory principale del progetto Commerce. Per la configurazione dell’host, utilizza il percorso del progetto sull’host. Per la configurazione del contenitore, utilizza il percorso in cui il progetto viene montato all’interno del contenitore di sviluppo. |
| I flussi di lavoro installati non sono visibili all’agente | Verifica che il bind mount o la sincronizzazione bidirezionale esponga lo stesso checkout. Attendere la sincronizzazione, quindi riavviare o ricaricare la sessione agente. |

## Aggiornare Node.js in Warden

Per aggiornare Node.js in un ambiente [!DNL Warden]:

1. Imposta `NODE_VERSION=22` nel file `.env` del progetto.
1. Esegui `warden env up -d`.
1. Eseguire `warden shell` per immettere di nuovo il contenitore.
1. Eseguire `node --version` per confermare la versione.

Per ulteriori informazioni, vedere la [guida alla configurazione del toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions). Per altre immagini, segui le istruzioni di personalizzazione delle immagini dell’ambiente di sviluppo.

## Upgrade Compatibility Tool e prove di compatibilità

Consente di distinguere un eseguibile UCT (Upgrade Compatibility Tool) mancante da un&#39;analisi non riuscita o da un formato di report non supportato. Queste richiedono diverse azioni di ripristino.

| Sintomo | Recupero |
| --- | --- |
| UCT mancante | Il toolkit di aggiornamento di Commerce verifica prima i file eseguibili autonomi registrati di Magento, Composer e review. Il programma di installazione di Toolkit non installa UCT, ma l&#39;agente può installare una copia autonoma in `var/commerce-upgrade/uct-standalone` dopo l&#39;approvazione dei comandi esatti. Le modifiche apportate al Compositore nel progetto rimangono gestite dall&#39;utente. |
| L&#39;acquisizione UCT è vuota o il percorso di acquisizione è stato modificato | La directory del progetto potrebbe non essere condivisa tra l’host e il contenitore. Non ritentare la stessa acquisizione. Approva l’esecuzione isolata. Usa `--from-container <php container>` solo se la sua immagine ha PHP compatibile e Node.js e inizia con le restrizioni del runner. In caso contrario, utilizza un’immagine runner dedicata. |
| Immagine runner UCT non trovata | Il corridore non tira mai le immagini. Utilizzare `--image <local image>` per selezionare un&#39;immagine compatibile già disponibile oppure creare l&#39;immagine runner dedicata seguendo l&#39;abilità `uct-install`. |
| Il rapporto UCT è segnalato come inutilizzabile, non valido o non aggiornato | Nella chat dell&#39;agente, eseguire `/upgrade-hop --phase=assess --rescan` per una valutazione o `/upgrade-hop --phase=analyze --rescan` per un report pre-hop. Un report conta solo quando è ben formato e corrisponde all&#39;evidenza corrente. |
| Mostra UCT **Non tentato** | Nessuna sonda UCT eseguita. Approva il passaggio di installazione o acquisizione UCT oppure scegli l&#39;opzione **Continua incompleto**. |
| La versione del metapacchetto cloud è diversa dalla versione del prodotto installata | Questo è informativo (`versionDivergence`), non un bloccante. Il toolkit legge la versione installata dal file di blocco. |
| Errore di scansione o probe UCT | Risolvi gli errori PHP, ambiente, accesso o configurazione segnalati. Eseguire nuovamente i comandi approvati e verificare che l&#39;acquisizione della versione desiderata sia stata eseguita correttamente. |
| La scansione ha esito positivo, ma la normalizzazione rifiuta lo schema o la diagnostica | Mantenere l’acquisizione come evidenza di sola revisione. Sono necessari accessori e adattatori rivisti dall&#39;uomo. La reinstallazione di UCT non è il rimedio. |
| Risultati in quarantena | Mantenerli visibili come bloccanti della revisione umana. Non trattare la quarantena come una scansione pulita o cancellarne i conteggi. |
| PHP o UCT è mostrato come non valutato | Rivedi il motivo dichiarato e il follow-up a gestione umana. I report esplicitamente incompleti non autorizzano la correzione. |
| Mancano prove di riferimento o target nella valutazione | Risolvere il problema di acquisizione, quindi eseguire `/upgrade-hop --phase=assess --rescan` in chat agente. Le acquisizioni richieste e la normalizzazione supportata sono necessarie per la completezza. |
| Le righe di terze parti o patch mostrano **Non valutato** | Rivedi il motivo e il follow-up della riga interessata. Esegui `/upgrade-hop --phase=assess` in chat agente e approva il passaggio mancante oppure segui l&#39;azione eseguita da un utente. |

Scegliere **installazione manuale o ripristino**, **continua incompleto** o **interrompi** quando le prove richieste non sono disponibili. Dopo la riparazione eseguita dall&#39;uomo, l&#39;agente esegue nuovamente la probe dell&#39;eseguibile. La conferma dell’installazione di uno strumento non prova che la scansione sia stata eseguita correttamente.

## Gate di sicurezza e approvazioni

| Sintomo | Recupero |
| --- | --- |
| Il gate segnala `review-missing` | Eseguire prima `review_change_plan.py review` per il piano esatto. Qualsiasi modifica al piano o alla policy di scrittura richiede una nuova revisione. |
| Un risultato è contrassegnato come preesistente (`baseline`) e non blocca | Il risultato esisteva su righe identiche prima del cambiamento. Correggilo con la propria modifica rivista. Il codice nuovo o modificato e i risultati critici vengono sempre bloccati. |
| PHPCS o PHPUnit non è installato | Uno strumento mancante non viene mai conteggiato come passato. Approvare un&#39;installazione della dipendenza di sviluppo o il record `not-applicable: tool not installed` con un motivo. |
| Una modifica sensibile è bloccata in attesa di approvazione | Eseguire il comando di approvazione visualizzato nel prompt nel proprio terminale e digitare la frase completa, ad esempio `APPROVE 3fa9c0b17d2e`. La digitazione solo di `APPROVE` è rifiutata. Eseguire `/upgrade-help approvals` per i passaggi. |
| `state-validate` segnala un riferimento di backup nel progetto | Registrare il backup come percorso assoluto all&#39;esterno del repository oppure come URI, ID `vault:` o ID `ticket:`. Non includere le credenziali. |
| È necessario rimuovere una patch hotfix in `m2-hotfixes/` | Nessun ruolo agente può modificare tale directory. Eseguire personalmente i comandi elencati. |
| Non si è sicuri del comando da eseguire successivamente | Esegui `/upgrade-help`. È di sola lettura e mostra la fase corrente e l&#39;esatto comando successivo. |

## Errori nella ricerca della documentazione

Se il recupero di una documentazione ufficiale restituisce HTTP `404`, il toolkit registra `http-not-found`. Questo è diverso dagli errori di accesso `401` o `403`. Un percorso errato `404` viene considerato tale solo dopo la verifica di una pagina di sostituzione collegata. Un gap di recupero della documentazione non blocca il lavoro UCT approvato in modo indipendente.

Se il recupero di una documentazione ufficiale restituisce HTTP `403`, il fallback curl controllato verifica TLS e reindirizzamenti. Se anche questa operazione non riesce, utilizza il browser revisionato o il fallback manuale del documento installato. Non disabilitare la verifica TLS o trattare un recupero non riuscito come evidenza verificata.

## Valutazione o pianificazione bloccata da input o approvazioni mancanti

Richiedi una [roadmap provvisoria](usage.md#planning-without-live-discovery) e fornisci dettagli noti, non segreti, sulla versione e sull&#39;edizione. Lascia sconosciuti i valori incerti invece di indovinare. La risposta identifica le azioni bloccate e le relative prove o approvazioni richieste senza eseguire i comandi del progetto o eseguire scritture non autorizzate.

Prima di eseguire il rilevamento o la scansione in tempo reale, verificare l&#39;ambiente locale o di sviluppo esatto, esaminare l&#39;avviso di esecuzione di routine e rispondere a eventuali richieste di approvazione separate. Non rimuovere le istruzioni di sicurezza o concedere l’accesso a un rivestimento esterno per aggirare un bloccante. Se non sono disponibili le prove richieste relative all’OICVM, scegliere esplicitamente se continuare con una valutazione incompleta. Tale scelta non autorizza l’esecuzione.

## Aggiornamenti o pubblicazione interrotti

Un errore dopo la pubblicazione non significa che nessun file sia stato modificato. Arresta l&#39;agente interessato e imposta le sessioni. Controlla l’area di lavoro rivista prima di riprovare. Non eseguire automaticamente il rollback delle modifiche utente, non creare nuovamente i marcatori mancanti e non utilizzare rapporti misti o non aggiornati.

Per le installazioni conservate e la pulizia legacy interrotta, seguire le [istruzioni di ripristino per l&#39;installazione esistente](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades) del toolkit. Per il ripristino è necessario esaminare il progetto, l&#39;ambiente e gli effetti. Non rimuovere un blocco solo perché è vecchio o contiene un identificatore di processo sconosciuto.

## Ottieni aiuto

Segnala problemi del toolkit riproducibili e non sensibili nell&#39;archivio [toolkit](https://github.com/adobe/commerce-upgrade-toolkit/issues). Includere la versione del toolkit, l&#39;agente di codifica, il sistema operativo all&#39;interno della shell di sviluppo, le versioni di runtime e una descrizione bonificata del passaggio non riuscito.

Non allegare origini cliente, acquisizioni non elaborate, segreti o configurazioni riservate. Utilizza il [canale di reporting per la sicurezza di Adobe](https://helpx.adobe.com/it/security/alertus.html) per rilevare potenziali vulnerabilità.
