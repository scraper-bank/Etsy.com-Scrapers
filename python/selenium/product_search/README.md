# Etsy Product Search Scraper - Selenium (Python)

This powerful Python scraper is designed to extract comprehensive search result data from Etsy using the Selenium framework and Undetected Chromedriver. It efficiently captures product listings, pricing, ratings, and seller information while utilizing ScrapeOps residential proxies to navigate Etsy's anti-bot protections.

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

- **Breadcrumbs**: Navigation path for the current search category.
- **Pagination Details**: Current page, total pages, and URLs for next/previous pages.
- **Product Information**: Product Name (string), Product ID (string), Description, and deep links.
- **Pricing Data**: Current Price (number), Pre-discount Price (number), and Currency (string).
- **Ratings & Reviews**: Aggregate rating value, review count, and best/worst rating scales.
- **Seller Details**: Shop Name and Seller Rating.
- **Media**: Product image URLs and associated alt text.
- **Search Metadata**: Contextual information regarding the search query.
- **Promotions & Badges**: Labels like "Popular now" and sponsored status indicators.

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
cd python/selenium/product_search
```

2. Edit the URLs in `scraper/etsy_scraper_product_search_v1.py`:

```python
# In etsy_scraper_product_search_v1.py
url = "https://www.etsy.com/in-en/search?q=gift"
```

3. Run the scraper:

```bash
python etsy_scraper_product_search_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Etsy_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.etsy.com/search?q=[QUERY]`
- `https://www.etsy.com/[REGION]/search?q=[QUERY]`
- `https://www.etsy.com/search?q=[QUERY]&ref=pagination&page=[PAGE_NUMBER]`

Example: `https://www.etsy.com/in-en/search?q=gift&ref=search_bar`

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
| `breadcrumbs` | null | Navigation hierarchy (if available) |
| `pagination` | object | Object containing page navigation state |
| `products` | array | Array of objects representing search result items |
| `recommendations` | object | Suggested products or categories |
| `relatedSearches` | array | List of similar search terms |
| `searchMetadata` | object | Metadata about the search execution |
| `sponsoredProducts` | array | List of paid advertisements on the page |

### Field Descriptions

- **breadcrumbs** (null): Currently reserved for future category path extraction.
- **pagination** (object): Contains `currentPage`, `hasNextPage`, and URLs for navigation.
- **products** (array): The main list of product items, including `name`, `price`, `productId`, and `seller` info.
- **recommendations** (object): Data regarding "You may also like" sections.
- **relatedSearches** (array): Alternative search queries suggested by Etsy.
- **searchMetadata** (object): Technical details about the search results count and filters.
- **sponsoredProducts** (array): Items specifically flagged as advertisements.

### Field Details
The `products` array contains nested objects:
- **aggregateRating**: Includes `ratingValue` (decimal) and `reviewCount` (integer).
- **images**: An array of objects with `url` and `altText`.
- **shipping**: Contains `freeShipping` (boolean) and estimated costs.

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

The scraper utilizes **Selenium** with **Undetected Chromedriver** to mimic a real user session, which is essential for bypassing Etsy's initial security checks. 

1. **Initialization**: It sets up a thread-local WebDriver instance configured with ScrapeOps residential proxies.
2. **Navigation**: The scraper navigates to the specified Etsy search URL and waits for the DOM to be fully populated using `WebDriverWait`.
3. **Extraction**: It uses a combination of Selenium selectors and BeautifulSoup to parse the page source. It specifically targets listing cards to extract product details, pricing, and shop information.
4. **Data Processing**: Extracted data is structured into a `ScrapedData` dataclass.
5. **Persistence**: The `DataPipeline` class handles deduplication (using Product IDs) and saves the results incrementally to a JSONL file to ensure data safety during long runs.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, the scraper will catch `TimeoutException` and attempt a retry.
- **Element Changes**: If Etsy updates its class names, the scraper logs a `NoSuchElementException`.
- **Proxy Issues**: If the connection fails, verify your ScrapeOps API key and balance.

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

This repository provides multiple implementations for scraping Etsy Product Search pages:

### Python Implementations

- [BeautifulSoup - Product Search](./python/BeautifulSoup/product_search/README.md)
- [Playwright - Product Search](./python/playwright/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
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

The scraper supports concurrent requests using `ThreadPoolExecutor`.

**Recommendations:**
- Start with minimal concurrency (2-3 threads) for testing.
- Gradually increase based on your ScrapeOps plan limits.
- Monitor for rate limiting or blocking.

### Output Format

Data is saved in JSONL format (one JSON object per line):
- Efficient for large datasets.
- Easy to process line-by-line.
- Can be imported into databases or data processing tools.

### Memory Usage

The scraper processes data incrementally:
- Products are written to file immediately after extraction.
- No need to load entire dataset into memory.

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings.
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard.
3. **Handle Errors Gracefully**: Implement proper error handling and logging.
4. **Validate URLs**: Ensure URLs are valid Etsy search pages before scraping.
5. **Update Selectors**: Etsy may change HTML structure; update selectors as needed.
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early.

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: [Selenium Python Docs](https://selenium-python.readthedocs.io/)
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/etsy_scraper_product_search_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.