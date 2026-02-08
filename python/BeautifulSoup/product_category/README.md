# Etsy Product Category Scraper - BeautifulSoup (Python)

This powerful Etsy Product Category scraper allows you to efficiently extract comprehensive product listings and category metadata from Etsy using Python and BeautifulSoup. Designed for scalability, it leverages the ScrapeOps Proxy API to bypass anti-bot protections while capturing product details, pricing, ratings, and pagination data across entire category sections.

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

- **breadcrumbs (array)**: The navigational path of the category (e.g., Etsy > Art & Collectibles).
- **categoryName**: The name of the current category (string).
- **categoryUrl**: The direct canonical link to the category page (string).
- **description**: The category's SEO or header description text (string).
- **pagination (object)**: Details including `currentPage`, `nextPageUrl`, and `totalResults` (number/string).
- **products (array)**: List of items containing:
    - Product name (string)
    - Price and Pre-discount price (number)
    - Currency (string)
    - Product ID (string)
    - Image URL (string)
    - Rating and Review Count (number)
    - Seller/Brand name (string)
    - Availability and Sponsored status (boolean/string)
- **subcategories (array)**: Links and names for related child categories (array).

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install -r requirements.txt
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/beautifulsoup/product_category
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

- `https://www.etsy.com/c/[category-name]`
- `https://www.etsy.com/in-en/c/[category-name]?ref=[query-params]`
- `https://www.etsy.com/[sub-category-path]`

Examples:
- `https://www.etsy.com/c/art-and-collectibles`
- `https://www.etsy.com/in-en/c/art-and-collectibles?ref=catnav-66`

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
| `breadcrumbs` | array | Array of objects containing category hierarchy names and URLs |
| `categoryName` | string | The display name of the current category |
| `categoryUrl` | string | The full URL of the category being scraped |
| `description` | string | Summary text describing the category |
| `pagination` | object | Object containing currentPage, nextPageUrl, totalPages, and totalResults |
| `products` | array | Array of objects representing individual product listings |
| `subcategories` | array | Array of links to nested sub-categories |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of object items showing the path from the homepage to the current category.
- **categoryName** (string): Example: "Art & Collectibles".
- **categoryUrl** (string): The absolute URL of the page.
- **description** (string): Truncated text content found in the category header.
- **pagination** (object): Contains nested data such as `totalResults` and `nextPageUrl`.
- **products** (array): Contains a list of product objects including `productId`, `price`, and `rating`.
- **subcategories** (array): Contains a list of related sub-category links and names.

### Field Details
- **Products Array**: Each item includes `isSponsored` (boolean) to distinguish ads from organic results, and `preDiscountPrice` to track sales.
- **Pagination**: `totalPages` may be null if the site uses infinite scroll or hidden pagination counts, but `nextPageUrl` is captured for crawling.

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

The scraper follows a structured pipeline to extract data:
1. **Request Generation**: It constructs a request to the Etsy category URL, routing it through the ScrapeOps Proxy API to avoid IP blocks.
2. **HTML Parsing**: Using `BeautifulSoup`, the scraper searches for specific CSS selectors and data attributes that Etsy uses to define product cards and category headers.
3. **Data Normalization**: Functions like `detect_currency` and `make_absolute_url` clean the raw HTML data into structured formats (e.g., converting relative URLs to absolute ones).
4. **Pagination**: The scraper identifies the "Next" page link to allow for multi-page crawling via the `pagination` object.
5. **Storage**: Data is processed through a `DataPipeline` class which checks for duplicates and saves results line-by-line into a JSONL file.

## Error Handling & Troubleshooting

- **Connection Errors**: If the scraper cannot connect, verify your ScrapeOps API key and internet connection.
- **Empty Results**: Etsy frequently changes its HTML structure. If no products are found, check if the CSS selectors in the code need updating.
- **Rate Limiting**: If you receive 429 errors, increase the retry delay or reduce the number of concurrent threads in `ThreadPoolExecutor`.
- **Duplicate Prevention**: The `DataPipeline` class uses a set to track `categoryUrl` + `product_count` to avoid saving the same page twice in a single run.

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

- [Playwright - Product Category](./python/playwright/product_category/README.md)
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

The scraper supports concurrent requests using `ThreadPoolExecutor`. See the scraper code for configuration options.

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