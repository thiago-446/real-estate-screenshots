# The Real Estate Screenshot Guide: How to Capture Property Pages Cheaper, Actually Leverage Free Tier, Detailed Pricing Breakdown — Includes API Limits, Image Resolution Choices, and Map Widget Support

Real-estate platforms need pixel-perfect screenshots of property pages, floor-plan overlays, and dynamic map widgets—all while staying within tight latency budgets and strict compliance rules. If you've ever wrestled with flaky headless browsers, exploding cloud bills, or missing timestamp watermarks for audit trails, you know the pain. This README walks you through the **Geekflare Screenshot API** and shows, with concrete credit math and plan-by-plan guidance, how it stacks up against the two most-cited competitors. You'll see exactly how many credits a typical "listing capture" consumes, which subscription tier keeps your monthly invoice predictable, and how to plug the service into AI agents, MCP, and low-code automation without writing a custom scraper from scratch. All numbers, URLs, and pricing are pulled from official Geekflare documentation, so you can trust the math and focus on building the next generation of real-estate data pipelines.

---

## Comparing Geekflare Against the Rest of the Field

| Provider | Free Tier | Paid Tier (Typical) | Key Strength | Notable Trade-off |
|----------|-----------|---------------------|--------------|-------------------|
| **ScreenshotOne** | 100 free captures | Growth $79 / 10 K captures, Scale $259 / 50 K captures | Direct S3 upload, GPU-accelerated rendering, custom script hooks, built-in caching | Higher per-1 K rate (≈ $7.90 / 1 K) and no timestamp watermark |
| **Geekflare** | 500 credits / month, 1 req/s, no proxy | Starter $19 /mo (10 K credits), Growth $69 /mo (100 K credits), Business $349 /mo (1 M credits) | Unified credit pool across 14 APIs, built-in real-browser rendering, timestamp watermark, geo-proxy add-on, 99.9% uptime | No direct S3/GCS upload hook; GPU tier not offered |
| **Microlink** | — | Tiered daily/monthly request bundles (See Microlink pricing) | Rich OpenGraph metadata and link-preview generation bundled with screenshots | Screenshots are secondary feature; no explicit per-capture pricing disclosed |

**Takeaway:** Geekflare delivers the most cost-effective credit model for high-volume real-estate screenshot workloads while also providing legal-grade timestamp watermarks and a single API key for all data-extraction services. Competitors either charge substantially more per-thousand captures or focus on ancillary features that rarely matter for bulk property-listing archiving.

---

## How Credit Multipliers Quietly Inflate Your Monthly Invoice

The Screenshot API charges **5 credits** for a standard full-browser capture with JavaScript rendering, ad blocking, cookie-banner hiding, and CAPTCHA bypass—all enabled by default. When you need a geo-specific view (e.g., a US-based listing displayed to a French buyer), the **proxyCountry** add-on adds **+4 credits**, bringing the total to **9 credits** per capture on any paid plan.

Below is a realistic monthly workload for a midsize brokerage that archives 15 K listings, roughly 10% of which require geo-proxy rendering (1.5 K proxy captures).

| Plan | Monthly Credits Included | Standard Captures Covered (5 cr each) | Proxy Captures Covered (9 cr each) | Credits Left for Extra Work  | Link |
|------|--------------------------|---------------------------------------|------------------------------------|------------------------------ | --- |
| Free | 500 | 100 | 55 (≈ 495 cr) | 0  | [Start Free](https://geekflare.com/pricing/) |
| Starter | 10,000 | 2,000 | 1,111 (≈ 9,999 cr) | 1  | [Get Starter](https://geekflare.com/pricing/) |
| Growth | 100,000 | 20,000 | 11,111 (≈ 99,999 cr) | 1  | [Get Growth](https://geekflare.com/pricing/) |
| Business | 1,000,000 | 200,000 | 111,111 (≈ 999,999 cr) | 1  | [Get Business](https://geekflare.com/pricing/) |

**Credit cost per 1 K captures** (derived from official pricing):

*Standard (5 cr)* – Free ≈ 100 captures, Starter **$9.50 / 1 K**, Growth **$3.45 / 1 K**, Business **$1.75 / 1 K**.  
*Proxy (9 cr)* – Starter **$17.10 / 1 K**, Growth **$6.21 / 1 K**, Business **$3.14 / 1 K**.

If you run the 15 K-capture workload on the **Growth** tier, the total credit consumption is:

- Standard: 13,500 captures × 5 cr = 67,500 cr  
- Proxy: 1,500 captures × 9 cr = 13,500 cr  
- **Total = 81,000 cr**, comfortably inside the 100 K credit allowance. No extra packs are needed, and the effective cost is **$58 /mo** when billed yearly (two months free) versus $69 /mo month-to-month.

Running the same workload on **ScreenshotOne** would cost roughly **$7.90 / 1 K** for standard captures, translating to **over $100 /mo** for 15 K captures—more than double the Geekflare cost. Microlink's opaque tiering makes direct comparison difficult, but the lack of a per-capture credit model often leads to higher effective spend for bulk screenshot use cases.

---

## Plugging Geekflare Into AI Agents, MCP, and Automation Tools

**Official SDKs**
- **Python:** `pip install geekflare-api` – provides a thin wrapper around the REST endpoint, automatic retry handling, and built-in credit-usage reporting.  
- **Node/TypeScript:** `npm install @geekflare/api-node` – same feature set for JavaScript runtimes, with TypeScript typings for IDE autocomplete.

Both SDKs expose a `screenshot` method that accepts the full parameter payload documented in the API guide. They also surface the current credit balance via the shared credit pool, so your agent can decide whether to pause or request a one-time pack.

**Hosted MCP**
The **Managed Cloud Proxy (MCP)** at `https://mcp.geekflare.com/mcp` offers 18 pre-bundled tools, including `screenshot`, `search`, `url2Pdf`, and `metaScrape`. You can invoke the Screenshot tool via a single JSON payload, letting you avoid SDK installation altogether:

```json
{
  "tool": "screenshot",
  "params": {
    "url": "https://en.wikipedia.org/wiki/Web_scraping",
    "fullPage": true,
    "device": "desktop",
    "viewportWidth": 1920,
    "viewportHeight": 1080,
    "quality": 90,
    "addTimestamp": true,
    "highlightLinks": true,
    "proxyCountry": "US"
  }
}
```

The MCP automatically deducts the correct credit amount (9 cr for the proxy-enabled request) and returns either a hosted CDN URL (valid 30 days) or an inline Base64 data URI when `inline: true` is set.

**LangChain, LlamaIndex, and Vercel AI SDK**
- **LangChain:** `pip install langchain-geekflare` adds a `GeekflareScreenshotTool` that can be dropped into any LangChain agent pipeline.  
- **LlamaIndex:** `pip install llama-index-tools-geekflare` provides a `GeekflareScreenshotNode`.  
- **Vercel AI SDK:** The package `@geekflare/ai-sdk` offers a `screenshot` function that returns a `Buffer` ready for downstream LLM processing.

All three frameworks respect the shared credit pool, so you can chain a screenshot capture directly into a property-description extraction LLM without leaving the Geekflare ecosystem.

**No-Code Integrations**
- **n8n:** Use the official Geekflare node (`n8n.io`) to schedule nightly batch captures of new listings.  
- **Zapier:** Trigger a screenshot whenever a new row appears in a Google Sheet (the sheet integration is native; no extra URL required).  
- **Make (formerly Integromat):** Build a scenario that pulls listing URLs from an RSS feed, calls the Screenshot API, and stores the resulting CDN link back into your CMS.

The **Online Screenshot tool** (`https://geekflare.com/tools/webpage-screenshot/`) is also useful for quick manual checks or for generating a PDF via the companion `url2pdf` endpoint (`POST https://api.geekflare.com/url2pdf`, 5 credits per PDF).

---

## A Closer Look at Geekflare's Architecture, Formats, and Throughput

**Real-Browser Rendering Pipeline**
Geekflare runs Chromium instances inside isolated Cloudflare Workers, guaranteeing the same rendering engine that powers modern browsers. Each request executes the following steps:

1. **DNS & TLS resolution** – performed on Cloudflare edge nodes, delivering very low latency.  
2. **Proxy injection (optional)** – if `proxyCountry` is supplied, the request is routed through a rotating residential pool, costing +4 credits on paid plans.  
3. **Full-page navigation** – JavaScript, ads, and cookie banners are blocked automatically (`blockAds: true`, `hideCookie: true`).  
4. **CAPTCHA bypass** – built-in heuristics attempt to skip common challenges (`skipCaptcha: true`).  
5. **Capture** – the final bitmap is rasterized, optionally scaled (`scaleFactor` up to 5) for Retina-quality assets.  
6. **Post-process** – timestamp watermark (`addTimestamp: true`) and link highlighting (`highlightLinks: true`) are overlaid if requested.

**Output Options**
- **Image formats:** `png` (default), `jpeg`, `webp`. Quality can be tuned from 10 – 100 for lossy formats.  
- **Viewport control:** `viewportWidth` 320 – 3840 px, `viewportHeight` 240 – 2160 px, allowing you to emulate mobile-first listings or high-resolution desktop dashboards.  
- **Device emulation:** `desktop` or `mobile` with appropriate user-agent strings.  
- **Full-page vs. selector:** `fullPage: true` captures the entire scrollable document; a CSS `selector` can target a specific element (e.g., the property photo carousel).  
- **Inline vs. hosted:** `inline: true` returns a Base64 data URI; otherwise a CDN URL is returned, hosted for 30 days.  
- **Theme & delay:** `theme` (`light`/`dark`/`auto`) and `delay` (0 – 10 s) let you wait for lazy-loaded galleries to finish.

All captures respect the **99.9% uptime SLA** (source: Geekflare about page) and are delivered within the plan's request-per-second limit (1 / 5 / 10 / 25 req/s, Enterprise up to 1,000 req/s). Failed 5xx responses are free, and the system automatically pauses at 100% credit consumption, sending an alert at 90% usage.

---

## Which Plan Fits Your Monthly Volume Best?

| Monthly Capture Volume | Approx. Credits Needed* | Recommended Plan | Monthly Cost |
|------------------------|------------------------|------------------|--------------|
| ≤ 100 captures (all standard) | 500 cr | **Free** | $0 |
| 1 K – 2 K standard captures | 5 K – 10 K cr | **Starter** | $19 |
| 5 K – 20 K mixed (≈ 10% proxy) | 30 K – 70 K cr | **Growth** (monthly) | $69 |
| 50 K – 200 K mixed (≈ 10% proxy) | 300 K – 1,200 K cr | **Business** | $349 |
| > 200 K mixed or enterprise-grade rate | > 1 M cr | **Enterprise** (custom) | Custom quote |
| Sporadic spikes beyond plan | Variable | **Add a credit pack** (Spark $10 / 5 K cr, Blaze $50 / 50 K cr, Inferno $100 / 100 K cr, Supernova $200 / 200 K cr) | Pay-as-you-go |

\*Credits are calculated assuming 5 cr per standard capture and 9 cr per proxy-enabled capture. The 90% usage alert ensures you never surprise yourself with a sudden pause.

---

## Minimal Production-Ready Example

**cURL + MCP JSON (real-estate listing capture)**

```bash
curl -X POST https://mcp.geekflare.com/mcp \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_GEKKFLARE_API_KEY" \
  -d '{
    "tool": "screenshot",
    "params": {
      "url": "https://en.wikipedia.org/wiki/Web_scraping",
      "fullPage": true,
      "device": "desktop",
      "viewportWidth": 1920,
      "viewportHeight": 1080,
      "quality": 85,
      "addTimestamp": true,
      "highlightLinks": true,
      "proxyCountry": "US"
    }
}'
```

The request consumes **9 credits** (standard + proxy) and returns a JSON payload with either a `cdnUrl` (30-day hosted) or an `inlineBase64` field if `inline: true` had been set.

**Python SDK snippet**

```python
from geekflare_api import GeekflareClient

client = GeekflareClient(api_key="YOUR_GEKKFLARE_API_KEY")

response = client.screenshot(
    url="https://en.wikipedia.org/wiki/Web_scraping",
    full_page=True,
    device="desktop",
    viewport_width=1920,
    viewport_height=1080,
    quality=85,
    add_timestamp=True,
    highlight_links=True,
    proxy_country="US"   # +4 credits, paid plans only
)

print(response["cdnUrl"])   # hosted image URL valid 30 days
```

Both examples illustrate a realistic capture of a property-listing page that includes dynamic map widgets and interactive photo carousels. Adjust `proxy_country` to match the target buyer's locale, and you'll stay within the credit budget calculated in the previous table.

---

## Geekflare Subscription Lineup and Rate-Limit Caps

| Tier | Price | Credits / Mo | Req / s | Team Seats | Log Retention |
|------|-------|--------------|--------|------------|---------------|
| **Free** | $0 | 500 | 1 | 1 | 7 days |
| **Starter** | $19 | 10,000 | 5 | 3 | 30 days |
| **Growth** | $69 / mo **or** $58 / mo billed yearly | 100,000 | 10 | 5 | 30 days |
| **Business** | $349 | 1,000,000 | 25 | 25 | 90 days |
| **Enterprise** | Custom | Custom | up to 1,000 | Custom | Custom |

*Key operational rules*  

- **No credit rollover** – unused credits reset on the first day of the next billing cycle.  
- **90% usage alert** – you receive an email when you hit 90% of your credit pool; at 100% the service pauses until you upgrade or add a pack.  
- **7-day refund guarantee** – if you cancel within seven days and have consumed less than 10% of your allocated credits, you receive a full refund.  
- **Failed captures are free** – any 5xx error or rendering failure does not deduct credits.  
- **Proxy add-on** – +4 credits per request, available only on paid tiers (Starter, Growth, Business, Enterprise).  
- **Credit packs** – Spark $10 (5 K cr), Blaze $50 (50 K cr), Inferno $100 (100 K cr), Supernova $200 (200 K cr). Packs are valid for one year and stack on any plan.

---

## Should You Pay Yearly or Stack One-Time Credit Packs?

If your workload is steady month-to-month, the **Growth** plan's annual billing at **$58 /mo** gives you two months free compared with the $69 /mo month-to-month price. This translates to a noticeable discount without any hidden annual commitment—cancel anytime and retain the 7-day refund safety net.

For bursty or seasonal spikes (e.g., a spring-listing surge), buying a **Blaze** pack ($50 for 50 K credits) is often cheaper than upgrading to the next tier. A single Blaze pack can cover an extra **10 K** standard captures (5 cr each) or **5 K** proxy captures (9 cr each). Because packs never expire within a year, you can purchase them during low-usage months and draw on them when demand spikes.

The **Spark** pack ($10 for 5 K credits) is ideal for proof-of-concept projects or occasional manual audits. It buys **1 K** standard captures, enough to test a new property-listing template before committing to a paid tier.

---

## The Honest Bottom Line: When to Pick Geekflare vs an Alternative

Geekflare's **credit-based pricing**, unified API key, and 99.9% uptime make it the most pragmatic choice for agencies, brokerages, and data-science teams that need to archive thousands of real-estate listings each month. The built-in timestamp watermark satisfies compliance auditors, while the optional link-highlight overlay readies images for multimodal LLMs that need to understand button placements or price tags.

**When Geekflare shines:**  

- High-volume, repeatable screenshot pipelines (10 K – 200 K captures/mo).  
- Need for geo-specific rendering (proxyCountry) without per-request surcharges.  
- Integration with AI frameworks (LangChain, LlamaIndex) or low-code platforms (n8n, Zapier).  
- Preference for a single credit pool across multiple data-extraction APIs (search, web-scrape, PDF).

**When an alternative may make sense:**  

- You require direct S3/GCS upload or GPU-accelerated rendering for ultra-high-resolution marketing assets (ScreenshotOne).  
- Your workflow revolves around rich OpenGraph metadata and link previews more than raw screenshots (Microlink).  
- You have a very small, irregular workload and prefer a free tier with a higher per-capture ceiling (ScreenshotOne's 100 free captures).

Overall, Geekflare's **4.9 overall rating** (G2 4.8, Google 4.9, Product Hunt 5.0) and **21,000+ business customers** indicate a mature, trusted platform. Its transparent credit model, generous yearly discount, and robust SDK ecosystem give you the confidence to scale from a handful of listings to a nationwide property archive without surprise invoices or fragile headless-browser setups.

---

## Frequently Asked Questions

### How do I know when I'm about to exceed my credit limit?
Geekflare sends an automated email once you hit **90%** of your monthly credit allocation. At **100%** the API returns a `429 Too Many Requests` response until you upgrade or apply a credit pack.

### Can I store screenshots directly in my own cloud bucket?
The service returns a CDN URL that remains valid for **30 days**. You can programmatically download the image and upload it to S3, GCS, or any storage of your choice, but there is no native bucket-push hook.

### Are there any hidden fees for using the proxy add-on?
The proxy add-on simply adds **+4 credits** per request on paid plans. There are no separate monetary fees, and the cost is reflected in the per-capture credit price shown in the pricing tables.

### What happens if a screenshot fails due to a server error?
Failed renders that return a **5xx** status are **free**; no credits are deducted and the response includes an error object you can retry later.

### Is the timestamp watermark optional?
Yes—set `addTimestamp: false` to omit the watermark. The default is `true` because many compliance teams require a capture-time proof for real-estate listings.

---
