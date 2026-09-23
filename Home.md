# invisible_playwright_mcp Wiki

<img src="https://github.com/feder-cr/invisible_playwright_mcp/releases/download/article-views/Home.png" width="1" height="1" alt="">

invisible_playwright_mcp is an open-source AI browser agent: a web browsing agent with a real browser. You say what you want in plain language, and it browses, clicks, types and reads the actual web to get it done. This wiki is the reading room
around it - what an AI web agent is, how the tools in this space compare,
what to do when an agent gets blocked, and how to put an agent to work.

The [README](https://github.com/feder-cr/invisible_playwright_mcp#readme) is the fastest way to
run invisible_playwright_mcp. The pages here are for the questions that come before and after:
which tool fits, why something failed, and what is actually happening
underneath. Every page on this wiki is one link away from this one.

## [Alternatives and Comparisons](guides-alternatives-and-comparisons)

The AI browser-agent landscape: OpenAI Operator and what replaced it,
browser-use, computer-use agents, and how the open-source options differ.

- [What is an AI web agent?](ai-web-agent-explained)
- [Choosing an AI browser agent](best-ai-browser-agent)
- [Open-source AI browser agents](ai-browser-agent-open-source)
- [Open-source computer-use agents](computer-use-agent-open-source)
- [AI browser vs AI browser agent: which one do you want?](ai-browser-vs-ai-browser-agent)
- [AI browser agents vs traditional scraping](ai-browser-agents-vs-traditional-scraping)
- [Is OpenAI Operator still available?](is-openai-operator-still-available)
- [OpenAI Operator alternatives](openai-operator-alternatives)
- [Open-source Operator-style agents](openai-operator-open-source)
- [OpenAI Operator vs Claude computer use](openai-operator-vs-claude-computer-use)
- [Gemini computer use vs Claude computer use](gemini-computer-use-vs-claude-computer-use)
- [Project Mariner is gone: what replaced it](project-mariner-is-gone)
- [browser-use alternatives](browser-use-alternatives)
- [Stagehand vs browser-use](stagehand-vs-browser-use)
- [Skyvern alternatives](skyvern-alternatives)
- [Manus alternatives](manus-alternatives)
- [Firecrawl vs an AI browser agent](firecrawl-vs-ai-browser-agents)
- [Browserbase alternatives](browserbase-alternatives)
- [Cloud browser infrastructure for AI agents, explained](cloud-browser-infrastructure-for-ai-agents)
- [AI browser agent vs RPA: which one fits the job](ai-browser-agent-vs-rpa)
- [AI browser agent vs n8n, Zapier and Make](ai-browser-agent-vs-no-code-automation)
- [Vercel agent-browser alternatives, compared honestly](agent-browser-alternatives)
- [invisible_playwright_mcp, reviewed honestly by its own wiki](invisible-playwright-mcp-review)

## [When the Agent Gets Blocked](guides-when-the-agent-gets-blocked)

Challenge pages, rate limits, timing tells, and which of those the browser
can fix versus which are yours.

- [Why does my AI agent get blocked?](why-does-my-ai-agent-get-blocked)
- [The timing signal AI agents give off](ai-agent-timing-signal)
- [Agent retry loops trip rate limits, not fingerprints](agent-retry-loops-rate-limits)
- [Claude computer use detected as a bot](claude-computer-use-detected-as-bot)
- [browser-use getting blocked: what you can and cannot change](browser-use-getting-blocked)

## [Using the Agent](guides-using-the-agent)

Task-shaped guides for putting an AI agent to work on real websites.

- [Getting an AI agent to fill out forms](ai-agent-fill-out-forms)
- [Extracting data to a CSV with an AI agent](how-to-extract-data-to-csv-with-an-ai-agent)
- [Getting website data into Google Sheets with an AI agent](website-data-to-google-sheets-ai-agent)
- [Monitoring a page for changes with an AI agent](how-to-monitor-a-page-with-an-ai-agent)
- [AI agents for web research](ai-agent-web-research)
- [Using an AI agent to download invoices from portals](ai-agent-download-invoices)
- [Using an AI agent to hunt for apartments](ai-apartment-hunting)
- [Using an AI agent to test your own website](ai-agent-to-test-website)
- [Posting to social media with an AI agent](posting-to-social-media-with-an-ai-agent)
- [Posting to X with an AI agent](ai-agent-post-to-x)
- [Posting to Facebook with an AI agent](post-to-facebook-with-an-ai-agent)
- [Posting to Instagram with an AI agent](post-to-instagram-with-an-ai-agent)
- [Automating LinkedIn posts: read this first](automating-linkedin-posts-read-this-first)
- [Appointment bots: what they are and what an agent can legitimately do](appointment-bots-explained)
- [How to write a task an AI browser agent can follow](writing-tasks-for-an-ai-browser-agent)
- [Track prices across sites with an AI agent](ai-agent-price-tracking)
- [Build a lead list with an AI browser agent](ai-agent-lead-list)
- [Move data between two web apps with an AI agent](move-data-between-web-apps-with-an-ai-agent)
- [Run an AI browser agent on a schedule](run-ai-agent-on-a-schedule)
- [AI browser agent with a local LLM: what changes](ai-browser-agent-local-llm)
- [Should you log your AI agent into your accounts?](should-you-log-your-ai-agent-into-accounts)
- [Which model to use with invisible_playwright_mcp](which-model-to-use-with-invisible-playwright-mcp)
- [Browser problem or model problem?](browser-problem-or-model-problem)
- [Running invisible_playwright_mcp's browser from Claude Code](running-invisible-playwright-mcp-with-claude-code)
- [Running invisible_playwright_mcp's browser from Claude Desktop](running-invisible-playwright-mcp-with-claude-desktop)
- [Running invisible_playwright_mcp's browser from Cursor](running-invisible-playwright-mcp-with-cursor)
- [Running invisible_playwright_mcp's browser from Cline](running-invisible-playwright-mcp-with-cline)
- [Running invisible_playwright_mcp's browser from Codex](running-invisible-playwright-mcp-with-codex)
- [Running invisible_playwright_mcp's browser from Gemini CLI](running-invisible-playwright-mcp-with-gemini-cli)
- [The MCP server: config blocks, settings, tools](mcp-server)
- [How the tools are shaped, and why](mcp-tool-design)

## The layer underneath

invisible_playwright_mcp drives a Firefox patched at the C++ level so the browser itself looks
and behaves like a normal desktop browser. That engine has its own
documentation, maintained with the same care as this wiki: the
[invisible_playwright wiki](https://github.com/feder-cr/invisible_playwright/wiki)
covers browser fingerprinting, bot-detection vendors, network and proxy
mechanics, and the automation layer in depth. Pages here link into it wherever
the mechanism matters.

