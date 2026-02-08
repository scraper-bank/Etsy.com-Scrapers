# Etsy Scrapers - BeautifulSoup (Python)

Effortlessly extract product data, category listings, and search results from Etsy using these high-performance Python scrapers built with BeautifulSoup. This collection provides a robust foundation for gathering e-commerce insights while leveraging the simplicity and speed of the BeautifulSoup library.

## Overview

This directory contains Python scrapers built with **BeautifulSoup**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why BeautifulSoup?

BeautifulSoup is the industry standard for parsing HTML and XML documents in Python due to its intuitive API and exceptional flexibility. When combined with a robust HTTP client like `requests` or `httpx`, it offers several distinct advantages for scraping Etsy:

- **High Performance**: As a lightweight parsing library, BeautifulSoup is significantly faster than browser automation tools like Selenium or Playwright. It consumes minimal CPU and RAM, making it ideal for high-volume data extraction.
- **Ease of Use**: Its "Pythonic" way of navigating, searching, and modifying the parse tree allows developers to write clean, maintainable code with very few lines.
- **Robust Parsing**: It automatically converts incoming documents to Unicode and outgoing documents to UTF-8, handling various encodings and messy HTML structures gracefully.
- **When to Use**: This stack is best used when the target Etsy pages are rendered on the server. Since it doesn't require a headless browser, it is the most cost-effective and efficient choice for scraping static HTML content at scale.
- **Low Overhead**: Without the need to manage browser binaries or drivers, deployment is simplified, and execution is near-instantaneous.

## Prerequisites

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: For anti-bot protection (free tier available)

## Installation

1. Navigate to the specific scraper directory:
```bash
cd product_category  # or product_data, product_search
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

4. Update the API key in the scraper file:
```python
API_KEY = 'YOUR-API-KEY'
```

## Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Etsy's anti-bot measures:
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## Output Format

All scrapers output data in **JSONL format** (one JSON object per line):
- Each line represents one product/result
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools

Example output files:
- `etsy_com_product_category_page_scraper_data_20260114_120000.jsonl`
- `etsy_com_product_page_scraper_data_20260114_120000.jsonl`
- `etsy_com_product_search_page_scraper_data_20260114_120000.jsonl`

## Alternative Implementations

This repository provides multiple implementations for different use cases:

### Python Alternatives
- [Playwright (Python)](../playwright/README.md)
- [Selenium (Python)](../selenium/README.md)

### Node.js Alternatives
- [Cheerio (Node.js)](../../node/cheerio-axios/README.md)
- [Puppeteer (Node.js)](../../node/puppeteer/README.md)
- [Playwright (Node.js)](../../node/playwright/README.md)

## Project Structure

```
BeautifulSoup/
- product_category/
  - example-data/
    - product_category.json
  - README.md
  - scraper/
    - etsy_scraper_product_category_v1.py
- product_data/
  - example-data/
    - product_data.json
  - README.md
  - scraper/
    - etsy_scraper_product_data_v1.py
- product_search/
  - example-data/
    - product_search.json
  - README.md
  - scraper/
    - etsy_scraper_product_search_v1.py
- README.md
```

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Etsy pages before scraping
5. **Update Selectors**: Etsy may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early
7. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **BeautifulSoup Documentation**: https://www.crummy.com/software/BeautifulSoup/bs4/doc/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using these scrapers.