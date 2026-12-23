# X-native routing

For X-native evidence only.

- Use authorised X MCP tools (including connections served by `xurl mcp`) or native X tools. Prefer read-only access. Read private bookmarks only when requested. If disconnected, report the gap. Never invoke `xurl` from the shell as a fallback.
- Never substitute web results. Label permitted web context separately.
- **Known ID:** Retrieve known posts even if counts fail. Start with post lookup. Request dotted `post.fields` including `note_post` or `article` as exposed. Read full bodies. Trace author IDs and reply parents in the conversation. Exclude others’ replies and quoted posts from the author’s chain.
- Preserve handles, timestamps, edits, links, query window and limits. Follow pagination tokens even on short pages within budget. Archive search does not extend recent counts. Match time windows and repost filters. Post counts do not measure unique people. Never infer totals from samples.
- **Actions:** Never post, reply, like, repost, follow, bookmark, or message without explicit authorization.

Docs: [X MCP](https://docs.x.com/tools/mcp)
