# AI Social Signals MCP Server

Query 800M+ public TikTok videos indexed since 2019 from Claude, Cursor, VS Code or any MCP client.

Website: https://aisocialsignals.com

MCP documentation: https://aisocialsignals.com/dev/mcp

## Connect

The server uses Streamable HTTP at the path `/mcp`. It is read-only and needs no key. There is no stdio product and no server-sent events.

See https://aisocialsignals.com/dev/mcp for the client configuration.

## Tools

| Tool | Description |
| --- | --- |
| `search_videos` | Posts, by caption and column filters. Same body as Videos. |
| `search_authors` | Profiles, by name, handle, and column filters. Same body as Authors. |
| `search_hashtags` | Hashtags, by title and column filters. Same body as Hashtags. |
| `search_comments` | Comments, by text and column filters. Same body as Comments. |

Independent analytics from publicly available data. Not affiliated with or endorsed by TikTok.
