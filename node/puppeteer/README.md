# Etsy Scrapers - Puppeteer (Node.js)

Effortlessly extract product listings, pricing, and category data from Etsy using these high-performance Node.js scrapers powered by Puppeteer. Designed for reliability and speed, these scripts leverage headless browser automation to navigate Etsy's dynamic content and retrieve structured data seamlessly.

## Overview

This directory contains Node.js scrapers built with **Puppeteer**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why Puppeteer?

Puppeteer is a powerful Node.js library that provides a high-level API to control Chrome or Chromium over the DevTools Protocol. It is an ideal choice for scraping Etsy for several reasons:

- **Dynamic Content Rendering**: Etsy utilizes modern frontend frameworks that load content dynamically. Puppeteer excels here by rendering JavaScript, ensuring that prices, reviews, and images are fully loaded before extraction.
- **Human-Like Interaction**: Puppeteer allows for complex user interactions such as clicking buttons, scrolling to trigger lazy-loading, and filling out forms, which helps in accessing data hidden behind UI elements.
- **Granular Control**: Developers have full control over the browser environment, including the ability to intercept network requests, modify headers, and manage cookies.
- **Performance**: While more resource-intensive than simple HTTP clients, Puppeteer's headless mode is highly optimized for speed and can be configured to block unnecessary assets (like images or CSS) to reduce bandwidth and increase scraping velocity.
- **When to use**: Choose Puppeteer over Cheerio when the target data is rendered via JavaScript or when you need to bypass basic client-side fingerprinting that simple request libraries cannot handle.

## Prerequisites

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: For anti-bot protection (free tier available)

## Installation

1. Navigate to the specific scraper directory:
```bash
cd product_category  # or product_data, product_search
```

2. Install dependencies:
```bash
npm install puppeteer cheerio
```

3. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

4. Update the API key in the scraper file:
```node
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

### Node.js Alternatives
- [Cheerio (Node.js)](../cheerio-axios/README.md)
- [Playwright (Node.js)](../playwright/README.md)

### Python Alternatives
- [Playwright (Python)](../../python/playwright/README.md)
- [BeautifulSoup (Python)](../../python/BeautifulSoup/README.md)
- [Selenium (Python)](../../python/selenium/README.md)

## Project Structure

```
puppeteer/
- product_category/
  - example-data/
    - product_category.json
  - README.md
  - scraper/
    - etsy_scraper_product_category_v1.js
- product_data/
  - example-data/
    - product_data.json
  - README.md
  - scraper/
    - etsy_scraper_product_data_v1.js
- product_search/
  - example-data/
    - product_search.json
  - README.md
  - scraper/
    - etsy_scraper_product_search_v1.js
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
- **Puppeteer Documentation**: https://pptr.dev/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using these scrapers.