# Pricing Models

Universal SaaS pricing model knowledge for AI agents. Choose and implement the right pricing model for your product -- metered, credits, balance, seats, quota, or hybrid combinations.

## Install

```bash
npx skills add commet-labs/pricing-models
```

## What's Inside

Decision frameworks and implementation patterns for these pricing models:

| Model | Best For | How It Works |
|-------|----------|--------------|
| **Metered** | API platforms, infrastructure | Pay for what you use, billed at period end |
| **Credits** | AI image generation, exports | Prepaid units; stop when exhausted by default, or roll over, cap spend, and bill overage at a price per credit |
| **Balance** | AI apps, multi-feature platforms | Prepaid dollar amount, real-time deduction |
| **Seats** | Team collaboration tools | Per-user pricing with advance + true-up |
| **Quota** | Projects, phone numbers, automations | Durable counts billed at the period's high-water mark |
| **Hybrid** | Most real products | Combine base plan + usage + seats + feature gates |

Plus a decision framework to help you choose, with real-world examples and code patterns using [@commet/node](https://github.com/commet-labs/commet).

## Skills

| Skill | Description |
|-------|-------------|
| `pricing-models` | Decision frameworks, model comparisons, implementation patterns |

## Links

- [Commet](https://commet.co) -- Billing and payments for SaaS
- [Commet SDK](https://github.com/commet-labs/commet) -- SDKs and libraries
- [Commet Skills](https://github.com/commet-labs/skills) -- Platform-specific agent skills

## License

MIT
