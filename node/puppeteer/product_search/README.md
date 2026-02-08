# Etsy Product Search Scraper - Puppeteer (Node.js)

This professional-grade scraper allows you to extract comprehensive search results from Etsy using Node.js and Puppeteer. It is designed to navigate through Etsy's search pages, handle dynamic content, and extract detailed product information, including pricing, ratings, and seller data, while utilizing ScrapeOps for enhanced reliability and anti-bot bypass.

## Table of Contents

- [What This Scraper Extracts](#what-this-scraper-extracts)
- [Quick Start](#quick-start)
- [Supported URLs](#supported-urls)
- [Configuration](#configuration)
- [Output Schema](#output-schema)
- [Anti-Bot Protection](#anti-bot-protection)
- [How It Works](#how-it-works)
- [Error Handling & Troubleshooting](#error-handling--troubleshooting)
- [Alternative Implementations](#alternative-implementations)

## What This Scraper Extracts

- **breadcrumbs (array)**: Navigation path for the current search context.
- **pagination (object)**: Details including current page, total pages, and next/previous page URLs.
- **products (array)**: List of search results including:
    - Product name (string)
    - Product ID (string)
    - Price and Pre-discount price (numbers)
    - Currency (string)
    - Ratings and Review counts (numbers)
    - Images and additional images (array of objects)
    - Seller information (name, rating, URL)
    - Badges (e.g., "Popular now", "Best Seller")
    - Shipping details (cost, free shipping status)
- **recommendations (object)**: Suggested items or categories based on the search.
- **relatedSearches (array)**: List of search terms related to the current query.
- **searchMetadata (object)**: High-level data about the search query and result counts.
- **sponsoredProducts (array)**: List of promoted items appearing in search results.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install puppeteer cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/puppeteer/product_search
```

2. Edit the URLs in `scraper/etsy_scraper_product_search_v1.js`:

```javascript
// In etsy_scraper_product_search_v1.js
const url = "https://www.etsy.com/search?q=gift";
```

3. Run the scraper:

```bash
node etsy_scraper_product_search_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Etsy_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.etsy.com`
- `https://www.etsy.com/search?q=[QUERY]`
- `https://www.etsy.com/in-en/search?q=gift&ref=search_bar`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```javascript
// ScrapeOps proxy configuration
const proxyUrl = `https://proxy.scrapeops.io/v1/?api_key=${API_KEY}`;
```

**ScrapeOps Features:**
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management
- Note: CAPTCHA challenges may occur depending on site behavior and cannot be guaranteed to be resolved automatically

## Output Schema

The scraper outputs data in JSONL format (one JSON object per line). Each object contains:

| Field | Type | Description |
| :--- | :--- | :--- |
| `breadcrumbs` | array | Array of navigation links |
| `pagination` | object | Object containing nested fields like `currentPage` and `hasNextPage` |
| `products` | array | Array of objects representing individual product listings |
| `recommendations` | object | Object containing nested data for recommended products |
| `relatedSearches` | array | Array of objects containing related search query terms |
| `searchMetadata` | object | Object containing nested data about the search result counts |
| `sponsoredProducts` | array | Array of products that are marked as sponsored ads |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of items showing the category path.
- **pagination** (object): Contains nested data regarding the result set navigation.
- **products** (array): Contains a list of object items, each representing a product card.
- **recommendations** (object): Contains nested data for cross-selling items.
- **relatedSearches** (array): Contains a list of object items for alternative queries.
- **searchMetadata** (object): Contains metadata such as total results found.
- **sponsoredProducts** (array): Contains a list of items that are paid advertisements.

**Field Details:**
- **products.images**: An array of objects containing `url` and `altText`.
- **products.seller**: Nested object with `name`, `rating`, and `url`.
- **products.shipping**: Nested object containing `shippingCost` and `freeShipping` boolean.

## Anti-Bot Protection

This scraper can integrate with ScrapeOps to help handle Etsy's anti-bot measures:

### Why ScrapeOps?

Etsy may employ various anti-scraping measures including:
- Rate limiting and IP blocking
- Browser fingerprinting
- CAPTCHA challenges (may occur depending on site behavior)
- JavaScript rendering requirements
- Request pattern analysis

### ScrapeOps Integration

The scraper can use ScrapeOps proxy service which may provide:

1. **Proxy Rotation**: May help distribute requests across multiple IP addresses
2. **Request Optimization**: May optimize headers and request patterns to reduce detection
3. **Retry Logic**: Built-in retry mechanism with exponential backoff

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

### Getting Started with ScrapeOps

1. Sign up for a free account at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
2. Get your API key from the dashboard
3. Replace `YOUR-API-KEY` in the scraper code
4. The scraper can use ScrapeOps for requests (if configured)

**Free Tier**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## How It Works

The scraper uses **Puppeteer** with the **StealthPlugin** to launch a headless browser instance. It navigates to the specified Etsy search URL and waits for the content to load. Once the page is ready, it passes the HTML content to **Cheerio** for efficient parsing. The extraction logic identifies product containers and maps HTML elements to structured JSON fields. Finally, the **DataPipeline** class handles the results, checking for duplicates and appending them line-by-line to a JSONL file to ensure data integrity even if the process is interrupted.

## Error Handling & Troubleshooting

If you encounter issues, check if the selectors have changed on Etsy's website. Common issues include timeouts due to slow proxy responses or blocks from Etsy's firewall. 

- **Rate Limiting**: Increase the delay between requests or use ScrapeOps Residential Proxies.
- **Empty Results**: Verify that the search URL is correct and accessible in a standard browser.
- **Selector Failures**: Etsy frequently updates its class names; use the debug mode to inspect the HTML.

### Debugging

Enable detailed logging:

```javascript
// Enable debug logging
console.log('Debug mode enabled');
```

This will show:
- Request URLs and responses
- Extraction steps
- Parsing errors
- Retry attempts

### Retry Logic

The scraper includes retry logic with configurable retry attempts and exponential backoff.

## Alternative Implementations

This repository provides multiple implementations for scraping Etsy Product Search pages:

### Python Implementations

- [BeautifulSoup - Product Search](./python/BeautifulSoup/product_search/README.md)
- [Playwright - Product Search](./python/playwright/product_search/README.md)
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
- [Playwright - Product Search](./node/playwright/product_search/README.md)

### Choosing the Right Implementation

**Use BeautifulSoup/Cheerio** when:
- You need fast, lightweight scraping
- JavaScript rendering is not required
- You want minimal dependencies
- You're scraping simple HTML pages

**Use Playwright** when:
- You need modern browser automation with excellent API
- You want built-in waiting and auto-waiting features
- You need cross-browser support (Chromium, Firefox, WebKit)
- You want reliable network interception

**Use Puppeteer** when:
- You only need Chromium/Chrome support
- You want a mature, stable API
- You need Chrome DevTools Protocol features
- You prefer a smaller dependency footprint

**Use Selenium** when:
- You need maximum browser compatibility
- You're working with legacy systems
- You need WebDriver standard compliance
- You want the most widely-used framework


## Performance Considerations

### Concurrency

The scraper supports concurrent requests. See the scraper code for configuration options.

**Recommendations:**
- Start with minimal concurrency for testing
- Gradually increase based on your ScrapeOps plan limits
- Monitor for rate limiting or blocking

### Output Format

Data is saved in JSONL format (one JSON object per line):
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools
- Each line is a complete, valid JSON object

### Memory Usage

The scraper processes data incrementally:
- Products are written to file immediately after extraction
- No need to load entire dataset into memory
- Suitable for scraping large pages

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Etsy pages before scraping
5. **Update Selectors**: Etsy may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: See framework-specific documentation
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/etsy_scraper_product_search_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.