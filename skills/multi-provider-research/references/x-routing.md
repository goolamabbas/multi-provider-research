# X-native routing

Use only for X-native evidence: posts, threads, X Articles, profiles, timelines, bookmarks, counts, or trends.

- **Interface choice:** Prefer configured read-only X MCP (`https://api.x.com/mcp?read_only=true`, omits write tools) or authenticated `xurl`. Do not duplicate queries across both unless checking a failure.
- **No silent web substitution:** Web search cannot replace unavailable X data. Report missing access, auth, or archive scope cleanly (label permitted web context as non-X corroboration).
- **Evidence details:** Keep author handle, timestamp, direct link, query/date window, and result limits. For X Articles or truncated `note_post` posts, fetch the full body via the live post-lookup tool (e.g., `get_posts_by_ids` with `post.fields: ["note_post"]` or the exposed article field) instead of citing a preview.
- **Read-only & credential safety:** Never post, reply, like, repost, follow, bookmark, or message without explicit authorization. Never print or inspect `xurl` credential stores, tokens, or auth headers.

Docs: [X MCP](https://docs.x.com/tools/mcp) · [xurl](https://github.com/xdevplatform/xurl)
