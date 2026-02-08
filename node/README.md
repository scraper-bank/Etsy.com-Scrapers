# Etsy Scrapers - Node.js

[![Node.js](https://img.shields.io/badge/Node.js-14+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Comprehensive Node.js web scrapers for Etsy.com using Cheerio, Playwright, and Puppeteer to extract product details, search results, and category data.

Master Etsy data extraction with this collection of Node.js scrapers. Whether you need high-speed HTML parsing with Cheerio or full browser automation via Playwright and Puppeteer, these tools enable you to harvest product prices, descriptions, and search rankings efficiently while integrating with ScrapeOps for proxy management.

## 📊 What Data You Can Scrape

These Node.js scrapers extract data from Etsy.com:

*   **Product Data**: Extract detailed information from individual product pages, including titles, prices, descriptions, images, and seller info.
*   **Product Search**: Scrape search result listings for specific keywords, capturing product IDs, prices, and ranking positions.
*   **Product Category**: Navigate through Etsy's category taxonomy to collect product links and overview data from specific niche sections.

## 📁 Scraper Structure

Each scraper type in the Etsy repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── etsy_scraper_product_v1.js
│   ├── example/
│   │   └── product.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── etsy_scraper_product_search_v1.js
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── etsy_scraper_product_category_v1.js
│   ├── example/
│   │   └── product_category.json
│   └── README.md
├── reviews/          # Coming soon
└── sellers/          # Coming soon
```

Each scraper directory contains:
- `scraper/` - Implementation files
- `example/` - Sample JSON output files
- `README.md` - Detailed documentation for that scraper

## 🚀 Features

- **Multiple Framework Support**: Cheerio (cheerio-axios), Playwright, Puppeteer
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Etsy's changing HTML structure

## 📋 Requirements

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [Cheerio](./cheerio-axios/README.md)
- [Playwright](./playwright/README.md)
- [Puppeteer](./puppeteer/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| Cheerio | HTTP | Fast, static data | Very Fast | Easy | No |
| Playwright | Browser | Modern web apps, SPAs | Medium | Medium | Yes |
| Puppeteer | Browser | Full automation, Chrome-first | Medium | Medium | Yes |

### Framework Documentation

- **Cheerio**: [README](./cheerio-axios/README.md) | [Official Docs](https://cheerio.js.org/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Puppeteer**: [README](./puppeteer/README.md) | [Official Docs](https://pptr.dev/)

## 🛡️ Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Etsy's anti-bot measures:

- **Proxy Rotation**: May help distribute requests across multiple IP addresses
- **Request Header Optimization**: May optimize headers to reduce detection
- **Rate Limiting Management**: Built-in rate limiting and retry logic

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

Get your API key at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

## 📦 Output Format

All scrapers output data in **JSONL format** (one JSON object per line):

- **Efficient**: Each line is a complete JSON object
- **Streamable**: Process line-by-line without loading entire file
- **Database-Friendly**: Easy to import into databases
- **Large Dataset Support**: Handles millions of records efficiently

Example output file: `etsy_com_product_page_scraper_data_20260114_120000.jsonl`

## 🤔 Choosing the Right Framework

Choosing the right framework depends on your specific Etsy scraping requirements:

*   **When to use HTTP Libraries (Cheerio/Axios):** Use this for large-scale crawling where speed is the priority. Etsy serves most product data in the initial HTML response, making Cheerio the most cost-effective and fastest choice.
*   **When to use Browser Automation (Playwright/Puppeteer):** Use these when you need to interact with the page (clicking variations, scrolling) or if Etsy's anti-bot system is blocking simple HTTP requests. Browsers are slower and consume more CPU/RAM but are harder to detect.
*   **Performance Considerations:** Cheerio can handle hundreds of pages per minute on a single core, whereas Playwright/Puppeteer are limited by the overhead of running a Chromium instance.
*   **Complexity vs Capability:** Cheerio is simple to write but cannot execute JavaScript. Playwright offers the best modern API and cross-browser support, while Puppeteer is the industry standard for Chrome-based automation.

## ⚠️ Common Issues & Solutions

*   **Installation Problems:** Ensure you run `npm install` in the specific framework directory. For Playwright/Puppeteer, ensure browser binaries are downloaded (`npx playwright install`).
*   **Dependency Conflicts:** Use a clean `node_modules` folder and ensure your Node.js version is 14+.
*   **Anti-bot Blocking:** If you receive 403 Forbidden errors, integrate the ScrapeOps Proxy in the configuration or switch from Cheerio to Playwright/Puppeteer to mimic real user behavior.
*   **Selector Changes:** Etsy frequently updates their CSS classes. If data returns `null`, check the `scraper/` files and update the CSS selectors to match the current site layout.
*   **Performance Issues:** When using Puppeteer/Playwright, run in `headless: true` mode and disable unnecessary resources like images and CSS to save bandwidth.

## 🔗 Alternative Implementations

This repository also provides Python implementations:

- [Python Scrapers](../python/README.md)

## 📖 Best Practices

1. **Use Virtual Environments**: Isolate dependencies per project
2. **Respect Rate Limits**: Use appropriate delays and concurrency settings
3. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
4. **Handle Errors Gracefully**: Implement proper error handling and logging
5. **Validate URLs**: Ensure URLs are valid Etsy pages before scraping
6. **Update Selectors Regularly**: Etsy may change HTML structure
7. **Test Regularly**: Test scrapers regularly to catch breaking changes early
8. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately
9. **Browser Management**: For browser automation, ensure proper cleanup and resource management
10. **Use JSONL Format**: Efficient for large datasets and streaming processing

## 📚 Resources & Documentation

### Framework Documentation
- **Cheerio**: [https://cheerio.js.org/](https://cheerio.js.org/)
- **Playwright**: [https://playwright.dev/](https://playwright.dev/)
- **Puppeteer**: [https://pptr.dev/](https://pptr.dev/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Node.js Documentation**: https://nodejs.org/docs/

### Project Resources
- **Root README**: [../README.md](../README.md) - Overview of all implementations
- **Framework READMEs**: See individual framework directories for specific guides
- **Scraper READMEs**: See individual scraper directories for detailed documentation

## ⚖️ License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using these scrapers.

See [LICENSE](../LICENSE) for full license details.

## ⚠️ Disclaimer

This software is provided for educational and commercial purposes. Users are responsible for ensuring their use complies with:

- Etsy's Terms of Service
- Etsy's robots.txt
- Applicable laws and regulations
- Rate limiting and respectful scraping practices

The authors and contributors are not responsible for any misuse of this software.