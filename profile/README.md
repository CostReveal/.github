# CostReveal

**Cost attribution for AI, cloud, & API spend. Every figure reconciled. Every basis labeled.**

Know what every dollar of spend is for.

[Website](https://costreveal.com) · [Documentation](https://docs.costreveal.com) · [Blog](https://blog.costreveal.com) · [Sign up](https://app.costreveal.com/signup)

---

## What it is

CostReveal answers one question with precision: what did this feature, customer, workflow, or model actually cost?

Cloud bills tell you what you spent. AI bills are harder: tokens, models, endpoints, and no clear line from spend to the thing that caused it. CostReveal attributes AI, cloud, and API spend to the team, feature, customer, or user responsible, and labels the evidence behind every figure.

## No SDK. No code changes.

CostReveal reads each provider's billing and usage through that provider's own mechanism, from the bills you already get. There is no SDK to add and no code to instrument. Kubernetes is read through the OpenTelemetry Collector's official Helm chart in your cluster; CostReveal installs nothing of its own, and nothing runs inside your workloads.

## Every figure carries its evidence basis

| Basis | Meaning |
|-------|---------|
| DIRECT | The provider states it, such as the service or, for AI providers, the model. |
| INFERRED | A signal you already have names the owner: a tag or label, a workspace or project owner you named, or a rule that assigns one. |
| ALLOCATED | A shared cost divided by something you can inspect: a split rule, what each Kubernetes workload used, or your usage data. |
| UNKNOWN | Nothing names the owner yet. Shown openly, never spread across owners to look complete. |

Most cost tools force every dollar into a bucket. A confident guess is still a guess. CostReveal shows UNKNOWN where the evidence ends, so you always know what is proven and what is not.

## Reconciliation, not just reporting

Attribution adds up exactly to an append only ledger, on every dimension. The ledger is checked against each provider's own total wherever the provider states one.

- A figure no invoice confirms yet is marked as not yet invoiced.
- A provider total that disagrees with the ledger is shown as a variance, never rounded away.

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

## Pricing

Flat pricing, never a percentage of your bill. A cost tool that takes a cut of your spend earns more when you waste more. Plans and the free trial are on the [pricing page](https://costreveal.com/pricing).

## Connect

- [LinkedIn](https://www.linkedin.com/company/costreveal)
- [X](https://x.com/CostReveal)
- [YouTube](https://www.youtube.com/@CostReveal)
- [Bluesky](https://bsky.app/profile/costreveal.bsky.social)
- [Instagram](https://www.instagram.com/costreveal)
- [TikTok](https://www.tiktok.com/@costreveal)

---

**CostReveal.** Know what every dollar of spend is for.
