# Credit-Based Pricing

Buy blocks of credits, consume them per action, hard stop when exhausted. Best for discrete, countable actions where customers want clear spending limits.

## How It Works

1. Plan includes a monthly **credit allowance** (resets each period)
2. Each action consumes a defined number of credits (`creditsPerUnit`)
3. When credits reach zero, the customer is **blocked** until they buy more or wait for renewal
4. Customers can **buy more credits** by quantity, at the plan's price per credit

```
Plan: Creator ($19/mo)
  - 100 credits/month included
  - Image generation: 2 credits each
  - Video export: 10 credits each

Customer uses: 40 generations (80 credits) + 2 exports (20 credits)
Remaining: 0 credits → blocked until renewal or a credit purchase
```

## When to Choose Credits

**Good fit:**
- Each action is discrete and visible to the customer (generation, export, transformation)
- Customers want to know exactly how many actions they have left
- You want hard limits to prevent runaway costs
- The "credits remaining" counter drives engagement and urgency

**Bad fit:**
- Costs vary significantly per action (use balance -- dollar-denominated)
- You need real-time dollar-level cost tracking (use balance)
- Customers expect unlimited usage within their plan (use metered)
- The feature is always-on access, not per-action (use boolean)

## Key Concepts

### Plan Credits vs Purchased Credits

Two separate balances with different lifecycles:

| Type | Source | Resets at Renewal | Survives Cancellation |
|------|--------|-------------------|----------------------|
| Plan credits | Included in plan | Yes (reset to `includedCredits`) | No |
| Purchased credits | Bought by quantity | No (never expire) | Yes (preserved) |

Consumption order: **plan credits first**, then purchased credits. This ensures purchased credits are spent last.

### Credits Per Unit

Each metered feature defines how many credits one unit of that feature consumes:

```
Image generation: creditsPerUnit = 2  → 1 generation costs 2 credits
HD video export:  creditsPerUnit = 10 → 1 export costs 10 credits
PDF report:       creditsPerUnit = 1  → 1 report costs 1 credit
```

### Buying More Credits

Customers buy any quantity at the plan's price per credit, from the Customer Portal or through your app. The plan can set a minimum quantity and volume prices that lower the price per credit from a given quantity:

```
Price per credit: $0.20, minimum 50 credits
From 500 credits: $0.14 per credit
```

Bought credits are applied immediately to `purchasedCredits`. Since purchased credits never expire, they act as a permanent safety net.

## Implementation

### Check before consuming

Always check availability before performing the action:

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

const availability = await commet.usage.check({
  featureCode: "image_generations",
  customerId: "user_123",
});

if (!availability.allowed) {
  // Customer has no credits left
  // Show a "buy more credits" prompt or redirect to portal
  const portal = await commet.portal.getUrl({
    customerId: "user_123",
  });
  return { error: "insufficient_credits", portalUrl: portal.portalUrl };
}

// Perform the action, then track
const image = await generateImage(prompt);

await commet.usage.track({
  customerId: "user_123",
  featureCode: "image_generations",
  value: 1,
});
```

### Check remaining balance

```typescript
const access = await commet.featureAccess.get({
  code: "image_generations",
  customerId: "user_123",
});

// For a usage feature on a credits plan, access.consumption carries:
// unitsUsed       = 40 (units recorded this period)
// creditsConsumed = 80 (credits this feature deducted)
// availableUnits  = 10 (units the remaining shared credit pool still covers)
// Use usage.check() for planCredits, purchasedCredits, and totalCredits.
```

### Buy more credits

```typescript
await commet.subscriptions.purchaseCredits({
  id: "sub_xxx",
  quantity: 500,
});
// Charges 500 credits at the price per credit of the subscription's plan version.
```

## Plan Configuration Example

```
Plan: Free ($0/mo)
  Credits: 10/month
  Feature: image_generations
    type: usage
    creditsPerUnit: 2
    includedAmount: 5  (10 credits / 2 per unit)

Plan: Creator ($19/mo)
  Credits: 100/month
  Feature: image_generations
    type: usage
    creditsPerUnit: 2
    includedAmount: 50  (100 credits / 2 per unit)
  Feature: video_exports
    type: usage
    creditsPerUnit: 10
    includedAmount: 10  (100 credits / 10 per unit)

Buying credits:
  - $0.20 per credit, minimum 50
  - $0.14 per credit from 500
```

## Billing Behavior

| Event | Plan Credits | Purchased Credits |
|-------|-------------|-------------------|
| Renewal | Reset to `includedCredits` | Intact |
| Upgrade | Reset to new plan's value | Intact |
| Downgrade | At renewal, reset to new value | Intact |
| Cancellation | No cancellation-specific change | Intact |
| Reactivation | Not reset when already initialized | Intact |
| Pause | No change | Intact |
| Resume after period-end pause | Reset to `includedCredits` for the new period | Intact |
| Resume after immediate pause | No change; the preserved period continues | Intact |

### Credits Per Unit Changes

When the founder changes `creditsPerUnit` or `includedCredits`, Commet publishes a new plan version. New subscribers get the new values. Existing subscriptions keep their version's values, whether the change costs customers more or fewer credits, until the founder moves them: moved now, the change applies at once; moved at renewal, nothing in the current period changes and the change applies from that renewal. Purchased credits are never affected.

### Price Per Credit Changes

The price per credit belongs to each plan version. A changed price applies to purchases by subscriptions on the new version; existing subscriptions buy at their version's price until moved. Previously purchased credits are not affected.
