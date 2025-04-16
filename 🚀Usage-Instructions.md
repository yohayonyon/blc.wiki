
**BLC (Broken Links Crawler)** is a Python command-line tool for crawling websites, identifying broken links, and optionally sending a report via email.

---

## 🛠️ How to Run

BLC can be executed in two ways:

1. **Directly from source:**

```bash
python blc.py [options] url
```

2. **As a standalone executable** (if compiled into a single file):

- On Linux:

```bash
./blc [options] url
```

- On Windows:

```bash
blc.exe [options] url
```

On [v1.0.6](https://github.com/yohayonyon/blc/releases/tag/v1.0.6) a compiled executable can be found in [the dist directory](https://github.com/yohayonyon/blc/tree/main/dist).

> 📝 These standalone versions can be generated using tools like [PyInstaller](https://pyinstaller.org/) or [Nuitka](https://nuitka.net/).

---

## 📦 Usage

```bash
usage: blc [-h] [-t THREADS] [-d DEPTH] [-s]
           [-v {none,trace,debug,info,success,warning,error,critical}]
           [--log_file LOG_FILE]
           [--log_display]
           [--text_report TEXT_REPORT]
           [--json_report JSON_REPORT]
           [--html_report HTML_REPORT]
           [--email_to EMAIL_TO]
           [--email_mode {always,on_error,never}]
           [--email_type {human,json,html}]
           [--email_config EMAIL_CONFIG]
           [--test_mode]
           url
```

---

## 🧾 Positional Argument

| Argument | Description |
|----------|-------------|
| `url` | The base URL of the website to crawl (**required**). |

---

## ⚙️ Optional Arguments

| Option | Description |
|--------|-------------|
| `-h`, `--help` | Show this help message and exit. |
| `-t THREADS`, `--threads THREADS` | Number of threads to execute in parallel. |
| `-d DEPTH`, `--depth DEPTH` | Maximum crawl depth (e.g., `2` means two levels deep). |
| `-s`, `--silent` | Suppress live terminal output. |
| `-v LEVEL`, `--log_verbosity LEVEL` | Logging verbosity level.<br>Options: `none`, `trace`, `debug`, `info`, `success`, `warning`, `error`, `critical` |
| `--log_file LOG_FILE` | Custom log file name (default: `blc.log`). |
| `--log_display` | If set, log messages will also be printed to `stdout`. |
| `--text_report TEXT_REPORT` | Custom name for the plain-text report file (default: `report.txt`). |
| `--json_report JSON_REPORT` | Custom name for the JSON report file (default: `report.json`). |
| `--html_report HTML_REPORT` | Custom name for the HTML report file (default: `report.html`). |
| `--email_to EMAIL_TO` | Destination email address for sending the report. |
| `--email_mode MODE` | When to send the report via email.<br>Options: `always`, `on_error`, `never` |
| `--email_type TYPE` | Format of the email report.<br>Options: `human`, `json`, `html` |
| `--email_config EMAIL_CONFIG` | Path to JSON config file with SMTP credentials. |
| `--test_mode` | Run the crawler in test mode to print a single csv line to the log. |

---

## 📌 Example

```bash
python blc.py -t 5 -d 3 --log_file crawler.log \
    --email_to admin@example.com --email_mode on_error --email_type html \
    --email_config email_config.json \
    https://example.com
```

This command:
- Crawls `https://example.com`
- Uses 5 threads and depth 3
- Logs to `crawler.log`
- Loads email settings from `email_config.json`
- Sends an HTML email report to `admin@example.com` **only if errors are found**

---

## 📝 Notes

- Reports are saved in **human-readable**, **JSON** and **HTML** formats.
- Email sending **requires a JSON file** with SMTP credentials, e.g.:

```json
{
  "smtp_address": "smtp.gmail.com",
  "smtp_port": "587",
  "sender_email": "your_email@gmail.com",
  "sender_password": "your_app_password"
}
```

- You can specify the config file using `--email_config`. If omitted, it defaults to `email_config.json`.

---
