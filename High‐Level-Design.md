# 🧱 High-Level Design

## General Overview

### Multithreading Architecture

The system is designed to operate with multiple threads to improve performance and responsiveness:

- A **main thread** is responsible for initializing the application and generating the final reports.
- Multiple **crawling threads** work concurrently to handle link fetching. While one thread waits for an HTTP response, others continue dispatching new requests, thus maximizing efficiency.

### Thread Synchronization

To manage the interaction between threads safely and effectively:

- A **thread-safe queue** is employed to coordinate the crawling workload.
- Each crawling thread retrieves URLs from the queue and visits the corresponding pages.
- Discovered URLs from HTML pages or PDF documents are added back to the queue for future crawling.
- All identified broken links are stored in a **thread-safe list** shared across threads.
- Upon completion of the crawling process, the main thread utilizes this list to generate comprehensive reports.

### 🧭 Architecture Diagram

- [System Architecture – Miro Board](https://miro.com/app/board/uXjVIHfIqSo=/)

---

## 📐 Class Diagram

- [Class Diagram – Miro Board](https://miro.com/app/board/uXjVIJXjSXk=/)

---

## 🧩 Class Responsibilities

### `BrokenLinksCrawler`

This is the primary class of the application. It coordinates and manages the following components:

- `WorkerManager`
- `Crawler`
- `Report`
- `EmailReportSender`

The `WorkerManager` utilizes the `Crawler` for link processing. After crawling is complete, `Report` instances are responsible for generating output, and `EmailReportSender` handles optional email delivery of the report.

---

### `WorkerManager`

This class orchestrates task execution in parallel threads. It is initialized with a task and a `Processor` instance responsible for processing that task. Its responsibilities include:

- Creating a **task queue** and adding the initial task.
- Launching the specified number of worker threads.
- Each worker thread fetches tasks from the queue and delegates them to `Processor.process()` for handling.
- If `process()` identifies additional tasks during execution, they are added to the queue.
- The manager ensures **task uniqueness** by tracking previously seen tasks and avoiding duplicates.

> In the context of this system, a task refers to a **URL**, and processing means **retrieving its content and discovering new links**.

---

### `Processor`

An **abstract class** defining the interface for task processing. It includes a method `process()` that accepts and handles one task.

---

### `Crawler`

A concrete implementation of the `Processor` class. It is instantiated by `BrokenLinksCrawler` and passed to the `WorkerManager` for use in concurrent task execution.

The `process()` method is thread-safe and may be invoked by multiple threads simultaneously. Core responsibilities include:

- Fetching the content of a URL
- Parsing HTML and PDF content to identify embedded links
- Determining which links should be validated or added to the crawl queue, and identifying those that are considered broken.
- Broken links are recorded in a thread-safe list, which is later utilized for generating comprehensive reports.

---

### `Link`

This class encapsulates information about a hyperlink. Each instance includes:

- The target **URL**
- The **depth** in the crawl hierarchy
- The **referring page** from which the link was discovered

> Implementation Note: `__eq__()` and `__hash__()` should be defined to support comparison and efficient storage in hash-based collections, such as `set`.

---

### `LinkStatus`

An `enum` representing the possible states of a `Link` object:

- `NOT_VISITED`
- `VISITED`
- `NO_SUCH_DOMAIN`
- `NO_SUCH_PAGE`
- `HTTP_INSTEAD_OF_HTTPS`
- `OTHER_ERROR`

> Status codes `NO_SUCH_DOMAIN`, `NO_SUCH_PAGE`, and `HTTP_INSTEAD_OF_HTTPS` indicate broken links, as defined in the system requirements. The `OTHER_ERROR` status is reserved for miscellaneous fetch failures.

---

### `Report`

An **abstract base class** that defines the interface for generating output reports.

---

### `JsonReport`

A concrete implementation of `Report` that generates structured reports in **JSON** format.

---

### `HumanReport`

A concrete implementation of `Report` that produces output in a **human-readable** format, suitable for console or log file review.

---

### `EmailReportSender`

This class is responsible for compiling and sending the generated report via email to predefined recipients.

---

### `ReportFactory`

A utility class for generating report instances based on user configuration or context. It returns objects implementing the `Report` interface, allowing for flexibility in how reports are handled.

