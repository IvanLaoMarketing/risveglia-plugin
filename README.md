# RisveglIA for Claude

Official RisveglIA plugin for Claude: it connects your business's WhatsApp archive and shared inbox to Claude, and teaches Claude how to use it safely.

## What it contains

- Official MCP connector `https://app.risveglia.it/mcp/ufficiale` (OAuth sign-in through the RisveglIA portal). It only sees numbers connected through WhatsApp Business Platform (Meta Cloud API) and their one-to-one chats, and every message it sends goes through the official API.
- Skill `risveglia`: which tool to use for each request, two-step confirmations, approvals in the portal, WhatsApp Business Platform limits.

## Requirements

An active RisveglIA account with at least one number connected through WhatsApp Business Platform. On first use Claude opens the RisveglIA sign-in page, where you choose what it may read and do.

## Examples

1. "What did Mario Rossi ask me on WhatsApp last week? Quote the messages."
2. "Which chats have been waiting for my reply for more than two days?"
3. "Create a reminder to call back yesterday's customer about the quote."

Every action that reaches real people asks for explicit confirmation first. Actions that reach many people must also be approved in the RisveglIA portal.

## Support and privacy

- Support: assistenza@risveglia.it
- Privacy: https://risveglia.it/privacy
- Terms: https://risveglia.it/termini

---

## In italiano

Plugin ufficiale di RisveglIA per Claude: collega a Claude l'archivio e la casella condivisa delle chat WhatsApp della tua attività e gli insegna come usarli in sicurezza.

- Connettore MCP ufficiale `https://app.risveglia.it/mcp/ufficiale`, con accesso OAuth dal portale RisveglIA: vede solo i numeri collegati con WhatsApp Business Platform e le loro chat individuali, e ogni invio passa dall'API ufficiale.
- Skill `risveglia`: quale strumento usare, conferme in due passaggi, approvazioni nel portale, limiti di WhatsApp Business Platform.

Esempi: «Cosa mi ha chiesto Mario Rossi su WhatsApp la settimana scorsa? Citami i messaggi.», «Quali chat aspettano una mia risposta da più di due giorni?», «Prepara un promemoria per richiamare il cliente della chat di ieri sul preventivo.»

Ogni azione che raggiunge persone vere chiede prima una conferma esplicita. Supporto: assistenza@risveglia.it.
