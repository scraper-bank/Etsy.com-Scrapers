# Etsy Product Data Scraper - Playwright (Node.js)

This high-performance Node.js scraper leverages Playwright and ScrapeOps to efficiently extract comprehensive product information from Etsy. It features stealth browser automation, residential proxy integration, and robust data extraction to handle complex product pages and anti-bot measures seamlessly.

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

- **Product Identity**: Name (string), Product ID (string), and URL (string)
- **Pricing**: Current Price (number), Pre-discount Price (number), and Currency (string)
- **Brand & Seller**: Brand name (string) and detailed Seller information (object)
- **Ratings**: Aggregate Rating (object) including rating value and review count
- **Inventory**: Availability status (string)
- **Media**: Images (array of objects with URLs and alt text) and Videos (array)
- **Metadata**: Category hierarchy (string), Product Description (string), and Features (array of strings)
- **Technical Specs**: Specifications (array) and Serial Numbers (array)
- **Social Proof**: Detailed Reviews (array of objects)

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
cd node/playwright/product_data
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

- `https://www.etsy.com/listing/*` (Standard product pages)
- `https://www.etsy.com/in-en/listing/*` (Localized product pages)
- `https://www.etsy.com` (Main domain entry points)

Example URL: `https://www.etsy.com/listing/4384524552/couple-portrait-doll-custom-couple-doll`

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

- **aggregateRating** (object): Contains nested data such as ratingValue and reviewCount
- **availability** (string): Current stock status (e.g., in_stock)
- **brand** (string): The brand or shop name (e.g., Handmadecraftbynang)
- **category** (string): Breadcrumb path (e.g., Toys & Games < Toys < Amigurumi)
- **currency** (string): Three-letter currency code (e.g., USD)
- **description** (string): Full text content of the product description
- **features** (array): List of key highlights (e.g., "Materials: Wool")
- **images** (array): List of image objects containing `url` and `alt_text`
- **name** (string): The full title of the product
- **preDiscountPrice** (number): The original price before any sales
- **price** (number): The current selling price
- **productId** (string): Etsy's unique identifier for the listing
- **reviews** (array): List of individual customer review objects
- **seller** (object): Detailed information about the shop owner
- **serialNumbers** (array): List of identifying numbers if available
- **specifications** (array): Technical details or product variations
- **url** (string): The canonical URL of the scraped product
- **videos** (array): List of product video links if present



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

This scraper uses **Playwright** with the **Stealth Plugin** to emulate a real user browsing Etsy. 

1. **Initialization**: The script sets up a Playwright browser instance using `playwright-extra` to apply stealth configurations that bypass common bot detection.
2. **Navigation**: It navigates to the provided Etsy product URL, utilizing ScrapeOps Residential Proxies to mask the scraper's origin.
3. **Extraction**: Once the page loads, the full HTML is passed to **Cheerio**. The `extractData` function uses CSS selectors to parse product details, prices, images, and reviews from the DOM.
4. **Data Processing**: The `DataPipeline` class ensures that no duplicate items are saved and handles the writing of extracted data into a JSONL file.
5. **Persistence**: Data is saved line-by-line to ensure stability even if the process is interrupted.

## Error Handling & Troubleshooting

- **Timeout Errors**: Etsy pages can be heavy. The `CONFIG.timeout` is set to 180 seconds to allow for slow loads.
- **Selector Failures**: If Etsy updates their UI, some fields might return null. Check the `extractData` function and update CSS selectors accordingly.
- **Proxy Issues**: Ensure your ScrapeOps API key is active and has remaining credits if requests are being blocked with 403 errors.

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