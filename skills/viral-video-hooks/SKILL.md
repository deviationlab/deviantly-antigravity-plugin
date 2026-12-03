---
name: viral-video-hooks
description: Finds TikTok seller videos in a niche and explains the hooks and formats behind their views and engagement. Use when the user asks for viral videos, hooks, ad angles or script ideas. Don't use for vetting a creator (use creator-check).
---

# Viral video hooks

1. If no product or niche is given, ask for one.
2. Call `deviantly_search_videos` with a short `query` and `limit: 8`. For seller videos across all niches, call `deviantly_get_trending_feed` with `is_seller: true` and `location: "US"`.
3. For up to three strong results, call `deviantly_get_video_insights` with the returned `video_id`. Call `deviantly_find_similar_videos` only if more examples are needed.
4. Compare views together with engagement. Do not treat very small videos as proof.

List the videos with links and returned figures. Then suggest three original scripts, clearly separated from the data. Views and engagement do not prove sales.
