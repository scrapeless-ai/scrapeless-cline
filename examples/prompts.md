# Scrapeless prompts for Cline

Start a new task in the Cline panel in VS Code and switch to **Act**. You can run each example independently. Expand **ARGUMENTS** and **Response** on the tool card to inspect what Cline sent and what Scrapeless returned.

## Read a webpage

```text
Use Scrapeless scrape_markdown to read https://example.com/. Quote the opening sentence and give the URL behind “Learn more.” Reply in English.
```

Check the opening sentence and the link destination, `https://iana.org/help/example-domains`, against the tool response. If the request times out, try it once more.

## Find and verify official documentation

Send these two prompts in order in the same task.

```text
Use the Scrapeless google_search tool to search for site:docs.scrapeless.com Cline MCP. List up to three results with their original titles and full URLs.
```

```text
From those results, choose the official Scrapeless guide to configuring Cline. Read it with scrape_markdown, quote the sentence that names the configuration file, and include the source URL. If the results contain no suitable official guide, read https://docs.scrapeless.com/en/docs/developer-tools/scrapeless-mcp/cline/ directly.
```

Search results can vary. Check that the document returned by `scrape_markdown` mentions `cline_mcp_settings.json`.

## Collect multiple pages from one site

```text
Use crawl_start on https://docs.scrapeless.com/en/docs/developer-tools/scrapeless-mcp/overview/ with limit set to 3, allowBackwardLinks set to true, and allowExternalLinks set to false. Give me the job ID, then call crawl_result once with the same ID and a timeout of 30 seconds. Report the latest status and the original ID. When the job finishes, list the URLs it actually collected.
```

If the job is still running, use `crawl_result` with the same ID again. When it finishes, check the completed page count (`completed`) and the page records (`data`). If Cline truncates the response, open the cached result at the location it reports to inspect each page.

## Get an AI answer and its sources

```text
Use ai_scraper to ask Perplexity, “What is the Model Context Protocol used for? Cite the official documentation.” Set actor to scraper.perplexity and timeout_seconds to 60. Submit the task once. Return the answer and any source URLs actually present in the response.
```

Check `status` and read the answer in `result.result_text`, then open any cited links to verify them. If the response times out and includes `task_id` and `help`, follow the instructions in `help` to retrieve the original task.
