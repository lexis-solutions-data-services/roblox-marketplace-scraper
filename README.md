## Roblox Marketplace Scraper

<img src="https://i.ibb.co/TMzsnZrG/roblox-marketplace-cover.png" alt="Roblox Marketplace Scraper" style="width:1000px;height:auto;" />

The **Roblox Marketplace Scraper** is an Apify actor that searches the Roblox Marketplace catalog and extracts item listings based on keyword, creator, category, topic, price range, sales type, and sorting preferences.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-q37WSsfWsKL4dZSZO-ZLPiM0AigO-Icon_%282%29.jpeg" alt="Roblox Marketplace Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/roblox-marketplace-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


---


## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `1.0.2` |
| **Last Update** | Nov 30, 2025 |

---


## ✨ Key Features

- **Flexible discovery**: Start from catalog URLs or free-text keyword searches.
- **Rich filtering**: Category, topic, price range, sales type (all/limited), and availability.
- **Sorting controls**: Relevance, most favorited, best selling, recently published, price low→high or high→low.
- **Creator filtering**: Target items from specific creators by name.
- **Structured output**: Item details, creator info, pricing, availability, media, and links.
- **Scalable**: Limit the number of items returned with `maxItems`.
- **Proxy support**: Use Apify proxies as needed for reliability and geo-targeting.

---

## 💡 Why It's Important

Roblox Marketplace is fast-moving, with new UGC drops, limited items, and pricing changes. With this actor, you can:

- **Monitor limited items and prices** in near real time.
- **Track new releases** by topic or creator.
- **Analyze creator portfolios** and popularity metrics (favorites, price trends).
- **Automate data collection** for dashboards, alerts, and research.

---

## 👤 Who Is It For?

- **UGC creators and studios** tracking competitors and market trends.
- **Analysts and researchers** studying item categories, topics, and velocity.
- **Collectors and resellers** monitoring limited items and availability.
- **Developers and data teams** building internal tools and datasets.

---

## 🚀 Business Use Cases

- **Price monitoring** across categories, topics, and creators.
- **Release tracking** for new items in specific topics.
- **Competitor analysis** on item popularity and pricing.
- **Catalog building** with images, URLs, and creator metadata.

---

## 🛠 Input Schema

The actor accepts the following input:

```json
{
  "startUrls": [
    {
      "url": "https://www.roblox.com/catalog?Keyword=pok&topics=bundle&Category=1&salesTypeFilter=2&SortType=1&TriggeredByTopicDiscovery"
    }
  ],
  "keyword": "", // optional free-text search term
  "creatorName": "", // optional creator display name filter
  "category": "all", // ["all","characters","clothing","accessories","heads","avataranimations"]
  "topic": "all", // ["all","ninja","martial arts","bundle","futuristic","scifi","robot","weapon","ranged","metal"]
  "minPrice": 0, // integer >= 0
  "maxPrice": 0, // integer >= 0
  "includeUnavailableItems": false, // include off-sale/unavailable items
  "salesType": "all", // ["all","limited"]
  "sortType": "relevance", // ["relevance","mostfavorited","bestselling","recentlypublished","pricelowhigh","pricehighlow"]
  "maxItems": 10, // cap the number of items to scrape
  "proxyConfiguration": {
    // Apify proxy configuration
    "useApifyProxy": false
  }
}
```

Notes:

You must provide either `startUrls` or at least one filter.

- **Start URLs**: Use catalog or search URLs to seed the crawl; combine with other filters to narrow results.
- **Keyword**: Used for search-based discovery when not strictly following catalog URLs.
- **Category**: One of `all`, `characters`, `clothing`, `accessories`, `heads`, `avataranimations`.
- **Topic**: One of `all`, `ninja`, `martial arts`, `bundle`, `futuristic`, `scifi`, `robot`, `weapon`, `ranged`, `metal`.
- **Price range**: `minPrice`/`maxPrice` are non-negative integers.
- **Availability**: Toggle `includeUnavailableItems` to include off-sale or out-of-stock items.
- **Sales type**: `all` or `limited`.
- **Sort type**: `relevance`, `mostfavorited`, `bestselling`, `recentlypublished`, `pricelowhigh`, or `pricehighlow`.
- **Limit**: `maxItems` caps the number of results.
- **Proxies**: Use `proxyConfiguration` for geo-targeted reliability and to align with Roblox regional behavior if needed.

---

## 📦 Output Schema

Each dataset item resembles the following structure (fields may vary slightly by `itemType`):

```json
{
  "itemCreatedUtc": "2025-02-05T16:35:49.031Z",
  "isPBR": false,
  "expectedSellerId": 6008803055,
  "owned": false,
  "isPurchasable": true,
  "id": 219456763124863,
  "itemType": "Bundle", // e.g., "Bundle" or "Asset"
  "isRecolorable": true, // present on some items
  "name": "Bundle",
  "description": "Fully compliant with Roblox’s Terms\nLet us know if you need help",
  "productId": 245982813350075,
  "itemStatus": [],
  "itemRestrictions": [],
  "creatorHasVerifiedBadge": false,
  "creatorType": "User", // e.g., "User" or "Group"
  "creatorTargetId": 6008803055,
  "creatorName": "matinJibrael",
  "price": 175,
  "lowestPrice": 175,
  "lowestResalePrice": 0,
  "unitsAvailableForConsumption": 0,
  "favoriteCount": 17,
  "offSaleDeadline": null,
  "collectibleItemId": "cf102539-db00-4b57-b520-b864ea4ce41e",
  "totalQuantity": 0,
  "saleLocationType": "ShopAndAllExperiences",
  "hasResellers": false,
  "isFreeItem": false,
  "quantityLimitPerUser": 0,
  "bundledItems": [
    // only for Bundles
    { "id": 117452978623138, "name": "Bundle - Left Leg", "type": "Asset" },
    { "id": 81136872997263, "name": "Bundle - Right Arm", "type": "Asset" }
  ],
  "mainImage": "https://tr.rbxcdn.com/...",
  "images": [
    "https://tr.rbxcdn.com/.../LeftLeg/Webp/noFilter",
    "https://tr.rbxcdn.com/.../RightArm/Webp/noFilter"
  ],
  "url": "https://www.roblox.com/bundles/219456763124863",
  "originalUrl": "https://www.roblox.com/catalog?topics=bundle&Category=1&salesTypeFilter=1&TriggeredByTopicDiscovery"
}
```

For non-bundle `Asset` items, fields like `bundledItems` may be empty or absent, while common fields such as `id`, `name`, `itemType`, `price`, `mainImage`, `url`, and `itemCreatedUtc` are always present when available from the source.

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://www.roblox.com/
