# Seat-Based Pricing

Per-user pricing where each team member costs a fixed amount per billing period. Charged advance at period start with prorated true-up for mid-period additions.

## How It Works

1. Plan defines **included seats** (free seats bundled in base price) and a **per-seat overage price**
2. At period start, customer is charged for all current seats beyond the included amount
3. If seats are added mid-period, the additional cost is **prorated** for the remaining days
4. Seat reductions are not refunded -- they take effect at the next period

```
Plan: Team ($99/mo)
  - 5 editors included
  - $25/extra editor

Day 1:  7 editors → charge 2 extra x $25 = $50 advance
Day 15: +3 editors → 3 x $25 x (15/30) = $37.50 prorated true-up
Day 20: -1 editor → no refund, reduction takes effect next period
```

## When to Choose Seats

**Good fit:**
- Value scales linearly with team size
- Each user represents a distinct, identifiable license
- Customers think in terms of "people on my team"
- You have different permission levels that warrant different prices

**Bad fit:**
- Usage does not correlate with user count (use metered or credits)
- Single-user product (seats add complexity for no reason)
- Users are anonymous or shared (use metered based on actions)

## Key Concepts

### Advance + True-up

Seats use a hybrid billing model:

| Component | When Charged | What It Covers |
|-----------|-------------|----------------|
| Advance | Period start | All current seats above included amount |
| True-up | Next invoice (for seats added mid-period) | Prorated cost of new seats for the days they were active |

This ensures the customer always pays proportionally for the time each extra seat was active.

### Seat Features

Define each license tier as its own feature with `type="seats"`. Each plan attaches the tier with its own included amount and per-seat overage price (there is no separate seat price list):

```
Features (type: seats): admin, editor, viewer

Plan: Team ($99/mo)
  - admin:  1 included, $50/extra
  - editor: 5 included, $25/extra
  - viewer: unlimited, free
```

Each seat feature is tracked independently via its `featureCode`. A customer might have 2 admins, 10 editors, and unlimited viewers.

### Proration

Daily proration for mid-period changes:

```
Day 1:  5 seats (already paid at period start)
Day 15: +2 seats added
True-up: 2 x $25 x (15 remaining days / 30 total days) = $25.00
```

### No Refunds for Reductions

Removing seats mid-period does not generate a refund. The reduced count takes effect at the next billing period. This prevents gaming (add 50 seats for one day, remove them, get a refund).

## Implementation

### Add seats

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

// Add 3 editor seats
await commet.seats.add({
  customerId: "org_456",
  featureCode: "editor",
  count: 3,
});
```

### Remove seats

```typescript
await commet.seats.remove({
  customerId: "org_456",
  featureCode: "editor",
  count: 2,
});
```

### Set to exact count

```typescript
// Set editors to exactly 10, regardless of current count
await commet.seats.set({
  customerId: "org_456",
  featureCode: "editor",
  count: 10,
});
```

### Set all seat features at once

```typescript
await commet.seats.setAll({
  customerId: "org_456",
  seats: { admin: 2, editor: 10, viewer: 50 },
});
```

### Check current seats

```typescript
const balance = await commet.seats.getBalance({
  customerId: "org_456",
  featureCode: "editor",
});
// balance.current = 10
// balance.asOf = "2026-03-15T10:00:00Z"

// Get all seat feature balances
const all = await commet.seats.getAllBalances({
  customerId: "org_456",
});
// { admin: { current: 2, asOf: "..." }, editor: { current: 10, asOf: "..." } }
```

### Check if more seats are allowed

```typescript
const access = await commet.featureAccess.get({
  code: "editor",
  customerId: "org_456",
});

if (!access.allowed) {
  // Plan does not allow more seats (e.g., at plan limit and overageEnabled is false)
}

if (access.type === "seats" && access.usage.remainingUnits === 0 && access.usage.overage.enabled) {
  // Adding a seat above the already-paid high-water mark incurs a prorated charge
}
```

## Plan Configuration Example

Each seat tier is a feature of type `seats`, attached to each plan with its own included amount and overage price:

```
Plan: Starter ($49/mo)
  Feature: editor (type: seats)
    includedAmount: 3
    overage: { enabled: true, unitPrice: 150000 }  (rate scale: $15/extra seat)

Plan: Team ($99/mo)
  Feature: admin (type: seats)
    includedAmount: 1
    overage: { enabled: true, unitPrice: 500000 }  (rate scale: $50/extra seat)
  Feature: editor (type: seats)
    includedAmount: 10
    overage: { enabled: true, unitPrice: 250000 }  (rate scale: $25/extra seat)
  Feature: viewer (type: seats)
    unlimited: true                                 (free, no cap)

Plan: Enterprise ($499/mo)
  Feature: admin (type: seats)
    includedAmount: 5
    overage: { enabled: true, unitPrice: 400000 }  (rate scale: $40/extra seat)
  Feature: editor (type: seats)
    includedAmount: 50
    overage: { enabled: true, unitPrice: 200000 }  (rate scale: $20/extra seat)
  Feature: viewer (type: seats)
    unlimited: true
```

## Billing Behavior

| Event | What Happens |
|-------|-------------|
| Period start | Advance charge for all current seats above included |
| Seats added mid-period | Prorated true-up billed on the next invoice |
| Seats removed mid-period | No refund. Reduction applies at next period. |
| Upgrade | New included seats and overage price apply immediately |
| Downgrade | At renewal, new values apply |
| Plan edit by founder (price, included seats, seat price) | New plan version for new subscribers; existing subscriptions keep theirs until moved (moved now: allowances change at once and the price from the next renewal; moved at renewal: everything at renewal) |

## Common Patterns

### Sync seats with your user database

When a team member is added or removed from your application, update the seat count:

```typescript
async function onTeamMemberAdded(organizationId: string) {
  await commet.seats.add({
    customerId: organizationId,
    featureCode: "editor",
    count: 1,
  });
}

async function onTeamMemberRemoved(organizationId: string) {
  await commet.seats.remove({
    customerId: organizationId,
    featureCode: "editor",
    count: 1,
  });
}
```

### Gate invitations on seat availability

```typescript
async function canInviteMember(organizationId: string): Promise<boolean> {
  const access = await commet.featureAccess.get({
    code: "editor",
    customerId: organizationId,
  });
  return access.allowed;
}
```
