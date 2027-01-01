[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Principi architetturali

**Traduzione automatica mediante IA — non verificata in modo indipendente.** Ogni traduzione umana di qualità o correzione è benvenuta tramite pull request. In caso di ambiguità, consultare [l’originale inglese](../../PRINCIPLES.md); la traduzione non modifica lo standard.

1. Universalità per impostazione predefinita, anziché mediante previsione esplicita.
2. Indipendenza da sistemi operativi, ambienti desktop, gestori di finestre, metodi di immissione, dispositivi e protocolli di comunicazione.
3. Indipendenza dalla posizione geografica: interazione locale, remota, virtualizzata, distribuita e annidata.
4. Accessibilità e ridimensionamento per impostazione predefinita, senza presumere particolari capacità sensoriali o fisiche.
5. Risoluzione reversibile dei conflitti tra scorciatoie e metodi di immissione, sotto il controllo dell'utente, ovunque sia tecnicamente possibile.
6. Conservazione di ciò che l’utente intende immettere; chiarire le ambiguità anziché ignorare silenziosamente l'intenzione.
7. Tolleranza predefinita agli errori singoli e a quelli che interagiscono tra loro.
8. Sicurezza accessibile: l'accessibilità non deve richiedere un indebolimento della sicurezza; la sicurezza non deve richiedere il sacrificio dell'accessibilità.
9. Indipendenza predefinita del dispositivo di autenticazione dal dispositivo di destinazione; preferire prove crittografiche al trasferimento di segreti riutilizzabili.
10. Verifica continua e indipendente delle vulnerabilità da parte di esseri umani e di diversi sistemi di IA costituzionali e di altro tipo. Registrare i fallimenti, le misure di mitigazione e le rivalutazioni periodiche. Non si rivendica una copertura esaustiva.

11. Isolamento dei componenti di interazione indipendenti per impostazione predefinita, anziché mediante previsione esplicita. L'attivazione simultanea intenzionale rimane possibile quando è espressamente autorizzata.

## Criterio generale di conformità

Un sistema che ha nascosto conoscenze all'utente non è riconosciuto come sistema che supporta questo standard.

Testo di riferimento in inglese:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Principio dell'armonia dinamica

Ispirato allo yin e allo yang: principi opposti ma reciprocamente necessari non devono escludersi per impostazione predefinita; devono essere conciliati dinamicamente secondo le circostanze. L'armonia non implica uguaglianza né compromessi obbligatori. Cercare miglioramenti simultanei ove possibile. Non utilizzare l'armonia per giustificare violazioni arbitrarie di diritti o garanzie di sicurezza.

## Paragrafo 23 — Aspettati l'inaspettato!

Nessuna architettura o struttura di test può prevedere tutte le circostanze o vulnerabilità future. Mantenere l'apertura a nuovi meccanismi, a critiche indipendenti, alla revisione e ai fallimenti imprevisti.

Questi principi sono impegni di ricerca, non restrizioni aggiuntive di licenza.
