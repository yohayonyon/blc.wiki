Sometimes URLs were not fetched successfully by the crawler, even though they worked fine in a browser. This section outlines the types of errors encountered and the solutions implemented.

---

### 🔤 URLs with Special Characters

Certain URLs containing special characters—such as **Hebrew letters**—could not be opened by the crawler.

✅ **Solution:**  
Use **IDNA (Internationalized Domain Names in Applications)** encoding to properly handle non-ASCII characters in domain names.

---

### 🔐 SSL Verification Errors

#### ❌ Client-Side Issues
Some clients have outdated or incomplete certificate stores

✅ Solution:
Use the [`certifi`](https://pypi.org/project/certifi/) package, which includes a trusted, up-to-date CA bundle maintained by Mozilla.

#### 🌀 Server-Side Issues
Misconfigured servers (e.g., expired certs, missing intermediates)

✅ Solution:
The crawler first attempts a request with full certificate validation.  
If that fails, it retries the request with SSL verification disabled.
⚠️ **note** - Skipping certificate validation is generally not recommended. However, for sites with incomplete certificate chains, it may be the only way to verify the link.  

---

#### 🛠️ More work to do
These strategies significantly improved the crawler's reliability when accessing a wide variety of web environments.