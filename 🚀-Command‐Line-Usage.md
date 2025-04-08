`blc.py` is a command-line tool for crawling websites and identifying broken links. It supports multi-threaded execution, customizable logging, reporting in multiple formats, and optional email notification.

---

## 📦 Syntax

```bash
blc.py [-h] [-t THREADS] [-d DEPTH] [-s]
       [-v {none,trace,debug,info,success,warning,error,critical}]
       [--log_file LOG_FILE]
       [--human_report HUMAN_REPORT]
       [--json_report JSON_REPORT]
       [--log_display]
       [--email_to EMAIL_TO]
       [--email_report_mode {never,errors,always}]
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
| `-h`, `--help` | Display the help message and exit. |
| `-t THREADS`, `--threads THREADS` | Number of threads to run in parallel. |
| `-d DEPTH`, `--depth DEPTH` | Maximum depth level to crawl (e.g., `2` means two levels deep). |
| `-s`, `--silent` | Run in silent mode with no terminal output. |
| `-v LEVEL`, `--log_verbosity LEVEL` | Set the log verbosity level. Options:<br>`none`, `trace`, `debug`, `info`, `success`, `warning`, `error`, `critical` |
| `--log_file LOG_FILE` | Specify a custom log file name (default: `blc.log`). |
| `--human_report HUMAN_REPORT` | Output a human-readable report to a custom file (default: `report.txt`). |
| `--json_report JSON_REPORT` | Output a JSON report to a custom file (default: `report.json`). |
| `--log_display` | Display logs in the terminal (`stdout`) as well as writing to the log file. |
| `--email_to EMAIL_TO` | Send the report via email to the specified address. |
| `--email_report_mode MODE` | Define when to send the report via email. Options:<br>`never`, `errors`, `always` |

---

In order to use the email report feature the `config.json` file should be edited with the following SMTP sender's parameters.

### 📄 Structure

| Key              | Description                                 |
|------------------|---------------------------------------------|
| `SMTP_ADDRESS`   | The SMTP server address (e.g., `smtp.gmail.com`) |
| `SMTP_PORT`      | The port used for SMTP communication (typically `587` for TLS) |
| `EMAIL_SENDER`   | The sender email address used for dispatching reports |
| `EMAIL_PASSWORD` | The application-specific password or token used for SMTP authentication |

### 🔐 Security Note

Ensure this file is **excluded from version control** by adding it to `.gitignore`, and **never upload it to public repositories**. Use environment variables or encrypted secrets in production.

### 📁 Example

```json
{
  "SMTP_ADDRESS": "smtp.gmail.com",
  "SMTP_PORT": "587",
  "EMAIL_SENDER": "your-email@example.com",
  "EMAIL_PASSWORD": "your-app-password"
}

---

## 📌 Example

```bash
python blc.py -t 5 -d 2 --log_display --email_to admin@example.com --email_report_mode errors https://example.com
```

This example:

- Crawls the site `https://example.com`
- Uses **5 threads**
- Crawls up to **2 levels deep**
- Displays log output in the terminal
- Sends an email report **only if errors are found** to `admin@example.com`

---

## 📝 Notes

- The default log file is `blc.log`.
- Reports are saved as:
  - Human-readable: `report.txt`
  - JSON: `report.json`
- Email reporting requires editing the config.json file. It holds the sender's SMTP configuration.
- Log levels follow the `rich.logging` convention for color-coded output.

---
