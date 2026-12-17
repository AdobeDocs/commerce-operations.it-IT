---
title: Utilizzare Commerce Upgrade Toolkit
description: Valutare la compatibilità, pianificare e analizzare i passaggi di aggiornamento, eseguire le modifiche approvate e preparare un runbook di distribuzione con Commerce Upgrade Toolkit.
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
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '2134'
ht-degree: 0%
---
# Utilizzo e aggiornamento del flusso di lavoro

Dopo aver completato l’installazione, apri la directory principale del progetto Commerce nell’agente di codifica. Directory che contiene `composer.json` e `bin/magento`. Esegui i comandi barra nella chat agente, non in un terminale. La sessione agente corrente coordina il flusso di lavoro, pertanto non è necessario selezionare un agente personalizzato.

Il toolkit fornisce tre comandi:

- `/upgrade-hop` esegue le fasi di sola lettura (valutazione, pianificazione e analisi).
- `/upgrade-hop-execute` applica le modifiche approvate e prepara la distribuzione.
- `/upgrade-help` report in cui sei.

Un hop è un aggiornamento da una versione Commerce alla successiva.

Inizia con `/upgrade-hop`. Rivedere e approvare ogni hop separatamente anziché trattare i comandi come uno script da eseguire senza revisione.

## Riferimento comando

Sostituisci `<version>` con la versione di destinazione esaminata. Non inserire letteralmente le parentesi angolari o il segnaposto. Le parentesi quadre contrassegnano gli argomenti facoltativi.

| Comando | Finalità |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | Esegue una fase di sola lettura per ogni esecuzione: **Valutazione**, **Piano**, quindi **Analisi**. Una esecuzione semplice avvia la fase successiva e si interrompe. Richiede l’edizione e il target oppure consiglia una versione. Utilizzare `--require mariadb=10.6` per trovare la versione più bassa che soddisfi un requisito di servizio. |
| `/upgrade-hop-execute [version]` | Applica modifiche approvate separatamente per un hop, con gate di convalida e di sicurezza. Utilizzare `--task=ID` per selezionare un&#39;attività o `--chunk=N` per riprendere da un blocco. Al termine di ogni hop, la relativa fase **Distribuzione** genera controlli di fattibilità e un runbook gestito da utenti umani. Non distribuisce. |
| `/upgrade-help [topic]` | Guida di sola lettura. Mostra la posizione dell&#39;aggiornamento, il comando successivo esatto e risponde a domande come `/upgrade-help approvals` o `/upgrade-help uct`. |

Un `/upgrade-hop` nudo non esegue mai una fase nel successivo e `/upgrade-hop-execute` non inizia mai a modificare il codice senza la tua conferma. Se non si è sicuri di cosa eseguire, utilizzare `/upgrade-help`.

## Aggiorna flusso di lavoro

![Diagramma del flusso di lavoro di aggiornamento che mostra le fasi di valutazione, pianificazione, analisi, approvazione, esecuzione e distribuzione.](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **Valutazione.** Esegui `/upgrade-hop`. Conferma il progetto e l’ambiente locale o di sviluppo, la tua edizione e la versione di destinazione.

   Il toolkit genera una valutazione di compatibilità HTML di sola lettura che valuta ogni area **Alta**, **Medium** o **Piccola** complessità.

1. **Piano.** Esegui di nuovo `/upgrade-hop`.

   Il toolkit trasforma la valutazione in un elenco di attività ordinate e scrive lo stato di aggiornamento. Planning non autorizza modifiche al codice o alle dipendenze dell&#39;applicazione.

1. **Analizza.** Esegui di nuovo `/upgrade-hop`.

   Il toolkit raccoglie [i risultati di Upgrade Compatibility Tool (UCT)](../upgrade-compatibility-tool/overview.md) e genera un report pre-hop. Riutilizza la scansione di valutazione quando le prove corrispondono ancora.

1. **Rivedi e approva** il report pre-hop e risolvi eventuali blocchi.

   Quindi approvate ogni modifica che desiderate che apporti il toolkit. I bloccanti includono risultati di scansione mancanti e risultati messi in quarantena dal toolkit messo da parte per la revisione. Per assistenza, vedere [Risoluzione dei problemi relativi a Commerce Upgrade Toolkit](troubleshooting.md). Un report o un elenco di attività non approva le modifiche.

1. **Esegui e convalida.** Esegui `/upgrade-hop-execute`. Verificare di disporre dei backup correnti e approvare ogni modifica prima che venga apportata dal toolkit.

   Rieseguire `/upgrade-hop-execute` dopo ogni attività fino a quando il toolkit segnala il completamento dell&#39;hop. Il toolkit esegue un&#39;attività eseguibile per ogni chiamata in ordine di dipendenza e convalida ogni gruppo di attività e l&#39;hop completato.

1. **Ripeti se necessario.**

   Se il toolkit non può essere aggiornato direttamente alla versione di destinazione, si consiglia una versione intermedia. Confermare la versione intermedia, quindi completare le fasi Valuta tramite Esegui e convalida per tale hop. Al termine dell&#39;hop, eseguire di nuovo `/upgrade-hop`. Il toolkit avvia un nuovo hop nella fase di valutazione e punta alla versione di destinazione originale. Ripetere l&#39;operazione finché il toolkit non segnala che il progetto è nella versione di destinazione. Quindi continua a distribuire.

1. **Distribuisci.** Dopo aver completato tutti i passaggi pianificati e risolto o approvato tutti gli elementi differiti, eseguire `/upgrade-hop-execute`.

   Il toolkit verifica la fattibilità della distribuzione e crea un runbook di distribuzione. Non distribuisce il progetto. L&#39;utente approva ed esegue la distribuzione.

>[!NOTE]
>
>Eseguire il backup del database locale e del file `app/etc/env.php`, inclusa la chiave di crittografia, prima di ogni hop. Mantenere i backup al di fuori dei report pubblici e del controllo del codice sorgente. L&#39;installazione di produzione, le modifiche all&#39;infrastruttura e le operazioni basate su chiavi di crittografia rimangono controllate dall&#39;uomo.

## Elementi coperti dalla valutazione

La fase di valutazione è di sola lettura. Valuta:

- **Adobe Commerce Core e Platform** - La versione installata viene letta dal file di blocco del progetto. Il toolkit consiglia una destinazione, ma non ne seleziona mai una senza di te.
- **Servizi e PHP**—Versioni del servizio richieste e la versione PHP per la versione di destinazione.
- **Estensioni di terze parti**: ogni estensione viene risolta con Composer rispetto alla piattaforma PHP di destinazione. Il report mostra tre colonne separate: **Risoluzione compositore, compatibilità Adobe Commerce (UCT) e compatibilità PHP (PHPStan)**
- **Patch e personalizzazioni**: le patch vengono verificate rispetto a una struttura di versione di destinazione eliminata.

La valutazione esegue un&#39;analisi UCT con `--ignore-current-version-compatibility-issues`. Se l&#39;unità UCT installata non supporta tale opzione, il toolkit esegue una coppia di scansione linea di base e destinazione.

Alcuni passaggi di valutazione scrivono solo nella directory `var/commerce-upgrade/` e si interrompono per l&#39;approvazione dei comandi esatti. Consulta [approvazioni per le quali potresti essere richiesto](#approvals-you-may-be-asked-for).

## Esempio: valutare, pianificare, analizzare ed eseguire

Nella chat degli agenti, inizia con:

```text
/upgrade-hop
```

Rispondere alle richieste dell&#39;edizione e del target ed esaminare il rapporto di valutazione. Supponiamo di scegliere `2.4.9` come destinazione. Esegui nuovamente `/upgrade-hop` per creare l&#39;elenco attività e analizzare ancora:

```text
/upgrade-hop 2.4.9
```

La versione è illustrativa, non è un consiglio per ogni progetto. Scegliere la versione supportata dalla versione corrente effettiva, dall&#39;ambiente, dalle dipendenze e dalla valutazione rivista.

Rivedi il rapporto pre-hop e risolvi eventuali blocchi, quindi esegui il seguente comando. Quando richiesto, esaminare e approvare ogni modifica esatta prima che venga applicata dal toolkit:

```text
/upgrade-hop-execute 2.4.9
```

La versione è facoltativa nelle esecuzioni successive. Se la convalida non riesce, mantenere l&#39;hop incompleto, risolvere l&#39;errore e riprendere attraverso i gate di esecuzione. Non saltare in avanti.

## Utilizza prompt in linguaggio naturale

Puoi gestire l’intero aggiornamento descrivendo cosa desideri nella chat degli agenti. GitHub Copilot seleziona l’abilità corrispondente dal linguaggio semplice. In Claude Code, il comando slash è il trigger più affidabile. Utilizzala se una richiesta in linguaggio semplice non avvia il flusso di lavoro.

Ogni porta di approvazione è ancora valida. Una richiesta in linguaggio semplice è **non** un&#39;approvazione. Backup, modifiche esatte, rotazione chiave e distribuzione di produzione rimangono passaggi confermati dall&#39;utente. Non includere mai credenziali, chiavi o token in un prompt.

Dai all&#39;agente l&#39;immagine completa del primo messaggio. Ogni risposta che includi è una domanda che l&#39;agente non deve fermare e chiedere:

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

Se non sei sicuro del target, chiedi un consiglio: &quot;Voglio eseguire l’aggiornamento ma non sai quale versione. Consigliane uno.&quot;

### Il percorso in linguaggio semplice

Segui le fasi in ordine. Ogni prompt è un esempio. Utilizza la tua formulazione e sostituisci `2.4.9` con la tua versione di destinazione.

| Fase | Esempio di prompt | Funzionamento del toolkit | Operazioni eseguite |
| --- | --- | --- | --- |
| Valuta | `Assess upgrading to 2.4.9.` | `/upgrade-hop` crea una valutazione HTML di sola lettura di compatibilità, servizi, moduli di terze parti e patch. | Conferma l’edizione e la versione di destinazione se l’agente lo richiede. |
| Piano | `The assessment looks right. Build the task list.` | `/upgrade-hop` crea un elenco di attività ordinate dalla valutazione. Non autorizza nulla. | Rivedi l&#39;elenco. |
| Analizza | `Continue with the upgrade.` | `/upgrade-hop` esegue l&#39;analisi UCT, quindi si arresta. | Esamina i risultati. |
| Esegui | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute` esegue i controlli di pre-esecuzione, quindi un&#39;attività alla volta. | Conferma il backup e approva ogni modifica esatta. |
| Riprendi | `Continue with the next task.` | `/upgrade-hop-execute` esegue la successiva attività eseguibile. | Approva ogni modifica esatta. |
| Distribuisci | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute` esegue i controlli di fattibilità e scrive un runbook. Non distribuisce nulla. | Esegui tu stesso il runbook. |

In qualsiasi momento, puoi richiedere lo stato o le risposte senza modificare nulla:

| Esempio di prompt | Cosa succede |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help` mostra lo stato di sola lettura e l&#39;esatto passaggio successivo. |
| `Which third-party modules and patches will cause problems?` | L&#39;agente risponde dal rapporto di valutazione. Non corre nulla. |

### Altre cose che puoi chiedere

| Esempio di prompt | Che cosa inizia |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | Il percorso diretto. L’agente invia una richiesta una volta, con evidenza, solo se il percorso è bloccato o se la destinazione non è pubblicata. |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### Quando l&#39;agente si ferma per chiedere

Rispondi solo con la decisione. Ad esempio, se l’agente chiede come può leggere i file di origine:

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

Il fatto che il progetto sia un’istanza locale indica all’agente che non esiste accesso in produzione, ma che non sostituisce le esclusioni di lettura verificate, pertanto il toolkit può comunque chiedere. Un passaggio che non può essere completato viene visualizzato nel report come **Non valutato**, **Sconosciuto** o **Bloccato**. Non viene mai segnalato come superato.

## Approvazioni che potrebbero esserti richieste

Il toolkit si arresta per l&#39;approvazione prima dei passaggi sensibili. Approva il comando esatto o cambia ogni volta.

| Interrompi | Perché | Se rifiuti |
| --- | --- | --- |
| Avviso esecuzione di routine | Identifica l&#39;istanza locale o di sviluppo, la coppia di versioni e i comandi di routine per l&#39;esecuzione. Non è richiesta alcuna risposta. | Non applicabile. Se il toolkit rileva un segnale di produzione, si arresta. Le azioni che richiedono un’approvazione separata rimangono bloccate fino all’approvazione. |
| Installa UCT (solo quando manca) | Installa una copia autonoma in `var/commerce-upgrade/uct-standalone`. L’agente controlla successivamente l’installazione. | Sospendi o continua incompleto con UCT visualizzato come **Non valutato**. |
| Applicazione di patch su un albero di prova | Esegue due comandi Compositore che creano una struttura delle versioni di destinazione da eliminare. | Le righe della patch rimangono **Non valutate**. |
| Risoluzione di terze parti | Esegue la risoluzione del Compositore rispetto alla piattaforma PHP di destinazione. | Le colonne del Compositore di terze parti rimangono **Non valutate**. |
| Strumento di compatibilità PHP | Installa PHPStan solo in `var/commerce-upgrade/tools/phpstan/`. I file di Project Composer non vengono modificati. | La compatibilità PHP rimane **Non valutata**. |
| Modifiche esatte | Ogni modifica proposta viene approvata singolarmente. | La modifica non viene applicata. |
| Modifiche sensibili | Il codice sensibile alla sicurezza richiede un&#39;approvazione di tipo. Vedere il paragrafo seguente. | Modifica bloccata. |

Installa UCT una volta prima della prima esecuzione e tale interruzione scompare nelle esecuzioni successive.

Per una modifica sensibile, eseguire il comando approval nel proprio terminale, come indicato nel prompt, e digitare la frase completa `APPROVE` seguita dal codice di 12 caratteri visualizzato, ad esempio `APPROVE 3fa9c0b17d2e`. La digitazione solo di `APPROVE` è rifiutata. Eseguire `/upgrade-help approvals` per i passaggi esatti.

Il lettore controllato blocca i percorsi delle credenziali noti, inclusi `auth.json`, `.env` file e `env.php`. Le sue esclusioni non si applicano agli strumenti dell’agente nativo o ai comandi shell. Prima di utilizzare gli strumenti di file nativi, utilizza uno snapshot rivisto e privo di segreto e verifica le esclusioni di lettura degli host. Consulta le [linee guida sulla sicurezza del toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) nell&#39;archivio di origine GitHub del toolkit di aggiornamento. Registra i riferimenti di backup come percorso all&#39;esterno del repository, come URI, ID `vault:` o ID `ticket:`. Non includere mai le credenziali.

## Pianificazione senza individuazione live

Se l&#39;ambiente locale o di sviluppo, l&#39;accesso all&#39;origine o l&#39;ambito di individuazione non è ancora approvato o disponibile, richiedere una **roadmap provvisoria - esecuzione non autorizzata** nella chat agente. Specifica la versione, l’edizione e la destinazione di Commerce correnti, se note. Puoi contrassegnare gli input non risolti come sconosciuti o saltarli per il momento.

La risposta provvisoria separa i fatti noti dalle proposte ed elenca le incognite, le azioni bloccate, le prove mancanti o le approvazioni e le fasi successive. Utilizza fatti forniti non segreti e documentazione pubblica consentita. Non esamina un’estrazione non rivista, non esegue comandi di progetto e non scrive lo stato e i rapporti del progetto senza le approvazioni richieste. L&#39;evidenza di versione mancante produce un elenco di controllo senza versione, non hop di aggiornamento inventati.

Per continuare con il rilevamento live, verifica che l’istanza locale o di sviluppo esatta non disponga di credenziali di produzione o di accesso. Rivedi l’avviso di esecuzione di routine e rispondi a eventuali richieste di approvazione separate prima che le azioni interessate procedano. Esaminare la valutazione risultante prima di pianificare. I dati forniti in precedenza non sostituiscono le approvazioni richieste.

## Report e come utilizzarli

Le fasi di valutazione, pianificazione e analisi scrivono lo stato del toolkit e creano report nel progetto senza modificare il codice o le dipendenze dell&#39;applicazione.

| Fase | Output | Rivedi elemento attivo |
| --- | --- | --- |
| Valuta | Valutazione della compatibilità di HTML di sola lettura, salvata come `upgrade-assessment-{date}.html` in `.claude/reports/` o `.github/reports/` | Risultati sulla compatibilità, valutazioni della complessità, stato di terze parti e patch, servizi, limitazioni e input client richiesto. |
| Piano | Stato di aggiornamento salvato come `upgrade-state.md` in `.claude/context/` o `.github/context/` e roadmap di aggiornamento salvato come `output/upgrade-roadmap-{date}.html` | Ordine attività, presupposti dell&#39;ambiente e rischi. |
| Analizza | Rapporto pre-hop | Risultati, lavori proposti, decisioni, rischi e blocchi per un target. |
| Esegui | Rapporto post-hop e stato aggiornato | Modifiche applicate, risultati della convalida e lavoro rimanente. Il completamento richiede il superamento della convalida. |
| Distribuisci | Verdetto di preparazione e runbook di distribuzione | Blocchi di preparazione e istruzioni di distribuzione gestite da operatori umani. |

I report sono file locali autonomi nel progetto Commerce. La creazione o la revisione di un report non autorizza le modifiche. La sessione dell’agente corrente esegue scansioni e normalizzazioni approvate e l’agente di documentazione compone i rapporti. La valutazione è disponibile solo in HTML.

Il toolkit registra anche un registro di controllo in `.commerce-upgrade/audit-log.jsonl`. Contiene percorsi e hash, senza codice sorgente. I file di lavoro temporanei sono archiviati in `var/commerce-upgrade/`.

La generazione del report non cancella i gate di scansione, quarantena, convalida o approvazione della distribuzione. Non riutilizzare i rapporti non aggiornati dopo un&#39;acquisizione o una pubblicazione non riuscita. Non modificare `upgrade-state.md` manualmente.

## Riprendere un aggiornamento interrotto

Eseguire `/upgrade-help` per identificare la fase corrente e il comando successivo, quindi eseguire il comando per riprendere. Per valutare, pianificare o analizzare, utilizzare `/upgrade-hop`. Per eseguire, utilizzare `/upgrade-hop-execute <version>`. Durante l&#39;esecuzione, utilizzare `--chunk=N` per riprendere da un blocco specifico oppure `--task=ID` per selezionare un&#39;attività. Il toolkit non consente di ignorare le dipendenze non completate.

## Preparare la distribuzione

Dopo aver completato e convalidato tutti i hop approvati, eseguire:

```text
/upgrade-hop-execute
```

La fase Distribuzione verifica la fattibilità della distribuzione. Rivedi i bloccanti di preparazione e risolvili prima di procedere. Il runbook risultante supporta la distribuzione gestita dall&#39;utente. Questo comando non distribuisce l&#39;applicazione.

## Ulteriori indicazioni

- [Limitazioni note e considerazioni](limitations.md)
- [Risoluzione dei problemi](troubleshooting.md)
- [Aggiorna runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Flusso di lavoro dettagliato del toolkit e diagrammi del gate di evidenza](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
