---
name: dropship-trend-radar
description: Finds and compares rising TikTok Shop and dropshipping products using demand, growth and competition data. Use when the user asks for winning or trending products to sell. Don't use for print-on-demand designs (use pod-winner-research) or a single niche verdict (use niche-check).
---

# Dropship & TikTok Shop Trend Radar Playbook

Use this workflow for TikTok Shop dropshipping product validation and breakout product detection.

## Step 1: Discover Winning Dropship Products
Call `deviantly_get_trending_ideas` with `mode: "dropship"`.
- Combine with `state` (`emerging`, `rising`, `peaking`, `saturated`, `evergreen`), `category`, or concise `query`.
- Prioritize high `opportunity_score`, strong `demand_ratio` (`units_7d / creators_count`), and positive `growth_pct`. Use `saturation_pct` only as a supporting signal.

## Step 2: Check Real-Time Breakout Spikes & Category Saturation
- Call `deviantly_get_trend_spikes` (`window_hours`: 6–72) to catch sudden multi-creator product breakouts.
- Call `deviantly_get_saturation_radar` (`mode: "dropship"`) and `deviantly_get_category_map` (`mode: "dropship"`) for system labels and creator crowding. These alone do not prove saturation.
- Call `deviantly_get_trend_trajectory` (`cluster_id: "dropship:<product_id>"`) to inspect a product's 30-day sales/view curve.

## Step 3: Go Deeper When Asked
- For video hooks, follow the `viral-video-hooks` skill.
- For a creator check, follow the `creator-check` skill.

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

## Output Standard
- Lead with a clear **Go / Differentiate / Avoid** verdict backed by exact `units_7d`, `revenue_7d` / `revenue_30d`, `growth_pct`, `creators_count`, `saturation_pct`, and `state`.
- Never extrapolate or fabricate revenue/conversion rates when fields are `null`.
