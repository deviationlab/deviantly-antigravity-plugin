---
name: dropship-trend-radar
description: Finds and compares rising TikTok Shop and dropshipping products using demand, growth and competition data. Use when the user asks for winning or trending products to sell. Don't use for print-on-demand designs (use pod-winner-research) or a single niche verdict (use niche-check).
---

# Dropship & TikTok Shop Trend Radar Playbook

Use this workflow for TikTok Shop dropshipping product validation and breakout product detection.

## Step 1: Discover Winning Dropship Products
Call `deviantly_get_trending_ideas` with `mode: "dropship"`.
- Combine with `state` (`emerging`, `rising`, `peaking`, `saturated`, `evergreen`), `category`, or concise `query`.
- Prioritize high `opportunity_score`, strong `demand_ratio` (`units_7d / creators_count`), low `saturation_pct` (`< 35%` Low, `35%–64%` Medium, `≥ 65%` High), and positive `growth_pct`.

## Step 2: Check Real-Time Breakout Spikes & Category Saturation
- Call `deviantly_get_trend_spikes` (`window_hours`: 6–72) to catch sudden multi-creator product breakouts.
- Call `deviantly_get_saturation_radar` (`mode: "dropship"`) and `deviantly_get_category_map` (`mode: "dropship"`) to verify whether a category is still `emerging`/`rising` or already `saturated`.
- Call `deviantly_get_trend_trajectory` (`cluster_id: "dropship:<product_id>"`) to inspect a product's 30-day sales/view curve.

## Step 3: Go Deeper When Asked
- For video hooks, follow the `viral-video-hooks` skill.
- For a creator check, follow the `creator-check` skill.

## Output Standard
- Lead with a clear **Go / Differentiate / Avoid** verdict backed by exact `units_7d`, `revenue_7d` / `revenue_30d`, `growth_pct`, `creators_count`, `saturation_pct`, and `state`.
- Never extrapolate or fabricate revenue/conversion rates when fields are `null`.
