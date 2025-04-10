
### 🚫 Sites That Restrict Automated Crawling

Certain websites actively restrict access by automated agents such as crawlers or bots. These restrictions may manifest as:

- HTTP `403 Forbidden` responses  
- HTTP `503 Service Unavailable` errors  
- Unexpected redirections  
- CAPTCHA challenges  
- Connection timeouts or dropped requests

Although the Broken Link Checker (BLC) is primarily intended for use by website owners—who are unlikely to block their own crawler—robustness across diverse web environments was a design objective.  
This section documents the techniques explored to improve compatibility with websites that impose crawler restrictions.

---

### 🤖 `robots.txt` Compliance

The `robots.txt` file is a standard mechanism through which websites communicate their crawling policies to automated agents.

Initially, BLC implemented logic to parse and adhere to `robots.txt` directives. However, this approach proved counterproductive for the following reasons:

- It did not reduce the frequency of fetch errors  
- BLC must validate **all links**, including those pointing to disallowed paths or **external domains**, to ensure comprehensive link coverage

**Conclusion:** Support for `robots.txt` was removed to avoid false negatives during validation.

---

### 🕵️ HTTP Header Manipulation: `User-Agent`

To simulate browser-like behavior, BLC experimented with custom `User-Agent` headers:

```python
headers = {"User-Agent": "Mozilla/5.0 (compatible; BLC/1.0)"}
```

Despite this adjustment, most target servers continued to restrict access. The modification had minimal impact and was therefore excluded from the final implementation.

---

### ⏱️ Rate Limiting and Throttling Strategies

To reduce the likelihood of triggering anti-bot mechanisms, BLC incorporated:

- Controlled request retries  
- Randomized delays between requests

These measures yielded **moderate improvements**. Nevertheless, due to BLC’s multithreaded architecture, some websites continued to block access after a short duration of high-frequency requests.

---

### 🧱 Anti-Bot Services (e.g., Cloudflare, Akamai)

Web infrastructure services such as **Cloudflare**, **Akamai**, and **BotFight Mode** employ sophisticated techniques to detect and block automated access.

While some bots may gain limited access by adhering to these services' guidelines, designing for full compliance was beyond the scope of this project. The focus remained on functional link validation rather than evasion or bypass strategies.

---

### 🔗 Validation of External Links

BLC is designed to verify **all discovered URLs**, including those linking to **external websites**. Even when these target sites restrict crawling, such links must be checked to identify broken or redirected endpoints.

Therefore, crawler compatibility strategies were assessed not only for first-party domains but also in the context of outbound link validation—an essential aspect of comprehensive link integrity.
