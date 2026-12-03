---
name: niche-check
description: Checks whether one TikTok Shop, dropshipping or print-on-demand niche is worth entering, with a Go, Differentiate or Avoid verdict. Use when the user names a niche and asks about competition or saturation. Don't use for open product discovery (use dropship-trend-radar or pod-winner-research).
---

# Niche check

1. Choose `mode: "dropship"` or `mode: "pod"`. Ask only if the request does not make it clear. If no niche is named, ask for one.
2. Call `deviantly_search_clusters` with the niche as `query` to find its `cluster_id`.
3. Call `deviantly_get_saturation_radar` with the same `mode` and `query` for competition and lifecycle state.
4. If a `cluster_id` was returned, call `deviantly_get_trend_trajectory` for the 30-day movement.
5. Call `deviantly_get_trending_ideas` with the same `mode` and `query` and `limit: 5` for leading products.

Answer with the verdict, the evidence, the main risk and the next check. Give no verdict when the evidence is missing.
