# Etsy Product Search Scraper - Playwright (Node.js)

This powerful Node.js scraper allows you to extract comprehensive product listing data from Etsy search result pages using the Playwright framework. It is designed to handle dynamic content, bypass anti-bot detections with ScrapeOps integration, and export structured data including pricing, ratings, and seller information in JSONL format.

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

- **Product details**: Name (string), Product ID (string), and full listing URL.
- **Pricing information**: Current price (number), pre-discount price (number), and currency code.
- **Ratings & Reviews**: Aggregate rating value, review count, and best/worst rating scales.
- **Seller information**: Seller name and shop rating.
- **Media**: Primary product image URLs and alt text.
- **Shipping info**: Free shipping flags and estimated shipping costs.
- **Search Metadata**: Pagination details (current page, total pages) and search result counts.
- **Badges**: Promotional labels like "Crafted with care".
- **Sponsored Content**: Flags for sponsored listings and dedicated sponsored product arrays.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install playwright cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/playwright/product_search
```

2. Edit the URLs in `scraper/etsy_scraper_product_search_v1.js`:

```javascript
// In etsy_scraper_product_search_v1.js
const url = "https://www.etsy.com/in-en/search?q=gift";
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

- `https://www.etsy.com/search?q=[QUERY]`
- `https://www.etsy.com/in-en/search?q=[QUERY]&ref=[REF_ID]`
- `https://www.etsy.com/c/[CATEGORY_PATH]`

Example valid URL: `https://www.etsy.com/in-en/search?q=gift&ref=search_bar`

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
| `breadcrumbs` | null | null value |
| `pagination` | object | Object containing nested fields |
| `products` | array | Array of objects |
| `recommendations` | object | Object containing nested fields |
| `relatedSearches` | null | null value |
| `searchMetadata` | object | Object containing nested fields |
| `sponsoredProducts` | array | Array |

### Field Descriptions

- **breadcrumbs** (null): Currently not extracted for search pages.
- **pagination** (object): Contains `currentPage`, `totalPages`, and navigation URLs for next/previous pages.
- **products** (array): A detailed list of product objects found in the search results.
- **recommendations** (object): Contains suggested items or categories based on the search.
- **relatedSearches** (null): Placeholder for alternative search queries.
- **searchMetadata** (object): Technical metadata regarding the search execution.
- **sponsoredProducts** (array): List of items explicitly marked as advertisements.

### Field Details
The `products` array contains objects with nested `aggregateRating` (ratingValue, reviewCount) and `shipping` (freeShipping, shippingCost) objects.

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

This scraper uses **Playwright** with a **Stealth Plugin** to launch a headless Chromium browser. It navigates to the Etsy search URL and waits for the content to render. Once the page is loaded, the HTML content is passed to **Cheerio**, which parses the DOM using optimized CSS selectors to extract product details.

Key features include:
- **Data Pipeline**: A custom class manages the data flow, ensuring that duplicate listings are filtered out before writing to the output file.
- **Stealth Mode**: Uses `playwright-extra` to minimize detection by mimicking real user behavior.
- **Incremental Saving**: Results are saved line-by-line to a `.jsonl` file, which prevents data loss in case of a crash during long-running tasks.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, increase the `CONFIG.timeout` value.
- **Selector Mismatches**: Etsy frequently updates its UI. If fields return `null`, check if the CSS selectors in the `extractData` function need updating.
- **Proxy Issues**: Ensure your ScrapeOps API key is valid and you have remaining credits.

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
- [Puppeteer - Product Search](./node/puppeteer/product_search/README.md)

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