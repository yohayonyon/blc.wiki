# Software Requirements

## 1. System Requirements

1. The system shall support website scanning and provide a list of all problematic links (as defined below) detected during the scan.
2. The system shall run on a **Linux Ubuntu** environment and be developed using the **Python** programming language.
3. The system shall operate via the **command line** interface, accepting all input data as parameters.

## 2. Queue Management and Concurrency

1. The system shall implement a **Producer-Consumer mechanism** (or a similar solution) for managing the crawl queue.
2. A **locking mechanism** shall be used to prevent concurrency conflicts when accessing the queue.
3. Users shall be able to define the **number of threads** used for link checking.
4. If possible, the system shall automatically detect the number of available CPU cores and adjust concurrency levels accordingly.
5. The system shall **not scan the same URL more than once**.

## 3. Link Validation and Error Detection

1. The system shall detect the following types of errors:
    1. **404 Not Found** – Link points to a non-existent file.
    2. **HTTP to HTTPS Mismatch** – A link redirects from HTTP to HTTPS without proper source configuration.
    3. **False 200 OK** – A website returns HTTP 200 status, but the content is actually an error page (e.g., WordPress custom 404).
    4. **403 DNS Error** – Domain name does not exist (DNS resolution failure).
2. A link is considered **external** if it does not begin with any of the scanned base URLs.
3. For external links, the system shall verify that the link exists but will **not perform a deep scan**.

## 4. Configuration Parameters

1. Number of parallel **threads** to use.
2. **Crawl depth** – How many levels deep the crawler should explore.
3. **Output format** – Choice of output file format (e.g., JSON or another user-friendly format).
4. Optional: Allow the user to enable or disable **PDF document parsing** to extract links.
5. Output verbosity on screen:
    1. **Silent mode** – Suppress all output.
    2. Option to print **runtime duration**, **progress updates**, and **diagnostic messages** during execution.

## 5. Output and Results

1. For each problematic link detected, the output shall include:
    1. The **URL** of the link.
    2. The **type of error** detected (as described in Section 3).
    3. The **page** on which the link was found.
2. The output shall include the **total runtime** of the system, presented in **days, hours, minutes, and seconds**.

## 6. Email Reporting

1. The system shall support **sending result reports via email**.
2. The user shall be able to configure when an email report is sent:
    1. Never
    2. Only when errors are found
    3. Always

## 7. Minimum Test Targets

1. The software shall be verified to function correctly on at least the following three websites:
    1. [https://webee.technion.ac.il/~ayellet/](https://webee.technion.ac.il/~ayellet/)
    2. [https://cgm.technion.ac.il/](https://cgm.technion.ac.il/)
    3. [https://ece.technion.ac.il/](https://ece.technion.ac.il/)
