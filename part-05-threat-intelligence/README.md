# Part 5: from threat intelligence to action

Blog post: [From threat intelligence to action](https://cloud-secure.ai/microsoft-perception-part-5/)

The Threat Intelligence Agent turned a Microsoft activity profile about app-only sign-ins and mailbox searches by service principals into a report with hunting queries. These are generic versions of those hunts.

## Queries

| File | What it finds | Where to run it |
|---|---|---|
| [`Hunt-SpnSignInsFromIPs.kql`](Hunt-SpnSignInsFromIPs.kql) | Successful service principal sign-ins from a list of IP addresses | Defender XDR advanced hunting |
| [`Hunt-GraphMailSearchBySpn.kql`](Hunt-GraphMailSearchBySpn.kql) | Microsoft Graph mailbox searches made by service principals | Log Analytics workspace with Microsoft Graph activity logs (not tested in our lab, which does not collect them) |

Replace the example IP addresses with the indicators from your own threat intelligence report. The examples use documentation ranges and will never match real traffic.

An empty result is not proof of safety: attackers change infrastructure. Record the result either way.

## Before you need it

The Graph query reads `MicrosoftGraphActivityLogs`. That table only exists if you send Microsoft Graph activity logs to a Log Analytics workspace through Entra ID diagnostic settings, and it only holds activity from when you turned it on.

---
Seán O'Farrell, [cloud-secure.ai](https://cloud-secure.ai/)
