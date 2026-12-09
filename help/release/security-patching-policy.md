---
title: Criterio di applicazione patch di sicurezza
description: Scopri le patch di sicurezza mensili di Adobe Commerce, le correzioni di sicurezza critiche isolate e le patch di sicurezza isolate e come applicare ogni aggiornamento.
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# Criterio di applicazione patch di sicurezza

A partire da gennaio 2027, Adobe Commerce fornirà le correzioni di sicurezza in base alla fase del ciclo di vita di ciascuna linea di rilascio:

- **Supporto standard o esteso:** Versioni mensili cumulative delle patch di sicurezza (`-pN`), distribuite tramite Composer. In presenza di una vulnerabilità critica con un punteggio CVSS (Common Vulnerability Scoring System) elevato, Adobe rilascia anche correzioni di sicurezza critiche opzionali isolate.
- **Periodo transitorio di sola protezione:** patch di sicurezza isolate limitate e non cumulative per Adobe Commerce 2.4.4 e 2.4.5, disponibili solo durante il [periodo transitorio di sola protezione](lifecycle-policy.md#security-only-transitional-period) di ogni riga di rilascio, al termine del supporto esteso. Adobe Commerce 2.4.6 riceve le versioni di `-pN` solo per la sicurezza invece durante il relativo periodo transitorio.

## Rilasci mensili delle patch di sicurezza

A partire da gennaio 2027, Adobe rilascerà mensilmente le patch di sicurezza per le righe di rilascio nel supporto standard o esteso come pacchetti del Compositore con versione, identificati dal suffisso `-pN`.

Queste versioni cumulative includono tutti gli hotfix di sicurezza, conformità e qualità rilasciati in precedenza per la riga di rilascio applicabile. Per mantenere la linea di base di sicurezza corrente, i clienti devono effettuare l&#39;aggiornamento alla versione più recente della patch di sicurezza.

Le patch di sicurezza per il supporto esteso sono disponibili solo per i clienti Adobe Commerce, non per le installazioni Magento Open Source.

Adobe Commerce 2.4.6 continua a ricevere le versioni di `-pN` solo per la sicurezza dal 1° settembre 2027 al 31 maggio 2028 durante il periodo transitorio di sola sicurezza, anziché patch di sicurezza isolate. Adobe non fornisce nuove correzioni di qualità per questa linea di rilascio durante tale periodo, comprese correzioni per bug funzionali inoltrati tramite il supporto Adobe Commerce.

## Correzioni di sicurezza critiche isolate

A partire da gennaio 2027, Adobe rilascerà [correzioni di sicurezza critiche isolate](versioning-policy.md#isolated-critical-security-fix) mensilmente per le righe della versione nel supporto standard o esteso quando una vulnerabilità ha un punteggio CVSS di 9,0 o superiore. L&#39;applicazione è facoltativa e la versione `-pN` corrispondente include ogni correzione. Non sostituiscono l&#39;aggiornamento alla versione più recente di `-pN`. Durante il periodo transitorio di sola sicurezza, Adobe Commerce 2.4.4 e 2.4.5 ricevono invece patch di sicurezza isolate, mentre la versione 2.4.6 riceve versioni `-pN` di sola sicurezza.

## Patch di sicurezza isolate durante il periodo transitorio di sola sicurezza

A partire da gennaio 2027, le patch di sicurezza isolate saranno disponibili solo per Adobe Commerce 2.4.4 e 2.4.5 durante i rispettivi [periodi transitori di sola sicurezza](lifecycle-policy.md#security-only-transitional-period), dopo la fine del supporto esteso.

Una patch di sicurezza isolata contiene solo il codice necessario per risolvere una o più vulnerabilità di sicurezza specifiche, distribuite come file code-diff specifico anziché come pacchetto Composer completo.

Durante questo periodo, le patch di sicurezza isolate sostituiscono le versioni mensili di `-pN` per la riga di rilascio idonea. Non sono cumulativi: ogni file contiene solo le correzioni specificate e i clienti devono applicare tutti i file applicabili nella sequenza richiesta.

| Riga di rilascio di Adobe Commerce | Fine del periodo transitorio riservato al titolo |
| --- | --- |
| 2.4.4 | 31 maggio 2027 |
| 2.4.5 | 31 maggio 2027 |

Il periodo transitorio per sola protezione è un’eccezione una tantum e limitata nel tempo dopo la fine del supporto esteso di ogni linea di rilascio idonea. Fornisce patch di sicurezza isolate per Adobe Commerce 2.4.4 e 2.4.5 e versioni `-pN` solo di sicurezza per 2.4.6. Nessuno dei due metodi di consegna include correzioni di qualità durante questo periodo.

## Applica aggiornamenti di protezione

Le seguenti procedure si applicano a partire da gennaio 2027, in base allo stato di supporto della linea di rilascio.

### Righe di rilascio nel supporto standard o esteso

1. Controlla la [pianificazione della versione](schedule.md), il bollettino sulla sicurezza e le note sulla versione per la tua riga sulla versione.

1. Effettua l&#39;aggiornamento alla versione mensile più recente di `-pN` tramite Composer, seguendo le [istruzioni di aggiornamento della patch di sicurezza](../upgrade/implementation/perform-upgrade.md#example---security-patch).

1. Convalida l’aggiornamento nella gestione temporanea prima della distribuzione in produzione.

>[!NOTE]
>
>A partire da gennaio 2027, se non è possibile distribuire immediatamente la versione cumulativa di `-pN`, è possibile applicare facoltativamente la correzione di sicurezza critica isolata corrispondente. La stessa correzione è inclusa in quella versione `-pN`.

### Righe di svincolo nel periodo transitorio riservato al titolo

Per Adobe Commerce 2.4.6, eseguire l&#39;aggiornamento alla versione più recente di `-pN` per sola sicurezza tramite Composer, seguendo le [istruzioni per l&#39;aggiornamento della patch di sicurezza](../upgrade/implementation/perform-upgrade.md#example---security-patch). Convalida l’aggiornamento nella gestione temporanea prima della distribuzione in produzione.

Le seguenti istruzioni di patch di sicurezza isolate si applicano solo a Adobe Commerce 2.4.4 e 2.4.5:

1. **Conferma idoneità.** Verificare che la linea di rilascio rientri nel periodo transitorio di sola protezione.
1. **Rivedere il bollettino sulla sicurezza e le istruzioni di installazione.** Identifica le vulnerabilità interessate, i componenti ed eventuali prerequisiti per le patch.
1. **Conferma la versione di base.** Le patch di sicurezza isolate vengono testate esclusivamente in base all&#39;ultima versione della patch di sicurezza, l&#39;ultima versione `-p`, per la riga di rilascio applicabile. Eseguire l&#39;aggiornamento a tale linea di base prima di applicare patch isolate.
1. **Verifica correzioni installate.** Utilizzare lo strumento [Versione di Commerce](../tools/commerce-version-tool/intro.md) per identificare le patch installate e mancanti. I clienti Cloud devono inoltre rivedere le [patch cloud installate per Commerce versione](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest) prima di applicare manualmente una correzione che potrebbe essere già inclusa.
1. **Applicare tutte le patch mancanti applicabili nella sequenza.** Seguire le istruzioni di installazione e utilizzare i file corrispondenti alle versioni dei componenti installati. L’applicazione solo della patch isolata più recente non include correzioni precedenti.
1. **Convalida e distribuzione.** Esegui il test nell’ambiente di staging, distribuiscilo attraverso il normale processo di modifica e verifica lo stato della patch risultante.

## Domande frequenti

Le risposte seguenti spiegano le differenze tra i rilasci mensili delle patch di sicurezza, le correzioni di sicurezza critiche isolate e le patch di sicurezza isolate.

### Le linee di rilascio supportate ricevono patch di sicurezza isolate nel 2027?

No. A partire da gennaio 2027, le righe di rilascio nel supporto standard o esteso riceveranno invece i rilasci mensili cumulativi di `-pN` patch di sicurezza, oltre a correzioni di sicurezza critiche facoltative isolate. Fino ad allora, i criteri di patch di sicurezza isolati esistenti rimangono in vigore, con le versioni successive al [calendario 2026](schedule.md).

### Quali sono le differenze tra le correzioni di sicurezza critiche isolate e le patch di sicurezza isolate?

A partire da gennaio 2027, le correzioni di sicurezza critiche isolate forniranno correzioni opzionali con aggiornamento singolo per le righe della versione in supporto standard o esteso e verranno incluse nella versione `-pN` corrispondente. Verranno rilasciati solo per le vulnerabilità con un punteggio CVSS di 9.0 o superiore. In base a questa policy, le patch di sicurezza isolate sono solo per Adobe Commerce 2.4.4 e 2.4.5 durante i loro periodi transitori di sola sicurezza. Queste due righe della versione non ricevono nuove versioni di `-pN`. Durante il periodo transitorio, Adobe Commerce 2.4.6 riceve le versioni di `-pN` solo per la sicurezza.

### Ogni riga di rilascio precedente riceve patch di sicurezza isolate?

No. A partire da gennaio 2027, l’idoneità sarà limitata a Adobe Commerce 2.4.4 e 2.4.5 durante i rispettivi periodi di transizione di sola sicurezza pubblicati, dopo la fine del supporto esteso di ogni linea di rilascio.

### È possibile attendere una versione cumulativa invece di applicare patch di sicurezza isolate?

Per Adobe Commerce 2.4.4 e 2.4.5, le correzioni vengono distribuite tramite patch di sicurezza isolate anziché tramite rilasci mensili cumulativi `-pN` durante il periodo transitorio di sola sicurezza. Non presumere che una versione cumulativa successiva includa queste correzioni per una delle righe di rilascio. Applicare tutte le patch di sicurezza isolate applicabili o eseguire l&#39;aggiornamento a una versione supportata. Durante il periodo transitorio, Adobe Commerce 2.4.6 riceve le versioni di `-pN` solo per la sicurezza.

### L’applicazione di patch di sicurezza isolate estende il ciclo di vita della linea di rilascio?

No. L’applicazione delle patch non modifica la data di fine pubblicata. Le versioni isolate delle patch di sicurezza si interrompono al termine del periodo transitorio di sola sicurezza.

### Questa modifica elimina gli hotfix di emergenza?

No. Gli hotfix di emergenza sono un tipo di patch separato disciplinato dai [criteri di rilascio di Adobe Commerce](versioning-policy.md#hotfix). Questa modifica riguarda la consegna di aggiornamenti di sicurezza pianificati.

## Risorse correlate

- [criteri del ciclo di vita Adobe Commerce](lifecycle-policy.md)
- [Criteri di rilascio di Adobe Commerce](versioning-policy.md)
- [Pianificazione rilascio patch](schedule.md)
- [Strumento Versione Commerce](../tools/commerce-version-tool/intro.md)
- [Bollettini sulla sicurezza e avvisi di Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
