# 🧭 Welcome to the Broken Links Crawler (BLC) Wiki

---

## 🔍 Overview

**BLC (Broken Links Crawler)** is a Python-based command-line utility designed to scan websites and detect broken or problematic hyperlinks. It's especially valuable for:

- Web administrators
- Developers
- Content managers
- QA and DevOps engineers

Whether you're maintaining a personal blog or managing large-scale institutional websites, BLC helps ensure the integrity and reliability of your site's external and internal links.

---

## ⚡ What BLC Can Do

BLC is optimized for performance, flexibility, and ease of use. It supports multi-threaded crawling and extensive configuration options to suit a wide range of scanning needs.

---

## ✅ Key Features

- 🚀 **High-performance, multi-threaded crawling**
- 🛑 **Detection of broken links**, including:
  - `404 Not Found`
  - DNS resolution failures
  - HTTP to HTTPS mismatches
  - Misleading `200 OK` error pages
- 🌐 **Validation of external links** without deep recursion
- 📄 **Optional PDF parsing** to extract and validate links inside documents - under implementation.
- 🎛️ **Configurable options** for:
  - Crawl depth
  - Thread count
  - Output format (`JSON`, `HTML`, `Text`)
- 📬 **Email-based reporting** with configurable triggers:
  - Always send
  - Send on error
  - Never send
- 🖥️ **Cross-platform compatible**:
  - Runs on Linux (Ubuntu) and Windows
  - Can be packaged into standalone executables (`blc`, `blc.exe`)
- 🔓 **Open-source** and easy to integrate into:
  - CI/CD pipelines
  - Scheduled cron jobs
  - Manual audits and automated health checks

---

## 📁 Get Started

> Head over to the [Usage Guide](./🚀-Command‐Line-Usage) for setup instructions, examples, and CLI options.

Looking to contribute? Have feedback? Want to report an issue? Visit the [GitHub repository](https://github.com/yohayonyon/blc).

---

Ensure your site stays healthy and link-error free — with BLC.
