<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=horsetelex-scraper"><img src="images/banner.png" alt="Horsetelex Scraper API by Piloterr – scrape Horsetelex data as JSON" width="100%"></a>
</p>

# Horsetelex Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=horsetelex-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Horsetelex Scraper API** lets you extract public data from Horsetelex as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Horsetelex Ad API** — Read one HorseTelex pedigree page from its URL: name, year, sire, dam, dam sire, studbook and number.
- **Horsetelex Search API** — Search HorseTelex horse pedigrees by name: page URL, birth year, sire, dam, dam sire, studbook and registration number, page by page.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Horsetelex Ad API](#horsetelex-ad-api) | `/v2/horsetelex/ad` | 200 | Read one HorseTelex pedigree page from its URL |
| [Horsetelex Search API](#horsetelex-search-api) | `/v2/horsetelex/search` | 200 | Search HorseTelex horse pedigrees by name |

## Table of contents

- [How it works](#how-it-works)
- [Horsetelex Ad API](#horsetelex-ad-api)
- [Horsetelex Search API](#horsetelex-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=horsetelex-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Horsetelex Ad API

Read one HorseTelex pedigree page from its URL: name, year, sire, dam, dam sire, studbook and number. Pedigree records carry no sale price.

`GET | POST https://api.piloterr.com/v2/horsetelex/ad` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of a horse pedigree page on horsetelex.com (path /horses/pedigree/ followed by the horse number), at most 500 characters. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/horsetelex/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.horsetelex.com/horses/pedigree/2762696/numero",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HorsetelexAd = {
  id?: string;
  dam?: string;
  sex?: unknown;
  url?: string;
  name?: string;
  sire?: string;
  year?: number;
  color?: unknown;
  price?: unknown;
  breeder?: unknown;
  currency?: unknown;
  dam_sire?: string;
  studbook?: string;
  description?: unknown;
  price_display?: unknown;
  studbook_number?: string;
};

const params = new URLSearchParams({
  "query": "https://www.horsetelex.com/horses/pedigree/2762696/numero",
});

const response = await fetch(`https://api.piloterr.com/v2/horsetelex/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HorsetelexAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/horsetelex/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.horsetelex.com/horses/pedigree/2762696/numero"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "2762696",
  "dam": "UNISSON DE L'ERVE",
  "sex": null,
  "url": "https://www.horsetelex.com/horses/pedigree/2762696/numero",
  "name": "NUMERO",
  "sire": "QUATOUBET DU ROUET",
  "year": 2001,
  "color": null,
  "price": null,
  "breeder": null,
  "currency": null,
  "dam_sire": "ARTICHAUT",
  "studbook": "Selle Francais",
  "description": null,
  "price_display": null,
  "studbook_number": "25000101318975F"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | HorseTelex number of the horse, taken from the URL. |
| `dam` | string | Name of the mother, or null. |
| `sex` | null | Sex of the horse, or null when not found. |
| `url` | string | URL of the pedigree page that was read. |
| `name` | string | Name of the horse. |
| `sire` | string | Name of the father, or null. |
| `year` | integer | Year of birth, or null when not found. |
| `color` | null | Coat colour, or null when not found. |
| `price` | null | Always null: a pedigree page has no sale price. |
| `breeder` | null | Breeder shown on the page, or null. |
| `currency` | null | Always null. |
| `dam_sire` | string | Name of the mother's father, or null. |
| `studbook` | string | Studbook where the horse is registered, or null. |
| `description` | null | First longer text paragraph of the page, or null. |
| `price_display` | null | Always null. |
| `studbook_number` | string | Registration number in the studbook, or null. |

## Horsetelex Search API

Search HorseTelex horse pedigrees by name: page URL, birth year, sire, dam, dam sire, studbook and registration number, page by page.

`GET | POST https://api.piloterr.com/v2/horsetelex/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Horse name or a HorseTelex search URL, 200 characters at most. |
| `page` | number | — | Page number from 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/horsetelex/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "Numero",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HorsetelexSearch = {
  results?: {
    id?: string;
    dam?: string;
    sex?: unknown;
    url?: string;
    name?: string;
    sire?: string;
    year?: number;
    price?: unknown;
    currency?: unknown;
    dam_sire?: string;
    studbook?: string;
    price_display?: unknown;
    studbook_number?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "Numero",
});

const response = await fetch(`https://api.piloterr.com/v2/horsetelex/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HorsetelexSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/horsetelex/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "Numero"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "2762696",
      "dam": "UNISSON DE L'ERVE",
      "sex": null,
      "url": "https://www.horsetelex.com/horses/pedigree/2762696/numero",
      "name": "NUMERO",
      "sire": "QUATOUBET DU ROUET",
      "year": 2001,
      "price": null,
      "currency": null,
      "dam_sire": "ARTICHAUT",
      "studbook": "Selle Francais",
      "price_display": null,
      "studbook_number": "25000101318975F"
    },
    {
      "id": "2990441",
      "dam": "JUANITA (1)",
      "sex": null,
      "url": "https://www.horsetelex.com/horses/pedigree/2990441/numero-i",
      "name": "NUMERO I",
      "sire": "LEMON",
      "year": 1997,
      "price": null,
      "currency": null,
      "dam_sire": null,
      "studbook": "Swedish Warmblood",
      "price_display": null,
      "studbook_number": "752004049702151"
    }
  ],
  "pagination": {
    "next": "https://www.horsetelex.com/horses/search?name=Numero&page=2",
    "page": 1,
    "per_page": 20,
    "total_pages": 29,
    "total_results": 564
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Horses of the page: id, name, url, sex, year, sire, dam, dam_sire, studbook, studbook_number, and price, price_display, currency which are null. |
| `results[].id` | string |  |
| `results[].dam` | string |  |
| `results[].sex` | null |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].sire` | string |  |
| `results[].year` | integer |  |
| `results[].price` | null |  |
| `results[].currency` | null |  |
| `results[].dam_sire` | string |  |
| `results[].studbook` | string |  |
| `results[].price_display` | null |  |
| `results[].studbook_number` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the following page or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Horsetelex plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=horsetelex-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Horsetelex?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/horsetelex/ad` **200**, `/v2/horsetelex/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=horsetelex-scraper) for plans.

### What data does the Horsetelex API return?

Each endpoint returns structured JSON: **Horsetelex Ad** — `id`, `dam`, `sex`, `url`, `name`, `sire`; **Horsetelex Search** — `results[]`, `results[].id`, `results[].dam`, `results[].sex`, `results[].url`, `results[].name`.

### How do I paginate Horsetelex results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=horsetelex-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=horsetelex-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=horsetelex-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=horsetelex-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Horsetelex is a trademark of its respective owner. This repository is not affiliated with or endorsed by Horsetelex. Examples are released under the MIT license.</sub>
