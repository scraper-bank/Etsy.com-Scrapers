# Etsy Scrapers - Selenium (Python)

Effortlessly extract product listings, pricing, and search results from Etsy using these Python-based scrapers powered by Selenium. Designed for reliability and flexibility, these tools allow you to navigate Etsy's dynamic marketplace and bypass common rendering hurdles.

## Overview

This directory contains Python scrapers built with **Selenium**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why Selenium?

Selenium is a powerhouse for web scraping when dealing with modern, JavaScript-heavy websites like Etsy. Unlike static scrapers, Selenium controls a real browser instance, allowing it to execute scripts, handle lazy-loading images, and interact with complex UI elements just like a human user would.

**Key Features and Capabilities:**
- **JavaScript Execution:** Etsy relies on dynamic content loading; Selenium ensures all elements are fully rendered before data extraction begins.
- **Human-like Interaction:** Selenium can simulate scrolling, clicking, and form submissions, which is essential for navigating paginated search results or triggering hidden product details.
- **Performance Characteristics:** While slower than headless HTTP clients, Selenium offers the highest compatibility for "difficult" sites where data is injected into the DOM post-load.
- **When to Use:** Choose this stack when BeautifulSoup fails to find elements that are rendered via JavaScript, or when you need to interact with the page (e.g., selecting product variations) to see the final price.
- **Framework-specific Advantages:** Python's Selenium bindings are mature and well-documented, making it easy to integrate with powerful parsing libraries like BeautifulSoup4 for post-processing the page source.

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
pip install selenium beautifulsoup4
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
- [Playwright (Python)](../playwright/README.md)
- [BeautifulSoup (Python)](../BeautifulSoup/README.md)

### Node.js Alternatives
- [Cheerio (Node.js)](../../node/cheerio-axios/README.md)
- [Puppeteer (Node.js)](../../node/puppeteer/README.md)
- [Playwright (Node.js)](../../node/playwright/README.md)

## Project Structure

```
selenium/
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
- **Selenium Documentation**: https://www.selenium.dev/documentation/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using these scrapers.