---
name: dropship-trend-radar
description: End-to-end TikTok Shop Dropshipping winner discovery, saturation audit, viral video hook analysis, and creator intelligence playbook using live Deviantly data. Use when the user asks for dropshipping or TikTok Shop product ideas, niche checks, video hooks or creator checks.
---

# Dropship & TikTok Shop Trend Radar Playbook

Use this workflow for TikTok Shop dropshipping product validation, breakout product detection, viral video hook analysis, and affiliate creator vetting.

## Step 1: Discover Winning Dropship Products
Call `deviantly_get_trending_ideas` with `mode: "dropship"`.
- Combine with `state` (`emerging`, `rising`, `peaking`, `saturated`, `evergreen`), `category`, or concise `query`.
- Prioritize high `opportunity_score`, strong `demand_ratio` (`units_7d / creators_count`), low `saturation_pct` (`< 35%` Low, `35%–64%` Medium, `≥ 65%` High), and positive `growth_pct`.

## Step 2: Check Real-Time Breakout Spikes & Category Saturation
- Call `deviantly_get_trend_spikes` (`window_hours`: 6–72) to catch sudden multi-creator product breakouts.
- Call `deviantly_get_saturation_radar` (`mode: "dropship"`) and `deviantly_get_category_map` (`mode: "dropship"`) to verify whether a category is still `emerging`/`rising` or already `saturated`.
- Call `deviantly_get_trend_trajectory` (`cluster_id: "dropship:<product_id>"`) to inspect a product's 30-day sales/view curve.

## Step 3: Deep-Dive Viral Videos & Hooks
- Call `deviantly_get_trending_feed` (`is_seller: true`, `location: "US"`) or `deviantly_search_videos` (`query`) for creative hook research.
- Every video result includes `video_id` (UUID) and `url`. Pass either `video_id` or the TikTok post ID to:
  - `deviantly_get_video_insights` for detailed engagement metrics and audience demographics.
  - `deviantly_find_similar_videos` for visually/semantically similar winning creatives.

## Step 4: Vet Affiliate Creators
- Call `deviantly_get_author_insights` (`author_id`: creator username without `@`) to verify follower base, average views, engagement rate, and top converting clips.

## Output Standard
- Lead with a clear **Go / Differentiate / Avoid** verdict backed by exact `units_7d`, `revenue_7d` / `revenue_30d`, `growth_pct`, `creators_count`, `saturation_pct`, and `state`.
- Never extrapolate or fabricate revenue/conversion rates when fields are `null`.
