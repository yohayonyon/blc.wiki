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

On [v1.0.1](https://github.com/yohayonyon/blc/releases/tag/v1.0.1) a compiled executable can be found in [the dist directory](https://github.com/yohayonyon/blc/tree/main/dist).

> 📝 These standalone versions can be generated using tools like [PyInstaller](https://pyinstaller.org/) or [Nuitka](https://nuitka.net/).

---

## 📦 Usage

```bash
blc.py [-h] [-t THREADS] [-d DEPTH] [-s]
       [-v {none,trace,debug,info,success,warning,error,critical}]
       [--log_file LOG_FILE]
       [--human_report_name HUMAN_REPORT_NAME]
       [--json_report_name JSON_REPORT_NAME]
       [--html_report_name HTML_REPORT_NAME]
       [--log_display]
       [--email_to EMAIL_TO]
       [--email_mode {always,on_error,never}]
       [--email_type {human,json,html}]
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
| `--human_report_name HUMAN_REPORT_NAME` | Custom name for the human-readable report (default: `report.txt`). |
| `--json_report_name JSON_REPORT_NAME` | Custom name for the JSON report file (default: `report.json`). |
| `--html_report_name HTML_REPORT_NAME` | Custom name for the HTML report file (default: `report.html`). |
| `--log_display` | If set, log messages will also be printed to `stdout`. |
| `--email_to EMAIL_TO` | Destination email address for sending the report. |
| `--email_mode MODE` | When to send the report via email.<br>Options: `always`, `on_error`, `never` |
| `--email_type TYPE` | Format of the email report.<br>Options: `human`, `json`, `html` |

---

## 📌 Example

```bash
python blc.py -t 5 -d 3 --log_file crawler.log \
    --email_to admin@example.com --email_mode on_error --email_type html \
    https://example.com
```

This command:
- Crawls `https://example.com`
- Uses 5 threads and depth 3
- Logs to `crawler.log`
- Sends an HTML email report to `admin@example.com` **only if errors are found**

---

## 📝 Notes

- Reports can be saved in **human-readable**, **JSON**, or **HTML** formats.
- Email sending requires proper SMTP credentials set via environment variables.
- You can customize verbosity to see live crawl progress or suppress it entirely.
- The tool can be packaged into an executable for portability and ease of use.

---
