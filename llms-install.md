# Install Developer Toolbox Data MCP in Cline

Developer Toolbox Data MCP is a hosted remote MCP server with 20 read-only tools for developer reference data. It returns live JSON rows from crates.io, Debian, CTAN, Docker Hub, Crossref, MITRE CWE, Cloudflare DNS-over-HTTPS, deps.dev, DefiLlama, dev.to, Discourse Meta, Datamuse, the Official Joke API and Dog CEO. It runs on our own Apify Actors, so Cline needs no source account, API key or cookie.

- Server page and API key: https://mcpize.com/mcp/developer-toolbox-data
- Repository: https://github.com/benthepythondev00/developer-toolbox-data
- Endpoint: `https://developer-toolbox-data.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans on MCPize: Free 50 calls/month, Pro $9/month for 1,636 calls, Business $29/month for 5,272 calls.

## 1. Get a free MCPize key

Open https://mcpize.com/mcp/developer-toolbox-data and create a free MCPize key. Every tool call counts as one MCPize call. The Free plan includes 50 calls a month and needs no card.

The endpoint requires this key on every request. A request without the Authorization header returns HTTP 401 with message `Bearer token required`.

If the user already gave you a key, use it. Otherwise ask the user for their `MCPIZE_API_KEY` or put the placeholder `YOUR_MCPIZE_API_KEY` in the config and tell the user to replace it before the first tool call.

## 2. Add the server to Cline

Cline reads this file and `README.md`. Use one method. Cline for VS Code, Cursor and Windsurf uses the same MCP settings.

### Option A: Cline CLI

```bash
cline mcp add developer-toolbox-data https://developer-toolbox-data.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

Check the saved entry:

```bash
cline config mcp --json
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`).

### Option B: Cline settings JSON

Open the Cline panel, click the MCP Servers icon, open Configure, and click Configure MCP Servers. Add this entry under `mcpServers` in `cline_mcp_settings.json`:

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

### Option C: Cline Remote Servers tab

1. Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers.
2. Server Name: `developer-toolbox-data`
3. Server URL: `https://developer-toolbox-data.mcpize.run/mcp`
4. Transport Type: `Streamable HTTP`
5. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

## 3. Verify the connection

Ask Cline:

"List the tools from developer-toolbox-data."

Cline should show 20 read-only tools. Then ask:

"Run search_crates_io with query tokio and limit 2."

The result should include two rows. The first row for `tokio` has `package_id`, `name`, `description`, `downloads`, `recent_downloads`, `max_version`, `license`, `repository`, `homepage`, `created_at`, `updated_at`, `source` and `search`, with `repository` set to `https://github.com/tokio-rs/tokio` and `homepage` set to `https://tokio.rs`.

A request without an Authorization header returns HTTP 401 `Bearer token required`. If a call answers HTTP 401 `Invalid or expired API key`, replace the key with a fresh key from the server page.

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
- `search_datamuse_words` returns at most 5 words for its means-like query, `lookup_cwe_weakness` returns one weakness, `search_dockerhub_images` accepts up to 10 search terms, and `list_dockerhub_official_images` returns the fixed official library list. Every tool returns at most 20 rows.
- One tool call counts as 1 MCPize subscription call, regardless of batch size within the cap.
- Each call runs the source Actor on our account at call time. Results are current snapshots and no history is kept between calls.
- Values use the source's own formats. Fields a source does not publish can be null.
- Upstream failures return a tool error with the HTTP status. No result is cached or reused across subscribers.
- Calls usually finish in 2 to 20 seconds. Set the Cline timeout to at least 120 seconds.

## Example prompts for Cline

- "Find Rust crates for async web servers and show their downloads and latest version."
- "Look up the Crossref works for CRISPR gene editing and list their DOI links."
- "What does MITRE CWE-89 say and which weaknesses is it related to?"
- "List Docker Hub official images with pull counts and last update dates."
- "Get the MX records for google.com through DNS-over-HTTPS."
- "Show DefiLlama yield pools for STETH with APY, chain and TVL."
- "Search Debian testing for python3 and show the package summary."

## Help and disclosure

Server page and billing: https://mcpize.com/mcp/developer-toolbox-data

Privacy policy: https://mcpize.com/privacy

Support: open an issue at https://github.com/benthepythondev00/developer-toolbox-data/issues or email benthepythondev0@gmail.com.

Independent server by benthepythondev. Not affiliated with or endorsed by crates.io, Debian, CTAN, Docker, Crossref, MITRE, Cloudflare, deps.dev, DefiLlama, dev.to, Discourse, Datamuse, the Official Joke API or Dog CEO. The same developer data is available through Apify Actors: https://apify.com/benthepythondev
