---
name: creator-check
description: Reviews one creator's followers, average views, engagement and top videos before a seller works with them. Use when the user names a creator handle and asks whether they fit. Don't use for finding video hooks (use viral-video-hooks).
---

# Creator check

1. If no handle is given, ask for one. Remove the leading `@`.
2. Call `deviantly_get_author_insights` with the handle as `author_id`.
3. Summarize followers, average views, engagement and top videos. Use only returned fields.

End with strengths, concerns and missing evidence. Do not guess private details, location, age or sales.
