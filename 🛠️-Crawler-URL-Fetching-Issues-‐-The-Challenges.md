### 🚫 Sites That Block Crawlers

Some websites deliberately block bots and automated crawlers. These blocks may result in errors like:

- HTTP `403 Forbidden`
- HTTP `503 Service Unavailable`
- Unexpected redirects
- CAPTCHA challenges
- Hanging or dropped connections

First and foremost, BLC is primarily intended for use by site owners, who are unlikely to block their own crawler. However, efforts were still made to improve compatibility with a wide range of websites. This section outlines strategies for crawling websites even when the crawler is not explicitly allowed or welcomed.
 
---

### 🤖 robots.txt Handling
The robots.txt file is a standard placed at the root of a website that instructs web crawlers which pages or directories may or may not be accessed.
BLC initially included logic to read, parse, and respect these rules; however, this had no impact on the fetch error rate.
Additionally, since BLC must still validate links to disallowed pages, the robots.txt handling was removed.

---

### 🕵️ Set a realistic `User-Agent`
Customizing the request headers to mimic those of a standard browser was expected to improve access. However, these adjustments had little to no effect, and the code was eventually removed.

  ```python
  headers = {"User-Agent": "Mozilla/5.0 (compatible; BLC/1.0)"}
  ```

---

### Too many requests in a short time (rate-limiting or throttling)
An attempt was made to adjust request retries and introduce varying delays between them. While this led to a modest improvement, BLC’s core goal is to scan a specific domain using many threads in parallel. As a result, some websites still block it—often rejecting all requests after a few minutes of activity.

---

### A word about anti-bot services like Cloudflare, Akamai, or BotFight Mode
Anti-bot services such as Cloudflare, Akamai, and BotFight Mode are security solutions that help websites identify, block, or restrict access from bots—particularly those that are unauthorized, abusive, or potentially harmful.
While legitimate crawlers can often improve their success rate by complying with these services' guidelines, doing so was beyond the scope of this project.
