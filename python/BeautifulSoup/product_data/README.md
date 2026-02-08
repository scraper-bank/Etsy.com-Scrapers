# Etsy Product Data Scraper - BeautifulSoup (Python)

This powerful Python scraper is designed to extract comprehensive product information from Etsy listings using BeautifulSoup and the ScrapeOps Proxy API. It efficiently captures detailed product metadata, pricing, seller information, and customer reviews, providing a robust solution for e-market research and competitive analysis.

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
- **Pricing & Availability**: Current Price (number), Pre-discount Price (number), Currency (string), and Stock Availability (string)
- **Brand & Seller Info**: Brand name (string) and detailed Seller metadata (object)
- **Media**: High-resolution Images (array of objects) and Video content (array)
- **Product Details**: Full Description (string), Category hierarchy (string), Features (array), and Specifications (array)
- **Ratings & Reviews**: Aggregate Rating (object with best, worst, and average values) and individual Review data (array)
- **Identifiers**: Serial Numbers or specific variant IDs (array)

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
cd python/beautifulsoup/product_data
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

- `https://www.etsy.com/listing/[ITEM_ID]/[ITEM_NAME]`
- `https://www.etsy.com/[REGION]/listing/[ITEM_ID]/[ITEM_NAME]`
- `https://proxy.scrapeops.io/v1/?` (Proxy-wrapped URLs)

Example: `https://www.etsy.com/in-en/listing/4384524552/couple-portrait-doll-custom-couple-doll`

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
| `aggregateRating` | object | Object containing nested rating values and review counts |
| `availability` | string | Current stock status (e.g., "in_stock") |
| `brand` | string | The brand or shop name associated with the product |
| `category` | string | Breadcrumb category path |
| `currency` | string | ISO currency code (e.g., "USD") |
| `description` | string | Full text description of the product |
| `features` | array | Array of key product feature strings |
| `images` | array | Array of objects containing image URLs and alt text |
| `name` | string | The title of the product listing |
| `preDiscountPrice` | number | Original price before any sales/discounts |
| `price` | number | Current selling price |
| `productId` | string | Unique Etsy internal product identifier |
| `reviews` | array | Array of individual customer review objects |
| `seller` | object | Object containing shop name and seller-specific details |
| `serialNumbers` | array | List of serial or identification numbers |
| `specifications` | array | Technical specifications and attributes |
| `url` | string | The canonical URL of the product page |
| `videos` | array | List of video assets associated with the listing |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `ratingValue` and `reviewCount`.
- **availability** (string): Standardized status such as `in_stock`.
- **brand** (string): Name of the creator or shop, e.g., "Handmadecraftbynang".
- **category** (string): Full hierarchy, e.g., "Toys & Games > Toys > Stuffed Animals & Plushies".
- **currency** (string): 3-letter currency code, e.g., "USD".
- **description** (string): The complete product description text.
- **features** (array): Contains a list of string items like materials or design credits.
- **images** (array): Contains a list of object items with `url` and `alt_text`.
- **name** (string): The full title of the listing.
- **preDiscountPrice** (number): The numeric value of the price before discount.
- **price** (number): The final numeric price.
- **productId** (string): Unique identifier, e.g., "4384524552".
- **reviews** (array): Contains a list of individual user review objects.
- **seller** (object): Detailed information about the Etsy shop.
- **serialNumbers** (array): Specific manufacturing or inventory numbers.
- **specifications** (array): Detailed product attributes (size, color, etc.).
- **url** (string): The direct link to the Etsy listing.
- **videos** (array): List of video URLs if available.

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

This scraper utilizes **Python** with the **BeautifulSoup** library for parsing and **Requests** for network communication. 

1. **Navigation**: The scraper accepts a list of Etsy product URLs. It routes these requests through the ScrapeOps Proxy API to bypass geographical restrictions and IP-based rate limits.
2. **Extraction**: It primarily targets `application/ld+json` scripts embedded in the HTML. This is a reliable method as Etsy provides structured data for SEO, which contains most of the required product fields in a clean JSON format.
3. **Parsing**: For data not found in the JSON-LD (like specific features or seller details), BeautifulSoup is used to traverse the DOM and extract specific HTML elements using CSS selectors and regex patterns.
4. **Processing**: It includes utility functions like `detect_currency` to normalize currency codes and `strip_html` to clean up description text.
5. **Persistence**: The data is validated using a Python `dataclass` and saved in JSONL format, ensuring each entry is structured and consistent.

## Error Handling & Troubleshooting

### Troubleshooting
- **Empty Results**: Check if the ScrapeOps API key is active. Etsy frequently updates its HTML structure; if selectors fail, verify the listing page layout.
- **Rate Limiting**: If you receive 429 errors, increase the timeout between requests or check your ScrapeOps dashboard for usage limits.
- **Missing Fields**: Some Etsy sellers do not provide all information (like pre-discount prices or videos). The scraper handles these as `null` or empty lists.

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

- [Playwright - Product Data](./python/playwright/product_data/README.md)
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
- **Framework Documentation**: [BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/etsy_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.