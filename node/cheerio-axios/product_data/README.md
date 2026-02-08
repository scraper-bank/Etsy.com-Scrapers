# Etsy Product Data Scraper - Cheerio (Node.js)

This industrial-grade Etsy scraper allows you to efficiently extract detailed product information using Node.js and the Cheerio library. By leveraging Axios for high-performance HTTP requests and ScrapeOps for proxy management, it provides a robust solution for monitoring Etsy product listings, pricing, and seller details at scale.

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

- **Product Identity**: Product name (string), Unique Product ID (string), and source URL.
- **Pricing & Availability**: Current price (number), Pre-discount price (number), Currency (string), and Stock status.
- **Media**: High-resolution Images (array of objects with URLs and alt text) and Videos (array).
- **Seller Information**: Detailed Seller data (object) including shop name and ratings.
- **Customer Feedback**: Aggregate Rating (object with value and count) and individual Reviews (array).
- **Product Details**: Full Description (string), Category breadcrumbs (string), Materials/Features (array), and technical Specifications (array).
- **Identifiers**: Serial Numbers and variations (array).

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
cd node/cheerio-axios/product_data
```

2. Edit the URLs in `scraper/etsy_scraper_product_data_v1.js`:

```javascript
// In etsy_scraper_product_data_v1.js
const url = "https://www.etsy.com/listing/4384524552/couple-portrait-doll-custom-couple-doll";
```

3. Run the scraper:

```bash
node etsy_scraper_product_data_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Etsy_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- Product Listing Pages: `https://www.etsy.com/listing/{PRODUCT_ID}/{SLUG}`
- Regional/Localized URLs: `https://www.etsy.com/in-en/listing/...`
- ScrapeOps Proxy URLs: `https://proxy.scrapeops.io/v1/?...`

Example valid URL: `https://www.etsy.com/in-en/listing/4384524552/couple-portrait-doll-custom-couple-doll`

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
| `aggregateRating` | object | Contains `ratingValue`, `reviewCount`, `bestRating`, and `worstRating` |
| `availability` | string | Stock status (e.g., "in_stock") |
| `brand` | string | The brand or shop name |
| `category` | string | Full category breadcrumb path |
| `currency` | string | Three-letter currency code (e.g., "USD") |
| `description` | string | Full product description text |
| `features` | array | List of product highlights or materials |
| `images` | array | List of objects containing `url` and `altText` |
| `name` | string | The product title |
| `preDiscountPrice` | number | Original price before any sales |
| `price` | number | Current selling price |
| `productId` | string | Unique Etsy listing ID |
| `reviews` | array | List of customer review objects |
| `seller` | object | Details about the shop owner/seller |
| `serialNumbers` | array | List of identifying numbers or variations |
| `specifications` | array | Technical product details |
| `url` | string | The source URL of the product |
| `videos` | array | List of product video URLs if available |

### Field Descriptions

- **aggregateRating** (object): Summary of customer feedback including the average score and total count.
- **availability** (string): Current stock status, typically "in_stock".
- **brand** (string): The name of the Etsy shop.
- **category** (string): Hierarchical category path separated by ">".
- **currency** (string): The currency used for pricing (e.g., USD).
- **description** (string): The long-form text provided by the seller.
- **features** (array): Key attributes like "Handmade" or specific materials used.
- **images** (array): Collection of product photos with their respective metadata.
- **name** (string): The headline title of the listing.
- **preDiscountPrice** (number): The numeric value of the price before discounts.
- **price** (number): The actual numeric price the user pays.
- **productId** (string): The numeric ID unique to the Etsy platform.
- **reviews** (array): Individual review entries containing text and ratings.
- **seller** (object): Nested data including shop name and seller ID.
- **serialNumbers** (array): Identifiers for different SKU variations.
- **specifications** (array): Key-value pairs of technical details.
- **url** (string): The canonical link to the product page.
- **videos** (array): List of video assets associated with the listing.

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

This scraper uses a high-performance HTTP-based approach to extract data:
- **Navigation**: It uses `axios` to fetch the raw HTML content of Etsy product pages. It routes these requests through the ScrapeOps Proxy API to bypass basic IP-based restrictions.
- **Extraction**: Once the HTML is retrieved, `cheerio` (a fast implementation of jQuery for Node.js) loads the DOM. The scraper then uses specific CSS selectors to target product titles, prices, and descriptions.
- **Data Processing**: The `extractData` function includes helper functions like `detectCurrency` to clean and normalize raw text into structured numbers and strings.
- **Pipeline**: A `DataPipeline` class manages the results, ensuring that duplicate products (based on `productId`) are filtered out before being appended to the local `.jsonl` file.

## Error Handling & Troubleshooting

- **Rate Limiting**: If you receive 429 status codes, increase the `maxRetries` in the `CONFIG` object or reduce `maxConcurrency`.
- **Selector Failures**: Etsy frequently updates its class names. If fields return `null`, inspect the page and update the selectors in the `extractData` function.
- **Network Timeouts**: For slow connections, increase the `timeout` value in the `CONFIG` constant.
- **Invalid API Key**: Ensure your ScrapeOps API key is valid and has remaining credits.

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

This repository provides multiple implementations for scraping Etsy Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Playwright - Product Data](./node/playwright/product_data/README.md)
- [Puppeteer - Product Data](./node/puppeteer/product_data/README.md)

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
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/etsy_scraper_product_data_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.