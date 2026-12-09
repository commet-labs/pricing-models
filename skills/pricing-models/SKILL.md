---
name: pricing-models
description: Use when choosing a pricing model for a SaaS product — metered (pay per use), credits (prepaid units that stop or bill overage when exhausted), balance (prepaid spend), seats (per-user), quota (durable counts billed at the high-water mark), or boolean (feature flags). Covers decision frameworks, implementation patterns, and when to use each model.
license: MIT
metadata:
  author: commet
  version: "1.0.0"
  homepage: https://commet.co
  source: https://github.com/commet-labs/pricing-models
---

# Pricing Models

## Decision Matrix

| Question | Metered | Credits | Balance | Seats | Quota |
|----------|---------|---------|---------|-------|-------|
| Is usage predictable? | No | Somewhat | Somewhat | Yes | Yes |
| Need hard limits? | No | Yes (default) | Optional | N/A | No |
| Per-user value? | No | No | No | Yes | No |
| Count goes up and down? | No | No | No | Yes | Yes |
| Multi-feature spend? | No | No | Yes | No | No |
| Sub-cent pricing? | Yes | No | Yes | No | No |
| Customer wants cost control? | Low | High | Medium | High | High |

## Quick Comparison

| Model | Charges When | Blocks on Limit | Best For |
|-------|-------------|-----------------|----------|
| **Metered** | Period end (true-up) | Only with overage off, on free plans, or in trials | API calls, bandwidth, storage |
| **Credits** | Upfront (included or bought) | By default; can roll over, cap daily/weekly spend, or bill overage at a price per credit | Image generation, exports, compute jobs |
| **Balance** | Real-time deduction | Configurable | AI token usage, multi-feature platforms |
| **Seats** | Period start (advance) + true-up | N/A | Team tools, per-user licenses |
| **Quota** | Period start (advance) + high-water mark | N/A | Projects, phone numbers, active automations |
| **Boolean** | Included in plan base | N/A | Feature flags, plan differentiation |

## Code Examples

### Metered -- Track API usage

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

await commet.usage.track({
  customerId: "user_123",
  featureCode: "api_calls",
  value: 1,
  eventId: "usage_abc123",
}, { idempotencyKey: "req_abc123" });
```

### Credits -- Check before consuming

```typescript
const availability = await commet.usage.check({
  featureCode: "image_generations",
  customerId: "user_123",
});

if (!availability.allowed) {
  // Customer exhausted credits -- prompt to buy more credits
  const portal = await commet.portal.getUrl({ customerId: "user_123" });
  return redirect(portal.portalUrl);
}

await commet.usage.track({
  customerId: "user_123",
  featureCode: "image_generations",
  value: 1,
});
```

### Balance -- AI token billing

```typescript
import { tracked } from "@commet/ai-sdk";
import { anthropic } from "@ai-sdk/anthropic";
import { generateText } from "ai";

const result = await generateText({
  model: tracked(anthropic("claude-sonnet-4-20250514"), {
    commet,
    feature: "ai_generation",
    customerId: "user_123",
  }),
  prompt: "Explain quantum computing",
});
// Tokens tracked, cost calculated, balance deducted automatically.
```

### Seats -- Manage team members

```typescript
await commet.seats.add({
  customerId: "org_456",
  featureCode: "editor",
  count: 3,
});

const balance = await commet.seats.getBalance({
  customerId: "org_456",
  featureCode: "editor",
});
// balance.current = 3
```

### Quota -- Durable resources

```typescript
// Keep the count in sync as the customer creates and deletes projects
await commet.quota.add({ customerId: "org_456", featureCode: "projects", count: 1 });
await commet.quota.remove({ customerId: "org_456", featureCode: "projects", count: 1 });
// Extra projects are billed at the period's high-water mark; deleting never lowers the charge
```

### Boolean -- Check feature access

```typescript
const access = await commet.featureAccess.get({
  code: "custom_branding",
  customerId: "user_123",
});

if (!access.allowed) {
  // Feature not included in their plan
}
```

## Detailed References

| Need | Reference |
|------|-----------|
| **Choosing between models** | [choosing-a-model.md](references/choosing-a-model.md) -- Decision framework, real-world examples |
| **Metered pricing** | [metered.md](references/metered.md) -- Pay-per-use, overage, included amounts |
| **Credit-based pricing** | [credits.md](references/credits.md) -- Buying credits by quantity, roll-over, spend limits, auto top-up, volume prices, credit overage |
| **Balance / prepaid** | [balance.md](references/balance.md) -- Prepaid spend, AI billing, top-ups and their volume prices |
| **Seat-based pricing** | [seats.md](references/seats.md) -- Per-user, advance + true-up, seat features |
| **Quota pricing** | [quota.md](references/quota.md) -- Durable counts, high-water mark billing |
| **Combining models** | [hybrid-models.md](references/hybrid-models.md) -- Base + usage, seats + metered, addons |

## Commet Building Blocks

Before building one of these yourself, use what Commet already has:

| Need | Commet feature | SDK call | Docs |
|------|----------------|----------|------|
| Give a customer a higher tier for a while without changing the price | Plan grant | `customers.createPlanGrant({ id, subscriptionId, planId, duration, reason })` | [Plan grants](https://commet.co/docs/plan-grants) |
| Goodwill credit that reduces future invoices | Customer credit | `customers.createCredit({ id, amount, currency })` | [Customer credits](https://commet.co/docs/customer-credits) |
| Campaign or coupon code | Offer + promo code | `offers.create`, `promoCodes.create` | [Promo codes](https://commet.co/docs/promo-codes) |
| Test a new price on some buyers | Plan experiment | `plans.createExperiment`, then sell `planCode: "pro:<experiment>"` | [Plan versions](https://commet.co/docs/plan-versions) |
| Move existing customers to a new price | Plan move | `plans.createMove`, `subscriptions.changeVersion` | [Plan versions](https://commet.co/docs/plan-versions) |
| Free fallback after a cancellation, failed payments or a card-less trial | Plan group default plan | `plans.create({ planGroupId, isFree: true, isDefault: true })` | [Plan groups](https://commet.co/docs/plan-groups) |
| Charge several periods upfront | Pay in advance | `subscriptions.create({ prepaidPeriods })` | [Pay in advance](https://commet.co/docs/pay-in-advance) |
| Simulate renewals, trials and dunning in sandbox | Test Clock | `testClock.advance`, `testClock.get` | [Testing](https://commet.co/docs/testing-sandbox) |
