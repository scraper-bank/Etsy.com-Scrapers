# Etsy Product Search Scraper - BeautifulSoup (Python)

This powerful Python scraper allows you to efficiently extract comprehensive product listings from Etsy search result pages. Utilizing the BeautifulSoup library and integrated with ScrapeOps for enhanced reliability, it captures detailed product metadata, pricing, ratings, and seller information to support your market research and data analysis needs.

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

- **breadcrumbs**: Navigation path for the current search category (null if general search).
- **pagination**: Current page, total pages, and URLs for next/previous pages.
- **products**: A detailed list of search results including:
    - Product Name (string)
    - Product ID (string/number)
    - Price and Pre-discount Price (number)
    - Currency (string)
    - Aggregate Ratings and Review Counts (object)
    - Seller Information (Name and Rating)
    - Image URLs and Alt Text (array)
    - Availability Status (string)
    - Badges like "Popular now" or "Sale" (array)
- **recommendations**: Suggested products based on the search.
- **relatedSearches**: Keywords and links for similar search terms.
- **searchMetadata**: Metadata regarding the search query and result count.
- **sponsoredProducts**: List of promoted items appearing in search results.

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
cd python/beautifulsoup/product_search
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

- `https://www.etsy.com`
- `https://www.etsy.com/in-en/search?q={query}`
- `https://proxy.scrapeops.io/v1/?`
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
| `breadcrumbs` | null | null value |
| `pagination` | object | Object containing nested fields |
| `products` | array | Array of objects |
| `recommendations` | object | Object containing nested fields |
| `relatedSearches` | array | Array of objects |
| `searchMetadata` | object | Object containing nested fields |
| `sponsoredProducts` | array | Array |

### Field Descriptions

- **breadcrumbs** (null): Currently returns null as search pages often lack standard breadcrumb structures.
- **pagination** (object): Contains `currentPage`, `hasNextPage`, `nextPageUrl`, and total page info.
- **products** (array): The main list of product objects found on the search page.
- **recommendations** (object): Data regarding "You may also like" sections.
- **relatedSearches** (array): List of related keyword suggestions provided by Etsy.
- **searchMetadata** (object): Contextual information about the search results.
- **sponsoredProducts** (array): List of items tagged as "Ad" or "Sponsored".

### Field Details
The `products` array contains objects with nested `aggregateRating` (including `ratingValue` and `reviewCount`) and `seller` information (including `name` and `rating`). Prices are extracted as floats to allow for numerical analysis.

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

This scraper uses **Python** with the **BeautifulSoup** library for parsing HTML. 
1. **Request Dispatch**: It sends HTTP requests to Etsy search URLs via the ScrapeOps Proxy API to bypass basic IP restrictions.
2. **HTML Parsing**: Once the HTML content is received, BeautifulSoup is used to locate specific CSS selectors and HTML tags containing product data.
3. **Data Structuring**: The scraper uses `dataclasses` to ensure data consistency. It extracts fields like price, product name, and ratings using helper functions like `detect_currency` and `strip_html`.
4. **Concurrency**: It utilizes `ThreadPoolExecutor` to handle multiple search pages simultaneously, significantly increasing throughput.
5. **Data Persistence**: Extracted items are passed through a `DataPipeline` that checks for duplicates and saves the results into a JSONL file.

## Error Handling & Troubleshooting

- **Connection Issues**: If the scraper fails to connect, verify your ScrapeOps API key and internet connection.
- **Empty Results**: Etsy occasionally changes its HTML structure. If no products are found, check if the CSS selectors in the code need updating.
- **Rate Limiting**: If you receive 429 errors, increase the delay between requests or check your ScrapeOps dashboard for usage limits.
- **Duplicate Data**: The `DataPipeline` class includes a hashing mechanism to prevent saving the same product set twice.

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

- [Playwright - Product Search](./python/playwright/product_search/README.md)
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