# Etsy Product Search Scraper - Playwright (Python)

This powerful Etsy Product Search scraper is built using Python and the Playwright framework to efficiently extract search results. It features advanced data extraction capabilities, including support for sponsored products, pagination, and detailed product metadata, while leveraging ScrapeOps for enhanced anti-bot bypass.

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

- **Breadcrumbs**: Navigation path for the current search context.
- **Pagination Details**: Current page, next/previous page URLs, and availability of more results.
- **Product Information**: Detailed list including Product Name (string), Product ID (string), and Price (number).
- **Ratings & Reviews**: Aggregate rating values, review counts, and best/worst rating scales.
- **Seller Data**: Shop name (string), shop rating (number), and shop URL.
- **Images**: Array of image URLs with associated alt text.
- **Badges & Promotions**: Special labels like "High craftsmanship" and discount details (percentage/type).
- **Shipping Info**: Free shipping status, estimated delivery, and shipping costs.
- **Search Metadata**: Contextual information regarding the search query.
- **Related Searches**: Array of suggested search terms and links.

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
cd python/playwright/product_search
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
- `https://www.etsy.com/in-en/search?q=gift&page=2`
- `https://www.etsy.com/in-en/search?q=gift`
- `https://www.etsy.com/in-en/search?q=gift&ref=search_bar`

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
| `breadcrumbs` | null | Navigation path (currently null in search views) |
| `pagination` | object | Object containing pagination state (currentPage, hasNextPage, etc.) |
| `products` | array | Array of objects containing detailed product listings |
| `recommendations` | null | Recommended items based on search |
| `relatedSearches` | array | Array of objects containing related search keywords and URLs |
| `searchMetadata` | object | Object containing search-specific metadata |
| `sponsoredProducts` | array | Array of products marked as sponsored or ads |

### Field Descriptions

- **breadcrumbs** (null): Placeholder for category path navigation.
- **pagination** (object): Contains nested data like `currentPage` (number) and `nextPageUrl` (string).
- **products** (array): Contains a list of object items representing individual search results.
- **recommendations** (null): Placeholder for suggested items.
- **relatedSearches** (array): Contains a list of object items for expanding search queries.
- **searchMetadata** (object): Contains metadata about the query execution.
- **sponsoredProducts** (array): Contains a list of items that are paid advertisements.

### Field Details
The `products` array includes nested objects for `aggregateRating` (numbers), `seller` (object with name and rating), and `shipping` (object with boolean flags and costs).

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

This scraper uses **Playwright** to launch a headless browser and navigate to Etsy search result pages. It utilizes `stealth_async` to minimize detection by modifying browser fingerprints. Once the page is loaded, the scraper executes custom extraction logic to parse the HTML structure into structured `ScrapedData` dataclasses. The data is then processed through a `DataPipeline` which handles de-duplication and saves the results into a JSONL file format.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, increase the `timeout` settings in the Playwright `goto` function.
- **Empty Results**: This usually happens if selectors have changed. Check if Etsy has updated their class names.
- **Blocked Requests**: Ensure your ScrapeOps API key is valid and that you are using the residential proxy configuration provided in the code.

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
- [Selenium - Product Search](./python/selenium/product_search/README.md)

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
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/etsy_scraper_product_search_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.