# Etsy Product Data Scraper - Selenium (Python)

This powerful Python scraper allows you to extract comprehensive product information from Etsy using the Selenium framework. Designed for reliability, it utilizes undetected-chromedriver and ScrapeOps residential proxies to navigate Etsy's anti-bot protections while capturing deep product details, pricing, and seller information.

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

- **Product Identity**: Product name, ID, and canonical URL
- **Pricing & Availability**: Current price (number), pre-discount price, currency, and stock status
- **Media**: Product images (array of URLs and alt text) and video content
- **Ratings & Reviews**: Aggregate rating (value, count, best/worst) and detailed review lists
- **Seller Information**: Brand name and detailed seller metadata
- **Product Details**: Full description (string), category hierarchy, and unique features
- **Specifications**: Technical specifications and serial numbers/SKUs

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 undetected-chromedriver selenium-wire
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_data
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

- Individual Listing URLs: `https://www.etsy.com/listing/{PRODUCT_ID}/{SLUG}`
- Regional Listing URLs: `https://www.etsy.com/in-en/listing/{PRODUCT_ID}/{SLUG}`
- Shortened Etsy URLs and promotional listing links.

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
PROXY_CONFIG = {
    'proxy': {
        'http': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'https': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'no_proxy': 'localhost:127.0.0.1'
    }
}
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
| `availability` | string | Stock availability status |
| `brand` | string | The brand or shop name |
| `category` | string | Full breadcrumb category path |
| `currency` | string | The currency code (e.g., USD) |
| `description` | string | Full product description text |
| `features` | array | Array of strings highlighting key product features |
| `images` | array | Array of objects containing image URLs and alt text |
| `name` | string | The title of the product |
| `preDiscountPrice` | number | Original price before any discounts |
| `price` | number | Current selling price |
| `productId` | string | Unique Etsy product identifier |
| `reviews` | array | List of customer review objects |
| `seller` | object | Detailed seller information |
| `serialNumbers` | array | List of product identifiers or SKUs |
| `specifications` | array | Technical details and attributes |
| `url` | string | Canonical product URL |
| `videos` | array | List of video media items |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `ratingValue` (e.g., 4.8) and `reviewCount`.
- **availability** (string): Current stock status, typically "in_stock".
- **brand** (string): The name of the Etsy shop (e.g., "Handmadecraftbynang").
- **category** (string): The full breadcrumb path (e.g., "Toys & Games < Toys < ...").
- **currency** (string): The currency used for the price (e.g., "USD").
- **description** (string): The full text of the product listing description.
- **features** (array): Key highlights such as "Handmade" or materials used.
- **images** (array): List of objects containing `url` and `altText`.
- **name** (string): The main product title.
- **preDiscountPrice** (number): The original numeric price if a sale is active.
- **price** (number): The current numeric price.
- **productId** (string): The unique numeric ID for the listing.
- **reviews** (array): Individual review objects from customers.
- **seller** (object): Metadata regarding the store owner.
- **serialNumbers** (array): Internal SKUs or variations.
- **specifications** (array): Specific item attributes.
- **url** (string): The direct link to the listing.
- **videos** (array): Any video assets found on the page.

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

This scraper uses **Selenium** combined with **undetected-chromedriver** to mimic a real user session. 
1. **Initialization**: It sets up a WebDriver instance with specific proxy settings via ScrapeOps.
2. **Navigation**: The scraper loads the Etsy product URL and waits for specific elements (like the price or title) to appear using `WebDriverWait`.
3. **Extraction**: It utilizes both Selenium selectors and BeautifulSoup to parse the page source. This hybrid approach allows for high-speed parsing once the JavaScript has finished rendering.
4. **Data Pipeline**: Extracted data is validated against a `ScrapedData` dataclass, ensuring consistency before being appended to a JSONL file.
5. **Concurrency**: It uses `ThreadPoolExecutor` to handle multiple URLs simultaneously, significantly increasing throughput.

## Error Handling & Troubleshooting

- **Timeout Errors**: If a page takes too long to load, the scraper catches `TimeoutException` and logs the failure.
- **Missing Elements**: Occasional layout changes are handled via `NoSuchElementException` gracefully, ensuring the scraper doesn't crash if one field is missing.
- **Duplicates**: The `DataPipeline` class maintains a set of `items_seen` to prevent duplicate data from being written to the output file.
- **Proxy Issues**: If the proxy connection fails, the scraper will log the error; ensure your ScrapeOps API key is active and has remaining credits.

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
- [Playwright - Product Data](./python/playwright/product_data/README.md)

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
- Start with minimal concurrency (e.g., 2-3 threads) for testing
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
- **Framework Documentation**: See Selenium and BeautifulSoup documentation
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/etsy_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.