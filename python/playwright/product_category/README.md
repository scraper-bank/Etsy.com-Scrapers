# Etsy Product Category Scraper - Playwright (Python)

This powerful Python scraper is designed to extract comprehensive product listing data from Etsy category pages using the Playwright framework. It features robust data extraction capabilities, including product details, pagination handling, and breadcrumb navigation, while leveraging ScrapeOps for enhanced anti-bot bypass and proxy management. This tool is ideal for market research, price monitoring, and competitive analysis on Etsy's diverse marketplace.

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

- **appliedFilters (array)**: List of currently active filters on the category page.
- **bannerImage (string/null)**: URL of the category header banner image.
- **breadcrumbs (array)**: Hierarchical navigation path (names and URLs) leading to the current category.
- **categoryId (string)**: Unique identifier for the category (e.g., "art-and-collectibles").
- **categoryName (string)**: Human-readable name of the category.
- **categoryUrl (string)**: The full URL of the scraped category page.
- **description (string)**: SEO or marketing description of the category.
- **pagination (object)**: Details including current page, next/prev page URLs, and total results count.
- **products (array)**: List of product objects containing:
    - Product Name (string)
    - Price and Pre-discount Price (numbers)
    - Currency (string)
    - Product ID (string)
    - Ratings and Review counts (numbers)
    - Product URL and Image URL (strings)
    - Badges (isSponsored, isPrime)
- **subcategories (array)**: List of nested subcategories found within the current page.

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
cd python/playwright/product_category
```

2. Edit the URLs in `scraper/etsy_scraper_product_category_v1.py`:

```python
# In etsy_scraper_product_category_v1.py
url = "https://www.etsy.com/c/art-and-collectibles"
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
- `https://www.etsy.com/in-en/c/[category-slug]?ref=[query-params]`
- `http://residential-proxy.scrapeops.io:8181` (Proxy testing endpoint)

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
| `appliedFilters` | array | Array of filter objects currently applied to the view |
| `bannerImage` | null | URL of the category banner image if available |
| `breadcrumbs` | array | Array of objects containing 'name' and 'url' |
| `categoryId` | string | The slug or ID of the category |
| `categoryName` | string | The display name of the Etsy category |
| `categoryUrl` | string | The canonical URL of the category |
| `description` | string | The descriptive text for the category |
| `pagination` | object | Object containing currentPage, nextPageUrl, and totalResults |
| `products` | array | Array of objects representing individual product listings |
| `subcategories` | array | Array of nested category links and names |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items showing active search refinements.
- **bannerImage** (null): Usually null unless a specific hero banner is detected on the page.
- **breadcrumbs** (array): Contains a list of object items representing the site hierarchy.
- **categoryId** (string): e.g., "art-and-collectibles".
- **categoryName** (string): e.g., "Art & Collectibles".
- **categoryUrl** (string): The full absolute URL of the page.
- **description** (string): SEO description of the Etsy category.
- **pagination** (object): Includes `totalPages` and `totalResults` to track scraping progress.
- **products** (array): List of products including IDs, prices, and ratings.
- **subcategories** (array): Links to deeper sub-niches within the current category.

### Field Details
The `products` array contains nested objects with `preDiscountPrice` (original price) and `price` (current selling price), allowing for discount percentage calculations.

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

This scraper uses **Playwright** for browser automation and **BeautifulSoup** for parsing the resulting HTML. 
1. **Navigation**: The scraper launches a headless browser and navigates to the specified Etsy category URL.
2. **Stealth**: It utilizes `playwright-stealth` to mimic real user behavior and reduce detection.
3. **Extraction**: Once the page is loaded, the script captures the HTML and uses CSS selectors/Regex to extract product metadata, pricing, and pagination links.
4. **Data Cleaning**: Prices are cleaned of currency symbols, and relative URLs are converted to absolute URLs.
5. **Storage**: Data is validated against a `ScrapedData` dataclass and appended to a JSONL file via a `DataPipeline` to prevent memory bloat and handle duplicates.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, increase the `timeout` parameter in the Playwright `goto` function.
- **Missing Data**: Etsy frequently updates its DOM. If fields return null, check if the CSS selectors in the extraction logic match the current site structure.
- **IP Blocks**: If you encounter 403 Forbidden errors, ensure your ScrapeOps API key is active and that you are using the residential proxy configuration.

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
- [Selenium - Product Category](./python/selenium/product_category/README.md)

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