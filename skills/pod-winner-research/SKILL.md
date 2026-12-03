---
name: pod-winner-research
description: Finds print-on-demand (POD) design and product ideas for t-shirts, hoodies, mugs and more, with demand and competition data. Use when the user asks for POD ideas or design angles. Don't use for dropshipping products (use dropship-trend-radar) or a single niche verdict (use niche-check).
---

# Print-on-Demand (POD) Winner Research Playbook

Follow this exact 4-step workflow when a user asks for POD product ideas, niche validation, design angles, or carrier winners.

## Step 1: Pull Live POD Ideas First
Call `deviantly_get_trending_ideas` with `mode: "pod"`.
- Filter by `carrier` (`t-shirt`, `hoodie`, `mug`, `tumbler`, `wall_art`, `ornament`, `sticker`, `hat`, `tote_bag`, `blanket`, `pillow`, `phone_case`) when specified.
- Filter by `state` (`emerging`, `rising`, `peaking`, `saturated`, `evergreen`) based on seller strategy:
  - Early-mover hunt -> `state: "emerging"` or `section: "early"`.
  - Proven revenue / fast-follower -> `state: "rising"` or `section: "recommended"`.
- Keep `query` concise (1–3 concept words like `"christmas cowboy"` or `"funny cat"`). Omit `query` for broad browsing.
- **Do NOT** use `deviantly_search_videos` for POD product discovery unless explicitly asked for non-commerce clips.

## Step 2: Map the Niche Landscape
Call `deviantly_get_category_map` with `mode: "pod"` (and matching `state` or `query`).
- Identify top L1 niches and L2 sub-niches by `opportunity_score`, `saturation_pct`, and `state_breakdown`.
- Use the returned `mermaid_mindmap` when the user wants a visual niche hierarchy.

## Step 3: Stress-Test Competition & Trajectory
- Call `deviantly_get_saturation_radar` (`mode: "pod"`, optional `category`/`state`/`carrier`) to compare sub-niche saturation vs opportunity score.
- Call `deviantly_get_trend_trajectory` with a `cluster_id` (e.g. `pod:pets-animals:dogs`) to inspect 30-day momentum and acceleration.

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

## Step 4: Synthesize With Grounded Proof Signals
For every recommended design/product, report ONLY verified fields:
- **Title, Carrier & Niche/Sub-niche**
- **Lifecycle State & Saturation**: e.g. `emerging`, `saturation_pct: 16%` (from `creators_count: 10`; creator crowding only)
- **Demand Proof**: `revenue_30d`, `sold_30d` / `sold_7d`, `views_7d`, `buy_intent_pct` (`itb_count / comments_fetched`), and `proof_signals`
- **Buyer Voice**: Quote actual `buyer_comments` when present
- **Direct Links**: `product_url`, `video_url`, and `product_image_url` (never invent marketplace URLs)
