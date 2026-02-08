# Etsy Product Category Scraper - Playwright (Node.js)

This high-performance Node.js scraper is designed to extract comprehensive product listing data from Etsy category pages. Utilizing Playwright for browser automation and Cheerio for lightning-fast HTML parsing, it efficiently captures product details, pagination info, and category metadata while navigating Etsy's dynamic layout.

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

- **appliedFilters (array)**: List of active filters applied to the category view.
- **bannerImage (string/null)**: URL of the category header banner.
- **breadcrumbs (array)**: Navigation path including names and URLs.
- **categoryId (string)**: The unique internal identifier for the Etsy category.
- **categoryName (string)**: The human-readable name of the category (e.g., "Art & Collectibles").
- **categoryUrl (string)**: The canonical URL of the category page.
- **description (string)**: The category's SEO or display description.
- **pagination (object)**: Details including `currentPage`, `nextPageUrl`, and `totalResults`.
- **products (array)**: List of items containing `productId`, `name`, `price`, `currency`, `rating`, `reviewCount`, `availability`, `brand`, and `isSponsored` status.
- **subcategories (array)**: Nested child categories available for further navigation.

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
cd node/playwright/product_category
```

2. Edit the URLs in `scraper/etsy_scraper_product_category_v1.js`:

```javascript
// In etsy_scraper_product_category_v1.js
const url = "https://www.etsy.com/in-en/c/art-and-collectibles";
```

3. Run the scraper:

```bash
node etsy_scraper_product_category_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Etsy_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.etsy.com/c/[category-slug]`
- `https://www.etsy.com/in-en/c/art-and-collectibles?ref=catnav-66`
- `https://www.etsy.com/c/[category-slug]?page=[number]`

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
| `appliedFilters` | array | List of strings representing active filters |
| `bannerImage` | string/null | URL to the category banner image if available |
| `breadcrumbs` | array | Array of objects with `name` and `url` |
| `categoryId` | string | Numeric string ID for the category |
| `categoryName` | string | Name of the current category |
| `categoryUrl` | string | Full URL of the category page |
| `description` | string | Text description of the category |
| `pagination` | object | Contains `currentPage`, `nextPageUrl`, and `totalResults` |
| `products` | array | Array of product objects (name, price, rating, etc.) |
| `subcategories` | array | List of related sub-category links |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (null): Usually null unless a specific marketing banner is present.
- **breadcrumbs** (array): Contains a list of object items showing the site hierarchy.
- **categoryId** (string): e.g., "66".
- **categoryName** (string): e.g., "Art & Collectibles".
- **categoryUrl** (string): The full verified URL.
- **description** (string): Short marketing text describing the category.
- **pagination** (object): Contains nested data regarding result counts and navigation.
- **products** (array): List of individual product listings found on the page.
- **subcategories** (array): List of child categories for deeper drilling.

### Field Details
The `products` array contains objects with:
- `isSponsored`: Boolean indicating if the listing is a paid advertisement.
- `preDiscountPrice`: The original price before any sales.
- `rating`: Numerical value (0-5).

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

This scraper uses a hybrid approach to maximize efficiency:
1. **Navigation**: It uses **Playwright** with the **Stealth Plugin** to launch a headless Chromium instance. This ensures that JavaScript-heavy elements on Etsy are fully rendered and anti-bot signals are minimized.
2. **Proxying**: Connection is routed through **ScrapeOps Residential Proxies** to prevent IP-based blocking.
3. **Extraction**: Once the page is loaded, the raw HTML is passed to **Cheerio**. Cheerio is significantly faster than using Playwright's internal selectors for bulk data extraction.
4. **Processing**: The `extractData` function parses the DOM for specific Etsy classes and data attributes. It handles relative URL conversion to absolute URLs.
5. **Data Pipeline**: Extracted items are passed through a `DataPipeline` class which checks for duplicates and streams the results into a `.jsonl` file to keep memory usage low.

## Error Handling & Troubleshooting

- **Timeout Errors**: Etsy pages can be heavy. The scraper is configured with a 180s timeout. If you experience timeouts, check your proxy connection.
- **Missing Fields**: Etsy frequently A/B tests layouts. If `products` returns empty, the CSS selectors in the `extractData` function may need updating.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is valid and that you are using the residential proxy endpoint.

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

This repository provides multiple implementations for scraping Etsy Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Puppeteer - Product Category](./node/puppeteer/product_category/README.md)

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
- **Example Output**: See `example-data/product_category.json` for sample data structure
- **Scraper Code**: See `scraper/etsy_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.