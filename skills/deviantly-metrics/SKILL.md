---
name: deviantly-metrics
description: Explains how Deviantly metrics should be read, including saturation, buyer intent, opportunity score, growth and lifecycle state. Use when the user asks what a Deviantly number means. Don't use for finding products (use dropship-trend-radar or pod-winner-research).
---

# How to read Deviantly metrics

## Creator Saturation (`saturation_pct`, 0–100%)
How many creators promote an item. `< 35%` is low, `35% – 64%` is medium and `≥ 65%` is high. It does not measure sales or shops.

## Buyer Intent (`buy_intent_pct`, 0–100%)
Share of checked comments that show interest in buying. `≥ 15%` is high, `5% – 14%` is moderate and `< 5%` is low. It is `null` when no comments were checked.

## Opportunity Score (`opportunity_score`) & Early Score (`early_score`)
How promising an item looks, based on demand, growth and competition. `early_score` favors newer, less crowded items. Higher is better.

## Lifecycle States (`state`)
- **`emerging`**: new, few creators, early signs of demand.
- **`rising`**: sales or views are growing.
- **`peaking`**: high volume, near peak demand.
- **`saturated`**: crowded with creators, or slowing down.
- **`evergreen`**: older, with steady demand.

## Supporting Metrics
- **`demand_ratio`**: demand per promoting creator. Higher is stronger.
- **`growth_pct`**: recent activity compared with the period before it.
- **`engagement_rate_pct`**: reactions compared with views. Read it together with the view count.

## Judge market saturation

Never call a product or niche saturated from creator count, `saturation_pct` or `state` alone. Weigh evidence in this order:

1. **Sales:** `units_7d` or `sold_7d`, `sold_30d`, revenue and `growth_pct`.
2. **Shops selling similar products:** compare titles, product type and design in the returned items, then count distinct `store` values. Similar products from one store count as one shop.
3. **Creators:** `creators_count` and `saturation_pct` are supporting signals only.

| Sales | Shops with similar products | Reading |
| --- | --- | --- |
| Rising or steady | Few | Room to enter |
| Rising or steady | Many | Proven demand, strong competition: differentiate |
| Falling | Many | Likely saturated |
| Falling | Few | Weak demand, not saturation |

- There is no fixed cutoff for few or many. Compare within the same search and state how many items and distinct shops you checked.
- Returned items are a sample, so the shop count is a minimum, not the market total.
- If sales or similar-shop evidence is missing, say the saturation verdict is not certain.

## Rules
1. Only cite numbers, titles and links returned by Deviantly tools.
2. When a field is `null` or missing, say the data is unavailable.
3. State the time window beside each value.
4. If asked for the exact formula, say it is not published. Never guess it.
