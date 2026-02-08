# Etsy Scrapers - Python

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Efficient Python-based web scrapers for Etsy.com using BeautifulSoup, Playwright, and Selenium to extract product data, search results, and category listings.

This repository provides a comprehensive suite of Python scrapers designed to extract high-quality data from Etsy. Whether you need high-performance static scraping with BeautifulSoup or need to handle dynamic content using Playwright or Selenium, these tools allow you to collect product details, pricing, and search rankings at scale.

## 📊 What Data You Can Scrape

These Python scrapers extract data from Etsy.com:

- **Product Data**: Extract detailed information from individual product pages, including titles, prices, descriptions, shipping info, and seller details.
- **Product Search**: Scrape search result pages to track keyword rankings, identify trending items, and monitor competitor pricing.
- **Product Category**: Systematically crawl Etsy category pages to discover products within specific niches or departments.

## 📁 Scraper Structure

Each scraper type in the Etsy repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── etsy_scraper_product_data_v1.py
│   ├── example/
│   │   └── product_data.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── etsy_scraper_product_search_v1.py
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── etsy_scraper_product_category_v1.py
│   ├── example/
│   │   └── product_category.json
│   └── README.md
├── reviews/          # Coming soon
└── sellers/          # Coming soon
```

Each scraper directory contains:
- `scraper/` - Implementation files
- `example/` - Sample JSON output files
- `README.md` - Detailed documentation for that scraper

## 🚀 Features

- **Multiple Framework Support**: BeautifulSoup, Playwright, Selenium
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Etsy's changing HTML structure

## 📋 Requirements

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [BeautifulSoup](./BeautifulSoup/README.md)
- [Playwright](./playwright/README.md)
- [Selenium](./selenium/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| BeautifulSoup | HTTP Library | Speed & efficiency on static pages | Fast | Easy | No |
| Playwright | Browser Automation | Modern SPAs, complex interactions | Medium | Medium | Yes |
| Selenium | Browser Automation | Legacy support, visual debugging | Slow | Medium | Yes |

### Framework Documentation

- **BeautifulSoup**: [README](./BeautifulSoup/README.md) | [Official Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Selenium**: [README](./selenium/README.md) | [Official Docs](https://www.selenium.dev/documentation/)

## 🛡️ Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Etsy's anti-bot measures:

- **Proxy Rotation**: May help distribute requests across multiple IP addresses
- **Request Header Optimization**: May optimize headers to reduce detection
- **Rate Limiting Management**: Built-in rate limiting and retry logic

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

Get your API key at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

## 📦 Output Format

All scrapers output data in **JSONL format** (one JSON object per line):

- **Efficient**: Each line is a complete JSON object
- **Streamable**: Process line-by-line without loading entire file
- **Database-Friendly**: Easy to import into databases
- **Large Dataset Support**: Handles millions of records efficiently

Example output file: `etsy_com_product_page_scraper_data_20260114_120000.jsonl`

## 🤔 Choosing the Right Framework

Choosing the right Python framework depends on your specific Etsy scraping requirements:

- **Use BeautifulSoup** if you need maximum speed and are scraping thousands of pages. Since Etsy serves much of its core product data in the initial HTML, BeautifulSoup (combined with `requests`) is the most resource-efficient choice.
- **Use Playwright** if you encounter content that only loads after scrolling or clicking (like certain reviews or dynamic pricing variations). Playwright is faster and more modern than Selenium, making it the preferred choice for browser automation in Python.
- **Use Selenium** if you have existing infrastructure built around it or need to perform very specific manual browser interactions for debugging.
- **Performance vs. Capability**: HTTP-based scrapers (BeautifulSoup) are significantly faster and use fewer system resources than Browser-based scrapers (Playwright/Selenium), but they cannot execute JavaScript.

## ⚠️ Common Issues & Solutions

- **Installation Problems**: Ensure you are using a virtual environment (`python -m venv venv`). For Playwright, remember to run `playwright install` after installing the pip package.
- **Anti-Bot Blocking**: Etsy uses sophisticated detection. If you receive 403 Forbidden errors, integrate the ScrapeOps Proxy SDK or use browser-based frameworks with realistic user agents.
- **Selector Changes**: Etsy frequently updates its CSS classes. If data returns as `null`, check the `README.md` in the specific scraper folder for updated selector logic or use the provided example data to verify structure.
- **Dependency Conflicts**: Always use the provided `requirements.txt` files to ensure compatibility between libraries like `urllib3` and `requests`.
- **Browser Automation Crashes**: When using Selenium or Playwright in a headless environment (like a Linux server), ensure you have the necessary system dependencies (Xvfb, libgbm, etc.) installed.

## 🔗 Alternative Implementations

This repository also provides Node.js implementations:

- [Node.js Scrapers](../node/README.md)

## 📖 Best Practices

1. **Use Virtual Environments**: Isolate dependencies per project
2. **Respect Rate Limits**: Use appropriate delays and concurrency settings
3. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
4. **Handle Errors Gracefully**: Implement proper error handling and logging
5. **Validate URLs**: Ensure URLs are valid Etsy pages before scraping
6. **Update Selectors Regularly**: Etsy may change HTML structure
7. **Test Regularly**: Test scrapers regularly to catch breaking changes early
8. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately
9. **Browser Management**: For browser automation, ensure proper cleanup and resource management
10. **Use JSONL Format**: Efficient for large datasets and streaming processing

## 📚 Resources & Documentation

### Framework Documentation
- **BeautifulSoup Docs**: https://www.crummy.com/software/BeautifulSoup/bs4/doc/
- **Playwright Docs**: https://playwright.dev/python/docs/intro
- **Selenium Docs**: https://www.selenium.dev/documentation/

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Python Documentation**: https://docs.python.org/3/

### Project Resources
- **Root README**: [../README.md](../README.md) - Overview of all implementations
- **Framework READMEs**: See individual framework directories for specific guides
- **Scraper READMEs**: See individual scraper directories for detailed documentation

## ⚖️ License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Etsy's Terms of Service and robots.txt when using these scrapers.

See [LICENSE](../LICENSE) for full license details.

## ⚠️ Disclaimer

This software is provided for educational and commercial purposes. Users are responsible for ensuring their use complies with:

- Etsy's Terms of Service
- Etsy's robots.txt
- Applicable laws and regulations
- Rate limiting and respectful scraping practices

The authors and contributors are not responsible for any misuse of this software.