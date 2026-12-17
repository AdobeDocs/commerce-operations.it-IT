---
title: Installazione e configurazione di Commerce Upgrade Toolkit
description: Scopri come installare Commerce Upgrade Toolkit e configurare il progetto Adobe Commerce per gli aggiornamenti assistiti da IA con GitHub Copilot o Claude Code.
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
source-wordcount: '1960'
ht-degree: 0%
---

# Installazione e configurazione

Imposta Commerce Upgrade Toolkit per valutare, pianificare ed eseguire gli aggiornamenti di Adobe Commerce con GitHub Copilot o Claude Code. Scegli il terminale host o un contenitore di sviluppo Linux esistente per installare il plug-in toolkit e configurare il progetto Commerce utilizzato dall&#39;agente di codifica.

>[!NOTE]
>
>Commerce Upgrade Toolkit è attualmente disponibile in versione beta. Caratteristiche, comandi e comportamenti potrebbero cambiare prima della disponibilità generale.

Commerce Upgrade Toolkit utilizza lo strumento di compatibilità per l&#39;aggiornamento di [Upgrade](../upgrade-compatibility-tool/overview.md) (UCT) per valutare il progetto, quindi ti guida attraverso la pianificazione e l&#39;applicazione dell&#39;aggiornamento.

## Prerequisiti

I seguenti requisiti si applicano all&#39;installazione. Ulteriori requisiti per la prima valutazione sono elencati in [Apri il progetto nel tuo agente di codifica](#open-the-project-in-your-coding-agent).

| Requisito | Dettagli |
| --- | --- |
| Ambiente di sviluppo | Node.js 22 o versione successiva e npm, installati sull’host (macOS, Linux o Windows tramite WSL) o all’interno del contenitore di sviluppo Linux del progetto. L&#39;installazione nativa di Windows non è supportata. |
| progetto Commerce | Estrazione locale o di sviluppo esistente con `composer.json` e `bin/magento`, scrivibile dal normale utente di sviluppo. Per la configurazione dell’host, il percorso del progetto e le relative directory principali non devono contenere collegamenti simbolici. |
| Agente di codifica | GitHub Copilot o Claude Code, installato e autenticato. |

>[!NOTE]
>
>Utilizza un ambiente di sviluppo senza accesso o credenziali di produzione. Non eseguire il programma di installazione come radice o utilizzare `sudo` per installare il toolkit. Prima di avviare un aggiornamento, eseguire il backup del database locale e del file `app/etc/env.php`.

## Funzionamento della configurazione

Il comando `aio commerce upgrade tools-setup` scarica il toolkit da npm e installa i file del flusso di lavoro per l&#39;agente di codifica selezionato nel progetto Commerce. Verifica la versione installata e l&#39;integrità del file gestito, quindi copia `upgrade-workflow.md` e `upgrade-runbook.md` nella cartella `docs/` del progetto. Il programma di installazione scrive i file toolkit ma non installa il codice dell&#39;applicazione UCT né modifica il codice dell&#39;applicazione, le dipendenze npm del progetto o il file di blocco npm del progetto.

Quando viene richiesto di selezionare un toolkit agente per il progetto, scegliere GitHub Copilot o Claude Code. Il plug-in `@adobe/commerce-upgrade-toolkit` fornisce il comando di installazione ed è l&#39;unico plug-in richiesto. Non sostituire `aio commerce extensibility tools-setup`, che configura strumenti diversi per l&#39;estensibilità di Commerce.

| Agente | File installati | Indicatore di versione |
| --- | --- | --- |
| Copilota GitHub | `.github/` istruzioni, agenti, abilità e assistenti | `.github/context/.commerce-upgrade-version` |
| Claude Code | `.claude/` flussi di lavoro e helper, più `CLAUDE.md` | `.claude/context/.commerce-upgrade-version` |

Continua solo dopo il completamento dell&#39;installazione dei report. Un pacchetto scaricato o un marcatore di versione da solo non prova che l’installazione sia stata completata correttamente. Risolvi gli errori segnalati prima di avviare un flusso di lavoro.

## Scegliere la posizione in cui eseguire la configurazione

Scegliere un ambiente di configurazione. In entrambi gli ambienti, installare Adobe I/O CLI e il plug-in toolkit, quindi eseguire il programma di installazione e selezionare [!UICONTROL GitHub Copilot] o [!UICONTROL Claude Code]. Entrambe le opzioni consentono di copiare i file del flusso di lavoro nello stesso progetto Commerce. Non è necessario installare il toolkit in entrambi i punti.

Per l’opzione A, Node.js, Adobe I/O CLI e il plug-in toolkit vengono eseguiti sull’host. Non è necessario installarli nel contenitore Commerce.

- **Opzione A: terminale host**. Utilizzare macOS, Linux o Windows tramite WSL. Scegliere questa opzione se si utilizza macOS o se il contenitore di sviluppo non è in grado di raggiungere il registro npm.
- **Opzione B: contenitore di sviluppo Linux**. Utilizzare questa opzione se si preferisce installare CLI e il plug-in all&#39;interno del contenitore. Il contenitore deve disporre di Node.js 22 o versione successiva e accedere al Registro di sistema npm.

| Componente | Dove viene eseguito |
| --- | --- |
| Adobe I/O CLI, plug-in toolkit e configurazione | Sull&#39;host per l&#39;opzione A o all&#39;interno del contenitore di sviluppo per l&#39;opzione B. |
| Agente di codifica | Sull&#39;host, con accesso agli stessi file del flusso di lavoro Commerce estratti e installati. |
| Comandi Magento, Composer e UCT | Nell’ambiente di sviluppo esistente del progetto, tramite il wrapper dei comandi rilevato dai flussi di lavoro o direttamente in una shell Linux semplice. |

Dopo aver completato l&#39;opzione scelta, continua con [Apri il progetto nell&#39;agente di codifica](#open-the-project-in-your-coding-agent).

## Opzione A: configurazione dal terminale host

Esegui i seguenti passaggi nel terminale host. In Windows, utilizzare WSL anziché una shell Windows nativa. Il contenitore Commerce rimane invariato.

1. Controlla Node.js e npm:

   ```bash
   node --version
   npm --version
   ```

   Prima di continuare, verifica che la versione di Node.js sia 22 o successiva. Se Node.js è mancante o è precedente alla versione 22, installalo o aggiornalo.

1. Installa Adobe I/O CLI e verifica che:

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   Se `aio` è già installato, ignorare l&#39;installazione ed eseguire `aio --version`. Se npm segnala `EACCES`, utilizza i [passaggi per l&#39;installazione della home utente](#install-adobe-io-cli) invece di `sudo`. Questi passaggi funzionano anche sull’host.

1. Installare il plug-in toolkit e verificare che la configurazione sia disponibile:

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   Se il plug-in è già installato, aggiornarlo con `aio plugins:update`, quindi verificare la Guida all&#39;installazione. Le versioni dei plug-in precedenti alla 1.0.9 rifiutano gli host macOS.

1. Vai alla directory principale del progetto Commerce sull&#39;host ed esegui l&#39;installazione:

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   Utilizza il percorso host del progetto senza collegamenti simbolici in esso o nelle directory principali. Utilizzare `cd -P /path/to/commerce/project` per risolvere un percorso collegato prima di eseguire l&#39;installazione. Scegliere **[!UICONTROL GitHub Copilot]** o **[!UICONTROL Claude Code]** quando richiesto. Vedere [esempio di output di installazione](#example-setup-output).

Se il file system del progetto non è in grado di fornire le scritture protette richieste dall&#39;installazione, utilizzare un volume locale o il fallback temporaneo del contenitore Linux [del toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container). In macOS, alcuni volumi di rete o esterni non supportano i percorsi `/.vol` basati su inode richiesti.

Conferma il completamento dell&#39;installazione dei report, quindi continua con [Apri il progetto nell&#39;agente di codifica](#open-the-project-in-your-coding-agent). Non è necessario completare l&#39;opzione B.

## Opzione B: configurazione all’interno del contenitore di sviluppo Linux

Esegui i seguenti passaggi all’interno della shell di sviluppo Linux del progetto. L’installazione o l’aggiornamento degli strumenti sull’host non modifica il runtime del contenitore.

### Inserisci la shell di sviluppo Linux

Avvia l’ambiente di sviluppo esistente del progetto. Dal **terminale host**, immettere la relativa shell Linux utilizzando il comando documentato per tale ambiente.

| Ambiente | Esempio di comando shell |
| --- | --- |
| Direttore | `warden shell` |
| Docker cloud per Commerce | `./bin/magento-docker bash` se fornito dal progetto; altrimenti `docker compose run --rm deploy bash`. |
| Markshust Docker Magento | `bin/bash` |
| Altri ambienti di composizione Docker | Identificare il servizio di sviluppo con `docker compose ps`, quindi eseguire `docker compose exec <service> bash`. |
| Altri ambienti Docker | Identificare il contenitore di sviluppo con `docker ps`, quindi eseguire `docker exec -it <container> bash`. |
| Linux senza Docker | Utilizza il terminale normale nella directory principale del progetto Commerce. |

Sostituire i segnaposto con il nome effettivo del servizio o del contenitore. Scegliere un servizio che esegue il mount dell&#39;origine di Commerce, non un servizio di database o di cache. Usa `sh` se Bash non è disponibile e segui la documentazione del tuo ambiente quando i suoi helper shell sono diversi.

All’interno della shell di sviluppo, verifica il sistema operativo e il runtime:

```bash
uname -s
node --version
npm --version
```

Continua solo se `uname -s` segnala `Linux` e Node.js è versione 22 o successiva. L’installazione o l’aggiornamento di Node.js sull’host non modifica il runtime del contenitore.

>[!NOTE]
>
>`docker compose run --rm deploy bash` avvia un contenitore temporaneo. Tieni aperta la shell attraverso la configurazione. Mantenere la home dell&#39;utente di sviluppo utilizzando la configurazione supportata dell&#39;ambiente o prevedere di reinstallare CLI e il plug-in dopo la ricreazione del contenitore.

### Installare Adobe I/O CLI

Esegui questi comandi separatamente all&#39;interno della shell di sviluppo Linux.

1. Aggiungere la directory di installazione di proprietà dell&#39;utente a `PATH`:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   Mantenere questa riga nel file di avvio della shell dell&#39;utente di sviluppo, ad esempio `~/.bashrc` o `~/.zshrc`.

1. Installare Adobe I/O CLI:

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   Se CLI è già installato per questo utente di sviluppo, ignorare l&#39;installazione.

1. Verificare la CLI:

   ```bash
   aio --version
   ```

### Installare il plug-in toolkit

Nella stessa shell Linux, installa il plug-in e verifica che il relativo comando di installazione sia disponibile:

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

Se il plug-in è già installato, aggiornarlo con `aio plugins:update`, quindi verificare la Guida all&#39;installazione.

### Configurare il progetto Commerce

Esegui l’installazione dalla directory principale del progetto Commerce per installare i flussi di lavoro per l’agente di codifica selezionato.

1. Vai alla directory principale del progetto Commerce **all&#39;interno di Linux**:

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   Utilizza il percorso del progetto del contenitore, non un percorso host come `/Users/...`. Ignora `cd` se sei già nella directory principale del progetto.

1. Esegui installazione:

   ```bash
   aio commerce upgrade tools-setup
   ```

1. Select **[!UICONTROL GitHub Copilot]** o **[!UICONTROL Claude Code]** quando richiesto. Per selezionare esplicitamente un agente:

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   Per Claude Code, utilizzare `--agent "Claude Code"`. Vedere [esempio di output di installazione](#example-setup-output).

L’interfaccia CLI e il plug-in vengono installati nella home dell’utente del contenitore, separatamente dall’origine Commerce. Se la home non viene mantenuta, reinstallare CLI e il plug-in dopo aver ricreato il contenitore.

Conferma il completamento dell&#39;installazione dei report, quindi continua con [Apri il progetto nell&#39;agente di codifica](#open-the-project-in-your-coding-agent). Non è necessario completare l&#39;opzione A.

## Apri il progetto nell’agente di codifica

Apri lo stesso checkout di Commerce in GitHub Copilot o Claude Code, quindi riavvia o ricarica la sessione dell’agente.

Prima di iniziare la prima valutazione, esaminare i seguenti requisiti. Non sono necessari per installare il toolkit.

| Requisito | Dettagli |
| --- | --- |
| Backup | Backup del database locale e di `app/etc/env.php`, inclusa la chiave di crittografia, eseguito prima di avviare ogni hop di aggiornamento. Archiviare i backup all&#39;esterno dell&#39;archivio del progetto. |
| Ricerca nella documentazione | Python 3 con un archivio di CA e un curl affidabili, disponibile dove l’agente di codifica esegue la ricerca. |
| Valutazione della compatibilità | Una valutazione completa richiede l’utilizzo di un’unità UCT, il completamento delle scansioni richieste e il supporto della normalizzazione. Se UCT non è presente, l’agente può installare una copia autonoma nel progetto dopo l’approvazione dei comandi esatti. |

Per entrambe le opzioni di installazione, l&#39;agente può essere eseguito sull&#39;host se i file installati sono visibili nello stesso check-out tramite il bind mount del progetto o la sincronizzazione bidirezionale. Attendere la sincronizzazione prima di ricaricare.

I flussi di lavoro rilevano Warden, Cloud Docker, Markshust, altre impostazioni Docker o una shell Linux semplice ed eseguono i comandi Magento, Composer e UCT in tale ambiente di sviluppo tramite il wrapper appropriato, ad esempio `warden shell --`. L&#39;installazione dei file del flusso di lavoro sull&#39;host non concede l&#39;autorizzazione per eseguire operazioni di progetto al di fuori dell&#39;ambiente di sviluppo approvato.

Nella chat dell&#39;agente **, non nel terminale**, eseguire:

```text
/upgrade-hop
```

La prima esecuzione avvia la fase di valutazione, una valutazione della compatibilità in sola lettura. L’agente richiede la versione dell’edizione e di destinazione o consiglia una destinazione. Esegui di nuovo `/upgrade-hop` per ogni fase successiva. Continua con [flusso di lavoro di utilizzo e aggiornamento](usage.md) per l&#39;intero flusso di lavoro oppure esegui `/upgrade-help` in qualsiasi momento per visualizzare il passaggio successivo.

Puoi anche descrivere cosa desideri in linguaggio semplice, ad esempio: &quot;Valuta l’aggiornamento di questo progetto ad Adobe Commerce 2.4.9&quot;. Consulta [richieste in linguaggio naturale](usage.md#use-natural-language-prompts).

## Ridurre i prompt di approvazione dell’editor (facoltativo)

L&#39;agente di codifica o l&#39;editor potrebbero richiedere separatamente l&#39;autorizzazione per l&#39;esecuzione dei comandi del terminale. Per ridurre queste richieste, configura le approvazioni per i comandi esatti di sola lettura utilizzando le impostazioni delle autorizzazioni dell’agente o dell’editor.

Negli esempi seguenti viene utilizzata l&#39;installazione di Claude Code:

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

Per GitHub Copilot, utilizza `.github/` invece di `.claude/` nel percorso helper.

Mantieni `bin/magento --version` soggetto all&#39;approvazione per esecuzione perché esegue PHP dall&#39;estrazione e dalle relative dipendenze.

Se un comando viene eseguito tramite un wrapper dell&#39;ambiente, includerlo nel relativo modello configurato. Ad esempio, sostituisci `"/^php -v$/"` con `"/^warden shell -c 'php -v'$/"` per farlo corrispondere a `warden shell -c 'php -v'`. Lascia aperti i comandi eseguiti direttamente sull&#39;host.

>[!NOTE]
>
>Non approvare i comandi in senso lato o attivare un&#39;opzione consenti tutto. Mantenere l&#39;approvazione limitata ai comandi esatti di sola lettura. Queste autorizzazioni non sostituiscono le approvazioni del flusso di lavoro toolkit.

## Aggiornare il toolkit

Aggiornare il plug-in CLI nella stessa posizione in cui è stato installato (l&#39;host per l&#39;opzione A o il contenitore per l&#39;opzione B) e come lo stesso utente:

```bash
aio plugins:update
```

Le versioni dei plug-in precedenti alla 1.0.9 rifiutano gli host macOS, pertanto aggiorna il plug-in prima di eseguire nuovamente la configurazione.

Dalla directory principale del progetto Commerce nello stesso ambiente, esegui nuovamente la configurazione e seleziona lo stesso agente:

```bash
aio commerce upgrade tools-setup
```

Il programma di installazione mantiene le istruzioni e lo stato di proprietà del progetto, segnala le modifiche apportate ai file gestiti e rifiuta i downgrade. Gli aggiornamenti dei plug-in sono distinti dall’aggiornamento dei flussi di lavoro installati nei progetti. Esegui nuovamente la configurazione del progetto dopo aver aggiornato il plug-in, quindi riavvia o ricarica l’agente di codifica.

Prima di riprendere un&#39;installazione conservata, interrompere le sessioni dell&#39;agente esistente e rivedere le [istruzioni per il ripristino dell&#39;installazione esistente](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) del toolkit. L’aggiornamento delle risorse gestite non revoca le autorizzazioni host concesse in precedenza né rimuove tutti gli hook legacy.

Se l&#39;installazione o l&#39;aggiornamento non riesce, vedere [risoluzione dei problemi](troubleshooting.md).

## Opzioni del comando di installazione {#setup-options}

Utilizzare queste opzioni con `aio commerce upgrade tools-setup` per selezionare l&#39;agente di codifica, la directory del progetto o la versione del toolkit.

| Opzione | Finalità |
| --- | --- |
| `--agent`, `-a` | Select `GitHub Copilot` o `Claude Code`. Richiede se omesso. |
| `--project`, `-p` | Select è un progetto Commerce esistente. Impostazione predefinita della directory corrente. |
| `--tools-version`, `-v` | Select: versione del toolkit o tag npm esatto. Impostazione predefinita: `latest`. |

## Esempio di output di configurazione

Gli esempi seguenti mostrano l’output di installazione per GitHub Copilot e Claude Code dopo l’installazione del plug-in. I percorsi dei progetti sono segnaposto; i numeri di versione, il conteggio dei pacchetti e la tempistica variano a seconda dell’installazione.

### Copilota GitHub

Questo esempio mostra un’installazione GitHub Copilot completata, inclusi i file del flusso di lavoro copiati e i passaggi successivi.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### Claude Code

Questo esempio utilizza un progetto che contiene già `CLAUDE.md`. Il file esistente viene mantenuto.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
