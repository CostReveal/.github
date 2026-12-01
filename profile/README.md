# CostReveal

**Cost attribution for AI, cloud, & API spend. Every figure reconciled. Every basis labeled.**

Know what every dollar of spend is for.

[Website](https://costreveal.com) · [Documentation](https://docs.costreveal.com) · [Blog](https://blog.costreveal.com) · [Pricing](https://costreveal.com/pricing) · [Security](https://costreveal.com/security) · [Book a demo](https://costreveal.com/demo) · [Request a free trial](https://app.costreveal.com/signup)

---

## What it is

CostReveal answers one question with precision: what did this feature, customer, team, or model actually cost?

Cloud bills tell you what you spent. AI bills are harder: tokens, models, workspaces, and no line from spend to the customer or feature behind it. CostReveal reads the bills you already get, attributes AI, cloud, and API spend to the team, feature, customer, or user responsible, and labels the evidence behind every figure.

## No SDK. Nothing in your request path.

CostReveal reads each provider's billing and usage through that provider's own mechanism. There is no SDK to add and nothing in your request path. Kubernetes is read through the OpenTelemetry Collector's official Helm chart in your cluster; nothing of CostReveal's runs inside your workloads.

## Every figure carries its evidence basis

| Basis     | Meaning                                                                                                                        |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| DIRECT    | The provider states it, such as the service or, for AI providers, the model.                                                   |
| INFERRED  | A signal you already have names the owner: a tag or label, a workspace or project owner you named, or a rule that assigns one. |
| ALLOCATED | A shared cost divided by something you can inspect: a split rule, what each Kubernetes workload used, or your usage data.      |
| UNKNOWN   | Nothing names the owner yet. Shown openly, never spread across owners to look complete.                                        |

## Reconciliation, not just reporting

Attribution adds up exactly to an append only ledger, on every dimension, and the ledger is checked against each provider's own total wherever the provider states one. A figure no invoice confirms yet is marked as not yet invoiced, and a provider total that disagrees with the ledger is shown as a variance, never rounded away.

## AI cost and margin by customer

The usage data your application or gateway records divides shared Anthropic and OpenAI spend by customer, feature, and team, where tags cannot. Connect Stripe, and revenue sits beside cost: gross margin for each customer, so you can see who costs more than they pay.

## Why spend spiked

CostReveal finds cost spikes and anomalies by service, by usage type, by team, and by saved view. For each one it shows what moved below the service, divided into more use and a higher price, and what changed around it, read from your cloud's own records: AWS CloudTrail, the Azure Activity Log, Google Cloud's audit logs, and Kubernetes rollouts. A change is evidence beside the anomaly, never presented as its cause.

## Budgets, reports, and chargeback

Budgets on any team, service, or project alert the people you choose by email, Slack, Microsoft Teams, PagerDuty, or a signed webhook, and never block anything. Scheduled reports arrive as a link opened with your own sign in, and chargeback statements never change once a month is closed.

## Ask from your own AI tools

Claude Code, Codex, Cursor, Visual Studio Code, ChatGPT, and any other MCP client read CostReveal through its MCP server, signed in as you, with your role, and changing nothing. Your coding agent can take a spike's evidence to the commit in your own repository; CostReveal never reads your code. See [the MCP server](https://docs.costreveal.com/mcp-server) and the [CostReveal plugin for Claude Code and Codex](https://github.com/CostReveal/costreveal-agents).

## Connectors

As Connections groups them:

- **AI and language models:** OpenAI, Anthropic, Google Gemini, AWS Bedrock, Azure OpenAI
- **Cloud:** AWS, Azure, Google Cloud, Oracle Cloud
- **APIs and communication:** Twilio, Cloudflare
- **Kubernetes**
- **Data platforms:** Snowflake, Databricks
- **Observability:** Datadog, Grafana Cloud, New Relic
- **AI developer tools:** Cursor
- **Revenue:** Stripe
- **Custom sources:** any other vendor's bill, as FOCUS files you upload or send with a key

## Built for the security review

Each organization's data is kept apart by row level security in the database itself. Two step verification, which an organization can require of everyone; roles, with each project granted whole or in part; an append only audit log; and a [Data Processing Agreement](https://costreveal.com/dpa). On Enterprise, SAML single sign on, which can be required, and SCIM provisioning. CostReveal only reads, and changes nothing in any provider. See [Security](https://costreveal.com/security).

## Pricing

Flat pricing, never a percentage of your bill. A cost tool that takes a cut of your spend earns more when you waste more. Plans and the free trial are on the [pricing page](https://costreveal.com/pricing).

## Follow CostReveal

- [LinkedIn](https://www.linkedin.com/company/costreveal)
- [X](https://x.com/CostReveal)
- [YouTube](https://www.youtube.com/@CostReveal)
- [Bluesky](https://bsky.app/profile/costreveal.bsky.social)
- [Instagram](https://www.instagram.com/costreveal)
- [TikTok](https://www.tiktok.com/@costreveal)

---

**CostReveal.** Know what every dollar of spend is for. [costreveal.com](https://costreveal.com)
