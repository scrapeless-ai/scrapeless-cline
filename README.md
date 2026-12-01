[![Cline + Scrapeless](assets/banner.png)](https://app.scrapeless.com/passport/register?utm_source=github&utm_medium=referral&utm_campaign=scrapeless-cline&utm_content=repository-readme)

# Use Scrapeless in Cline for VS Code

Ask Cline to read a webpage and return a quote and its source link in your VS Code chat. The same Scrapeless MCP connection lets you search Google, crawl multiple pages on a site, and retrieve answers from Perplexity.

**[$5 in free credits · No credit card required → Sign up](https://app.scrapeless.com/passport/register?utm_source=github&utm_medium=referral&utm_campaign=scrapeless-cline&utm_content=repository-readme)**

<p align="center">
  <a href="https://app.scrapeless.com/passport/register?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cline&amp;utm_content=repository-readme"><img src="assets/start-free.png" alt="Get started" width="161" height="28" /></a>
  <a href="https://www.scrapeless.com/en/blog?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cline&amp;utm_content=repository-readme"><img src="assets/blog.png" alt="Blog" width="168" height="28" /></a>
  <a href="https://x.com/Scrapelessteam?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cline&amp;utm_content=repository-readme"><img src="assets/x.png" alt="X" width="140" height="28" /></a>
  <a href="https://www.linkedin.com/company/scrapeless/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cline&amp;utm_content=repository-readme"><img src="assets/linkedin.png" alt="LinkedIn" width="190" height="28" /></a>
</p>

## Connect Scrapeless to Cline

1. Install and open the Cline extension in VS Code. Sign in to Cline or configure a model that supports tool calls. Send a short message to check that the model responds. [Cline extension](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)
2. Install a supported Node.js LTS release. Run `node --version` and `npx --version` in the VS Code terminal and check that both print a version number.
3. In the Scrapeless dashboard, open **Settings → API Key Management** and copy your API key. The first example requires access to Web Unlocker. [Open the dashboard](https://app.scrapeless.com/?utm_source=github&utm_medium=referral&utm_campaign=scrapeless-cline&utm_content=repository-readme)

### Add the server with a prompt

Switch to **Act** in the Cline panel in VS Code and send this prompt.

```text
In the cline_mcp_settings.json file that Cline currently uses, add a server named scrapeless under mcpServers, set it to run npx -y scrapeless-mcp-server@latest with env.SCRAPELESS_API_KEY set to the placeholder YOUR_SCRAPELESS_API_KEY, preserve existing settings and keys, skip the edit if the server already exists, and tell me where to enter my key.
```

If Cline asks to edit the file, review the change and approve it. Replace the placeholder with your Scrapeless API key in the local file and save it. Keep the key out of chat. Under **Installed → scrapeless → Tools**, look for `scrape_markdown`, then try the webpage example below.

### Add the server manually

Next to the Cline chat input, select **Show MCP Servers → Go to MCP server settings**. Under **Customize → MCP → Installed**, select **Edit Configuration** to open `cline_mcp_settings.json`.

For a new configuration, copy the JSON below and replace `YOUR_SCRAPELESS_API_KEY` with your key. If you already use other MCP servers, add just the `scrapeless` entry to your existing `mcpServers` object. [Open the configuration example](examples/cline_mcp_settings.example.json)

```json
{
  "mcpServers": {
    "scrapeless": {
      "command": "npx",
      "args": ["-y", "scrapeless-mcp-server@latest"],
      "env": {
        "SCRAPELESS_API_KEY": "YOUR_SCRAPELESS_API_KEY"
      }
    }
  }
}
```

Save the file, return to **Installed**, and expand **scrapeless → Tools**. Look for `scrape_markdown`. The screenshot shows the 25 tools listed during this run.

![Cline in VS Code showing the connected Scrapeless server and its 25 tools](assets/cline-mcp-tools.png)

## Read a webpage in Cline

Select **Done → New Task**, switch to **Act**, and paste the prompt below. If Cline asks for approval, check the tool name and target URL before approving the call.

```text
Use Scrapeless scrape_markdown to read https://example.com/. Quote the opening sentence and give the URL behind “Learn more.” Reply in English.
```

When the call finishes, expand **Response** on the `scrape_markdown` tool card. Compare these two items with Cline's answer.

| What to check | What the tool returned in this run |
| --- | --- |
| Opening sentence | This domain is for use in documentation examples without needing permission. |
| Destination of “Learn more” | `https://iana.org/help/example-domains` |

![Cline showing the English prompt, scrape_markdown arguments, quoted sentence, and destination URL](assets/cline-scrape-markdown-result.en.png)

## More ways to use Scrapeless

| Task | Product and tools | Where to look in the result |
| --- | --- | --- |
| Find official documentation | Scraping API · `google_search` | Check the titles and URLs, then open the matching document to verify the wording. |
| Read a specific page | Web Unlocker · `scrape_markdown` | Find the passage and its links in the returned Markdown. |
| Collect several pages from one site | Crawl · `crawl_start`, `crawl_result` | Query the original job ID to see how many pages finished and read each page. |
| Get an answer from Perplexity | AI Scraper · `ai_scraper` | Read `result.result_text` and check any sources included in the response. |

[Try all four prompts in Cline](examples/prompts.md)

## Worked example: compare Raspberry Pi 5 prices

Follow a Cline conversation from Google Search to a source-linked table of 8 GB board prices. The example includes the prompts, tool screenshots, and handling for pages that returned no usable content. [Open the price comparison](examples/raspberry-pi-price-comparison/README.md)

## Troubleshooting

- **No tools appear under Installed.** Check the JSON syntax and run `npx --version` in the terminal. If Cline cannot find npx, set `command` to the absolute path of your npx executable, save the configuration, and select **Restart Server**.
- **Tools appear, but a call fails authentication.** Check `SCRAPELESS_API_KEY` in your local configuration and verify that your account has access to the product used by the tool.
- **A crawl status check times out.** Copy the job ID returned by `crawl_start` and pass it to `crawl_result` again. Set `timeout` to 30 seconds to limit how long that check waits.

## Related projects and documentation

- [The Scrapeless integration guide for Cline](https://docs.scrapeless.com/en/integrations/cline/?utm_source=github&utm_medium=referral&utm_campaign=scrapeless-cline&utm_content=repository-readme) covers client setup and examples that use multiple tools in one task.
- [Scrapeless MCP Server](https://github.com/scrapeless-ai/scrapeless-mcp-server) provides the server started by this configuration. [Browse the tool catalog](https://docs.scrapeless.com/en/docs/developer-tools/scrapeless-mcp/tools-by-product/?utm_source=github&utm_medium=referral&utm_campaign=scrapeless-cline&utm_content=repository-readme)
- The examples in this repository are available under the [MIT License](LICENSE).
