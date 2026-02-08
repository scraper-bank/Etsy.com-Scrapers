# Etsy Product Category Scraper - Cheerio (Node.js)

This Etsy Product Category scraper is a high-performance Node.js tool designed to extract comprehensive product listings and category metadata using Axios and Cheerio. It leverages the ScrapeOps Proxy API to bypass anti-bot protections while efficiently capturing product details, pricing, and pagination data from Etsy category pages.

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

- **Category Metadata**: Name, ID, Description, and Category URL
- **Product List**: A detailed array of products including:
    - Product Name (string)
    - Product ID (string)
    - Price and Pre-discount Price (numbers)
    - Currency (string)
    - Brand/Shop Name (string)
    - Product Image URL (string)
    - Availability Status (string)
    - Sponsored status (boolean)
- **Pagination**: Current page, total results, and next/previous page URLs
- **Navigation**: Full breadcrumb trail (array of objects)
- **Filters**: Currently applied category filters

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install cheerio axios
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/cheerio-axios/product_category
```

2. Edit the URLs in `scraper/etsy_scraper_product_category_v1.js`:

```javascript
// In etsy_scraper_product_category_v1.js
const url = "https://www.etsy.com/in-en/c/art-and-collectibles?ref=catnav-66";
```

3. Run the scraper:

```bash
node etsy_scraper_product_category_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Etsy_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.etsy.com/c/[category-name]`
- `https://www.etsy.com/in-en/c/[category-name]?ref=[ref-id]`
- `https://www.etsy.com/in-en/c/art-and-collectibles?ref=catnav-66`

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
| `aggregateRating` | null | null value |
| `appliedFilters` | array | Array of active filters |
| `availability` | string | Global availability status |
| `bannerImage` | null | Category banner image URL |
| `brand` | string | Brand name |
| `breadcrumbs` | array | Array of objects containing name and url |
| `category` | string | Category name |
| `categoryId` | string | Unique Etsy category ID |
| `categoryName` | string | Name of the category |
| `categoryUrl` | string | Canonical URL for the category |
| `currency` | string | Currency code (e.g., USD) |
| `description` | string | Category description text |
| `features` | array | Specific category features |
| `images` | array | Category level images |
| `name` | string | Display name |
| `pagination` | object | Object containing currentPage, nextPageUrl, totalResults, etc. |
| `preDiscountPrice` | null | null value |
| `price` | null | null value |
| `productId` | string | Product identifier |
| `products` | array | Array of product objects found in this category |
| `reviews` | array | Array of review data |
| `seller` | null | Seller information |
| `serialNumbers` | array | List of serial numbers |
| `specifications` | array | List of category specs |
| `subcategories` | array | Array of subcategory objects |
| `url` | string | Source URL |
| `videos` | array | Array of video URLs |

### Field Descriptions

- **aggregateRating** (null): Not typically available on category-level views.
- **appliedFilters** (array): Contains a list of active filter items applied to the search.
- **availability** (string): Indicates if the category items are generally in_stock.
- **bannerImage** (null): Placeholder for category header images.
- **brand** (string): Brand or shop associated with the view.
- **breadcrumbs** (array): Contains a list of object items representing the path from Home to the current category.
- **category** (string): Main category string (e.g., Art & Collectibles).
- **categoryId** (string): The internal Etsy ID for the category (e.g., 66).
- **categoryName** (string): The human-readable name of the category.
- **categoryUrl** (string): The direct link to the Etsy category page.
- **currency** (string): The currency used for pricing (e.g., USD).
- **description** (string): A short SEO description of the category.
- **features** (array): Specific highlighted features of the category.
- **images** (array): List of images associated with the category header.
- **name** (string): The primary heading of the page.
- **pagination** (object): Contains nested data including `currentPage`, `nextPageUrl`, and `totalResults`.
- **preDiscountPrice** (null): Not available at the parent category level.
- **price** (null): Not available at the parent category level.
- **productId** (string): Empty for category pages.
- **products** (array): Contains a list of individual product objects, each with its own `name`, `price`, and `url`.
- **reviews** (array): List of reviews (usually empty on category pages).
- **seller** (null): Seller details.
- **serialNumbers** (array): List of internal identifiers.
- **specifications** (array): List of category-specific attributes.
- **subcategories** (array): Contains a list of nested subcategory objects.
- **url** (string): The URL currently being scraped.
- **videos** (array): List of video assets.

### Field Details
The `products` array contains objects with the following structure:
- `name`: String
- `price`: Number
- `preDiscountPrice`: Number (if on sale)
- `image`: String (URL)
- `url`: String (Direct listing link)
- `brand`: String (Shop name)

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

This scraper uses a static extraction approach combining **Axios** for HTTP requests and **Cheerio** for HTML parsing. 
1. **Request**: The scraper sends a GET request to the Etsy category URL via the ScrapeOps Proxy.
2. **Parsing**: Once the HTML is returned, Cheerio loads the DOM.
3. **Extraction**: The `extractData` function uses CSS selectors to find product cards, pagination links, and category metadata.
4. **Data Pipeline**: Extracted items are passed through a `DataPipeline` class which checks for duplicates and saves the data line-by-line into a `.jsonl` file.
5. **Efficiency**: Since it doesn't use a full browser (like Playwright), it is extremely fast and consumes very little memory.

## Error Handling & Troubleshooting

### Troubleshooting
- **Empty Results**: Etsy often changes its CSS classes. If the `products` array is empty, inspect the Etsy page and update the selectors in the `extractData` function.
- **403 Forbidden**: This usually means your IP is blocked. Ensure your ScrapeOps API key is valid and that the proxy configuration is active.
- **Timeout Errors**: Increase the `CONFIG.timeout` value if the category pages are particularly large or the proxy response is slow.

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

This repository provides multiple implementations for scraping Etsy Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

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
- **Scraper Code**: See `scraper/etsy_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using this scraper.