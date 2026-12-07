# Quota Pricing

A durable count the customer holds, such as projects, phone numbers or active automations. Unlike a usage meter that only counts up, a quota balance rises and falls as the customer creates and deletes things.

## How It Works

1. The plan includes a number of units (`includedAmount`) and a price per extra unit
2. Units above the included amount at the start of a period are billed for the **full period in advance**
3. During the period, billing follows the **high-water mark**: each increase above the highest count held so far is billed from the day of the increase to the end of the period
4. Deleting units never lowers the charge, and re-creating units below the high-water mark costs nothing

```
Plan: Pro ($29/mo)
  - tasks: 15 included, $0.75/extra task

Day 1:  25 tasks → 10 extra x $0.75 = $7.50 billed in advance
Day 15: +10 tasks (35 total) → 10 x $0.75 x (15/30) = $3.75
Day 20: -10 tasks → no refund; the $3.75 stays
```

The mid-period charges land on the next renewal invoice.

## When to Choose Quota

**Good fit:**
- The cost or value is the resource existing, not each action on it
- The count goes up and down (projects, numbers, connected accounts)
- You want to stop create-and-delete gaming without metering events

**Bad fit:**
- Each action is a one-off event (use metered or credits)
- The count is people on a team (use seats, which bill the same way per user)

## Implementation

Create the feature with type `quota`, attach it to the plan with an included amount and overage price, then keep the count in sync:

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

// A project was created
await commet.quota.add({ customerId: "org_456", featureCode: "projects", count: 1 });

// A project was deleted
await commet.quota.remove({ customerId: "org_456", featureCode: "projects", count: 1 });

// Reconcile with your database
await commet.quota.set({ customerId: "org_456", featureCode: "projects", count: 12 });

const quota = await commet.quota.get({ customerId: "org_456", featureCode: "projects" });
// quota.current, quota.included, quota.remaining (null when unlimited), quota.billedQuantity
```

`quota.remove` returns `400 insufficient_balance` if the count would go below zero.

## Billing Behavior

| Event | What Happens |
|-------|-------------|
| Period start | Units above the included amount billed for the full period in advance |
| Increase mid-period | Units above the high-water mark billed from that day to period end, on the next invoice |
| Decrease mid-period | No refund |
| Upgrade | New plan charged in full, old plan base price credited for unused days; extra-unit charges already paid are not credited |
| Plan edit by founder (included amount, unit price) | New plan version for new subscribers; existing subscriptions keep theirs until moved |

See [Quota](https://commet.co/docs/how-does-quota-based-billing-work) and [Quota Management](https://commet.co/docs/quota-management) in the Commet docs.
