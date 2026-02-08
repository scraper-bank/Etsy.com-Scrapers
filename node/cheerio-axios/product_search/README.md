# Etsy Product Search Scraper - Cheerio (Node.js)

This Node.js scraper efficiently extracts product search results from Etsy using the Cheerio and Axios libraries. It is designed to navigate search pages, handle pagination, and extract comprehensive product details including pricing, ratings, and seller information while utilizing ScrapeOps for proxy rotation and anti-bot bypass.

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

- **Pagination Data**: Current page, total pages, and next/previous page URLs.
- **Product Details**: Name (string), Product ID (string), and Price (number).
- **Pricing Information**: Currency (string), Pre-discount price (number), and Price range (object).
- **Ratings & Reviews**: Aggregate rating value (number) and total review count (number).
- **Seller Information**: Seller name (string), Seller rating (number), and Shop URL (string).
- **Media**: Primary product images (array) and additional image URLs.
- **Badges & Features**: Promotional labels (e.g., "High craftsmanship") and shipping details like "Free Shipping".
- **Search Context**: Related searches and search metadata.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install cheerio axios
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/cheerio-axios/product_search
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

- `https://www.etsy.com`
- `https://www.etsy.com/in-en/search?q=gift&ref=search_bar`
- `https://proxy.scrapeops.io/v1/?`
- `https://www.etsy.com/in-en/search?q=[QUERY]`

Example URL: `https://proxy.scrapeops.io/v1/?`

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
| `pagination` | object | Object containing nested fields like currentPage and nextPageUrl |
| `products` | array | Array of objects containing individual product details |
| `recommendations` | object | Object containing nested recommended product data |
| `relatedSearches` | array | Array of objects containing related search terms |
| `searchMetadata` | object | Object containing metadata about the search result |
| `sponsoredProducts` | array | Array of products marked as sponsored |

### Field Descriptions

- **breadcrumbs** (null): Currently not extracted for search pages.
- **pagination** (object): Contains navigation data including `currentPage`, `hasNextPage`, and `nextPageUrl`.
- **products** (array): The main list of product objects found on the page.
- **recommendations** (object): Suggested products based on the search query.
- **relatedSearches** (array): A list of alternative search terms suggested by Etsy.
- **searchMetadata** (object): Technical data regarding the search execution.
- **sponsoredProducts** (array): List of items that are paid advertisements in search results.

### Field Details
- **products.aggregateRating**: Nested object containing `ratingValue` (1-5 scale) and `reviewCount`.
- **products.shipping**: Includes `freeShipping` (boolean) and `shippingCost` (number).
- **products.images**: An array of objects containing `url` and `altText`.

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

The scraper follows a structured workflow to extract data:
1. **Request Initialization**: It uses `axios` to send a GET request to the target Etsy search URL. To bypass basic blocks, the request is routed through the ScrapeOps Proxy API.
2. **HTML Parsing**: Upon receiving the HTML response, `cheerio` loads the document, providing a jQuery-like syntax to traverse the DOM.
3. **Data Extraction**: The `extractData` function targets specific CSS selectors to pull product names, IDs, prices, and ratings. It includes logic to convert relative URLs to absolute URLs.
4. **Data Pipeline**: Extracted items are passed through a `DataPipeline` class which checks for duplicates based on `productId` and appends the unique results to a `.jsonl` file.
5. **Concurrency & Retries**: The script includes a retry mechanism with exponential backoff to handle transient network errors or rate limits.

## Error Handling & Troubleshooting

- **403 Forbidden Errors**: Usually indicates an IP block. Ensure your ScrapeOps API key is valid and you are using the proxy URL correctly.
- **Selector Failures**: Etsy frequently updates its classes. If fields return `null`, inspect the page and update the selectors in `extractData`.
- **Empty Output**: Check if the search query returns results in a standard browser. Some niche queries might lead to "No results found" pages with different layouts.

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

- [Playwright - Product Search](./node/playwright/product_search/README.md)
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