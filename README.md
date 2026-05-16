# IrishJobs.ie Scraper

Extract structured data from [irishjobs.ie](https://irishjobs.ie) — Ireland's irishjobs.ie for structured job data including salary range, skills, and employment type. Incremental mode tracks new and changed jobs across runs via a stable stateKey. Filter by Irish county or a radius around any city.

**[IrishJobs.ie Scraper on Apify →](https://apify.com/blackfalcondata/irishjobs-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 📍 county, 🔀 sort by, 📡 radius (km), and more.

**Multiple input modes** — full (all jobs) or incremental (new/changed only). Switch modes without re-scraping.

**Detail enrichment** — Fetch full job descriptions, salary data, employer profiles, contact information for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 10.000). Set to 0 for the full catalog.

**Proxy support** — Route traffic through Apify Proxy or your own proxy group to avoid regional blocks and rate limits.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from irishjobs.ie on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from irishjobs.ie.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations on irishjobs.ie to inform pricing decisions, hiring plans, or candidate negotiations.

**Lead generation**
Extract employer contact details alongside listings to build outreach lists for recruiters, staffing agencies, or B2B sales teams.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "software engineer",
  "maxResults": 50,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Job search keywords (e.g. "software engineer"). Use JSON array ["query1", "query2"] for multi-query. |
| `location` | string | — | City or region (e.g. "Dublin", "Cork"). Use JSON array for multi-location. |
| `startUrls` | array | — | Direct IrishJobs.ie search or job detail URLs. Overrides query/location when provided. |
| `county` | enum | — | Filter by Irish county. Overrides location when set. |
| `sort` | enum | `"relevance"` | Sort order for results |
| `age` | integer | — | Only show jobs posted within this many days (1, 3, 7, or 14) |
| `remote` | boolean | — | Only show remote/home office positions |
| `radius` | enum | — | Search radius around location in km (requires location) |
| `minSalary` | integer | — | Minimum annual salary filter (EUR) |
| `contractType` | enum | — | Filter by contract/employment type |
| `experience` | enum | — | Filter by experience level |
| `workType` | enum | — | Filter by work schedule (full-time / part-time) |
| `companyId` | integer | — | Filter by company ID (numeric) |
| `language` | string | — | Filter by job posting language (e.g., 'en', 'de') |
| `applicationMethod` | enum | — | Filter by how to apply |
| `excludeSponsored` | boolean | `false` | Skip sponsored/promoted listings. Filters out items where isSponsored=true. |
| `includeKeywords` | object | — | Require at least one of these keywords in title/description/skills. Example: {"keywords":["React","Node.js"],"matchTitle":true,"matchDescription":true,"matchSkills":true}. |
| `excludeKeywords` | object | — | Exclude jobs containing any of these keywords. Same config shape as includeKeywords. |
| `fromDate` | string | — | Only include jobs posted on or after this date. Accepts YYYY-MM-DD or ISO-8601. |
| `toDate` | string | — | Only include jobs posted on or before this date. |
| `maxAgeMinutes` | integer | `0` | Only include jobs posted within the last N minutes. 0 = no limit. Pairs well with scheduled runs (e.g. 60 for hourly cron). |
| `customFilters` | array | — | Array of rules applied to any output field. Each rule: {"field":"<name>","op":"includes\|notIncludes\|equals\|notEquals\|gt\|gte\|lt\|lte","value":...}. Example: [{"field":"location","op":"includes","value":"Dublin"}, {"field":"description","op":"notIncludes","value":"php"}, {"field":"salaryMin","op":"gte","value":50000}]. |
| `includeDetails` | boolean | `true` | Fetch each job's detail page for full description, structured salary, company profile, and similar jobs. Slower but much richer data. |
| `descriptionFormat` | enum | `"all"` | Which description formats to include in output. |
| `maxResults` | integer | `50` | Maximum total job listings to return. 0 = unlimited. |
| `maxPages` | integer | `5` | Maximum SERP pages per search source (25 jobs/page). Auto-raised when needed to satisfy Max Results — you usually don't need to change this. |
| `compact` | boolean | `false` | When true, each result contains only the most essential fields: jobId, title, company, location, salary, skills, url, description. Use in AI-agent and MCP workflows where token budgets matter. |
| `descriptionMaxLength` | integer | `0` | Truncate the description field to this many characters, appending '...' if truncated. 0 = no truncation. Pairs well with compact mode. |
| `outputFields` | array | — | Select subset of output fields. Supports dot notation: 'locationDetail.city'. If empty: all fields returned. |
| `datasetName` | string | — | Custom dataset name. Supports masks: {DATE} = YYYYMMDD, {TIME} = HHMMSS |
| `mode` | enum | `"full"` | full = return all jobs found. incremental = only return new/changed jobs (requires stateKey). |
| `incrementalMode` | boolean | `false` | Track changes between runs. Emits NEW, UPDATED, EXPIRED records. Requires stateKey. |
| `stateKey` | string | — | Optional stable identifier for the tracked search universe. Leave empty to auto-derive a stable identifier from your search inputs — different keyword/location/filter combinations get isolated state automatically. |
| `emitUnchanged` | boolean | `false` | In incremental mode, also emit records that haven't changed since last run. |
| `emitExpired` | boolean | `false` | In incremental mode, also emit records no longer found on the site. |
| `skipReposts` | boolean | `false` | Exclude listings detected as reposts of previously seen jobs. |
| `dedupStoreName` | string | — | Named KV store for cross-run dedup. Same name across runs = only new jobs pushed. |
| `dedupKey` | string | `"jobId"` | Field used as unique key for dedup (default: jobId) |
| `proxyConfiguration` | object | `{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"],"apifyProxyCountry":"IE"}` | Configure proxy settings. Default works for most use cases. |
| `telegramToken` | string | — | Telegram bot token from @BotFather. Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID where alerts are sent (e.g. "-100123456789" for a private group, or "@yourchannel"). |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Get one from Server Settings → Integrations → Webhooks. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. Create at api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone number ID from Meta Business Manager (NOT the phone number itself — the numeric ID shown next to your business number). Free service-conversation messages within 24 hours of last user-initiated contact. |
| `whatsappAccessToken` | string | — | Meta Cloud API access token with `whatsapp_business_messaging` scope. Get a permanent token from a system user in Meta Business Manager. |
| `whatsappTo` | string | — | Recipient phone in E.164 format (e.g. +919876543210). Recipient must have messaged your business number within the last 24 hours — outside that window, free-form text is rejected by Meta. |
| `webhookUrl` | string | — | Generic webhook URL that receives a JSON POST with the full job payload + run metadata. Universal escape hatch for n8n / Make / Zapier / your own backend. |
| `webhookHeaders` | object | — | Optional headers (e.g. {"Authorization": "Bearer xyz"}) sent with the webhook POST. |
| `notificationLimit` | integer | `5` | Maximum number of jobs included in each notification message (1–20). Excess jobs are still in the dataset; notifications get a summary line. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW / UPDATED / REAPPEARED jobs. Has no effect outside incremental mode. |
| `includeRunMetadata` | boolean | `true` | Prepend a one-line summary (query + total count) to each notification batch. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |

---

## Output fields

Every listing returns the same 81-field schema. Missing values are `null` — never omitted.

- `jobId`
- `harmonisedId`
- `legacyJobId`
- `title`
- `company`
- `companyId`
- `companyLogo`
- `companyUrl`
- `companyWebsite`
- `companyEmployees`
- `companyIndustries`
- `companyBenefits`
- `companyAddress`
- `contactName`
- `contactEmail`
- `contactPhone`
- `applyEmail`
- `location`
- `postCode`
- `description`
- `descriptionHtml`
- `descriptionMarkdown`
- `descriptionLength`
- `textSections`
- `textSnippet`
- `textSnippetCleaned`
- `salaryText`
- `salaryMin`
- `salaryMax`
- `salaryCurrency`
- `salaryPeriod`
- `unifiedSalary`
- `ceSalary`
- `locationDetail`
- `workFromHome`
- `workFromHomeLabel`
- `employmentType`
- `directApply`
- `industry`
- `skills`
- `labels`
- `isSponsored`
- `isTopJob`
- `isPartnershipJob`
- `isAnonymous`
- `isHighlighted`
- `companyRating`
- `partnership`
- `metaData`
- `section`
- `datePosted`
- `postedDaysAgo`
- `publishFromDate`
- `publishToDate`
- `validThrough`
- `canonicalUrl`
- `portalUrl`
- `applyUrl`
- `sourceUrl`
- `sourceDomain`
- `searchQuery`
- `scrapedAt`
- `detailFetched`
- `contentQuality`
- `contentHash`
- `similarJobCount`
- `isRepost`
- `originalPublishDate`
- `repostOfId`
- `repostDetectedAt`
- `changeType`
- `trackedHash`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`
- `expiredAt`
- `stateKey`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "ec326ca2c29a5513d3f816f614d6e7728ab9b6923f92517b9bc6b5640ff9f02f",
  "harmonisedId": "c7eaa32a-0440-46cd-b6e5-4ae2cb1803bc",
  "legacyJobId": 107260554,
  "title": "Android Developer - Associate",
  "company": "J.P MORGAN S.E Dublin Branch",
  "companyId": 1242650,
  "companyLogo": "https://www.irishjobs.ie/CompanyLogos/6ff3aac8-b969-4a3e-b968-7d440126a4c3.png",
  "companyUrl": "https://www.irishjobs.ie/jobs/jp-morgan?cmpId=1242650&cmp=1",
  "companyWebsite": "https://careers.jpmorgan.com/global/en/home",
  "companyEmployees": "0 - 49",
  "companyIndustries": [
    "Accounting & Finance"
  ],
  "companyBenefits": []
}
```

*Truncated — full records contain 81 fields. See Output fields for the complete schema.*

**[Try IrishJobs.ie Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/irishjobs-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.0015 |

See the [actor on Apify](https://apify.com/blackfalcondata/irishjobs-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape irishjobs.ie?**
Use this actor on Apify to extract structured data from irishjobs.ie. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get irishjobs.ie data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape irishjobs.ie?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check irishjobs.ie's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://apify.com/blackfalcondata/stepstone-scraper?fpr=1h3gvi) — Job listings from 18 European portals
- [Indeed Job Scraper](https://apify.com/blackfalcondata/indeed-job-scraper?fpr=1h3gvi) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://apify.com/blackfalcondata/glassdoor-job-scraper?fpr=1h3gvi) — Glassdoor listings with company ratings
- [Arbeitsagentur Scraper](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Germany's official job portal (1M+ listings)
- [SEEK Scraper](https://apify.com/blackfalcondata/seek-scraper?fpr=1h3gvi) — Australia & NZ's largest job board
- [Naukri Scraper](https://apify.com/blackfalcondata/naukri-scraper?fpr=1h3gvi) — India's largest job portal

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [IrishJobs.ie Scraper](https://apify.com/blackfalcondata/irishjobs-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 05*
