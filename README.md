# Stripe: update a payment status and download the record

The [Stripe integration](https://noca.ai/integrations/stripe/) connects Noca to Stripe payments. This demo is a public page that resembles the product, using mock data. It does not sign in to a live account.

## What the demo does

[Open the live Stripe demo](https://app.noca.ai/s/M2NTEz3). The Stripe-style payments list shows three fictional payments with amounts, dates, and statuses. Change a status to download the updated payment record.

## Flow

```mermaid
flowchart LR
  list[Stripe payment list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Open the [live demo](https://app.noca.ai/s/M2NTEz3).
2. Change a payment status to download the updated record.
3. To rebuild the demo, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=stripe-demo).

## The exact prompt

```text
Create a public page that looks like a Stripe payments list. Show three payments from Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, with amount, date, and status. Changing a status downloads the payment record. Do not connect a live Stripe account. No login.
```

## How it works

Noca builds the payments list from fictional records. The demo does not call the Stripe API or process real payments.

## FAQ

### Where is the live demo?

Open the live demo linked above to try the Stripe-style payments list. No Stripe account is required.

### Does this demo connect to a live Stripe account?

No. It uses three fictional payments so the demo does not need a paid Stripe account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated payment record. A dialog with only Done is not enough for this demo.

### Can I run Stripe actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Stripe connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Stripe token into this repo.

### Why is there no Stripe API script?

A local script would not show the Noca Stripe integration. The published page is the demo. A live account can replace the sample payments later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Stripe payments and statuses, using fictional data.

## Related Noca products

- [Stripe Integration](https://noca.ai/integrations/stripe/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
