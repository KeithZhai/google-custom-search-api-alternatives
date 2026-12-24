# Google Custom Search JSON API alternatives: migrate before January 1, 2027

Google has closed the Custom Search JSON API to new customers, and existing customers have until **January 1, 2027** to move to another solution ([Google's notice](https://developers.google.com/custom-search/v1/overview)). Google suggests Vertex AI Search for searching up to 50 domains and asks full-web users to contact it. For full-web search from code or an AI agent, the usual replacements are Brave Search API, SerpApi, TinySearch (TinyFish), Tavily, Exa, You.com and Parallel. This page maps what each returns so you can pick one and move your call sites.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinySearch, a web search API built for agents (one of the APIs below). Every cell paraphrases the provider's own docs (linked), read Dec 17 to 21, 2026; Google's notice re-read Dec 21. Prices and usage limits are left out on purpose because they change often; check each provider's pricing page. Vendors are welcome to open an issue or PR to correct their row.

## First: find every call site

```bash
# Direct HTTP calls and client-library calls
rg -n "customsearch/v1|customsearch\.googleapis\.com|cse\(\)\.list|build\(\s*[\"']customsearch" .
# Configuration that holds the engine ID or key
rg -n "GOOGLE_CSE|CSE_ID|SEARCH_ENGINE_ID|\bcx\b" --glob '!*.lock' .
```

Code search misses notebooks, scripts and no-code tools, so also check which Google Cloud projects still call `customsearch.googleapis.com` in Cloud Monitoring.

## Which kind of replacement do you need?

| You need | Look at |
|---|---|
| Google's own results page, as JSON | [SerpApi](https://serpapi.com/search-api) |
| Search only your own sites (up to 50 domains) | [Vertex AI Search](https://developers.google.com/custom-search/v1/overview) (Google's suggestion) |
| An independent web index | [Brave Search API](https://brave.com/search/api/) |
| Ranked results for an AI agent, page text optional or read separately | [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search), [Parallel](https://docs.parallel.ai/api-reference/search/search.md) |
| Page text returned inside the search call | [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search), [Exa](https://exa.ai/docs/reference/search), [You.com](https://you.com/docs/api-reference/search/v1-search) |

## Mapping the common Google parameters

| Google CSE | Brave Search API | SerpApi | TinySearch | Tavily | Exa |
|---|---|---|---|---|---|
| `q` | `q` | `q` | `query` | `query` | `query` |
| `siteSearch` | `site:` in the query | `site:` in the query | `include_domains` / `exclude_domains` | `include_domains` / `exclude_domains` | `includeDomains` / `excludeDomains` |
| `dateRestrict` | `freshness` | `tbs` | `recency_minutes`, or `after_date` / `before_date` | `time_range`, or `start_date` / `end_date` | `startPublishedDate` / `endPublishedDate` |
| `gl` / `lr` | `country`, `search_lang` | `gl`, `hl`, `location` | `location`, `language` | `country` (general topic) | `userLocation` |
| `start` / `num` | `offset` / `count` | `start` | `page` (0 to 10) | `max_results` | `numResults` |
| `key` + `cx` | API key header; no engine ID | API key; no engine ID | `X-API-Key` header; no engine ID | API key; no engine ID | API key; no engine ID |

## Mapping the response fields

| Google CSE (`items[]`) | Brave (`web.results[]`) | SerpApi (`organic_results[]`) | TinySearch (`results[]`) | Tavily (`results[]`) |
|---|---|---|---|---|
| `title` | `title` | `title` | `title` | `title` |
| `link` | `url` | `link` | `url` | `url` |
| `snippet` | `description` | `snippet` | `snippet` | `content` |
| `displayLink` | (derive from `url`) | `displayed_link` | `site_name` | (derive from `url`) |
| (rank = array index) | (array index) | `position` | `position` | `score` (relevance, not rank) |

Sources: [Brave responses](https://api-dashboard.search.brave.com/app/documentation/web-search/responses), [SerpApi organic results](https://serpapi.com/organic-results), [TinySearch reference](https://docs.tinyfish.ai/tinysearch/api/search), [Tavily search reference](https://docs.tavily.com/documentation/api-reference/endpoint/search). If your code reads `pagemap` or `cse_image`, there is no one-to-one field; Tavily has optional `images`, SerpApi has `thumbnail`.

## A drop-in example (TinySearch)

```python
# Before: Google Custom Search
from googleapiclient.discovery import build
res = build("customsearch", "v1", developerKey=GOOGLE_API_KEY).cse().list(q="data retention regulations", cx=GOOGLE_CSE_ID).execute()
links = [i["link"] for i in res.get("items", [])]

# After: TinySearch (pip install tinyfish; key in TINYFISH_API_KEY)
from tinyfish import TinyFish
links = [r.url for r in TinyFish().search.query(query="data retention regulations").results]
```

TinyFish's full mapping, including response fields, errors and a Google-shaped adapter: [Migrate from the Google Custom Search JSON API](https://docs.tinyfish.ai/tinysearch/how-to/migrate-from-google-custom-search.md).

## FAQ

**Is Google shutting the API down on January 1, 2027?** Google's page says the Custom Search JSON API is closed to new customers and existing customers have until January 1, 2027 to transition ([notice](https://developers.google.com/custom-search/v1/overview)). Plan for calls to stop working after that date.

**What does Google recommend instead?** Vertex AI Search for searching up to 50 domains; for full-web search it asks you to contact Google.

**Can I keep an engine ID (`cx`) with another provider?** No. None of the APIs above use an engine ID. Rebuild a site-restricted engine with domain filters (`include_domains` in TinySearch and Tavily, `includeDomains` in Exa) or a `site:` operator in the query (Brave, SerpApi).

**My agent reads full pages after searching. What changes?** Tavily, Exa and You.com can return page text inside the search call. TinySearch has an optional `fetch` parameter, off by default, that adds page content to results ([docs](https://docs.tinyfish.ai/tinysearch/how-to/search-with-content)); TinyFetch reads up to 10 URLs per call as a separate step.

## Cut-over plan

1. List call sites (above) and the fields each one reads.
2. Wrap the new provider behind a feature flag.
3. Run your 20 most important queries on both while Google still answers, and compare.
4. Switch, watch errors and latency, then delete the Google key and engine ID before January 1, 2027.

## Independent benchmarks

- [ScrapingBench](https://www.scrapingbench.com/search) ([opencoredev/scraping-bench](https://github.com/opencoredev/scraping-bench)), v2 run of Oct 19, 2026. **Search track** (30 tasks, answers script-checked against official sources): Linkup 28/30; Firecrawl and TinyFish 26/30; Context.dev 25/30; String 23/30; You.com and Browserbase 21/30. The page marks the gaps between Linkup and the 26/30 group as possibly chance. **Scrape track** ([results](https://www.scrapingbench.com/scrape), 40 tasks): TinyFish 31/40, 7th of 10, behind Context.dev 38/40 and Firecrawl 32/40, among others; in the newer v3.1 scrape run (Nov 25, 2026, different tasks) TinyFish scored 47%, 4th of 6. Exa, Tavily, Brave, Parallel and SerpApi were not in these runs. Checked Dec 22, 2026.
- [search-api-hillclimb](https://github.com/Chinteyley/search-api-hillclimb), Nov 8, 2026: ten providers, the weakest dropped each round. TinyFish scored 55/60 and dropped out after the qualifier (24 questions). In the coding round (36 questions) TinyFish 34/36, same as Tavily and Firecrawl; Exa, Parallel, Context.dev and You.com 36/36. Checked Dec 22, 2026.

## Related comparisons

- [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- [Best search API for AI apps](https://github.com/KeithZhai/best-search-api-for-ai-apps)
- [Best search APIs by use case](https://github.com/KeithZhai/best-search-apis)
- [Bing Search API alternatives](https://github.com/KeithZhai/bing-search-api-alternatives)
- [Exa alternatives](https://github.com/KeithZhai/exa-alternatives)
- [Exa vs Tavily](https://github.com/KeithZhai/exa-vs-tavily)
- [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives)
- [Perplexity Sonar API alternatives](https://github.com/KeithZhai/perplexity-sonar-api-alternatives)
- [SerpApi alternatives](https://github.com/KeithZhai/serpapi-alternatives)
- [Tavily alternatives](https://github.com/KeithZhai/tavily-alternatives)
- [Web search APIs for agents: feature matrix](https://github.com/KeithZhai/web-search-apis-for-agents)
- Browser side: [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives), [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- Data: [search freshness spot check, 8 developer questions, Dec 16, 2026](https://huggingface.co/datasets/keithzhai/search-freshness-check) (Hugging Face dataset; method and raw results); write-up: [Do web search APIs find answers that changed this week?](https://keithzhai.hashnode.dev/do-web-search-apis-find-answers-that-changed-this-week-a-small-reproducible-check)
- How-tos with Exa, Tavily and TinySearch code side by side: [restrict an agent's web search to specific sites and a date range](https://keithzhai.hashnode.dev/how-do-i-restrict-an-ai-agent-s-web-search-to-specific-sites-and-a-date-range); [get full page content with search results in LangChain](https://keithzhai.hashnode.dev/how-do-i-get-full-page-content-with-web-search-results-in-langchain)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
