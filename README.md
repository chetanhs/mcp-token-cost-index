# MCP Server Token Cost Index

Measured schema token costs for MCP servers, from the ClaudeRules install tests.
Generated 2026-12-22. 242 servers tested: 63 working, 15 asked for sign-in, 164 did not run under their listed install command.

Canonical page: https://clauderules.net/learn/mcp-token-cost-index
Data files: `mcp-token-cost-index.csv` and `mcp-token-cost-index.json` in this repo.
Free to use and cite, with a link back to the canonical page.

## Method

Each server was launched from its listed install command, or connected to at its listed endpoint, inside a sandbox. The test performed the standard MCP initialize handshake and then called tools/list. Schema token cost is the size of the returned tool definitions (tool names, descriptions, and input schemas) measured with the cl100k_base tokenizer via gpt-tokenizer. Local servers that declared environment keys were measured with dummy values in place of real keys. Servers that asked for sign-in before listing tools could not be measured. The test environment has no Docker, so servers whose only documented install is a Docker command could not complete the test there. Schema tokens are the fixed cost a server adds to every session; real context consumption also includes tool results, which this index does not measure. We do not record the server version string; the measurement date on each row is the version anchor.

## Working servers, ranked by schema token cost

| Server | Tools | Schema tokens | Tokens per tool | Write-capable | Tested |
|---|---|---|---|---|---|
| [Microsoft 365 MCP Server](https://clauderules.net/mcp/softeria-ms-365-mcp-server) | 203 | 242,247 | 1193.3 | 123 | 2026-12-22 |
| [InDesign MCP Server](https://clauderules.net/mcp/io-github-zachshallbetter-adobe-mcp-indesign) | 423 | 178,958 | 423.1 | 358 | 2026-12-22 |
| [After Effects MCP Server](https://clauderules.net/mcp/io-github-zachshallbetter-adobe-mcp-aftereffects) | 164 | 56,604 | 345.1 | 140 | 2026-12-22 |
| [AnyForge](https://clauderules.net/mcp/ai-anyforge-anyforge) | 223 | 51,826 | 232.4 | 125 | 2026-12-22 |
| [apple-icloud-mcp](https://clauderules.net/mcp/io-github-chrischall-apple-icloud-mcp) | 59 | 28,316 | 479.9 | 22 | 2026-12-22 |
| [Premiere Pro MCP Server](https://clauderules.net/mcp/io-github-zachshallbetter-adobe-mcp-premiere) | 96 | 26,428 | 275.3 | 74 | 2026-12-22 |
| [orcaslicer-mcp](https://clauderules.net/mcp/io-github-maxellis-orcaslicer-mcp) | 94 | 23,460 | 249.6 | 58 | 2026-12-22 |
| [firecrawl](https://clauderules.net/mcp/com-mcparmory-firecrawl) | 22 | 19,678 | 894.5 | 3 | 2026-12-22 |
| [Suno by Ace Data Cloud](https://clauderules.net/mcp/io-github-acedatacloud-mcp-suno) | 48 | 17,589 | 366.4 | 28 | 2026-12-22 |
| [ETABS MCP](https://clauderules.net/mcp/io-github-moha2005269-etabs-mcp) | 71 | 16,372 | 230.6 | 46 | 2026-12-22 |
| [Multisim MCP](https://clauderules.net/mcp/io-github-yxy050208-multisim-mcp) | 123 | 15,764 | 128.2 | 43 | 2026-12-22 |
| [mcp-server-chart](https://clauderules.net/mcp/antv-mcp-server-chart) | 25 | 12,165 | 486.6 | 24 | 2026-12-22 |
| [Firecrawl MCP Server](https://clauderules.net/mcp/io-github-firecrawl-firecrawl-mcp-server) | 26 | 11,953 | 459.7 | 9 | 2026-12-22 |
| [Desktop Commander](https://clauderules.net/mcp/wonderwhy-er-desktopcommandermcp) | 25 | 9,980 | 399.2 | 12 | 2026-12-22 |
| [ahujasid/blender-mcp](https://clauderules.net/mcp/ahujasid-blender-mcp) | 14 | 7,878 | 562.7 | 7 | 2026-12-22 |
| [x64dbg](https://clauderules.net/mcp/io-github-bromoket-x64dbg) | 23 | 7,255 | 315.4 | 6 | 2026-12-22 |
| [Silica](https://clauderules.net/mcp/io-github-simaanc-silica-eda) | 18 | 6,869 | 381.6 | 8 | 2026-12-22 |
| [AgentPhone](https://clauderules.net/mcp/io-github-agentphone-ai-agentphone) | 28 | 6,459 | 230.7 | 11 | 2026-12-22 |
| [Openverse](https://clauderules.net/mcp/io-github-pipeworx-io-openverse) | 11 | 5,997 | 545.2 | 0 | 2026-12-22 |
| [novaposhta](https://clauderules.net/mcp/io-github-shopanaio-novaposhta) | 50 | 5,993 | 119.9 | 16 | 2026-12-22 |
| [mobile-mcp](https://clauderules.net/mcp/mobile-next-mobile-mcp) | 35 | 5,944 | 169.8 | 23 | 2026-12-22 |
| [Midjourney](https://clauderules.net/mcp/io-github-acedatacloud-mcp-midjourney) | 16 | 5,064 | 316.5 | 7 | 2026-12-22 |
| [Colab-MCP (unofficial)](https://clauderules.net/mcp/io-github-amgallego8-colab-mcp) | 42 | 4,446 | 105.9 | 22 | 2026-12-22 |
| [KeyShot](https://clauderules.net/mcp/io-github-lfoletti-keyshot-mcp) | 33 | 4,210 | 127.6 | 19 | 2026-12-22 |
| [Angel One](https://clauderules.net/mcp/io-github-ameernoufil-angel-one) | 32 | 4,147 | 129.6 | 7 | 2026-12-22 |
| [Scopus](https://clauderules.net/mcp/io-github-anddrrew-scopus-mcp) | 8 | 4,143 | 517.9 | 0 | 2026-12-22 |
| [Klavis-AI/YouTube](https://clauderules.net/mcp/klavis-ai-youtube) | 25 | 3,993 | 159.7 | 18 | 2026-12-22 |
| [microsoft/playwright-mcp](https://clauderules.net/mcp/microsoft-playwright-mcp) | 25 | 3,993 | 159.7 | 18 | 2026-12-22 |
| [Matryoshka Mind Map](https://clauderules.net/mcp/io-github-nhorie-canal-mmm-mcp-server) | 11 | 3,623 | 329.4 | 1 | 2026-12-22 |
| [macrofactor-mcp](https://clauderules.net/mcp/io-github-nasseralbusaidi-macrofactor-mcp) | 29 | 3,482 | 120.1 | 6 | 2026-12-22 |
| [HOI4 Agent Tools](https://clauderules.net/mcp/io-github-klimpaskov-hoi4-agent-tools) | 13 | 3,457 | 265.9 | 1 | 2026-12-22 |
| [musescore-mcp](https://clauderules.net/mcp/io-github-chrischall-musescore-mcp) | 10 | 3,061 | 306.1 | 6 | 2026-12-22 |
| [Gretl MCP](https://clauderules.net/mcp/io-github-ondrejlapes-gretl-mcp) | 12 | 3,006 | 250.5 | 4 | 2026-12-22 |
| [kronan-mcp](https://clauderules.net/mcp/io-github-sandsower-kronan-mcp) | 33 | 2,857 | 86.6 | 9 | 2026-12-22 |
| [wan-mcp](https://clauderules.net/mcp/io-github-runapi-builder-wan-mcp) | 9 | 2,667 | 296.3 | 6 | 2026-12-22 |
| [Cookidoo for Thermomix (unofficial)](https://clauderules.net/mcp/io-github-tobilektri-mcp-cookidoo) | 12 | 2,521 | 210.1 | 4 | 2026-12-22 |
| [easyeda-pro-mcp](https://clauderules.net/mcp/io-github-vlab-software-easyeda-pro-mcp) | 19 | 2,201 | 115.8 | 1 | 2026-12-22 |
| [trackman-mcp](https://clauderules.net/mcp/io-github-bjornj12-trackman-mcp) | 12 | 1,919 | 159.9 | 3 | 2026-12-22 |
| [Memory](https://clauderules.net/mcp/memory) | 9 | 1,784 | 198.2 | 6 | 2026-12-22 |
| [thunderbird-cli](https://clauderules.net/mcp/io-github-vitalio-sh-thunderbird-cli) | 12 | 1,751 | 145.9 | 5 | 2026-12-22 |
| [Screaming Frog SEO Spider MCP Server (headless)](https://clauderules.net/mcp/io-github-bzsasson-screaming-frog-mcp) | 9 | 1,691 | 187.9 | 3 | 2026-12-22 |
| [IFC MCP](https://clauderules.net/mcp/io-github-flinker-app-ifc-mcp) | 5 | 1,563 | 312.6 | 2 | 2026-12-22 |
| [agent-infra/mcp-server-browser](https://clauderules.net/mcp/agent-infra-mcp-server-browser) | 21 | 1,552 | 73.9 | 1 | 2026-12-22 |
| [midjourney-mcp](https://clauderules.net/mcp/io-github-runapi-builder-midjourney-mcp) | 10 | 1,433 | 143.3 | 6 | 2026-12-22 |
| [upstash/context7](https://clauderules.net/mcp/upstash-context7) | 2 | 1,218 | 609.0 | 0 | 2026-12-22 |
| [水獭 AI 比价](https://clauderules.net/mcp/xyz-shuita-ai-price) | 7 | 1,175 | 167.9 | 0 | 2026-12-22 |
| [reddit-mcp-buddy](https://clauderules.net/mcp/karanb192-reddit-mcp-buddy) | 5 | 1,135 | 227.0 | 0 | 2026-12-22 |
| [fontpool](https://clauderules.net/mcp/io-github-travisvaleri-fontpool) | 3 | 922 | 307.3 | 1 | 2026-12-22 |
| [Indian NSE Stock Insights](https://clauderules.net/mcp/io-github-alokbarnwal-nse-public-mcp) | 12 | 864 | 72.0 | 0 | 2026-12-22 |
| [Awesome MCP Servers by punkpeye](https://clauderules.net/mcp/awesome-mcp-servers-by-punkpeye) | 4 | 796 | 199.0 | 0 | 2026-12-22 |
| [mcp-server](https://clauderules.net/mcp/ilovevideoeditor-mcp-server-ppg2) | 10 | 750 | 75.0 | 3 | 2026-12-22 |
| [mcp-reddit-search-thread-scraper](https://clauderules.net/mcp/com-mambabuilt-mcp-reddit-search-thread-scraper) | 1 | 688 | 688.0 | 0 | 2026-12-22 |
| [Stremio MCP Server](https://clauderules.net/mcp/io-github-netixc-stremio-mcp) | 5 | 673 | 134.6 | 2 | 2026-12-22 |
| [Firecrawl](https://clauderules.net/mcp/io-github-pipeworx-io-firecrawl) | 3 | 528 | 176.0 | 0 | 2026-12-22 |
| [nuditok](https://clauderules.net/mcp/com-nuditok-nuditok) | 7 | 501 | 71.6 | 0 | 2026-12-22 |
| [Iran Software Downloads](https://clauderules.net/mcp/io-github-sepehr071-iran-downloads-mcp) | 4 | 497 | 124.2 | 0 | 2026-12-22 |
| [events-mcp](https://clauderules.net/mcp/io-github-himanshusaleria-events-mcp) | 3 | 460 | 153.3 | 0 | 2026-12-22 |
| [OpenSCAD](https://clauderules.net/mcp/io-github-fboldo-openscad-mcp-server) | 2 | 407 | 203.5 | 0 | 2026-12-22 |
| [udacity-commit](https://clauderules.net/mcp/io-github-qwertymuzaffar-udacity-commit) | 3 | 372 | 124.0 | 1 | 2026-12-22 |
| [Pokemon](https://clauderules.net/mcp/io-github-pipeworx-io-pokemon) | 4 | 329 | 82.2 | 0 | 2026-12-22 |
| [browsermcp/mcp](https://clauderules.net/mcp/browsermcp-mcp) | 1 | 300 | 300.0 | 1 | 2026-12-22 |
| [scribe](https://clauderules.net/mcp/com-writulos-scribe) | 2 | 281 | 140.5 | 2 | 2026-12-22 |
| [nx-console](https://clauderules.net/mcp/io-github-nrwl-nx-console) | 2 | 183 | 91.5 | 0 | 2026-12-22 |

Servers that asked for sign-in (15) and servers that did not run (164) are in the data files with their status; their tool cost cannot be measured without an account or a working start.
