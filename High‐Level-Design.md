# 🧱 High-Level Design

## General Overview

### Multithreading Architecture

The system is designed to operate with multiple threads to improve performance and responsiveness:

- A **main thread** is responsible for initializing the application and generating the final reports.
- Multiple **crawling threads** work concurrently to handle link fetching. While one thread waits for an HTTP response, others continue dispatching new requests, thus maximizing efficiency.
- A **live display thread** shows the execution time and progress.

![threads timeline](https://github.com/user-attachments/assets/fcf710a4-7b4c-43ea-afe5-840d13235e4b)

### Thread Synchronization and data sharing

To manage the interaction between threads safely and effectively:

- A **thread-safe queue** is employed to coordinate the crawling workload.
- Each crawling thread retrieves URLs from the queue and visits the corresponding pages.
- Discovered URLs from HTML pages or PDF documents are added back to the queue for future crawling.
- All identified broken links are stored in a **thread-safe list** shared across threads.
- The live display thread uses both the queue and the list to update the display during crawling.
- Upon crawling completion of the crawling process, the main thread utilizes this list to generate comprehensive reports.


![threads_data_sharing_diagram](https://github.com/user-attachments/assets/54b53905-ac1a-49c7-9d67-e946876e5277)

---

## 📐 Class Diagram

[![View Miro Board](https://github.com/yohayonyon/blc/blob/main/images/class_diagram.jpg)](https://miro.com/app/board/uXjVIJXjSXk=/)

---

## 🧩 Class Responsibilities
Note: The Enum classes (LinkStatus, EmailMode, and ReportType) are omitted from the diagram for clarity and simplicity.

### `BrokenLinksCrawler`

This is the primary class of the application. It coordinates and manages the following components:

- [`WorkerManager`](#workermanager)
- [`Crawler`](#crawler)
- [`Report`](#report)
- [`EmailReportSender`](#emailreportsender)

The [`WorkerManager`](#workermanager) utilizes the [`Crawler`](#crawler) for link processing. After crawling is complete, [`Report`](#report) instances are responsible for generating output, and [`EmailReportSender`](#emailreportsender) handles optional email delivery of the report.

---

### `WorkerManager`

This class orchestrates task execution in parallel threads. It is initialized with a task and a [`Processor`](#processor) instance responsible for processing that task. Its responsibilities include:

- Creating a **task queue** and adding the initial task.
- Launching the specified number of worker threads.
- Each worker thread fetches tasks from the queue and delegates them to [`Processor.process()`](#processor) for handling.
- If `process()` identifies additional tasks during execution, they are added to the queue.
- The manager ensures **task uniqueness** by tracking previously seen tasks and avoiding duplicates.

> In the context of this system, a task refers to a **URL**, and processing means **retrieving its content and discovering new links**.

---

### `Processor`

An **abstract class** defining the interface for task processing. It includes a method `process()` that accepts and handles one task.

---

### `Crawler`

A concrete implementation of the [`Processor`](#processor) class. It is instantiated by [`BrokenLinksCrawler`](#brokenlinkscrawler) and passed to the [`WorkerManager`](#workermanager) for use in concurrent task execution.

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
- The **status** of link (refer to [`LinkStatus`](#linkstatus) below)
- An optional **error text** 

> A Python implementation Note: `__eq__()` and `__hash__()` should be defined to support comparison and efficient storage in hash-based collections, such as `set`.

---

### `LinkStatus`

An `enum` representing the possible states of a [`Link`](#link) object:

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

### `JsonReport`, `HumanReport` and `HtmlReport`

Concrete implementation of [`Report`](#report) that generates structured reports in JSON, human-readable text and HTML formats.

---

### `EmailReportSender`

This class is responsible for compiling and sending a report via email to predefined recipients. The method of delivery may vary depending on the report type.

---

### `ReportFactory`

A utility class for generating report instances based on user configuration. It returns objects implementing the [`Report`](#report) interface.

---

### `EmailMode` and `ReportType`

These are Enum classes that define the available options for email sending behavior and report formats, respectively.
