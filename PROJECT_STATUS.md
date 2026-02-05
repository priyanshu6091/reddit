# YARS - Yet Another Reddit Scraper
## Project Status Document
**Last Updated:** February 5, 2026

---

## 📋 Project Overview

A Reddit scraper built from scratch (inspired by the YARS package) with Apify Actor integration for cloud deployment. The scraper uses Reddit's public JSON API endpoints (no API key required).

**Reference Actor:** `gustavotr/reddit-scraper` (Node.js/Puppeteer-based)

---

## 🏗️ Project Structure

```
/home/priyanshu.galani/Desktop/scraper/reddit/
├── .actor/
│   ├── actor.json          # Apify Actor configuration
│   └── README.md           # Actor documentation
├── yars.py                 # Core scraper logic (~575 lines)
├── config.py               # ScraperInput configuration class
├── utils.py                # Utility functions (URL parsing, data formatting)
├── src.py                  # Apify Actor entry point (async main)
├── main.py                 # Local CLI entry point
├── input_schema.json       # Apify input schema definition
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker configuration for Apify
└── PROJECT_STATUS.md       # This file
```

---

## ✅ Completed Features

### Phase 1: Core Scraper (Local) - COMPLETE ✅
- [x] Subreddit scraping (hot, new, top, rising posts)
- [x] Post details with full metadata
- [x] Comments scraping with nested replies
- [x] User profile scraping
- [x] User posts and comments
- [x] Search functionality (posts, communities, users)
- [x] Community/subreddit info
- [x] Rate limiting (1 second between requests)
- [x] Configurable limits (max items, max comments, etc.)
- [x] CLI interface with argparse
- [x] Debug mode logging

### Phase 2: Apify Integration - PARTIALLY COMPLETE ⚠️

#### Working on Apify ✅
- [x] Actor structure and configuration
- [x] Input schema with all parameters
- [x] Apify Proxy integration (residential proxies)
- [x] SSL verification bypass for MITM proxy
- [x] Async Actor lifecycle (init/exit)
- [x] Dataset output (push_data)
- [x] **Subreddit scraping via startUrls**
- [x] **User profile scraping via startUrls**
- [x] **Individual post scraping via startUrls**
- [x] **Comments on posts**

#### NOT Working on Apify ❌
- [ ] Search posts (`/search.json?type=link`) - Returns 403
- [ ] Search communities (`/search.json?type=sr`) - Returns 403
- [ ] Search users (`/search.json?type=user`) - Returns 403

**Root Cause:** Reddit's `/search.json` endpoint has stricter anti-bot protection than subreddit endpoints. Even residential proxies are being blocked with 403 errors.

---

## 🔧 Technical Details

### Dependencies
```
requests>=2.31.0
apify>=1.7.0
```

### Key Files

#### `yars.py` - Core Scraper
- `YARS` class with all scraping methods
- `__init__`: Accepts `config`, `user_agent`, `proxy_url`
- `ssl_verify`: Set to `False` when proxy is used (for MITM compatibility)
- `_make_request()`: Central HTTP method with retry logic
- `run()`: Main entry point that processes URLs and searches

#### `src.py` - Apify Entry Point
- Async main function using `async with Actor:`
- Proxy configuration via `Actor.create_proxy_configuration()`
- Uses `actor_proxy_input` format for proxy setup
- Pushes results to Apify dataset

#### `config.py` - Configuration
- `ScraperInput` dataclass with all parameters
- `from_dict()` class method for Apify input parsing
- Default values for all optional parameters

### Apify Input Schema
Key input fields:
- `startUrls`: Array of Reddit URLs to scrape
- `searches`: Array of search queries
- `proxy`: Proxy configuration object
- `maxItems`, `maxPostCount`, `maxComments`: Limits
- `skipComments`, `skipUserPosts`: Skip flags
- `sort`, `time`: Search filters

---

## 🚀 Deployment

### Apify Actor
- **Actor ID:** `tm7cbjgzrOQaRmPzV`
- **Latest Build:** 1.0.9 (ID: `ocflCWEV2UmfzaYSa`)
- **Console URL:** https://console.apify.com/actors/tm7cbjgzrOQaRmPzV

### Deploy Command
```bash
cd /home/priyanshu.galani/Desktop/scraper/reddit
apify push
```

### Local Testing
```bash
# Basic subreddit scrape
python3 main.py --url "https://www.reddit.com/r/Python/" --limit 10

# Search with debug
python3 main.py --search "Python" --limit 5 --debug

# Skip comments for faster scraping
python3 main.py --url "https://www.reddit.com/r/programming/" --skip-comments
```

---

## 🐛 Known Issues

### Issue 1: Search API 403 on Apify
**Problem:** Reddit's `/search.json` endpoint returns 403 Forbidden even with residential proxies.

**Affected Features:**
- `searches` input parameter
- `searchPosts`, `searchCommunities`, `searchUsers` flags

**Potential Solutions (not yet implemented):**
1. **Use old.reddit.com** - Try `old.reddit.com/search.json` instead
2. **Enhanced headers** - Add more browser-like headers (Accept, Accept-Language, Referer)
3. **Cookie handling** - Visit homepage first to get session cookies
4. **Random delays** - Use random delays (1-3s) instead of fixed 1s
5. **Reddit OAuth API** - Use official API with registered app credentials

### Issue 2: Rate Limiting
**Current:** Fixed 1-second delay between requests
**Risk:** May still trigger Reddit's rate limiting on large scrapes

---

## � Reference Actor Analysis

Analyzed reference: `gustavotr/reddit-scraper` (Apify Actor)

### Comparison: Reference vs Our Scraper

| Aspect | Reference Actor | Our Scraper | Gap |
|--------|-----------------|-------------|-----|
| **Language** | Node.js | Python | Different ecosystem |
| **HTTP Client** | `got-scraping` (anti-detect) | `requests` (basic) | 🔴 Major |
| **Browser** | Puppeteer + Chrome | None (JSON API) | 🟡 Different approach |
| **Framework** | Crawlee (queues, retries) | Manual loops | 🔴 Major |
| **Headers** | `header-generator` (realistic) | Static user-agent | 🔴 Major |
| **Fingerprint** | `fingerprint-generator` | None | 🟡 Medium |
| **Scrolling** | Real browser scrolling | JSON API pagination | ✅ OK |
| **Anti-detect** | Full suite | Minimal | 🔴 Major |
| **Proxy rotation** | Per-request session | Single session | 🟡 Medium |

### Reference Actor Dependencies (Key)
```
- crawlee@3.15.3          # Request queue, retries, anti-detect
- got-scraping@3.2.15     # HTTP client with header rotation
- header-generator@2.1.79 # Realistic browser headers
- fingerprint-generator   # Browser fingerprinting
- puppeteer@24.36.1       # Headless Chrome for JS-heavy pages
```

---

## 📝 Next Steps (Priority Order)

### Phase 3: Anti-Detection Improvements 🔴 HIGH PRIORITY

#### Option A: Quick Fixes (Python - Moderate Effort)
1. **Browser-like headers** - Add Accept, Accept-Language, Accept-Encoding, Referer
2. **Session cookies** - Visit homepage first to get Reddit session cookies
3. **Random delays** - Use random 1-3s delays instead of fixed 1s
4. **old.reddit.com** - Try `old.reddit.com/search.json` for search endpoint
5. **Retry with backoff** - Exponential backoff on 403/429 errors

#### Option B: Use curl_cffi (Python - Medium Effort)
Replace `requests` with `curl_cffi` which has TLS fingerprint impersonation:
```python
from curl_cffi import requests
response = requests.get(url, impersonate="chrome")
```

#### Option C: Crawlee Python Rewrite (High Effort, Best Results)
Rewrite using `crawlee` Python package:
- `PlaywrightCrawler` for browser automation
- Built-in proxy rotation and fingerprinting
- Request queue with automatic retries
- Same architecture as reference actor

### Phase 4: Feature Parity 🟡 MEDIUM PRIORITY
1. **Pagination** - Support scraping more than 100 posts (use `after` parameter)
2. **Session rotation** - Use different proxy session IDs per request
3. **Retry logic** - Implement exponential backoff for failed requests
4. **Better error categorization** - Distinguish rate limit vs blocked vs not found

### Phase 5: Polish 🟢 LOW PRIORITY
1. **Scheduled runs** - Configure Actor for scheduled/recurring scrapes
2. **Webhooks** - Add webhook integration for completed runs
3. **Output formats** - Support CSV, Excel export in addition to JSON
4. **Actor SEO** - Better README, screenshots, example outputs

---

## 📊 Test Results

### Local Testing ✅
```
python3 main.py --search "Python" --limit 3 --skip-comments --debug
# Result: Works perfectly, returns posts, comments, communities, users
```

### Apify Testing ⚠️
```
Input:
- startUrls: ["https://www.reddit.com/r/Python/"]
- searches: ["Claude"]
- proxy: { useApifyProxy: true, apifyProxyGroups: ["RESIDENTIAL"] }

Result:
- Subreddit posts: 50 items ✅
- Search results: 0 items (403 blocked) ❌
```

---

## 🔑 Key Code Sections

### Proxy Configuration (src.py, lines 61-95)
```python
proxy_configuration = await Actor.create_proxy_configuration(
    actor_proxy_input={
        'useApifyProxy': True,
        'apifyProxyGroups': proxy_groups if proxy_groups else None,
        'apifyProxyCountry': proxy_country
    }
)
if proxy_configuration is not None:
    proxy_url = await proxy_configuration.new_url()
```

### SSL Bypass (yars.py, lines 32-40)
```python
self.ssl_verify = True  # Default: verify SSL
if proxy_url:
    self.session.proxies = {'http': proxy_url, 'https': proxy_url}
    self.ssl_verify = False  # Disable for MITM proxy
```

### Request Method (yars.py, lines 55-60)
```python
response = self.session.get(url, params=params, timeout=10, verify=self.ssl_verify)
```

---

## 📚 References

- **YARS Original:** https://github.com/example/yars (inspiration)
- **Reddit JSON API:** Append `.json` to any Reddit URL
- **Apify SDK Python:** https://docs.apify.com/sdk/python
- **Apify Proxy:** https://docs.apify.com/proxy

---

## 🤝 Handoff Notes

To continue development:
1. Open this workspace in VS Code
2. Read this document for context
3. Check `yars.py` for core scraping logic
4. Check `src.py` for Apify integration
5. Run `apify push` to deploy changes
6. Test on Apify console with proxy enabled

**Main blocker:** Search API 403 errors on Apify. Focus on implementing browser-like behavior to bypass Reddit's bot detection for the search endpoint.
