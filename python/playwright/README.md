# Etsy Scrapers - Playwright (Python)

Efficiently extract product listings, search results, and detailed product information from Etsy using Python and the Playwright browser automation framework. These scrapers are designed to navigate Etsy's dynamic interface while utilizing robust anti-bot bypass techniques to ensure reliable data collection.

## Overview

This directory contains Python scrapers built with **Playwright**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why Playwright?

Playwright is a modern, high-performance browser automation library that offers several advantages for scraping highly interactive sites like Etsy:

- **Dynamic Content Rendering**: Unlike static libraries, Playwright executes JavaScript, allowing it to scrape content that is rendered dynamically or hidden behind user interactions.
- **Auto-Wait Functionality**: Playwright automatically waits for elements to be actionable before performing tasks, significantly reducing flakiness caused by slow network responses or asynchronous loading.
- **Speed and Efficiency**: Playwright is generally faster than Selenium and supports headless execution across Chromium, Firefox, and WebKit engines with a single API.
- **Resilience to Detection**: By simulating real browser behavior (mouse movements, scrolling, and natural delays), Playwright is less likely to be flagged as a bot compared to simple HTTP request libraries.
- **When to Use**: Choose this stack when you need to extract data from pages with heavy JavaScript, infinite scrolls, or when BeautifulSoup/Requests are being blocked by Etsy's client-side security checks.

## Prerequisites

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: For anti-bot protection (free tier available)

## Installation

1. Navigate to the specific scraper directory:
```bash
cd product_category  # or product_data, product_search
```

2. Install dependencies:
```bash
pip install playwright beautifulsoup4
playwright install chromium
```

3. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

4. Update the API key in the scraper file:
```python
API_KEY = 'YOUR-API-KEY'
```

## Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Etsy's anti-bot measures:
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## Output Format

All scrapers output data in **JSONL format** (one JSON object per line):
- Each line represents one product/result
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools

Example output files:
- `etsy_com_product_category_page_scraper_data_20260114_120000.jsonl`
- `etsy_com_product_page_scraper_data_20260114_120000.jsonl`
- `etsy_com_product_search_page_scraper_data_20260114_120000.jsonl`

## Alternative Implementations

This repository provides multiple implementations for different use cases:

### Python Alternatives
- [BeautifulSoup (Python)](../BeautifulSoup/README.md)
- [Selenium (Python)](../selenium/README.md)

### Node.js Alternatives
- [Cheerio (Node.js)](../../node/cheerio-axios/README.md)
- [Puppeteer (Node.js)](../../node/puppeteer/README.md)
- [Playwright (Node.js)](../../node/playwright/README.md)

## Project Structure

```
playwright/
- product_category/
  - example-data/
    - product_category.json
  - README.md
  - scraper/
    - etsy_scraper_product_category_v1.py
- product_data/
  - example-data/
    - product_data.json
  - README.md
  - scraper/
    - etsy_scraper_product_data_v1.py
- product_search/
  - example-data/
    - product_search.json
  - README.md
  - scraper/
    - etsy_scraper_product_search_v1.py
- README.md
```

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Etsy pages before scraping
5. **Update Selectors**: Etsy may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early
7. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Playwright Documentation**: https://playwright.dev/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using these scrapers.