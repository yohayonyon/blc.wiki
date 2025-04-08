Sometimes URLs were not fetched successfully by the crawler, even though they worked fine in a browser. This section outlines the types of errors encountered and the solutions implemented.

---

### 🔤 URLs with Special Characters

Certain URLs containing special characters—such as **Hebrew letters**—could not be opened by the crawler.

✅ **Solution:**  
Use **IDNA (Internationalized Domain Names in Applications)** encoding to properly handle non-ASCII characters in domain names.

---

### 🔐 SSL Verification Errors

#### ❌ Case 1: SSL: CERTIFICATE_VERIFY_FAILED – Missing Root or Intermediate Certificates

Some websites failed certificate validation because Python's default certificate store may be outdated or missing necessary certificates (e.g., intermediate certs).

✅ Solution:
Use the [`certifi`](https://pypi.org/project/certifi/) package, which includes a trusted, up-to-date CA bundle maintained by Mozilla.

---

#### 🌀 Case 2: SSL: CERTIFICATE_VERIFY_FAILED – Incomplete Certificate Chain

A complete certificate chain includes:

1. Server certificate  
2. Intermediate certificate(s)  
3. Root CA (trusted by the client)

If any part of this chain—especially the intermediate cert—is missing, the SSL handshake fails.

✅ Solution:
The crawler first attempts a request with full certificate validation.  
If that fails, it retries the request with SSL verification disabled.
⚠️ **note** - Skipping certificate validation is generally not recommended. However, for sites with incomplete certificate chains, it may be the only way to verify the link.  

---

#### 🛠️ More work to do
These strategies significantly improved the crawler's reliability when accessing a wide variety of web environments.
Yet, there are issues that more complicated to solve.