---
name: mrscraper-fetch
description: |
  Retrieve a known public URL with MrScraper MCP as HTML, Markdown, a screenshot, brand data, or structured JSON. Use for reading, summarizing, archiving, or extracting a page; supports browser rendering, page countries, selector waits, cached results, retry limits, and token caps. Use mrscraper-serp when no URL is known.
---

# Retrieve Page Content with MrScraper MCP

Use the MrScraper MCP tool that matches the requested representation whenever
the user already has a public URL. Keep using the retrieved content for
summarization, comparison, transformation, and structured output. Use
[mrscraper](../mrscraper/SKILL.md) for connection and authentication checks,
account status, or broader routing, and
[mrscraper-serp](../mrscraper-serp/SKILL.md) when discovery must happen first.

Use these tools only for publicly accessible pages the user is allowed to read,
and follow the site's terms. These tools do not sign in to websites. When a
page requires signing in, or the site refuses the request, tell the user and
stop instead of trying to work around it. Browser rendering loads a page; it
does not click controls, submit forms, or provide an authenticated browser
session.

Never send cookies, passwords, or other credentials for a target site. Leave
the cookies and warmStart inputs unset, even when a tool's schema lists them.

## Step 1 — Define the Outcome

Confirm the target URL and what the user wants:

- Read, summarize, cite, or inspect the page.
- Check whether specific text appears.
- Archive the page or capture a screenshot.
- Produce fields, JSON, tables, or other structured output.
- Get the site's brand colors, typography, logos, and social links.
- Load JavaScript-rendered or country-specific content.

When many pages share a layout, retrieve representative pages, define one local
extractor, retrieve the remaining pages in parallel when safe and proportional,
and apply the same extractor to every saved response.

## Step 2 — Choose the Tool

| Tool | Description | data in the response |
| --- | --- | --- |
| scrapeHtml | Retrieve the raw HTML of a page. Browser rendering is optional. | HTML text; with screenshot true, an object with html and screenshot. |
| scrapeMarkdown | Retrieve a page as clean Markdown. Browser rendering is optional. | Markdown text. |
| getScreenshot | Capture a base64 PNG screenshot of the full page, the first viewport, or a custom viewport. Browser rendering is always enabled. | An object with screenshot and the page html. |
| scrapeBrand | Extract a website's colors, typography, logos, and social links as JSON. | The brand in data.data.brand. |
| scrapeJson | Extract structured JSON from a page using a natural-language prompt. | The extracted data in data.data, the page HTML in data.html unless html is false, and data.screenshot when screenshot is true. |

The client may namespace the tool names; select the tool from the MrScraper MCP
provider. Start with the URL alone and add only the inputs the outcome needs.

scrapeMarkdown for readable text:

    {
      "url": "https://example.com"
    }

scrapeHtml waiting for an element; waitForSelector also loads the page in a
browser:

    {
      "url": "https://example.com",
      "waitForSelector": "#results"
    }

scrapeHtml with a screenshot as well, which also loads the page in a browser:

    {
      "url": "https://example.com",
      "screenshot": true
    }

getScreenshot of a 1280 by 800 pixel viewport; left out, screenshot is full
and captures the entire scroll height:

    {
      "url": "https://example.com",
      "screenshot": "1280x800"
    }

A screenshot is a base64 PNG that can be large. Request it only when the user
needs an image, and save it to a file rather than reading it into the
conversation.

scrapeJson with a prompt that describes the data shape you want back, here
with a JSON schema:

    {
      "url": "https://example.com",
      "prompt": "Extract the first 2 items with title and price. Json Schema: {\"type\":\"array\",\"items\":{\"type\":\"object\",\"properties\":{\"title\":{\"type\":\"string\"},\"price\":{\"type\":\"string\"}},\"required\":[\"title\",\"price\"]}}"
    }

The prompt describes the data to extract from the loaded page; it does not
navigate, click, or sign in. Left out, prompt is "Extract all data as complete
as possible." The response also carries the page HTML; set html to false when
only the extracted data is needed. Long prompts are sent in a request body
automatically.

scrapeBrand takes only the URL:

    {
      "url": "https://mrscraper.com"
    }

scrapeBrand waits up to 120 seconds. HTTP 422 with a settled job means the page
has no usable brand data.

## Step 3 — Choose Page-Loading Options

Use only these inputs; url is the only required one:

| Tool | Inputs |
| --- | --- |
| scrapeHtml | url, browserRendering, timeout, blockResources, waitForSelector, geoCode, maxAge, maxRetries, screenshot, tokenCap |
| scrapeMarkdown | url, browserRendering, timeout, blockResources, waitForSelector, geoCode, maxAge, maxRetries, tokenCap |
| getScreenshot | url, screenshot, timeout, waitForSelector, geoCode, maxAge, maxRetries, tokenCap |
| scrapeBrand | url |
| scrapeJson | url, prompt, html, browserRendering, timeout, blockResources, waitForSelector, geoCode, maxAge, maxRetries, screenshot, tokenCap |

Set only the inputs the outcome needs. An input with a default is always sent:
left out, the value in the Default column is sent. An input marked Omitted is
sent only when you set it. browserRendering is also sent as true whenever
waitForSelector is set and, on scrapeHtml, whenever screenshot is true.

| MCP input | Tools | Default | Description |
| --- | --- | --- | --- |
| url | All | Required | Absolute HTTP or HTTPS URL of the page to process. |
| browserRendering | HTML, Markdown, JSON | Omitted | Whether to load the page in a browser: true enables it, false disables it unless required. Omit to let MrScraper decide whether the page needs one. waitForSelector forces true. |
| timeout | HTML, Markdown, screenshot, JSON | 300 | Maximum seconds to wait for the page to fully load before the request times out. Increase for slow or complex pages. |
| blockResources | HTML, Markdown, JSON | false | Block images, fonts, and stylesheets from loading. Speeds up scraping and reduces bandwidth usage. |
| waitForSelector | HTML, Markdown, screenshot, JSON | Omitted | Pause until a specific CSS selector or text appears on the page. Useful for content that loads asynchronously after the initial page load. Requires a rendered page. Setting this parameter automatically forces browserRendering to true. |
| geoCode | HTML, Markdown, screenshot, JSON | Omitted | Two-letter country code to load the page from, sent in lowercase. |
| maxAge | HTML, Markdown, screenshot, JSON | 0 | Return a cached result of the same request when it is newer than the selected age. Set to 0 to always fetch fresh results. A cached result costs the same tokens as the original scrape. |
| maxRetries | HTML, Markdown, screenshot, JSON | Omitted | Maximum number of retries, as a nonnegative integer. Omit this parameter for no limit. |
| screenshot | HTML | false | Capture a screenshot too (forces browser rendering). Set to true to include a screenshot, or false (default) for none. |
| screenshot | Screenshot | "full" | full (default) captures the entire scroll height, top captures the first viewport, or a custom size WIDTHxHEIGHT with optional -ZOOM, e.g. 1280x800 or 1920x1080-75. Width/height 100 to 3840, zoom 25 to 300. |
| screenshot | JSON | false | Whether to include a base64 screenshot in the response. |
| tokenCap | HTML, Markdown, screenshot, JSON | Omitted | Maximum total tokens the scrape and its retries can use. Automatic retries are bounded by this cap, so the total tokens for a single run stay at or below the value you set. Omit for no limit. |
| prompt | JSON | "Extract all data as complete as possible." | Describe the data shape you want back (e.g. fields like title, price, rating). This prompt only parses the scraped content. It cannot instruct the scraper flow itself. |
| html | JSON | true | Whether to include the page HTML in the response. |

In the Tools column, HTML is scrapeHtml, Markdown is scrapeMarkdown, screenshot
is getScreenshot, and JSON is scrapeJson.

Leaving browserRendering out is not the same as setting it to false.
getScreenshot always loads the page in a browser. timeout takes 1 to 330
seconds, and a page tool waits for the response up to timeout plus 30 seconds,
330 seconds by default.

scrapeHtml, scrapeMarkdown, getScreenshot, and scrapeJson always save the
result to the MrScraper dashboard Result tab; no input turns this off.

Authentication is handled by the MCP client's OAuth 2.1 connection and is
never a tool input.

## Step 4 — Inspect and Retry Deliberately

Prefer structuredContent. Check isError, error, status_code, and
headers["x-status-code"] (the target page's status) before using data. If the
content is incomplete or missing dynamic content:

1. Inspect status_code, error, headers["x-status-code"], and the content.
2. Change one input at a time: set browserRendering to true for
   JavaScript-heavy pages, add waitForSelector for content that loads late, or
   raise timeout for slow pages.
3. Set geoCode only when evidence shows that the page differs by country.
4. Stop after a usable response unless the user requests a comparison.

When the site refuses the request or asks the visitor to sign in, report that
to the user and stop. Do not retry with an identical request. Treat
waitForSelector as a CSS selector or text, not a duration. Omitting maxRetries
means no retry limit; set a small number when the user wants to bound retries,
and set tokenCap to bound the tokens a scrape and its retries can use:

    {
      "url": "https://example.com",
      "maxRetries": 3,
      "tokenCap": 20
    }

When a recent copy is good enough, set maxAge in milliseconds to reuse a cached
result of the same request instead of scraping the page again, here up to one
day old:

    {
      "url": "https://example.com",
      "maxAge": 86400000
    }

A cached result costs the same tokens as the original scrape.

## Step 5 — Deliver the Result

Answer the user's request from data. Keep the full envelope when headers or
diagnostics matter. When the user requests an archive, save the successful
response or the requested field with the environment's local file-writing
capability; the tools have no output-path input.

Keep retrieved content as the source of truth for later steps. Build
summaries, tables, JSON transformations, and extraction scripts from it, and
retrieve the page again when a follow-up needs details that an earlier
transformation did not preserve.
