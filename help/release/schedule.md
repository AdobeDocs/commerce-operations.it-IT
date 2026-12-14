---
title: Pianificazione rilascio patch
description: Scopri quando Adobe prevede di rilasciare mensilmente patch di sicurezza, correzioni di sicurezza critiche isolate e altre patch per ogni riga di rilascio di Adobe Commerce supportata.
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 9fc4df3f46ed65affd2994085f784a795bd3b35d
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 3%
---

# Pianificazione rilascio patch

Adobe cerca continuamente di trovare il giusto equilibrio tra la semplificazione e la prevedibilità degli aggiornamenti dei prodotti e la velocizzazione della distribuzione di miglioramenti agli utenti che li hanno adottati per primi (consulta [criteri di controllo delle versioni](versioning-policy.md)).

Lo scopo di questa pianificazione è quello di fornire le date in cui Adobe pianifica di annunciare il rilascio di [patch](versioning-policy.md#patch-release) per ogni riga di rilascio supportata dell&#39;applicazione Adobe Commerce PHP di base. Le versioni patch offrono l’opportunità di aggiornare la base di codice principale per mantenere la piattaforma sicura, affidabile e performante.

>[!NOTE]
>
>Per ulteriori informazioni sulle nuove funzioni, sull&#39;infrastruttura cloud e sulle versioni di estensibilità, consulta la [documentazione sulla versione di Adobe Commerce Services](https://experienceleague.adobe.com/it/docs/commerce/user-guides/release-information/release-notes-all).

Oltre alle patch di qualità, sicurezza e versione beta pianificate elencate in questa pagina, Adobe fornisce l&#39;accesso a [singole patch](versioning-policy.md#individual-patch) tramite lo strumento [Patch di qualità](../tools/quality-patches-tool/usage.md). Lo strumento consente di applicare, ripristinare e visualizzare informazioni generali su tutte le singole patch disponibili per la versione installata di Adobe Commerce.

Le versioni patch di Adobe Commerce vengono rilasciate in base alle seguenti linee guida:

- **Correzioni di sicurezza critiche isolate**: a partire da gennaio 2027, Adobe rilascerà [correzioni di sicurezza critiche isolate](versioning-policy.md#isolated-critical-security-fix) con cadenza mensile per le righe della versione in supporto standard o esteso. Adobe invierà queste correzioni **solo tra mesi, quando sarà necessario risolvere vulnerabilità critiche con un punteggio CVSS (Common Vulnerability Scoring System) elevato**. Non verranno rilasciate correzioni di sicurezza critiche isolate in mesi senza tali vulnerabilità. Per garantire che le vulnerabilità critiche possano essere risolte il più rapidamente possibile, Adobe rilascia queste correzioni isolate in aggiunta alle versioni cumulative di sicurezza &quot;-p&quot;. I clienti possono applicarli immediatamente per una protezione temporanea durante la preparazione all’installazione della versione completa di Cumulative Security.

- **patch di sicurezza isolata**: a partire da gennaio 2027, [patch di sicurezza](versioning-policy.md#isolated-security-patch) singole e non cumulative vengono rilasciate solo per Adobe Commerce 2.4.4 e 2.4.5 durante i rispettivi [periodi di transizione per la sola sicurezza](lifecycle-policy.md#security-only-transitional-period), al termine del supporto esteso. Queste patch forniscono correzioni di sicurezza limitate e non includono correzioni di qualità. I clienti devono utilizzare l&#39;ultima versione della patch di sicurezza (l&#39;ultima versione `-p`) per la propria riga di rilascio, in quanto le patch di sicurezza isolate vengono testate esclusivamente per tale versione.

- **Patch di sicurezza**—A partire da gennaio 2027, [le patch di sicurezza](versioning-policy.md#security-patch-release) (`-p` versioni) vengono rilasciate mensilmente per tutte le righe della versione di Adobe Commerce in [supporto standard o esteso](lifecycle-policy.md). Queste patch cumulative includono tutti gli hotfix di sicurezza, conformità e qualità rilasciati in precedenza per la linea di rilascio applicabile. Per garantire che le vulnerabilità critiche possano essere corrette il più rapidamente possibile, Adobe rilascia correzioni di sicurezza critiche isolate in aggiunta alle patch di sicurezza cumulative, se applicabili.

- **Patch**—Una [patch](versioning-policy.md#patch-release) completa per la riga di rilascio Adobe Commerce 2.4.x LTS (periodo di supporto di 3 anni) viene rilasciata ogni anno.


- **patch Beta**—Una [patch beta](versioning-policy.md#beta-patch-release) per la riga di rilascio Adobe Commerce 2.4.x LTS viene rilasciata ogni anno.

Per ulteriori informazioni, vedere i calendari seguenti. Le versioni nell’ambito della politica esistente seguono il calendario 2026. Non sono state rilasciate patch di sicurezza isolate a novembre o dicembre 2026. Il calendario 2027 mostra la cadenza mensile `-pN` che inizia a gennaio 2027.

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![Il calendario di versione di Adobe Commerce 2026 mostra le patch di sicurezza e le patch di sicurezza isolate per mese, senza le patch di sicurezza isolate rilasciate a novembre o dicembre. Segue una tabella con le stesse informazioni.](../assets/release/release-calendar.png)

+++Visualizzare il calendario 2026 come tabella

| Data di rilascio | Versione | Patch di sicurezza | Patch di sicurezza isolate |
| --- | --- | --- | --- |
| Gennaio | Nessuno | Nessuno | Nessun rilascio |
| Febbraio | Nessuno | Nessuno | Nessun rilascio |
| 10 marzo | 2.4.9-beta1 | 2.4.8-p4, 2.4.7-p9, 2.4.6-p14, 2.4.5-p16, 2.4.4-p17 | Nessuno |
| Aprile 14 | Nessuno | Nessuno | Nessun rilascio |
| Maggio 12 | 2.4.9 | 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17, 2.4.4-p18 | Nessuno |
| 9 giugno | Nessuno | Nessuno | Nessuno pianificato |
| Luglio 14 | Nessuno | Nessuno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 11 agosto | Nessuno | Nessuno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 8 settembre | Nessuno | Nessuno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 13 ottobre | 2.4.10-alfa | Nessuno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| Novembre 10 | Nessuno | Nessuno | Nessuna patch di sicurezza isolata rilasciata. |
| 8 dicembre | Nessuno | Nessuno | Nessuna patch di sicurezza isolata rilasciata. |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![Calendario della versione di Adobe Commerce 2027 che mostra le patch di sicurezza mensili, le correzioni di sicurezza critiche facoltative e le patch di sicurezza isolate per le versioni 2.4.4 e 2.4.5. Segue una tabella con le stesse informazioni.](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>Adobe Commerce `2.4.6-p24` a settembre e `2.4.6-p25` a ottobre sono versioni di sola sicurezza e non forniscono nuove correzioni di qualità. Il periodo transitorio di sola sicurezza di 2.4.6 va dal 1° settembre 2027 al 31 maggio 2028.

+++Visualizzare il calendario 2027 come tabella

Le correzioni di sicurezza critiche isolate possono essere rilasciate quando applicabili per le linee di rilascio nel supporto standard o esteso.

| Data di rilascio | Versione | Patch di sicurezza | Patch di sicurezza isolate | Correzioni di sicurezza critiche isolate |
| --- | --- | --- | --- | --- |
| Gennaio 12 | Nessuno | 2.4.9-p1, 2.4.8-p6, 2.4.7-p11, 2.4.6-p16 | 2.4.5, 2.4.4 | Se applicabile |
| 8 febbraio | Nessuno | 2.4.9-p2, 2.4.8-p7, 2.4.7-p12, 2.4.6-p17 | 2.4.5, 2.4.4 | Se applicabile |
| 9 marzo | Nessuno | 2.4.9-p3, 2.4.8-p8, 2.4.7-p13, 2.4.6-p18 | 2.4.5, 2.4.4 | Se applicabile |
| Aprile 13 | 2.4.10-beta1 | 2.4.9-p4, 2.4.8-p9, 2.4.7-p14, 2.4.6-p19 | 2.4.5, 2.4.4 | Se applicabile |
| Maggio 11 | Nessuno | 2,4,9-p5, 2,4,8-p10, 2,4,7-p15, 2,4,6-p20 | 2.4.5, 2.4.4 | Se applicabile |
| 8 giugno | 2.4.10 | 2.4.9-p6, 2.4.8-p11, 2.4.7-p16, 2.4.6-p21 | Nessuno | Se applicabile |
| Luglio 13 | Nessuno | 2.4.10-p1, 2.4.9-p7, 2.4.8-p12, 2.4.7-p17, 2.4.6-p22 | Nessuno | Se applicabile |
| 10 agosto | Nessuno | 2.4.10-p2, 2.4.9-p8, 2.4.8-p13, 2.4.7-p18, 2.4.6-p23 | Nessuno | Se applicabile |
| 14 settembre | Nessuno | 2.4.10-p3, 2.4.9-p9, 2.4.8-p14, 2.4.7-p19, 2.4.6-p24 | Nessuno | Se applicabile |
| 12 ottobre | Nessuno | 2.4.10-p4, 2,4,9-p10, 2,4,8-p15, 2,4,7-p20, 2,4,6-p25 | Nessuno | Se applicabile |
| Novembre 9 | Nessuno | Nessuno | Nessuno | Se applicabile |
| Dicembre 14 | Nessuno | Nessuno | Nessuno | Se applicabile |

+++

>[!ENDTABS]

>[!NOTE]
>
>Le patch di supporto estese sono disponibili solo per i clienti di Adobe Commerce nelle righe di rilascio nel supporto esteso. A partire da gennaio 2027, le patch di sicurezza isolate saranno disponibili solo per i clienti Adobe Commerce nelle righe di rilascio nel [periodo transitorio di sola sicurezza](lifecycle-policy.md#security-only-transitional-period).

## Canali di notifica delle versioni

Adobe notifica ai clienti le nuove versioni delle patch tramite i seguenti canali:

- [Bollettini sulla sicurezza e avvisi di Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- E-mail
- Avvisi interni al prodotto

>[!NOTE]
>
> Per le date di rilascio di ogni versione secondaria, patch e di sicurezza e per le date di fine del supporto regolare, vedere [Versioni rilasciate](/help/release/versions.md).
