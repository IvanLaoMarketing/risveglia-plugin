# RisveglIA for Claude

Official RisveglIA plugin for Claude: it connects your business's WhatsApp archive and shared inbox to Claude, and teaches Claude how to use it safely.

## What it contains

- MCP connector `https://app.risveglia.it/mcp/claude` (OAuth sign-in through the RisveglIA portal), with all RisveglIA features except AI image and video generation.
- Skill `risveglia`: which tool to use for each request, two-step confirmations, approvals in the portal, limits.

## Requirements

An active RisveglIA account with at least one connected WhatsApp number. On first use Claude opens the RisveglIA sign-in page, where you choose what it may read and do.

## Examples

1. "What did Mario Rossi ask me on WhatsApp last week? Quote the messages."
2. "Which chats have been waiting for my reply for more than two days?"
3. "Create a reminder to call back yesterday's customer about the quote."

Every action that reaches real people asks for explicit confirmation first. Actions that reach many people must also be approved in the RisveglIA portal.

## Support and privacy

- Support: assistenza@risveglia.it
- Privacy: https://risveglia.it/privacy
- Terms: https://risveglia.it/termini

The ChatGPT version (WhatsApp Business Platform only) is on the `chatgpt` branch.

---

## In italiano

Plugin ufficiale di RisveglIA per Claude: collega a Claude l'archivio e la casella condivisa delle chat WhatsApp della tua attività e gli insegna come usarli in sicurezza.

- Connettore MCP `https://app.risveglia.it/mcp/claude`, con accesso OAuth dal portale RisveglIA: tutte le funzioni di RisveglIA tranne la generazione di immagini e video con l'AI.
- Skill `risveglia`: quale strumento usare, conferme in due passaggi, approvazioni nel portale, limiti.

Esempi: «Cosa mi ha chiesto Mario Rossi su WhatsApp la settimana scorsa? Citami i messaggi.», «Quali chat aspettano una mia risposta da più di due giorni?», «Prepara un promemoria per richiamare il cliente della chat di ieri sul preventivo.»

Ogni azione che raggiunge persone vere chiede prima una conferma esplicita. Supporto: assistenza@risveglia.it.
