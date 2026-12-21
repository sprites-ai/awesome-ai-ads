# Awesome AI ads

A curated list of AI advertising tools, grouped by the job they do. One line each. Sprites is first in every section it belongs in, and the line says so.

Official ad-platform MCP notes are from public docs as recorded on September 21, 2026, with Google's server re-read on December 4, 2026. Check the vendor page before you rely on a detail.

## Ad creative

- [Sprites](https://www.sprites.ai/ai-agent-ads) — AI ads agent. Writes ad copy, headlines and concepts, and holds every account change for approval. Copy-paste jobs: [ai-ads-agent-workflows](https://github.com/sprites-ai/ai-ads-agent-workflows).
- [AdCreative.ai](https://adcreative.ai) — AI ad creative tool.
- [Foreplay](https://foreplay.co) — swipe file and briefs for ad creative. It does not connect to an ad account.

## AI video ads

- [Sprites Director](https://www.sprites.ai/director) — AI video ads agent. A brief becomes a finished video ad. Scored prompt examples from the September 2026 bakeoff: [ai-video-ad-prompts](https://github.com/sprites-ai/ai-video-ad-prompts).
- [Kling](https://klingai.com) — video model. In that bakeoff, Kling 3.0 won the product packshot and the physics prompt.
- [Runway](https://runwayml.com) — video generation product.
- [Google DeepMind](https://deepmind.google) — Veo. Veo 3.1 Fast was one of the six models in the same bakeoff.
- [Ace Data Cloud Maestro](https://studio.acedata.cloud/maestro) — Generates narrated video drafts from a product brief and reference media and can revise earlier jobs by task ID.

## Ad intelligence and libraries

- [Sprites ads library](https://www.sprites.ai/ads-library) — searchable reads of public ad libraries, for research inside the same agent that runs accounts.
- [Meta Ad Library](https://www.facebook.com/ads/library/) — Meta's own library. One Page at a time.
- [Google Ads Transparency Center](https://adstransparency.google.com/) — Google's public record of ads on Search, Display, YouTube and Shopping.
- [LinkedIn Ad Library](https://www.linkedin.com/ad-library/) — LinkedIn's public ad library.
- [TikTok Creative Center](https://ads.tiktok.com/business/creativecenter) — TikTok's curated Top Ads gallery, not the full EU commercial-content library.
- [Microsoft ad library](https://adlibrary.ads.microsoft.com) — Microsoft Advertising's EU ad library (Bing and the Microsoft network).
- [Apple ad repository](https://adrepository.apple.com) — Apple's EU repository of paid App Store ads.
- [Motion](https://motionapp.com/) — creative analytics. Connects Meta, TikTok, YouTube and LinkedIn ad accounts and pairs each creative with its metrics. This is motionapp.com, not the calendar app at usemotion.com.

## MCP servers for ads

- [Sprites Ads MCP](https://www.sprites.ai/mcp) — one hosted server at `https://mcp.sprites.ai/mcp` for Google, Meta, LinkedIn, TikTok, Reddit, Microsoft and Apple Ads, plus GA4, Search Console and Shopify. Every change is an approval. Client configs: [ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers).
- [Google Ads MCP](https://github.com/googleads/google-ads-mcp) — Google's open-source server. You host it. It reports through GAQL and can create some assets and manage labels. Google's own words: it cannot create, modify, pause or enable campaigns, ad groups, ads, budgets or bids. [Docs](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server).
- [Meta Ads MCP](https://mcp.facebook.com/ads) — Meta's hosted server. Creates campaigns, ad sets, ads, creatives and custom audiences, paused, and asks the client to confirm before activation. [Docs](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview).
- [Microsoft Advertising MCP](https://learn.microsoft.com/en-us/advertising/guides/mcp-setup) — Microsoft's hosted server. Read-only: campaigns, ad groups, ads, keywords and performance. You register your own Entra app.
- [TikTok for Business MCP](https://ads.tiktok.com/resources/help/article/about-tiktok-for-business-mcp-server) — TikTok's hosted server for advertisers.
- [Amazon Ads MCP](https://advertising.amazon.com/library/news/amazon-ads-mcp-server-open-beta) — open beta for Amazon Ads partners with API credentials. Endpoint `https://advertising-ai.amazon.com/mcp`.
- [X Ads MCP](https://docs.x.com/x-ads-api/mcp) — hosted. Needs your own X developer app with Ads API access. New campaigns are created paused.
- [Snapchat Ads MCP](https://developers.snap.com/marketing-api/Ads-MCP/Introduction) — hosted. Read-only when last checked. An Org Admin approves each agent.
- [Pinterest MCP](https://developers.pinterest.com/about-pinterest-mcp/) — partner alpha. Not something an advertiser can connect yet.
- LinkedIn and Reddit do not publish an MCP endpoint other clients can connect to. LinkedIn's own ads app is inside ChatGPT and read-only. Sprites covers both on the Marketing and Reddit Ads APIs, with approval on writes.

## Automation and agents

- [Sprites](https://www.sprites.ai/ai-agent-ads) — AI ads agent for the channels above. It reads the account, proposes the change with the before and after, and waits. Recurring jobs run as autopilots. n8n templates: [n8n-workflows](https://github.com/sprites-ai/n8n-workflows).
- [n8n](https://n8n.io) — workflow automation. The Sprites templates post a weekly ad brief, a wasted-spend email and a competitor-ad watch.
- [Optmyzr](https://www.optmyzr.com/) — Google Ads optimisation suite, including Microsoft, Amazon and Meta, with a rule engine and account audits.
- [Opteo](https://opteo.com/) — suggestion-led Google Ads tool. Google Ads only.
- [Adalysis](https://adalysis.com/) — standing audits and ad testing for Google Ads and Microsoft Ads.
- [Bïrch](https://bir.ch/) — rules engine, formerly Revealbot, for Meta, Google, TikTok and Snapchat.
- [Madgicx](https://madgicx.com/) — Meta-first optimisation, with Google Ads as a second channel.
- [Google Ads](https://ads.google.com/) — Smart Bidding, Performance Max, responsive search ads and the recommendations tab. Google's own automation, inside one Google Ads account.
- [Skai](https://skai.io/) — enterprise platform for search, social, retail media and app campaigns.
- [Marin Software](https://www.marinsoftware.com/) — enterprise paid-search platform, also covering social and ecommerce channels.

## Measurement

- [Sprites](https://www.sprites.ai/google-analytics-mcp) — reads ad performance beside GA4 in the same conversation. The hosted server also reads PostHog funnels and retention next to the spend that bought them.
- [Google Analytics MCP](https://github.com/googleanalytics/google-analytics-mcp) — Google's open-source GA4 server. Read-only by default. You host it.
- [Supermetrics](https://mcp.supermetrics.com) — MCP over many marketing sources. Campaign writes are off until you enable them per account.
- [PostHog](https://posthog.com/docs/model-context-protocol) — product analytics MCP: insights, funnels, experiments and flags.
- [Mixpanel](https://docs.mixpanel.com/docs/features/mcp) — queries, dashboards, cohorts and experiments over MCP.
- [Amplitude](https://amplitude.com/docs/amplitude-ai/amplitude-mcp) — charts, cohorts, experiments and session replays over MCP.
- [Northbeam](https://docs.northbeam.io/docs/northbeam-mcp) — Northbeam's MCP documentation.
- [Motion](https://motionapp.com/) — creative reporting that pairs the ad with its metrics. Also listed under libraries.

## See also

- [Sprites MCP setup for every client](https://www.sprites.ai/mcp)
- [ChatGPT ads: how the format works](https://www.sprites.ai/chatgpt-ads), and the [public library of examples](https://www.sprites.ai/chatgpt-ads-library)
- [AEO grader](https://www.sprites.ai/tools/aeo-grader) for a citation check before you draft answer pages

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Add a tool only if you can say what it does in one factual line and link the vendor's own page.

## License

[MIT](LICENSE).
