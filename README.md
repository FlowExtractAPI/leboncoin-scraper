**[Leboncoin.fr Scraper](https://apify.com/dz_omar/leboncoin-scraper?fpr=smcx63)** extracts listings from **any leboncoin.fr search URL** — real estate, cars, jobs and every other category — with **price, location with GPS, seller details, photos and every category-specific attribute** (surface, rooms, DPE/GES energy rating, mileage, fuel…), plus **optional full descriptions**.

Perfect for **real estate investors and agencies**, **car dealers** and **market analysts** working on the French market.

## What does Leboncoin.fr Scraper do?

- **Any search URL** — every filter you set on leboncoin.fr (category, location and radius, price, property type, rooms, surface, energy, fuel, gearbox, mileage, seller type, sort) is parsed automatically.
- **Category attributes** — real estate (surface, rooms, DPE/GES, floor, heating, charges, notary fees) and vehicles (mileage, fuel, gearbox, year) as a flat map.
- **Seller data** — name, pro/private, store ID, agency and mandate type.
- **Optional descriptions** — leboncoin omits descriptions from search results; `fetchAdDetails` opens each ad to fill `body`.
- **Nothing thrown away** — `raw` keeps leboncoin's complete original response.
- **Resumable, no duplicates** — interrupted runs resume from the last completed page; ads repeated across pages or URLs are skipped.

### What data can you extract from leboncoin.fr?

| Category | Fields |
|---|---|
| Ad | `list_id`, `url`, `status`, `category_id`, `category_name`, `subject`, `body`, `first_publication_date`, `index_date` |
| Price | `price`, `price_cents` |
| Location | `city`, `zipcode`, `department_id`, `region_id`, `lat`, `lng` |
| Seller | `poster_type`, `seller_name`, `seller_store_id`, `seller_user_id` |
| Media | `image_count`, `images`, `thumb_url` |
| Attributes | `attributes` (category-specific, flattened) |
| Original | `raw` — e.g. `raw.owner.siren`, full location record, all image sizes, attribute codes |

### Why use Leboncoin.fr Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **automatic proxy selection** — nothing to configure.

## How to scrape leboncoin.fr

1. Open [Leboncoin.fr Scraper](https://apify.com/dz_omar/leboncoin-scraper?fpr=smcx63) in Apify Console.
2. Run your search on leboncoin.fr with any filters and copy the URL.
3. Paste it into **Start URLs** (add more for other searches).
4. Set **Max results** per URL (start small: `10`; `0` = all pages) and turn on **Fetch ad details** only if you need descriptions.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape leboncoin.fr?

You pay per ad saved — no start fee:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Ad data | $0.001 | $0.0008 | $0.0007 | $0.0006 |
| Full description add-on (with `fetchAdDetails`) | $0.003 | $0.0015 | $0.001 | $0.0009 |

- **1,000 ads** cost about **$1** on the FREE plan price and **$0.60** on GOLD; with descriptions, add $3 and $0.90.
- The add-on is charged only for ads whose description was retrieved. Runs that return nothing cost nothing.
- The budget cap is applied before scraping starts, so a run never over-fetches.

## Input and output examples

### Input

```json
{
    "startUrls": [
        { "url": "https://www.leboncoin.fr/recherche?category=9&locations=Lyon_69001__45.7597_4.8422_10000_10000&real_estate_type=1" },
        { "url": "https://www.leboncoin.fr/recherche?category=2&text=peugeot&kst=k&price_max=8000" }
    ],
    "maxResults": 100,
    "fetchAdDetails": false
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `startUrls` | array | — | leboncoin.fr search URLs; all filters are parsed from the URL |
| `maxResults` | integer | 10 | Ads per URL; `0` = all pages |
| `fetchAdDetails` | boolean | `false` | Open each ad to fetch its full description |

| URL parameter | Example | Meaning |
|-----------|---------|-------------|
| `category` | `category=9` | Category ID |
| `text` + `kst=k` | `text=citroen&kst=k` | Keyword search |
| `locations` | `Paris_75001__48.86_2.35_10000_10000` | City + GPS + radius |
| `real_estate_type` | `real_estate_type=2` | Property type |
| `price_min` / `price_max` | `price_max=200000` | Price range in € |
| `rooms_min` / `rooms_max`, `square_min` / `square_max` | `square_min=40` | Rooms and surface ranges |
| `fuel`, `gearbox`, `mileage_max`, `regdate_min` | `fuel=2` | Vehicle filters |
| `owner_type` | `owner_type=pro` | `pro` / `private` / `all` |
| `sort` | `sort=price_asc` | `relevance` / `time` / `price_asc` / `price_desc` |
| `page` | `page=3` | Start from page N |

### Output

```json
{
  "list_id": 3126745351,
  "url": "https://www.leboncoin.fr/ad/ventes_immobilieres/3126745351",
  "status": "active",
  "category_name": "Ventes immobilières",
  "subject": "Appartement 3 pièces 70 m²",
  "body": null,
  "price": 84500,
  "first_publication_date": "2026-03-09 13:27:23",
  "city": "Mayenne",
  "zipcode": "53100",
  "lat": 48.28813,
  "lng": -0.6071946,
  "poster_type": "pro",
  "seller_name": "Audrey Mainfray - IAD France",
  "image_count": 10,
  "images": ["https://img.leboncoin.fr/api/v1/lbcpb1/images/fa/57/dc/fa57dc...jpg?rule=ad-large", "..."],
  "attributes": {
    "real_estate_type": "Appartement",
    "square": "70 m²",
    "rooms": "3",
    "bedrooms": "2 ch.",
    "energy_rate": "D",
    "ges": "D",
    "heating_type": "Individuel",
    "floor_number": "1",
    "building_year": "1950",
    "annual_charges": "178 €",
    "price_per_square_meter": "1207",
    "estimated_notary_fees": "6760 €",
    "mandate_type": "exclusive"
  },
  "hasDetailData": false,
  "raw": { "...": "leboncoin's complete original response for this ad" },
  "_source": "leboncoin_scraper"
}
```

### Dataset views

| View | Purpose |
|------|---------|
| **Overview** | Photo, title, price, city, ZIP, category, seller, dates |
| **Detailed** | Body text, coordinates, price in cents, seller IDs, source URL |
| **Real Estate Attributes** | Surface, rooms, DPE/GES, floor, heating, charges, notary fees |
| **Seller & Contact** | Seller name, pro/private, store ID, agency, mandate type |
| **Location & Map** | City, ZIP, department, region, GPS |
| **Photos** | Thumbnail and full image array |

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Kleinanzeigen Scraper](https://apify.com/dz_omar/kleinanzeigen-scraper?fpr=smcx63)** | Business Phones, Views & No 10k Limit |
| **[Idealista Scraper API](https://apify.com/dz_omar/idealista-scraper-api?fpr=smcx63)** | Any Search URL, No Result Cap & France |
| **[Idealista Scraper](https://apify.com/dz_omar/idealista-scraper?fpr=smcx63)** | No URLs, 140+ Filters, 10 Property Types |
| **[Zimmo Scraper](https://apify.com/dz_omar/zimmo-scraper?fpr=smcx63)** | Belgian Listings, EPC & Agency Contacts |
| **[Carsales Scraper](https://apify.com/dz_omar/carsales-scraper?fpr=smcx63)** | Australian New & Used Cars |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Why is `body` empty?

Leboncoin doesn't include descriptions in search results. Turn on `fetchAdDetails` to fetch them (one request per ad, roughly an hour per 1,000 ads instead of ~2.5 minutes). `hasDetailData` shows whether a description was retrieved; ads without one are still returned and never charged the add-on.

### How fast is it?

About 2.5 minutes per 1,000 ads on paying plans (35 ads per page), and around 7 minutes on Apify's FREE plan. Real-world timing varies with leboncoin's load.

### Which proxy does it use?

Selection is automatic: paying plans use a faster dedicated network with automatic switch-over; other plans use Apify's residential proxy. There is nothing to configure.

### Why did a URL return nothing?

| Situation | What you see | What to do |
|---|---|---|
| URL isn't a recognised leboncoin.fr search URL | An `_error` field on that item | Copy the URL from your address bar |
| No start URLs | A single guidance item | Add at least one URL |
| Max charge below the price of one ad | A guidance item with the minimum | Raise the run's maximum total charge |
| A search page fails after retries | A log entry; the run continues | Re-run later or narrow the search |

### Is it legal to scrape leboncoin.fr?

The Actor collects publicly visible ads. Comply with leboncoin.fr's terms and the GDPR, especially for seller data, and verify prices and availability with sellers. This is not legal advice.

### Can I use Leboncoin.fr Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — ads visible to any visitor, no login, no cookies.
- **Rate limiting** — modest request rates with automatic retries.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by leboncoin.fr is implied.

---

*Leboncoin.fr Scraper — by FlowExtract API. Turn any website into structured data.*
