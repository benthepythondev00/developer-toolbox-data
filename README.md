# Developer Toolbox Data MCP

Hosted Model Context Protocol server with 20 read-only developer reference tools. It returns live JSON rows from crates.io, Debian, CTAN, Docker Hub, Crossref, MITRE CWE, Cloudflare DNS-over-HTTPS, deps.dev, DefiLlama, dev.to, Discourse Meta, Datamuse, the Official Joke API and Dog CEO.

- Server page and API keys: https://mcpize.com/mcp/developer-toolbox-data
- MCP endpoint: `https://developer-toolbox-data.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans: Free 50 calls/month ($0), Pro $9/month for 1,636 calls, Business $29/month for 5,272 calls.
- Install guide for agents: [llms-install.md](llms-install.md)
- Cline MCP docs: https://docs.cline.bot/mcp/mcp-overview

The server runs its own Apify Actors at call time. It needs no crates.io, Debian, CTAN, Docker Hub, Crossref, MITRE, Cloudflare, deps.dev, DefiLlama, dev.to, Discourse, Datamuse, Official Joke API or Dog CEO login, cookie or API key. The server is unofficial and not affiliated with or endorsed by those sources.

## Connect in Cline

Cline for VS Code, Cursor and Windsurf uses the same MCP settings and remote server flow.

Get a free MCPize key on https://mcpize.com/mcp/developer-toolbox-data first. The Free plan includes 50 calls a month and needs no card. The endpoint requires this key on every request; a request without the Authorization header returns HTTP 401 `Bearer token required`.

### Option 1: Cline CLI

```bash
cline mcp add developer-toolbox-data https://developer-toolbox-data.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`). Check the entry with `cline config mcp --json`.

### Option 2: Cline panel (VS Code, Cursor, Windsurf)

1. Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers.
2. Server Name: `developer-toolbox-data`
3. Server URL: `https://developer-toolbox-data.mcpize.run/mcp`
4. Transport Type: `Streamable HTTP`
5. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

### Option 3: Cline settings JSON

Add this entry under `mcpServers` in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "developer-toolbox-data": {
      "type": "streamableHttp",
      "url": "https://developer-toolbox-data.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MCPIZE_API_KEY}"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `MCPIZE_API_KEY` in the environment Cline runs in, or replace `${env:MCPIZE_API_KEY}` with your MCPize key. Cline expects `"type": "streamableHttp"` for a remote Streamable HTTP server. A generic `"type": "http"` value is not valid in `cline_mcp_settings.json`, and omitting `type` defaults to legacy SSE.

### Verify the connection

Ask Cline: "List the tools from developer-toolbox-data."

Cline should show 20 read-only tools. Then ask: "Run search_crates_io with query tokio and limit 2."

The result should include a row for `tokio` with `package_id`, `name`, `description`, `downloads`, `recent_downloads`, `max_version`, `license`, `repository`, `homepage`, `created_at`, `updated_at`, `source` and `search`. If a call answers HTTP 401 `Invalid or expired API key`, replace the key with a fresh key from the server page.

## Tools

Package registries and build metadata:

- `search_crates_io`: crates.io Rust package search with name, description, total and recent downloads, max version, license, repository, documentation and homepage links, creation and update dates.
- `search_debian_packages`: Debian package search in stable, testing, unstable or oldstable with summary, package page URL and available suites.
- `search_ctan_packages`: CTAN LaTeX package records with package key, name, caption and ctan.org package URL.
- `get_deps_dev_versions`: package versions from deps.dev for npm, PyPI, Cargo, Maven or Go with publish date, default flag, licenses and advisory keys.
- `list_devto_tags`: dev.to tags with id, name, short summary and background and text colors.

Containers:

- `list_dockerhub_official_images`: Docker Hub official library images with description, pull count, star count, media types, storage size and registration and update dates.
- `search_dockerhub_images`: Docker Hub image search for one or more terms with namespace, image name, description, stars, pulls, official and automated flags and the hub.docker.com URL.
- `search_dockerhub_repositories`: Docker Hub repository search with repo name, pull count, owner, star count, official and automated flags and short description.

Research metadata and security taxonomy:

- `search_crossref_funders`: Crossref Funder Registry records with funder id, name, location, DOI URI, alternate names and name tokens.
- `search_crossref_funder_terms`: normalized funder name tokens from Crossref funders search, one token value per row.
- `search_crossref_journals`: Crossref journal records with title, publisher, status check time, deposits flag, DOI counts and ORCID, ROR, funder and license coverage counts.
- `search_crossref_works`: Crossref works records with titles, DOI URL, links, license and primary resource URLs, type, relevance score, member, prefix, source and publisher.
- `lookup_cwe_weakness`: one MITRE CWE weakness by number with name, description, extended description, abstraction, status, structure, related weaknesses and the cwe.mitre.org URL.

Network and DeFi:

- `lookup_dns_records`: Cloudflare DNS-over-HTTPS answers for a domain and record type (A, AAAA, MX, TXT, CNAME, NS) with TTL, data, question name and response status.
- `list_defillama_chains`: DefiLlama chains with current TVL, CoinMarketCap id, chain id, GeckoTerminal id and native token symbol.
- `list_defillama_yields_pools`: DefiLlama yield pools with symbol, pool id, chain, project, APY, base APY, 7-day APY change, TVL in USD, sigma, IL risk and outlier flag.

Reference and community data:

- `search_datamuse_words`: Datamuse words for a means-like phrase with score, tags, definitions and syllable count (up to 5 words).
- `list_discourse_meta_topics`: latest Discourse Meta topics with title, description, creation date, views, slug, excerpt and moderation flags.
- `get_programming_jokes`: programming dad jokes with id, type, setup and punchline.
- `list_dog_breeds`: Dog CEO breed list with breed name and sub-breeds.

## Limits

- Every call returns at most 20 rows.
- Datamuse returns at most 5 words for its means-like query, a CWE lookup returns one weakness, `search_dockerhub_images` accepts up to 10 search terms, and Docker Hub official images are a fixed library list. Every tool returns at most 20 rows.
- Each call runs the source Actor on our account at call time. Results are current snapshots and no history is kept between calls.
- Values use the source's own formats. Fields a source does not publish can be null.
- Upstream failures return a tool error with the HTTP status. No result is cached or reused across subscribers.
- One tool call counts as one MCPize call against your plan. Calls usually finish in 2 to 20 seconds, so set the Cline timeout to at least 120 seconds.

## Plans

| Plan | Quota and price |
|---|---|
| Free | 50 calls/month ($0) |
| Pro | 1,636 calls/month ($9/month, $0.0055/call) |
| Business | 5,272 calls/month ($29/month, $0.0055/call) |

See https://mcpize.com/mcp/developer-toolbox-data for the current plans and key.

## Example prompts

- "Which Rust crates match async runtime and how many downloads do they have?"
- "Show me the Crossref works for climate and their DOI links."
- "What does MITRE CWE-79 say and which weaknesses is it related to?"
- "List Docker Hub official images and their pull counts."
- "Look up the MX records for example.com."
- "Which DefiLlama yield pools for STETH have the highest APY?"
- "Find Debian packages for python3 in testing."

## Security and data notes

- The server has 20 read-only tools, marked `readOnlyHint: true` and `destructiveHint: false`, and performs no writes.
- The only credential Cline stores is your MCPize API key in the local MCP settings file. The endpoint sees that header over HTTPS; no credential is sent to the source sites.
- The tools read public pages and public first-party APIs only and never ask for or use a crates.io, Debian, CTAN, Docker Hub, Crossref, MITRE, Cloudflare, deps.dev, DefiLlama, dev.to, Discourse, Datamuse, Official Joke API or Dog CEO password, cookie or developer key.
- MCPize privacy policy: https://mcpize.com/privacy. MCPize terms: https://mcpize.com/terms.
- This repository holds the client install docs and icon for the hosted server. There is no local binary or code download.

## Feedback and issues

Open an issue at https://github.com/benthepythondev00/developer-toolbox-data/issues.

Independent server by benthepythondev. Not affiliated with or endorsed by crates.io, Debian, CTAN, Docker, Crossref, MITRE, Cloudflare, deps.dev, DefiLlama, dev.to, Discourse, Datamuse, the Official Joke API or Dog CEO. The same data is available through Apify Actors: https://apify.com/benthepythondev
