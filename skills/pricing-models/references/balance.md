# Balance / Prepaid Pricing

A dollar-denominated balance that depletes in real-time as the customer uses features. Best for products where cost varies per action, like AI token billing.

## How It Works

1. Plan includes a monthly **dollar balance** (e.g., $10.00 of AI usage)
2. Each action's cost is calculated in real-time and deducted from the balance
3. When balance reaches zero, behavior depends on configuration:
   - `blockOnExhaustion = true` -- Customer is blocked, must top up or wait for renewal
   - `blockOnExhaustion = false` -- Usage continues, overage charged at period end (paid, active subscriptions only; trials and free plans always stop)
4. At each renewal the plan balance resets to `includedBalance` (or rolls over, if the plan is set to). Purchased top-ups are kept

```
Plan: Pro ($49/mo)
  - $10.00 AI balance included
  - blockOnExhaustion: false

Customer uses:
  - 50,000 input tokens (claude-sonnet): $0.15
  - 10,000 output tokens (claude-sonnet): $0.60
  - 20,000 input tokens (gpt-4o): $0.05
  Total consumed: $0.80
  Remaining balance: $9.20
```

## When to Choose Balance

**Good fit:**
- Cost per action varies (different AI models, different operation types)
- You need real-time cost tracking and deduction
- Customers want to see a dollar balance, not an abstract credit count
- You are building on top of variable-cost APIs (AI providers, cloud services)

**Bad fit:**
- All actions cost the same amount (use credits -- simpler mental model)
- You do not need real-time deduction (use metered -- simpler to implement)
- Customers want to count discrete actions, not dollars (use credits)

## Balance vs Credits

| Dimension | Balance | Credits |
|-----------|---------|---------|
| Denomination | Dollars ($) | Abstract units |
| Cost per action | Variable (calculated per action) | Fixed (`creditsPerUnit`) |
| Mental model | "I have $7.50 left to spend" | "I have 35 credits left" |
| Sub-cent pricing | Yes (rate scale) | No |
| Best for | Variable-cost APIs, AI models | Fixed-cost discrete actions |
| Deduction timing | Real-time | Real-time |
| Top-up | Amount in the currency, manual or automatic | Any quantity at the price per credit, manual or automatic |

## Key Concepts

### Included Balance

Monthly amount bundled with the plan, set on the plan price in the currency's **minor unit** (cents for USD), like the plan price itself. It is not rate scale.

```
includedBalance: 1000   → $10.00/month
includedBalance: 5000   → $50.00/month
```

Commet converts it to rate scale internally when it fills the balance. Only usage costs and overage unit prices are written in rate scale (10000 = $1.00).

### Unused Balance, Unlimited Balance and Spend Limits

By default, unused plan balance expires at each reset: the plan balance is replaced with `includedBalance`. Plan options change that (each change publishes a new plan version):

| Option | Effect |
|--------|--------|
| `unusedPlanBalance: { type: "roll_over", maxPlanBalance }` | Each reset adds `includedBalance` to the unused plan balance, capped at `maxPlanBalance` (USD cents) |
| `unlimitedPlanBalance: true` | Usage never spends plan balance; only `planBalanceLimit` caps it |
| `planBalanceLimit: { amount, interval: "day" \| "week" }` | Caps the plan balance spent per day or week (`amount` in USD cents) |

```typescript
await commet.plans.update({
  id: "pln_xxx",
  unusedPlanBalance: { type: "roll_over", maxPlanBalance: 5000 }, // carry up to $50
  planBalanceLimit: { amount: 1000, interval: "day" },          // spend at most $10/day of plan balance
});
```

### Block on Exhaustion

Configurable per plan:

| Setting | Behavior | Best For |
|---------|----------|----------|
| `false` (default) | Usage continues, overage billed at period end | Revenue-maximizing, less friction |
| `true` | Customer blocked at $0.00, must top up | Cost control, budget-sensitive customers |

### Top-ups

Customers can add to their balance via the Customer Portal at any time, or you can call `commet.subscriptions.topupBalance({ id, amount })` (`amount` in the currency's minor unit). A top-up is added once its payment is confirmed. It goes to a separate **purchased balance**, which is spent after the plan balance and is kept until the subscription ends: the renewal reset only rewrites the plan balance. Customers can also turn on auto top-up (`commet.subscriptions.updateAutoTopUp`) so a top-up is bought when the balance falls to a threshold.

**Volume prices** charge less for larger top-ups while the balance still receives the whole amount. A top-up that reaches one is charged at that price per $1, the highest one it reaches when there are several:

```
From $100: $0.95 per $1  → a $100 top-up charges $95.00 and adds $100.00
From $500: $0.90 per $1  → a $500 top-up charges $450.00 and adds $500.00
```

They apply to every way of topping up: the API, the Customer Portal, the checkout, and auto top-up. They are terms of the plan version: set them in the plan's Balance rules → Top-ups, or as `rules.topUpTiers` in a plan draft (`fromAmount` in USD cents, `unitPrice` per $1 in rate scale, below 10000).

### Rate Scale

Usage costs, overage unit prices and the running balance use rate scale (10000 = $1.00) for sub-cent precision. This matters for token-based billing where costs per unit are fractions of a cent. Plan prices, `includedBalance` and top-up amounts are in the currency's minor unit (cents).

## Implementation

### AI Token Billing (Automatic)

The easiest way to bill for AI usage. Wrap any AI SDK model with `tracked()`:

```typescript
import { Commet } from "@commet/node";
import { tracked } from "@commet/ai-sdk";
import { anthropic } from "@ai-sdk/anthropic";
import { generateText } from "ai";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

const result = await generateText({
  model: tracked(anthropic("claude-sonnet-4-20250514"), {
    commet,
    feature: "ai_generation",
    customerId: "user_123",
  }),
  prompt: "Explain quantum computing",
});
// Tokens counted, cost calculated from AI model catalog, balance deducted.
```

### Manual Token Tracking

For cases where you are not using `@commet/ai-sdk`:

```typescript
await commet.usage.track({
  customerId: "user_123",
  featureCode: "ai_generation",
  model: "anthropic/claude-3-opus",
  inputTokens: 1000,
  outputTokens: 500,
  cacheReadTokens: 100,
  cacheWriteTokens: 50,
});
```

When `model` is provided, `inputTokens` and `outputTokens` are required. Costs are calculated from the AI model catalog with configurable margins per feature per plan.

### Value-Based Balance Tracking

For non-AI features on a balance model, track with a value:

```typescript
await commet.usage.track({
  customerId: "user_123",
  featureCode: "data_processing",
  value: 500,  // 500 units processed
});
// Cost = 500 x overageUnitPrice, deducted from balance
```

### Check Balance

```typescript
const access = await commet.featureAccess.get({
  code: "ai_generation",
  customerId: "user_123",
});

// For a usage feature on a balance plan, access.consumption carries:
// unitsUsed      = units recorded this period
// spent          = { amount, currency } deducted by this feature this period
// availableUnits = units the remaining balance covers at a fixed price
//                  (absent for AI model pricing)
```

### Check Before Using (for blockOnExhaustion)

```typescript
const availability = await commet.usage.check({
  featureCode: "ai_generation",
  customerId: "user_123",
});

if (!availability.allowed) {
  // Balance exhausted and blocking is enabled
  return { error: "insufficient_balance" };
}
```

## Cost Calculation (AI Models)

When tracking AI token usage, costs are calculated from the model catalog:

```
inputCost    = ceil(inputTokens    x inputPricePerMillionTokens    / 1,000,000)
outputCost   = ceil(outputTokens   x outputPricePerMillionTokens   / 1,000,000)
subtotal     = inputCost + outputCost + cacheReadCost + cacheWriteCost
marginAmount = ceil(subtotal x margin / 10000)
total        = subtotal + marginAmount
```

All values in rate scale. Margin is configured per feature per plan in basis points (2000 = 20% markup). All costs use `Math.ceil()` to prevent underbilling.

## Plan Configuration Example

```
Plan: Starter ($29/mo)
  Balance: $5.00/month (includedBalance: 500)
  blockOnExhaustion: true
  Feature: ai_generation
    type: usage
    pricingMode: ai_model
    margin: 2000  (20% markup on AI costs)

Plan: Pro ($49/mo)
  Balance: $25.00/month (includedBalance: 2500)
  blockOnExhaustion: false
  Feature: ai_generation
    type: usage
    pricingMode: ai_model
    margin: 1500  (15% markup)

Plan: Enterprise ($199/mo)
  Balance: $100.00/month (includedBalance: 10000)
  blockOnExhaustion: false
  Feature: ai_generation
    type: usage
    pricingMode: ai_model
    margin: 0  (pass-through cost)
```

## Billing Behavior

| Event | Balance |
|-------|---------|
| Renewal | Plan balance reset to `includedBalance` (or rolled over, if configured); purchased balance kept |
| Upgrade | Reset to new plan's `includedBalance` |
| Downgrade | At renewal, reset to new value |
| Top-up | Added to the purchased balance once paid; kept until the subscription ends |
| Cancellation | No cancellation-specific change |
| Reactivation | Not reset when already initialized |
| Pause | No change |
| Resume after period-end pause | Reset to `includedBalance` for the new period |
| Resume after immediate pause | No change; the preserved period continues |
| Plan edit by founder (`includedBalance`, overage price) | New plan version for new subscribers; existing subscriptions keep theirs until moved. Moved now, usage already tracked is deducted first, then the `includedBalance` difference is added or subtracted at once (a decrease never creates new debt); moved at renewal, the balance, usage checks, and access stay as they are until the renewal, whose reset uses the new value |
