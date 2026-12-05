# Ethico · Green Coffee Operations

Ethico is a small Korean green coffee distributor serving cafés and roasters. We built internal tools for work that used to be spread across order channels, warehouse checks, and an Excel sales ledger.

| Project | What it does | Where to see it |
| --- | --- | --- |
| Green Coffee Operations | Order intake, dispatch, quoting, and checked updates to the Excel sales ledger. | [Open the interactive demo](https://hkyisland.github.io/ethico-builder-portfolio/) · [Demo source](index.html) |
| Ethico Cupping | A tasting event site and a standalone multi-table timer used to time preparation and brewing. | [Live timer](https://muto.cafe/timer) · [Event site](https://muto.cafe/) |
| Ethico Market Observatory | An internal monitor that records observations from market sources and surfaces possible changes for review. | Internal project overview |

## Try the reconciliation demo

Open `index.html` in a browser. To serve it locally, run `python3 -m http.server 8000` from this folder and open `http://localhost:8000`. No dependencies or credentials are required.

1. Open **Missing bag** and flag a warehouse check.
2. Open **Possible duplicate** and flag both records for review.
3. Open **Matching records** and confirm the match.
4. Select **Reset demo** to start over.

The demo uses fictional records and keeps review actions in memory. It illustrates the workflow used to decide whether a discrepancy should be escalated. The internal applications, data, and integrations run separately.

## What I want to build with Grok

My next experiment is a Grok-assisted review queue for Korean coffee trade paperwork. Given redacted order, dispatch, and ledger records, it would return a structured suggestion with the source record IDs, a short explanation, and an explicit abstention when evidence is missing.

I would start with synthetic cases for missing bags, repeated rows, and incomplete references. I would measure false matches, whether the cited records support the suggestion, and review time against a rules-based baseline. Operators would approve any downstream change.
