# Etsy Product Data Scraper - Playwright (Python)

This powerful Etsy Product Data scraper utilizes the Playwright framework in Python to extract comprehensive product information directly from Etsy listing pages. It features built-in support for ScrapeOps residential proxies to bypass anti-bot protections, ensuring reliable data extraction for competitive analysis, price monitoring, and product research.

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

- **Product Identity**: Product name, unique Product ID (SKU), and full listing URL.
- **Pricing & Availability**: Current price (number), pre-discount price, currency (USD), and stock status.
- **Ratings & Reviews**: Aggregate rating (value, count, best/worst) and individual review data.
- **Media**: High-resolution image gallery (URLs and alt text) and video links.
- **Seller Information**: Detailed seller/shop metadata.
- **Product Details**: Full description (text), category breadcrumbs, brand name, and product features.
- **Specifications**: Technical specifications and serial numbers where available.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install playwright beautifulsoup4
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/playwright/product_data
```

2. Edit the URLs in `scraper/etsy_scraper_product_data_v1.py`:

```python
# In etsy_scraper_product_data_v1.py
url = "https://www.etsy.com/listing/4384524552/couple-portrait-doll-custom-couple-doll"
```

3. Run the scraper:

```bash
python etsy_scraper_product_data_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Etsy_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- Product Listing URLs: `https://www.etsy.com/listing/{PRODUCT_ID}/{SLUG}`
- Regional Listing URLs: `https://www.etsy.com/in-en/listing/{PRODUCT_ID}/{SLUG}`
- Shortened URLs and proxy-wrapped URLs for testing.

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
proxy_url = f"https://proxy.scrapeops.io/v1/?api_key={API_KEY}"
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
| `aggregateRating` | object | Object containing nested fields (ratingValue, reviewCount, etc.) |
| `availability` | string | Availability status (e.g., "in_stock") |
| `brand` | string | The brand or shop name |
| `category` | string | Full category breadcrumb path |
| `currency` | string | Three-letter currency code (e.g., USD) |
| `description` | string | Full product description text |
| `features` | array | Array of strings highlighting key product features |
| `images` | array | Array of objects containing image URLs and alt text |
| `name` | string | The title/name of the product |
| `preDiscountPrice` | number | Original price before any sales/discounts |
| `price` | number | Current selling price |
| `productId` | string | Unique Etsy listing identifier |
| `reviews` | array | Array of objects containing individual user reviews |
| `seller` | object | Object containing nested shop and seller details |
| `serialNumbers` | array | Array of objects for specific identification numbers |
| `specifications` | array | Array of objects containing technical attributes |
| `url` | string | The canonical URL of the scraped product |
| `videos` | array | List of video URLs associated with the product |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `ratingValue`, `reviewCount`, `bestRating`, and `worstRating`.
- **availability** (string): Current stock status, typically "in_stock".
- **brand** (string): The name of the Etsy shop (e.g., Handmadecraftbynang).
- **category** (string): Hierarchical path (e.g., Toys & Games > Toys > Stuffed Animals).
- **currency** (string): The currency used for pricing (e.g., USD).
- **description** (string): The full text found in the product details section.
- **features** (array): List of specific attributes like "Handmade" or materials used.
- **images** (array): List of objects, each with a `url` and `altText`.
- **name** (string): The full title of the listing.
- **preDiscountPrice** (number): The numeric value of the price before discounts.
- **price** (number): The numeric value of the current price.
- **productId** (string): The unique numeric ID associated with the Etsy listing.
- **reviews** (array): List of review objects including ratings and comments.
- **seller** (object): Details about the shop owner and shop policies.
- **serialNumbers** (array): Specific identifiers if provided by the seller.
- **specifications** (array): Key-value pairs of technical product specs.
- **url** (string): The direct link to the product page.
- **videos** (array): List of video assets found on the page.

### Field Details
- **Images**: Nested objects provide high-resolution URLs suitable for image processing.
- **Reviews**: If present, this array captures the most recent feedback left by customers.
- **Seller**: Includes shop name and potentially shop rating data.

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

This scraper uses **Playwright** for browser automation to navigate Etsy listing pages.
- **Navigation**: It opens a headless browser instance and navigates to the provided Etsy URL.
- **Stealth**: It utilizes `playwright-stealth` to hide automation signatures and mimic real user behavior.
- **Extraction**: Data is extracted using a combination of CSS selectors and JSON-LD parsing (where available) to ensure high data accuracy.
- **Processing**: The `DataPipeline` class handles de-duplication (using `productId`) and saves the results incrementally to a JSONL file.
- **Proxying**: All requests are routed through the ScrapeOps Residential Proxy gateway to minimize the risk of IP bans.

## Error Handling & Troubleshooting

- **Selector Failures**: If Etsy updates their UI, selectors may break. Check the logs for "Extraction failed" messages.
- **Timeouts**: If pages load slowly, increase the `timeout` parameter in the Playwright `goto` or `wait_for_selector` calls.
- **Duplicate Items**: The scraper tracks `productId` and will skip items already processed in the current session.

### Debugging

Enable detailed logging:

```python
# Enable debug logging
import logging
logging.basicConfig(level=logging.DEBUG)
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
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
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
- **Scraper Code**: See `scraper/etsy_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.