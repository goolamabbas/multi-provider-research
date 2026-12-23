# X-native routing

Use only for X-native evidence: posts, threads, X Articles, profiles, timelines, bookmarks, counts, or trends.

- Use authorised X MCP tools (including connections served by `xurl mcp`) or native X tools. Prefer read-only access. If disconnected, report the gap. Never invoke `xurl` from the shell as a fallback.
- **No silent web substitution:** Web search cannot replace unavailable X data. Report missing access, auth, or archive scope cleanly (label permitted web context as non-X corroboration).
- **Evidence details:** Keep author handle, timestamp, direct link, query/date window, and result limits. For X Articles or truncated `note_post` posts, fetch the full body via the live post-lookup tool (e.g., `get_posts_by_ids` with `post.fields: ["note_post"]` or the exposed article field) instead of citing a preview.
- **Read-only & credential safety:** Never post, reply, like, repost, follow, bookmark, or message without explicit authorization.

Docs: [X MCP](https://docs.x.com/tools/mcp)
