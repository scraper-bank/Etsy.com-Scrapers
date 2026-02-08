# Etsy Product Category Scraper - Selenium (Python)

This powerful Python-based scraper is designed to extract comprehensive product listings and category metadata from Etsy category pages using Selenium. By leveraging Selenium Wire and Undetected Chromedriver, it effectively navigates Etsy's dynamic content while integrating with ScrapeOps Residential Proxies to handle anti-bot protections and ensure reliable data collection at scale.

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

- **appliedFilters (array)**: List of active filters applied to the current category view.
- **bannerImage (string)**: URL of the category header or banner image.
- **breadcrumbs (array)**: Navigation path leading to the current category, including names and URLs.
- **categoryId (string)**: The unique numerical identifier for the Etsy category.
- **categoryName (string)**: The display name of the category (e.g., "Art & Collectibles").
- **categoryUrl (string)**: The canonical URL of the category page.
- **description (string)**: The SEO or marketing description of the category.
- **pagination (object)**: Details about the current page, next/previous page URLs, and total result counts.
- **products (array)**: List of product items containing:
    - Product name, ID, and URL
    - Price, pre-discount price, and currency
    - Ratings and review counts
    - Brand/Seller name
    - Image URLs and availability status
- **subcategories (array)**: List of related sub-categories with their names and URLs.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 selenium-wire undetected-chromedriver
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_category
```

2. Edit the URLs in `scraper/etsy_scraper_product_category_v1.py`:

```python
# In etsy_scraper_product_category_v1.py
url = "https://www.etsy.com/in-en/c/art-and-collectibles"
```

3. Run the scraper:

```bash
python etsy_scraper_product_category_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Etsy_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.etsy.com/c/[category-slug]`
- `https://www.etsy.com/[language-code]/c/[category-slug]`
- `https://www.etsy.com/in-en/c/art-and-collectibles?ref=catnav-66`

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
| `appliedFilters` | array | Array of strings representing active search filters |
| `bannerImage` | string | URL of the category banner image (null if not present) |
| `breadcrumbs` | array | Array of objects containing `name` and `url` |
| `categoryId` | string | Unique Etsy internal category identifier |
| `categoryName` | string | Human-readable name of the category |
| `categoryUrl` | string | Full URL of the scraped category |
| `description` | string | Short text description of the category |
| `pagination` | object | Object containing `currentPage`, `nextPageUrl`, and `totalResults` |
| `products` | array | Array of objects containing detailed product data |
| `subcategories` | array | Array of objects containing nested category links |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (null): The hero image URL found at the top of the category page.
- **breadcrumbs** (array): Contains a list of object items representing the site hierarchy.
- **categoryId** (string): e.g., "66" for Art & Collectibles.
- **categoryName** (string): The name of the category as displayed on the page.
- **categoryUrl** (string): The full absolute URL of the category.
- **description** (string): Marketing text describing the category contents.
- **pagination** (object): Contains nested data regarding page numbers and result counts.
- **products** (array): Contains a list of individual product objects found in the listing grid.
- **subcategories** (array): Contains a list of links to more specific sub-categories.

### Field Details
The `products` array includes objects with `productId`, `price`, `currency`, `rating`, and `isSponsored` status. The `pagination` object includes `totalResults` which is an integer representing the total items available in that category.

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

The scraper uses **Selenium** with **Undetected Chromedriver** to mimic a real user session, which is essential for Etsy as it heavily relies on JavaScript for rendering product grids. 

1. **Initialization**: It sets up a WebDriver instance configured with ScrapeOps Residential Proxies via Selenium Wire.
2. **Navigation**: The scraper visits the provided Category URL and waits for specific elements (like product cards) to load using `WebDriverWait`.
3. **Extraction**: It uses a combination of Selenium's `find_elements` and BeautifulSoup for fast HTML parsing of the page source once the DOM is ready.
4. **Data Processing**: Currency detection and absolute URL conversion are handled via utility functions.
5. **Concurrency**: It utilizes `ThreadPoolExecutor` to handle multiple pages or categories simultaneously if configured.
6. **Storage**: Data is serialized into a `ScrapedData` dataclass and saved in JSONL format for durability.

## Error Handling & Troubleshooting

- **TimeoutErrors**: If the page fails to load, ensure your `API_KEY` is valid and the category URL is correct.
- **Selector Failures**: Etsy frequently updates its class names. If data is missing, check if the CSS selectors in the code match the current site structure.
- **Rate Limiting**: If you receive 429 errors, increase the sleep timers between requests or check your ScrapeOps dashboard for usage limits.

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

This repository provides multiple implementations for scraping Etsy Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Playwright - Product Category](./node/playwright/product_category/README.md)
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
- **Scraper Code**: See `scraper/etsy_scraper_product_category_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.