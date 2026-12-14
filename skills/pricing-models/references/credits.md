# Credit-Based Pricing

Buy blocks of credits, consume them per action, stop when exhausted (the default; a plan can instead bill the shortfall as overage). Best for discrete, countable actions where customers want clear spending limits.

## How It Works

1. Plan includes a monthly **credit allowance** (resets each period)
2. Each action consumes a defined number of credits (`creditsPerUnit`)
3. When credits reach zero, the customer is **blocked** until they buy more or wait for renewal, unless the plan allows credit overage (see [Credit Rules](#credit-rules))
4. Customers can **buy any quantity** at the plan's price per credit (lower for larger purchases with [volume prices](#volume-prices)), or turn on auto top-up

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
| Plan credits | Included in plan | Yes (reset to `includedCredits`, or rolled over if configured) | No |
| Purchased credits | Bought by quantity or by auto top-up | No (never expire, unless the plan sets a purchase expiry) | Yes (preserved) |

Consumption order: **plan credits first**, then purchased credits. This ensures purchased credits are spent last.

### Credits Per Unit

Each metered feature defines how many credits one unit of that feature consumes:

```
Image generation: creditsPerUnit = 2  → 1 generation costs 2 credits
HD video export:  creditsPerUnit = 10 → 1 export costs 10 credits
PDF report:       creditsPerUnit = 1  → 1 report costs 1 credit
```

### Buying More Credits

Customers buy any whole quantity at the plan's price per credit, from the Customer Portal or through your app. The plan can set a minimum quantity, and [volume prices](#volume-prices) lower the price per credit for larger purchases:

```
Price per credit: $0.20, minimum 50 credits
From 500 credits: $0.14 per credit
```

Purchased credits are added to `purchasedCredits` once the payment is confirmed. By default they never expire and act as a permanent safety net. A plan can instead set `purchaseExpiry`, from 1 to 120 months: each purchase, automatic top-up and positive manual adjustment then expires that long after it was added, usage spends the purchase that expires soonest first, and whatever is left on its date is removed.

### Credit Rules

By default, unused plan credits expire at each reset and usage stops when plan and purchased credits run out. Each of these plan options changes that (each change publishes a new plan version; existing subscriptions keep theirs until moved):

| Option | Effect |
|--------|--------|
| `unusedPlanCredits: { type: "roll_over", maxPlanCredits }` | Each reset adds `includedCredits` to the unused plan credits, capped at `maxPlanCredits` |
| `unlimitedPlanCredits: true` | Usage never spends plan credits (every price includes 0); only `planCreditLimit` caps it |
| `planCreditLimit: { credits, interval: "day" \| "week" }` | Caps plan credits spent per day or week. Past it, purchased credits are spent, then usage is rejected with `402 plan_credit_limit_reached` |
| Price per credit (dashboard: Credit rules → Buying credits) | Customers buy any whole quantity with `subscriptions.purchaseCredits({ id, quantity })`; required for auto top-up and credit overage |
| `blockOnExhaustion: false` | Usage continues past plan and purchased credits; the shortfall is billed as overage at the price per credit at the next renewal. Needs a price per credit. Trials and free plans always stop |

```typescript
await commet.plans.update({
  id: "pln_xxx",
  unusedPlanCredits: { type: "roll_over", maxPlanCredits: 2500 },
  planCreditLimit: { credits: 100, interval: "day" },
});

// Customer-side: buy credits automatically when they fall to 100
await commet.subscriptions.updateAutoTopUp({
  id: "sub_xxx",
  enabled: true,
  threshold: 100,
  quantity: 500,
  maxPerPeriod: 3,
});
```

### Volume Prices

Volume prices give larger purchases a lower price per credit. A purchase that reaches one pays it on every credit, the highest one it reaches when there are several; below the first one, the price per credit applies. Credit overage always uses the price per credit.

```
Price per credit: $0.10
From 1,000 credits: $0.09
From 5,000 credits: $0.08

  500 credits → $0.10 each = $50.00
1,000 credits → $0.09 each = $90.00
5,000 credits → $0.08 each = $400.00
```

They apply to every way of buying: the API, the Customer Portal, the checkout, and auto top-up. Like the price per credit, they are terms of the plan version: set them in the dashboard (Buying credits → Add volume price) or as `rules.creditPurchaseTiers` in a plan draft, with `unitPrice` in rate scale. A plan holds up to 10, each starting above the purchase minimum and the one before it, and each cheaper than the price per credit and the one before it.

```typescript
await commet.plans.updateDraft({
  id: "pln_xxx",
  draftId: "plr_draft",
  rules: {
    creditPurchaseUnitPrice: 1000, // $0.10 per credit
    creditPurchaseTiers: [
      { fromQuantity: 1000, unitPrice: 900 },
      { fromQuantity: 5000, unitPrice: 800 },
    ],
  },
});
```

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
  // No credits left (or the daily/weekly plan credit limit is reached)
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
// Charges 500 credits at the subscription's plan version price per credit,
// or at the volume price the quantity reaches.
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
| Renewal | Reset to `includedCredits`, or rolled over up to `maxPlanCredits` if configured | Intact |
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
