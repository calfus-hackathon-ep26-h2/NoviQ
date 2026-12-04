# NoviQ

**NoviQ is an AI sales team for B2B services companies.** It carries a deal from "which market should we go after?" all the way to "the follow-up email is approved and sent". At each step a person stays in control.

```
Market Scout → Account Research → Pitch & Demo Studio → Live call with Demo Buddy → Post-call review → Follow-up
```

## The problem

A services company with a strong catalog (agentic products, data engineering, software engineering or ERP modernization, for example) still sells one deal at a time, by hand:

- **Picking where to sell.** Choosing markets and target accounts takes weeks of desk research, and the result is out of date by the time it's finished.
- **Preparing each pitch.** Every pitch means rebuilding the same account brief, battlecard and demo runbook from scratch.
- **Answering live questions.** During a demo, the rep has to answer technical questions on the spot. "Does it connect to SAP ECC?" gets a vague answer, or the promise of an email later.
- **Following up.** Notes, the scorecard, the follow-up email and the CRM entry pile up after every call, and they often happen late or not at all.

## What NoviQ does

| Stage | What the user gets |
|---|---|
| **Market Scout** | Onboarding questions about what you sell, then market analysis: the ideal customer, buyer personas, competitors, positioning and pricing, and the markets and prospects to go after. Sources include trusted publishers and public tenders. |
| **Account Research** | A cited brief on each target account: its business, its tech stack, trigger events and who's who. |
| **Pitch & Demo Studio** | A battlecard and a demo runbook for each deal, built from your approved catalog and the account research. |
| **Demo Buddy (live call)** | A notetaker bot joins the Teams meeting and listens. When the buyer asks a question, the presenter's private panel shows a short, sourced answer within seconds. It also shows a no-answer cue when NoviQ doesn't know, so the rep never bluffs. Runbook progress and MEDDPICC signals update as the call goes. The bot never speaks or writes in the meeting. |
| **Post-call review** | The transcript, a call scorecard, how MEDDPICC changed, and action items on the deal. |
| **Follow-up** | A drafted follow-up email with meeting slots to offer. The rep edits it and approves it, with a short undo window, before it's sent and logged in the CRM. |
| **Leadership view** | A CEO/CTO dashboard across deals, calls and markets. |

## Principles

- **A human approves anything that leaves the building.** Scout targets, research, battlecards and follow-ups are all reviewed before they're used or sent.
- **Every answer has a source.** Buddy only answers from approved knowledge (catalog, research and battlecards), and it shows where each answer came from.
- **Help is private.** Only the presenter sees Buddy's cues.
- **Each company's data stays separate.** Every query and every search is scoped to one company.

## How it's built

- **Agents:** Market Scout and Account Research are AI research agents that run on our agent platform. The live copilot and the writing steps use Claude models.
- **Backend:** a Python (FastAPI) service and worker, PostgreSQL, and object storage for recordings and files.
- **Knowledge:** Qdrant, with embeddings computed locally, holds the catalog, research and battlecards that Buddy answers from.
- **Meeting bot:** a Teams bot that streams the live transcript to NoviQ over a WebSocket.
- **Front end:** a React web app for the whole journey, plus a browser side panel for the live call.

## Team

Built by the NoviQ team for the Calfus hackathon. Each team member owns an area: Market Scout, the strategy agents, Demo Buddy and the platform, decks and knowledge connectors, the product journey front end, and CI and security. The code is in the team's private repository.
