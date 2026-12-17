---
title: Panoramica di Commerce Upgrade Toolkit
description: Scopri in che modo Commerce Upgrade Toolkit aiuta gli sviluppatori a pianificare, valutare ed eseguire gli aggiornamenti approvati di Adobe Commerce con GitHub Copilot o Claude Code.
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
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce Upgrade Toolkit

>[!NOTE]
>
>Commerce Upgrade Toolkit è attualmente disponibile in versione beta. Caratteristiche, comandi e comportamenti potrebbero cambiare prima della disponibilità generale.

Commerce Upgrade Toolkit fornisce flussi di lavoro guidati dall’intelligenza artificiale e approvati dagli sviluppatori per l’aggiornamento di Adobe Commerce su infrastrutture cloud (PaaS). Utilizza GitHub Copilot o Claude Code per valutare la compatibilità, pianificare i passaggi di aggiornamento, rivedere le modifiche proposte e preparare un runbook di distribuzione.

Commerce Upgrade Toolkit utilizza lo strumento di compatibilità per l&#39;aggiornamento di [Upgrade](../upgrade-compatibility-tool/overview.md) (UCT) per valutare il progetto, quindi ti guida attraverso la pianificazione e l&#39;applicazione dell&#39;aggiornamento.

Il toolkit funziona con un checkout Commerce locale o di sviluppo esistente. Supporta gli aggiornamenti delle versioni, non lo sviluppo di estensioni per Adobe Commerce as a Cloud Service (SaaS).

>[!NOTE]
>
>Prima di avviare un aggiornamento, eseguire il backup del database locale e del file `app/etc/env.php`. Utilizzare il toolkit in un ambiente locale o di sviluppo senza l&#39;accesso o le credenziali di produzione. I piani, i rapporti e le scansioni di successo generati dall’intelligenza artificiale non sono una prova di compatibilità o di idoneità alla produzione. Rivedi e approva l’ambiente, il piano di aggiornamento e le modifiche esatte prima dell’esecuzione.

## A chi serve questa guida?

Questa guida è destinata agli sviluppatori e agli integratori che mantengono Adobe Commerce sull’infrastruttura cloud e hanno familiarità con Composer, gli strumenti della riga di comando di Commerce e l’ambiente di sviluppo del loro progetto.

## Informazioni fornite dal toolkit

| Funzionalità | Descrizione |
| --- | --- |
| Valutazione della compatibilità | Prima fase di `/upgrade-hop`. Produce una valutazione HTML di sola lettura di core, servizi, PHP, estensione di terze parti e compatibilità delle patch, con classificazioni di complessità High, Medium o Small. |
| Pianificazione dell&#39;aggiornamento | Trasforma la valutazione in un elenco di attività ordinato e in grado di riconoscere le dipendenze e in una roadmap di aggiornamento. Planning non autorizza nulla. |
| Analisi hop | Raccoglie i risultati dello strumento di compatibilità per l’aggiornamento (UCT) per la destinazione, li classifica e genera un rapporto pre-hop con rischi e bloccanti. |
| Esecuzione approvata | Applica le modifiche approvate separatamente un&#39;attività alla volta con `/upgrade-hop-execute`, le convalida e registra i risultati. |
| Preparazione all’implementazione | Fase finale di `/upgrade-hop-execute`. Verifica la fattibilità e produce un runbook di distribuzione gestito da utenti umani. Il toolkit non viene distribuito. |
| Stato e guida | `/upgrade-help` mostra la posizione dell&#39;aggiornamento, il comando successivo esatto e risponde alle domande. È di sola lettura. |
| Aggiornamenti dei requisiti di servizio | `/upgrade-hop --require mariadb=10.6` trova la versione più bassa che soddisfa un requisito di servizio. |
| Cancello di sicurezza | Analizza le modifiche al codice generate dall’intelligenza artificiale prima che vengano applicate e richiede l’approvazione umana tipizzata per le modifiche sensibili. |

## Relazione tra toolkit e UCT

Lo strumento di compatibilità per l&#39;aggiornamento di [Upgrade](../upgrade-compatibility-tool/overview.md) (UCT) analizza i moduli installati e il codice di base rispetto a una versione di Commerce di destinazione. Commerce Upgrade Toolkit utilizza le prove UCT come parte di un flusso di lavoro più ampio di valutazione, analisi e convalida. Non sostituisce la TDU.

Il programma di installazione di Toolkit non installa UCT. Se durante l&#39;esecuzione della valutazione manca UCT, l&#39;agente può installare una copia autonoma nella directory `var/commerce-upgrade/uct-standalone` del progetto, ma solo dopo l&#39;approvazione dei comandi esatti.

Una valutazione completa della compatibilità richiede un eseguibile UCT funzionante, analisi richieste riuscite e supporto della normalizzazione dei risultati acquisiti. L&#39;elenco di task prodotto dalla fase di pianificazione non è una valutazione della compatibilità. Vedi [limitazioni note](limitations.md#compatibility-evidence).

## Termini chiave {#key-terms}

| Termine | Definizione |
|---|---|
| Hop | Un aggiornamento dalla versione [!DNL Commerce] corrente alla versione successiva alla quale si applica il toolkit. Un hop include la valutazione, la pianificazione, l&#39;analisi, l&#39;approvazione, l&#39;esecuzione e la convalida. |
| Versione intermedia | Una versione tra la versione corrente e la versione di destinazione. Se non è possibile eseguire un aggiornamento diretto, è possibile confermare una versione intermedia e il toolkit completa un hop per la prima volta. |
| Risultati scansione | Output di [Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) (UCT) letto dal toolkit per valutare il progetto. |
| Risultato in quarantena | Rilevamento della scansione che il toolkit viene accantonato perché non può essere classificato automaticamente. Prima di continuare, è necessario esaminarlo. |
| Blocco | Gruppo di attività correlate convalidate insieme dal toolkit. Utilizzare `--chunk=N` per riprendere in un blocco specifico. |
| Elemento posticipato | Un&#39;attività che si rimanda a un hop successivo o a dopo la distribuzione. Risolvi o approva tutti gli elementi differiti prima della distribuzione. |
| Runbook di distribuzione | Una guida dettagliata che il team segue per distribuire il progetto aggiornato. Il toolkit crea il runbook ma non distribuisce il progetto. |

## Introduzione

1. Rivedi i prerequisiti e [installa il toolkit](installation.md) dal terminale host (macOS, Linux o WSL) o all&#39;interno del contenitore di sviluppo Linux.
1. Apri lo stesso pagamento Commerce in GitHub Copilot o Claude Code.
1. Esegui `/upgrade-hop` nella chat agente. La prima esecuzione inizia con una valutazione della compatibilità di sola lettura. Esegui nuovamente per ogni fase successiva: Pianifica, quindi Analizza.
1. Esaminare i risultati prima di eseguire `/upgrade-hop-execute` per applicare le modifiche approvate.

Per comandi, esempi, prompt in linguaggio naturale e un diagramma del flusso di lavoro, vedere [flusso di lavoro di utilizzo e aggiornamento](usage.md).

Se l&#39;individuazione in tempo reale non è ancora approvata o disponibile, `/upgrade-hop` può fornire una roadmap provvisoria in chat da input noti non segreti. Non esegue comandi di progetto o scrive lo stato del progetto senza le approvazioni necessarie. Una roadmap provvisoria non è un’autorizzazione per eseguire un aggiornamento. Vedi [pianificazione senza individuazione in tempo reale](usage.md#planning-without-live-discovery).

## Guide in questa sezione

| Guida | Descrizione |
| --- | --- |
| [Installazione e configurazione](installation.md) | Requisiti dell&#39;ambiente di sviluppo, installazione CLI, configurazione degli agenti, verifica e aggiornamenti. |
| [Flusso di lavoro di utilizzo e aggiornamento](usage.md) | Valutazione, pianificazione, analisi hop, esecuzione approvata, prompt in linguaggio naturale, approvazioni, report e preparazione della distribuzione. |
| [Risoluzione dei problemi](troubleshooting.md) | Installazione, ambiente, prove UCT e ripristino con aggiornamento interrotto. |
| [Limitazioni note e considerazioni](limitations.md) | Limiti della piattaforma, valutazioni incomplete, approvazioni, gestione dei dati e operazioni controllate dall&#39;uomo. |

## Risorse e feedback

- [Archivio Commerce Upgrade Toolkit](https://github.com/adobe/commerce-upgrade-toolkit)
- [Panoramica del processo di aggiornamento di Commerce](../overview.md)
- [Aggiorna runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Guida alla configurazione di Toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [Segnalare un problema del toolkit](https://github.com/adobe/commerce-upgrade-toolkit/issues)

Non includere codice cliente, credenziali, dati personali o materiale riservato in questioni pubbliche. Segnala le vulnerabilità sospette tramite [il canale di segnalazione della sicurezza di Adobe](https://helpx.adobe.com/it/security/alertus.html).
