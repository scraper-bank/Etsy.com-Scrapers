# Etsy Product Data Scraper - Puppeteer (Node.js)

This industrial-grade Etsy scraper allows you to extract detailed product information including pricing, reviews, seller details, and specifications. Built with Node.js and Puppeteer, it features stealth integration and ScrapeOps proxy support to navigate Etsy's anti-bot protections effectively.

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

- **Product Identity**: Name, Product ID, and canonical URL.
- **Pricing & Availability**: Current price, pre-discount price, currency, and stock status.
- **Media**: Full-resolution image arrays (with alt text) and video links.
- **Ratings & Reviews**: Aggregate rating values, review counts, and detailed review objects.
- **Seller Information**: Seller name and related metadata.
- **Product Details**: Full description, category hierarchy, brand, and feature lists.
- **Technical Specs**: Product specifications and serial numbers.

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
cd node/puppeteer/product_data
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

- `https://www.etsy.com`
- `https://www.etsy.com/listing/[PRODUCT_ID]/[PRODUCT_SLUG]`
- `https://www.etsy.com/[REGION]/listing/[PRODUCT_ID]/[PRODUCT_SLUG]`

**Example valid URL:**
`https://www.etsy.com/in-en/listing/4384524552/couple-portrait-doll-custom-couple-doll?ls=s&ga_order=most_relevant`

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
| `aggregateRating` | object | Object containing nested fields |
| `availability` | string | String value |
| `brand` | string | String value |
| `category` | string | String value |
| `currency` | string | String value |
| `description` | string | String value |
| `features` | array | Array of strings |
| `images` | array | Array of objects |
| `name` | string | String value |
| `preDiscountPrice` | number | Numeric value |
| `price` | number | Numeric value |
| `productId` | string | String value |
| `reviews` | array | Array of objects |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array of objects |
| `specifications` | array | Array of objects |
| `url` | string | String value |
| `videos` | array | Array |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `ratingValue` and `reviewCount`.
- **availability** (string): Stock status (e.g., "in_stock").
- **brand** (string): The brand or shop name of the creator.
- **category** (string): Breadcrumb path (e.g., Toys & Games > Toys).
- **currency** (string): Three-letter currency code (e.g., USD).
- **description** (string): Full product description text.
- **features** (array): List of specific product features or materials.
- **images** (array): List of image objects containing `url` and `altText`.
- **name** (string): The full title of the product.
- **preDiscountPrice** (number): The original price before any sales.
- **price** (number): The current selling price.
- **productId** (string): Etsy's unique identifier for the listing.
- **reviews** (array): List of individual customer review objects.
- **seller** (object): Details about the shop/seller.
- **serialNumbers** (array): Identification numbers if available.
- **specifications** (array): Technical details or dimensions.
- **url** (string): The source URL of the scraped product.
- **videos** (array): Links to product videos.

### Field Details
- **Images Array**: Each item is an object: `{ "url": "string", "altText": "string" }`.
- **Aggregate Rating**: Includes `bestRating` (usually 5) and `worstRating` (usually 1).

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

The scraper uses **Puppeteer** with the **Stealth Plugin** to launch a headless browser instance that mimics human behavior. 

1. **Navigation**: It navigates to the provided Etsy product URL using ScrapeOps Residential Proxies to mask the scraper's origin.
2. **Extraction**: Once the page loads, the content is passed to **Cheerio**. Cheerio is used to parse the HTML DOM efficiently, selecting elements like the product title, price, and description using CSS selectors.
3. **Data Processing**: The `DataPipeline` class checks for duplicate items to ensure data integrity.
4. **Storage**: Extracted data is formatted as a JSON object and appended to a `.jsonl` file in real-time, preventing data loss during long-running tasks.

## Error Handling & Troubleshooting

If the scraper fails to extract data, check the following:
- **Selectors**: Etsy frequently updates its DOM structure. If fields are returning `null`, inspect the page and update the selectors in `extractData`.
- **Timeouts**: For slow-loading pages, increase the `CONFIG.timeout` value.
- **Proxy Issues**: Ensure your ScrapeOps API key is active and has remaining credits.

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

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
- [Playwright - Product Data](./node/playwright/product_data/README.md)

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