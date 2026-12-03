---
name: niche-check
description: Checks whether one TikTok Shop, dropshipping or print-on-demand niche is worth entering, with a Go, Differentiate or Avoid verdict. Use when the user names a niche and asks about competition or saturation. Don't use for open product discovery (use dropship-trend-radar or pod-winner-research).
---

# Niche check

1. Choose `mode: "dropship"` or `mode: "pod"`. Ask only if the request does not make it clear. If no niche is named, ask for one.
2. Call `deviantly_search_clusters` with the niche as `query` to find its `cluster_id`.
3. Call `deviantly_get_saturation_radar` with the same `mode` and `query` for competition and lifecycle state.
4. If a `cluster_id` was returned, call `deviantly_get_trend_trajectory` for the 30-day movement.
5. Call `deviantly_get_trending_ideas` with the same `mode` and `query` and `limit: 20`. Use these items to compare sales and count shops selling similar products.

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

Answer with the verdict, the evidence, the main risk and the next check. Give no verdict when the evidence is missing.
