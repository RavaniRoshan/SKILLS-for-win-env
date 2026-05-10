---
name: firecrawl-cli-skill
description: Web scraping and interaction via Firecrawl CLI for AI agents. Search, scrape, and navigate websites from the terminal.
---

# Firecrawl CLI Skill

## Purpose
Enable AI coding agents to search, scrape, and interact with web pages using the Firecrawl CLI. Supports full documentation fetching, site crawling, and interactive browser sessions.

## When to Use
- Need to fetch or search web documentation for a library or tool
- Extract content from a specific URL or set of URLs
- Crawl a website to discover all pages
- Need structured data extraction from websites
- Automate web research tasks from the CLI

## When Not to Use
- Static local file parsing (use the parse API)
- Real-time page interaction with complex JavaScript (use puppeteer/playwright directly)
- When API rate limits or network access is restricted
- For very large crawls that would exceed token limits

## Inputs
- Target URL(s) or search query
- Desired output format (markdown, structured data, screenshots)
- Authentication credentials (API key) if needed
- Crawl depth or page limit parameters

## Outputs
- Scraped content in markdown format by default
- Structured JSON data when using extract/parse modes
- Search results from web search
- Screenshots when requested
- Crawl maps showing site structure

## Rules
- Respect robots.txt and website terms of service
- Handle rate limiting with appropriate delays
- Cache results to avoid redundant requests
- Use authentication only when authorized
- Prefer structured extraction over raw scraping when data schema is known

## Failure Modes
- Network errors or timeouts from target sites
- JavaScript-rendered content not captured in basic scrape
- Rate limiting or IP blocking from aggressive crawling
- Token limits exceeded from very large documents
- Authentication failures if API key is invalid or expired

## Checklist
1. Install Firecrawl CLI via `npx -y firecrawl-cli@latest init --all --browser`
2. Authenticate with API key using `firecrawl login`
3. Determine the target URL and desired output format
4. For documentation: fetch `llms.txt` index first to discover pages
5. Use `firecrawl scrape <url>` for single page extraction
6. Use `firecrawl search <query>` for web search
7. Use `firecrawl crawl <url>` for site-wide crawling with depth limits
8. Review extracted content for completeness and accuracy
