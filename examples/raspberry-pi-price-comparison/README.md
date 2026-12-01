# Compare Raspberry Pi 5 prices inside Cline

Compare the 8 GB standalone board across stores. The December 1, 2026 run found three page-listed prices, from USD 175 to USD 200. The quotes exclude optional accessories, shipping, and taxes.

## Find the offers

[Connect Scrapeless to Cline in VS Code](../../README.md), open a new task, and switch to **Act**. The original search prompt was:

> Use only the Scrapeless MCP tools. Run google_search for Raspberry Pi 5 8GB board only at US retailers (Adafruit, SparkFun, PiShop.us, or other US shops). Print the candidate product URLs first. Then call scrape_markdown on three distinct store product pages from those results. Return a compact English table: store, model, RAM, displayed item price and currency, a short exact product-page quote, and source URL. Check the selected variant and distinguish the board from kits. If a page is unreadable, unpriced or a different variant, label it separately. Do not use search snippet prices or invent currency. No file changes.

![Cline calling Scrapeless Google Search](search.png)

Check the actual product URL in the search response. Micro Center product 673711 was a board, while 683916 was an Ultimate Kit. Discard search listings that cover multiple products. Cline then passed the candidate URLs to Web Unlocker.

![Cline requesting the Micro Center board page with scrape_markdown](read.png)

## Recover the product pages

The first reads produced a verification page or a connection error. We supplied two additional URLs directly (Adafruit and PiShop.us). In the original run, Cline started their single-page Crawl jobs. The other two jobs started separately through Scrapeless MCP, and Cline retrieved their results by ID. The following replay prompt starts all four jobs in Cline. Use an account with access to Scraping API, Web Unlocker, and Crawl.

```text
Use Scrapeless crawl_start for each URL below. Set limit to 1 and request Markdown. Keep the job ID for each URL and use crawl_result with that ID and a 30-second timeout. If a job is still running, check the same ID again. Extract the product heading, RAM, single-unit price, currency, and source URL. Distinguish an unpriced product from an unreadable or empty response.
https://www.cyntech-usa.com/products/raspberry-pi-5-8gb
https://www.elexp.com/products/raspberry-pi-5-8gb
https://www.adafruit.com/product/5813
https://www.pishop.us/product/raspberry-pi-5-8gb/
```

![Cline confirming the first two Crawl results](crawl.png)

## Check the evidence and build the table

Open each result in Cline. Check the visible price for the selected board against the currency and amount in the page metadata. For example, Cyntech-USA showed an empty-cart total elsewhere on the same page. Its product metadata recorded an amount of 199.00 and currency of USD. A completed Electronix Express job returned an empty page list in the original run.

Ask Cline to sort only the verified rows by price, quote each product heading, and keep unreadable pages outside the table.

| Store | RAM | Unit price | Product heading | Source |
| --- | --- | --- | --- | --- |
| PiShop.us | 8 GB RAM | 175.00 USD | “Raspberry Pi 5/8GB” | [SKU 8GB-9028](https://www.pishop.us/product/raspberry-pi-5-8gb/) |
| Cyntech-USA | 8 GB RAM | 199.00 USD | “Raspberry Pi 5 8GB” | [Product page](https://www.cyntech-usa.com/products/raspberry-pi-5-8gb) |
| Adafruit | 8 GB RAM | 200.00 USD | “Raspberry Pi 5 - 8 GB RAM” | [Product ID 5813](https://www.adafruit.com/product/5813) |

![The three-store price table in the original Cline conversation](result.png)

These are observed listing prices. The figures and the set of readable pages can change between runs. Check inventory and shipping separately before using this as a purchasing comparison.

## Fresh run entirely inside Cline

On December 1 we opened a new Cline task and sent the four-URL crawl prompt (the version above is translated for this guide). Cline started all four jobs itself, set the page limit to one per URL, and queried each ID with a 30-second timeout. All four jobs returned one page each. The three earlier prices matched. Electronix Express also returned a product this time: “Raspberry Pi 5 8GB”, USD 199.95, confirmed by the amount and currency in the product metadata. [Electronix Express product page](https://www.elexp.com/products/raspberry-pi-5-8gb)

![English summary of the four offers from the new Cline task](retest.png)
