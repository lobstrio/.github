<h1 align="center">Get the data you need</h1>

<p align="center">
  Web data API for your code and your AI agents: one call, JSON back in seconds.
</p>

<p align="center">
  <a href="https://docs.lobstr.io?utm_source=github-profile&utm_medium=readme"><strong>Docs</strong></a> ·
  <a href="https://api.lobstr.io/v2/catalog.md"><strong>Catalog</strong></a> ·
  <a href="https://docs.lobstr.io/llms.txt"><strong>llms.txt</strong></a> ·
  <a href="https://docs.lobstr.io/changelog/v2?utm_source=github-profile&utm_medium=readme"><strong>Changelog</strong></a> ·
  <a href="https://www.lobstr.io/pricing?utm_source=github-profile&utm_medium=readme"><strong>Pricing</strong></a> ·
  <a href="https://www.lobstr.io/about?utm_source=github-profile&utm_medium=readme"><strong>About</strong></a>
</p>

---

### One call, JSON back

```bash
curl https://api.lobstr.io/v2/run \
  -H "Authorization: Bearer $LOBSTR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "source": "google_maps",
    "operation": "places/get",
    "options": {
      "place": "Gramercy Tavern, New York"
    },
    "fields": [
      "name",
      "categories",
      "address.street",
      "address.city",
      "phone",
      "website_url",
      "rating"
    ]
  }'
```

```json
{
  "object": "run",
  "status": "succeeded",
  "count": 1,
  "cost": {
    "credits": 1
  },
  "duration_ms": 1521,
  "results": [
    {
      "object": "place",
      "id": "ChIJvSQIgqFZwokRFYQbJdzceSs",
      "name": "Gramercy Tavern",
      "categories": [
        "New American restaurant"
      ],
      "address": {
        "street": "42 E 20th St",
        "city": "New York"
      },
      "phone": "+12124770777",
      "website_url": "https://www.gramercytavern.com/",
      "rating": {
        "value": 4.6,
        "scale": 5,
        "count": 5091,
        "distribution": {
          "1": 102,
          "2": 100,
          "3": 215,
          "4": 711,
          "5": 3963
        }
      }
    }
  ]
}
```

A real answer of 26 November 2026, its envelope shortened. Every operation answers the same way: the same fields every time, what the call cost, and the call for the next page. Your key is in the [app](https://app.lobstr.io/dashboard/api), with 100 free credits a month.

### In your code

```bash
pip install lobstrio
```

```python
from lobstrio import Lobstr

client = Lobstr()  # reads LOBSTR_API_KEY

run = client.google_maps.places.search(query="bakeries in Austin, TX")
for place in run.results:
    print(place["name"], place["phone"])
```

```bash
npm install lobstrio
```

```ts
import { Lobstr } from 'lobstrio';

const client = new Lobstr(); // reads LOBSTR_API_KEY

for await (const review of client.iterate('google_maps/reviews/list', { place: 'ChIJCar0f49ZwokR6ozLV-dHNTE' }, { maxRecords: 100 })) {
  console.log(review.rating.value, review.text);
}
```

A typed method for every operation, every page in one loop, retries that are never charged twice, and a `lobstr` command: [lobstrio-python](https://github.com/lobstrio/lobstrio-python), [lobstrio-node](https://github.com/lobstrio/lobstrio-node).

### In your agent

```bash
claude mcp add --transport http lobstr https://api.lobstr.io/v2/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

The same server works in ChatGPT, Cursor, VS Code and any MCP client ([lobstr-mcp](https://github.com/lobstrio/lobstr-mcp)), in five tools: it finds the operation, says what it costs, runs it, reads your balance, and tells us what went wrong.

### What you can get

<!-- catalog:start -->
```text
airbnb/homes/get
airbnb/homes/search
airbnb/reviews/list

amazon/offers/list
amazon/products/get
amazon/products/search
amazon/reviews/list

bienici/listings/get
bienici/listings/search

booking/hotels/get
booking/hotels/search
booking/reviews/list
booking/rooms/list

ebay/listings/get
ebay/listings/search
ebay/reviews/list
ebay/sellers/get

expedia/hotels/search
expedia/reviews/list

facebook/comments/list

facebook_ads/ads/get
facebook_ads/ads/search
facebook_ads/advertisers/search

facebook_groups/posts/list

facebook_marketplace/conversations/list
facebook_marketplace/listings/get
facebook_marketplace/listings/search
facebook_marketplace/messages/list
facebook_marketplace/messages/send
facebook_marketplace/reviews/list
facebook_marketplace/sellers/get

facebook_pages/pages/get
facebook_pages/posts/list
facebook_pages/reviews/list

google_flights/flights/search
google_flights/offers/list

google_lens/matches/search

google_maps/photos/list
google_maps/places/get
google_maps/places/search
google_maps/reviews/list

google_news/articles/search

google_shopping/products/search

google_trends/trends/list

idealista/listings/get
idealista/listings/search

indeed/companies/get
indeed/jobs/get
indeed/jobs/search
indeed/reviews/list
indeed/salaries/get
indeed/salaries/list

instagram/comments/list
instagram/explore/list
instagram/followers/list
instagram/following/list
instagram/posts/get
instagram/posts/list
instagram/posts/search
instagram/profiles/get
instagram/profiles/search
instagram/reels/list
instagram/stories/get
instagram/stories/list
instagram/timeline/list

lacentrale/listings/check
lacentrale/listings/get
lacentrale/listings/search

leboncoin/conversations/list
leboncoin/listings/check
leboncoin/listings/get
leboncoin/listings/search
leboncoin/messages/list
leboncoin/messages/send
leboncoin/phones/get

linkedin/comments/list
linkedin/companies/get
linkedin/companies/search
linkedin/conversations/list
linkedin/invitations/send
linkedin/jobs/get
linkedin/jobs/search
linkedin/messages/list
linkedin/messages/send
linkedin/posts/list
linkedin/posts/search
linkedin/profiles/get
linkedin/profiles/search
linkedin/reactions/list

pinterest/pins/get
pinterest/pins/list
pinterest/pins/search

product_hunt/comments/list
product_hunt/launches/get
product_hunt/launches/list
product_hunt/products/get

realtor/listings/get
realtor/listings/search

reddit/comments/list
reddit/posts/get
reddit/posts/list
reddit/posts/search
reddit/subreddits/get
reddit/subreddits/search

sales_navigator/companies/get
sales_navigator/companies/search
sales_navigator/leads/get
sales_navigator/leads/search

seloger/listings/get
seloger/listings/search

stackoverflow/questions/get
stackoverflow/questions/search

tiktok/comments/list
tiktok/profiles/get
tiktok/transcripts/get
tiktok/videos/get

tripadvisor/reviews/list

trustpilot/reviews/list

vinted/items/get
vinted/items/list
vinted/items/search
vinted/members/get
vinted/reviews/list

websites/contacts/get

x/bookmarks/list
x/followers/list
x/following/list
x/profiles/get
x/replies/list
x/timeline/list
x/tweets/delete
x/tweets/get
x/tweets/list
x/tweets/search

yelp/businesses/get
yelp/businesses/search
yelp/categories/list
yelp/photos/list
yelp/questions/list
yelp/reviews/list

youtube/channels/get
youtube/channels/search
youtube/comments/list
youtube/transcripts/get
youtube/videos/get
youtube/videos/list
youtube/videos/search

zillow/homes/get
zillow/homes/search
```
<!-- catalog:end -->

One operation for each thing a site does, more each week: each one's options, record, price and errors in the [catalog](https://api.lobstr.io/v2/catalog.md).

### Open source

- [lobstrio-python](https://github.com/lobstrio/lobstrio-python) and [lobstrio-node](https://github.com/lobstrio/lobstrio-node): the SDKs.
- [lobstr-mcp](https://github.com/lobstrio/lobstr-mcp): the MCP server, in the official MCP registry.
- [google-business-categories](https://github.com/lobstrio/google-business-categories): every Google Business category, 4,053 of them, kept up to date.
- [deproto](https://github.com/lobstrio/deproto): decode Google Maps protobuf responses in Python.

---

<p align="center"><sub>Bootstrapped, scraping the web since 2018, built by two people and a fleet of agents.</sub></p>
