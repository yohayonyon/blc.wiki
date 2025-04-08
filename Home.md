<!-----

You have some errors, warnings, or alerts. If you are using reckless mode, turn it off to see useful information and inline alerts.
* ERRORs: 0
* WARNINGs: 0
* ALERTS: 2

Conversion time: 2.074 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β44
* Tue Apr 08 2025 04:03:14 GMT-0700 (PDT)
* Source doc: BLC - SRD
* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server. NOTE: Images in exported zip file from Google Docs may not appear in  the same order as they do in your doc. Please check the images!


WARNING:
You have 10 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 2.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Broken Links Crawler


# <p dir="rtl">
פרוייקט בהנדסת חשמל ב'</p>



# <p dir="rtl">
04401690</p>



# <p dir="rtl">
יוחאי אוחיון</p>



# <p dir="rtl">
</p>



[TOC]



# <p dir="rtl">
</p>



# <p dir="rtl">
דרישות</p>




1. דרישות מערכת
    1. המערכת תתמוך בסריקת אתר אינטרנט ותספק רשימה של כל הלינקים הבעייתיים (כפי שיוגדרו להלן) שיתגלו.
    2. המערכת תעבוד בסביבת Linux Ubuntu ותפותח בשפת Python.
    3. המערכת תופעל דרך שורת הפקודה (Command-Line) ותקלוט את כל הנתונים כפרמטרים.
2. ניהול תורים ומקביליות
    4. המערכת תשתמש במנגנון Producer-Consumer או פתרון דומה לניהול תור הסריקה.
    5. יש ליישם מנגנון נעילה על התור למניעת התנגשויות בבדיקת הלינקים.
    6. המשתמש יוכל לקבוע את מספר ה-threads שישמשו לבדיקה.
    7. אם אפשרי, המערכת תזהה את מספר הליבות הקיימות ותתאים את רמת המקביליות באופן אוטומטי.
    8. המערכת לא תסרוק פעמיים את אותה הכתובת.
3. בדיקת לינקים וזיהוי תקלות
    9. המערכת תזהה את סוגי התקלות הבאים:
        1. לינק מוביל לקובץ שלא קיים (404 Not Found).
        2. לינק עם שינוי מ-HTTP ל-HTTPS ללא התאמה במקור.
        3. המערכת תזהה מקרים בהם אתר מחזיר סטטוס 200, אך בפועל מדובר בדף שגיאה מעוצב. כגון 404 מדומה ב-WordPress).
        4. שגיאה 403 - השם לא קיים ב-DNS
    10. לינק חיצוני הוא לינק שאף אחת מכתובות האתרים לסריקה לא מתחילה אותו. בעת בדיקת לינקים חיצוניים המערכת תוודא שהלינק קיים אך לא תבצע סריקה מעמיקה.
4. פרמטרים להגדרה
    11. אפשרות לקביעת מספר ה-threads הפועלים במקביל.
    12. קביעת עומק הסריקה (כמה רמות פנימה לבדוק).
    13. בחירת פורמט הפלט (JSON או קובץ אחר לקריאה נוחה).
    14. רשות - לאפשר למשתמש להחליט האם לבצע Parsing למסמכי PDF כדי לזהות לינקים בתוכם.
    15. רמת פירוט הפלט במסך:
        5. מצב שקט (Silent mode) ללא הדפסות למסך.
        6. אפשרות להדפסת זמן ריצה, התקדמות ומידע על מצב הבדיקה.
5. תוצאות ופלט
    16. לכל לינק בעייתי, הפלט יכלול:
        7. את הלינק
        8. סוג השגיאה שהתגלתה כמפורט בסעיף 3.1.
        9. באיזה עמוד הלינק מופיע
    17. הפלט יכלול זמן את זמן הריצה של המערכת בפורמט ימים, שעות, דקות ושניות.
6. שליחת דוחות במייל
    18. המערכת תתמוך באפשרות לשליחת דוח תוצאות הבדיקה במייל.
    19. המשתמש יוכל להגדיר מתי יישלח דו"ח באימייל:
        10. אף פעם
        11. רק אם התגלו שגיאות
        12. תמיד
7. התוכנה צריכה לעבוד לפחות על 3 בכתובות הבאות:
    20. [https://webee.technion.ac.il/~ayellet/](https://webee.technion.ac.il/~ayellet/)
    21. [https://cgm.technion.ac.il/](https://cgm.technion.ac.il/)
    22. [https://ece.technion.ac.il/](https://ece.technion.ac.il/)


# <p dir="rtl">
</p>



# High Level Design


## A General Description


### The Threads In The System

The system will have a few threads:



1. A main thread to start the execution and generate the reports.
2. A few crawling threads to optimize the crawling work. Instead of waiting for an HTTP reply, another thread will send another request.


### Threads Synchronization

A thread-safe queue will be used to synchronize the crawling threads work. Each crawling thread will get URLs from the queue and visit them. It will look for URLs on the visited page or PDF file that it finds. The found URLs will be put back to the queue to be visited later by any crawling thread.

All the broken links found by the crawling threads will be appended to a thread-safe list. After the crawling is done this list will be used by the main thread to generate the reports.




<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")



[https://miro.com/app/board/uXjVIHfIqSo=/](https://miro.com/app/board/uXjVIHfIqSo=/)


## A Class Diagram




<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")



[https://miro.com/app/board/uXjVIJXjSXk=/](https://miro.com/app/board/uXjVIJXjSXk=/)


## The Classes Roles



1. BrokenLinksCrawler

    The main class of the app; It will contain instances of the following classes:

1. WorkerManager
2. Crawler
3. Report
4. EmailReportSender

    The WorkerManger Instance will get The Crawler instance to work with. After the crawling is done the instances of Report will generate reports. The instance of EmailSender will email the report.

2. WorkerManager

    A class that receives a task and a Processor object that can process tasks. WorkerManager creates a task queue and adds the given task to it. Then it starts as many threads as asked to get the work done in parallel. On every thread WorkerManager gets a task out of the queue and uses Processor.process() to process it. If Processor.process() found during processing other tasks that should be done, WorkerManager put them in the queue. The work is done when the queue is empty.


    This class has a feature of not repeating the same task. It means that it remembers all the tasks that were put in the queue and does not put the same task in the queue more than once.


    In our case a task is a link and processing it means fetching it and finding more links in it.

3. Processor 

    An abstract class; Its method process() should process one task.

4. Crawler

    An implementation of Processor; An instance of this class is created by an instance of BrokenLinksCrawler and given to WorkerManager to process tasks (links in our case).


    The method Crawler.process() may be executed in parallel by a few threads.


    This class contains the following logic:

1. Fetching a URL
2. Parsing HTML pages and PDF files and finding URLs in them
3. Deciding what URLs should be tested and/or crawled later.
5. Link

    A class to hold a link’s data; Beside of the URL it includes its depth and on what URL it was found.


    An implementation note: __eq__() and __hash__() should be implemented so that links may be compared and saved in hash-containers (set on our case).

6. LinkStatus

    An enum class that holds the possible states of a Link:

1. NOT_VISITED
2. VISITED
3. NO_SUCH_DOMAIN
4. NO_SUCH_PAGE
5. HTTP_INSTEAD_OF_HTTPS
6. OTHER_ERROR

    3, 4 and 5 are the broken links as defined on the requirements. 6 will be used for other fetching errors.

7. Report

    An abstract class that defines the interface to generating a report

8. JsonReport

    An implementation of Report; It generates a report in JSON format.

9. HumanReport

    An implementation of Report; It generates a report in a human readable format.

10. EmailReportSender

    Generates and sends an email report

11. ReportFactory

    Creates and returns an instance of one of the implementations of Report; The calling environment should use the interface of Report on the object that was created.


    



# Implementation Notes


## Environement and Tools

Some technical details about the environment and tools that were used in this project:



1. **OS **- Mainly Windows; Later on Ubuntu 24.04.1 LTS was used over WSL according to the requirements.
2. **Programming language **- Python 3.12.3
3. **IDE **- Mainly PyCharm Community; Later on PyCharm Professinal was used for WSL integration.
4. **Version control **- GitHub was used. The code is [here](https://github.com/yohayonyon/blc).
5. **Packages dependencies** - According to the common practice the file requirements.txt under the main code directory contains all the dependencies.


## Coding

As mentioned above, he code is [here](https://github.com/yohayonyon/blc).

The PEP8 coding convention was followed and enforced by the IDE.

The documentation is minimal. A readable code was preferred.


## Concurrency Safety

Three data containers are used by multiple threads. This is how concurrency safety is implemented for every one:



1. The queue urls_to_visit is read and changed by all the threads in the system. The Python native Queue.queue type is used as it is thread safe.
2. The set visited_urls is used by all the crawling threads. The concurrency safey was achieved with a lock. Only one thread can access it on the same time.
3. The list broken_urls is used by all the crawling threads and the main thread. The concurrency safey was achieved with a lock used by the crawling threads. Only one crawling thread can access it on the same time. After the crawling step, this list is not changed and the main thread is the only reader.


# Command Line Activation


## General

The main class BrokenLinksCrawler was wrapped so that it can be activated from a command line.


## Usage

blc.py 	[-h] [-t THREADS] [-d DEPTH] [-s]

            [-v--log_verbosity {none,trace,debug,info,success,warning,error,critical}]

            [--log_file LOG_FILE] [--human_report HUMAN_REPORT]

            [--json_report JSON_REPORT] [--log_display LOG_DISPLAY]

            [--email_to EMAIL_TO]

            [--email_report_mode {never,errors,always}]

            url


## The Command Line Arguments Description


### Positional Arguments



1. **url **- A website URL to crawl


### Options



1. **--help **- Show this help message and exit
2. **-t, --threads THREADS **- Number of threads to execute in parallel
3. **-d, --depth DEPTH **-  Maximum crawl depth
4. **-s, --silent **- Suppress live terminal output
5. **-v, -log_verbosity {none,trace,debug,info,success,warning,error,critical}** - Log verbosity level
6. **--log_file LOG_FILE **- Change the log file name from blc.log
7. **--human_report HUMAN_REPORT **- Change the human-readable report file name from report.txt
8. **--json_report JSON_REPORT **- Change the json report file name from report.json
9. **--log_display LOG_DISPLAY **- If set log will be printed also to stdout
10. **--email_to EMAIL_TO **- Destination email address for sending report
11. **--email_report_mode {never,errors,always}** - When to send the report via email


# 


# Testing


## Test Set

Three sites were given to test the program on:



1. [https://webee.technion.ac.il/~ayellet/](https://webee.technion.ac.il/~ayellet/)
2. [https://cgm.technion.ac.il/](https://cgm.technion.ac.il/)
3. [https://ece.technion.ac.il/](https://ece.technion.ac.il/)

The following URLs were designed for testing and were used as well:



1. [http://saucedemo.com/](http://saucedemo.com/)
2. [https://ultimateqa.com/automation](https://ultimateqa.com/automation)
3. [https://gh-users-search.netlify.app/](https://gh-users-search.netlify.app/)
4. [https://thinking-tester-contact-list.herokuapp.com/](https://thinking-tester-contact-list.herokuapp.com/)
5. [https://www.telerik.com/support/demos](https://www.telerik.com/support/demos)
6. [http://webdriveruniversity.com/index.html](http://webdriveruniversity.com/index.html)
7. [https://demo.applitools.com/](https://demo.applitools.com/)
8. [http://the-internet.herokuapp.com/](http://the-internet.herokuapp.com/)
9. [https://parabank.parasoft.com/parabank/index.htm](https://parabank.parasoft.com/parabank/index.htm)
10. [https://restful-booker.herokuapp.com/](https://restful-booker.herokuapp.com/)
11. [https://jsonplaceholder.typicode.com/](https://jsonplaceholder.typicode.com/)
12. [https://httpbin.org/#/](https://httpbin.org/#/)
13. [https://httpbin.org/#/](https://httpbin.org/#/)
14. [https://petstore.swagger.io/](https://petstore.swagger.io/)
15. [http://automationpractice.com/index.php](http://automationpractice.com/index.php)
16. [http://demoqa.com/](http://demoqa.com/)
17. [https://compendiumdev.co.uk/](https://compendiumdev.co.uk/)


## Test Methods



1. Debug log inspection - the debug log is very detailed and gives a clear picture of the program flow.
2. Comparing results to other crawling tools - 


## Known Issues

The only known issue is that some websites qre not fetched by the crawler though they are successfully fetch by browsers. This issue will be discussed in the following part of this document.

There are no other known issues. All the requirements including the PDF parsing non-mandatory requirements were met.


# Crawler URLs Fetching Issues

Sometimes URLs were not fetched successfully by the crawler, though they were fetched successfully using a browser. This section will describe the various error that were seen and the attempts to overcome them.


## URLs with Special Characters

URLs with special characters like Hebrew letters were not openned by the crawler. Encoding the URL with IDNA (Internationalized Domain Names in Applications) solved this issue.


## SSL Verification Error

The crawler encountered SSL verification errors. The causes wre two:



1. Misconfigured sites that do not provide a complete certificate chain (e.g., missing intermediate certificates). 
2. Sites that needed the crawler certificate to continue.

The final solution has two steps:



1. Update system CAs and send it (using the lib certifi). If the problem is #2, this is enough.
2. Retry without SSL verification. This solves #1.


## Web Server that Actively Blocked The Crawler

Some websites actively blocked the attempt to fetch pages. The error was - “No connection could be made because the target machine actively refused it”. A few attempts to overcome this were done. Those attempt are described below.


### Obeying To robots.txt

Most websites has a file named robots.txt under their main domain. It contains directives to robots that want to crawl in the website.

A few attempts to parse and consider the directives in this file were done, but those attempts were left out of the final code. The reasons:



1. Websites still blocked the crawler. There was no improvement.
2. If a link appears under the given domain, the crawler’s goal is to verify that it is not broken regardless of the site policy.


# What’s next?



1. Registration - 00440169 or 044169
2. ~~Move to Linux Ubuntu~~
3. ~~Normaliaze all URLs to be with or without / pm the end.~~
4. ~~Handle cuurent_url#something as out of domain URLs.~~
5. Fix crawling issues, if not possible document. Robots.txt
    1. 2025-04-05 17:30:41 | ERROR    | Worker-1 | Fetching https://lihi.net.technion.ac.il/ got HTTPSConnectionPool(host='lihi.net.technion.ac.il', port=443): Max retries exceeded with url: / (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1002)')))
        1. [http://www.technion.ac.il/](http://www.technion.ac.il/)
        2. 
    2. HTTPConnectionPool(host='moodle.technion.ac.il', port=80): Max retries exceeded with url: /course/view.php?id=1905 (Caused by NewConnectionError('&lt;urllib3.connection.HTTPConnection object at 0x0000028504132390>: Failed to establish a new connection: [WinError 10061] No connection could be made because the target machine actively refused it'))
        3. [http://moodle.technion.ac.il/course/view.php?id=1905](http://moodle.technion.ac.il/course/view.php?id=1905)
        4. [http://www.technion.ac.il/~sagikatz/siggraph_issues.htm](http://www.technion.ac.il/~sagikatz/siggraph_issues.htm)
        5. [http://www.ee.technion.ac.il/](http://www.ee.technion.ac.il/)
        6. [https://webee.technion.ac.il/~ayellet/students.html](https://webee.technion.ac.il/~ayellet/students.html)
        7. [https://webee.technion.ac.il/~ayellet/students.html](https://webee.technion.ac.il/~ayellet/students.html)
        8. [http://www.technion.ac.il/~sagikatz](http://www.technion.ac.il/~sagikatz)
        9. 
        10. 
    3. Request took too long
        11. [http://www.focus.technion.ac.il/June14/research_story3.asp](http://www.focus.technion.ac.il/June14/research_story3.asp)
        12. [http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/DstnctSal/](http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/DstnctSal/)
        13. [http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/FGEval/](http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/FGEval/)
        14. [http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/HDR/HDR.html](http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/HDR/HDR.html)
        15. [http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/OTC/](http://cgm.technion.ac.il/Computer-Graphics-Multimedia/Software/OTC/)
        16. [http://lihi.eew.technion.ac.il/](http://lihi.eew.technion.ac.il/)
        17. [http://www.cs.technion.ac.il/~ytzur](http://www.cs.technion.ac.il/~ytzur)
        18. http://tx.technion.ac.il/~michkol
    4. 2025-04-05 17:30:41 | DEBUG    | Worker-1 | Fetching https://www.linkedin.com/in/lihi-zelnik/ in depth 2

    2025-04-05 17:30:41 | DEBUG    | Worker-1 | Header request successful - **999**

    5. 2025-04-05 17:30:41 | DEBUG    | Worker-1 | https://www.linkedin.com/in/lihi-zelnik/ is not under https://cgm.technion.ac.il, so not fetching and parsing page. - **Is that a correct behavior?**
    6. 2025-04-05 17:30:42 | DEBUG    | Worker-1 | Fetching https://hovav.cgm.technion.ac.il/ in depth 2

    2025-04-05 17:30:42 | DEBUG    | Worker-1 | Header request successful - **403**

    7. 2025-04-05 17:30:43 | DEBUG    | Worker-1 | Fetching https://scholar.google.com/citations?user=d30gRrcAAAAJ&hl=iw in depth 2

    2025-04-05 17:30:43 | DEBUG    | Worker-1 | Header request successful - **429**

    8. 2025-04-05 17:30:43 | DEBUG    | Worker-1 | Fetching https://twitter.com/amir_belder in depth 2

    2025-04-05 17:30:44 | DEBUG    | Worker-1 | Header request successful - **403**

    9. 2025-04-05 17:31:23 | DEBUG    | Worker-1 | Fetching https://www.sciencedirect.com/science/article/pii/S0097849322001030 in depth 2

    2025-04-05 17:31:24 | DEBUG    | Worker-1 | Header request successful - **403**

    10. 2025-04-05 17:31:32 | ERROR    | Worker-1 | Fetching https://cgm.technion.ac.il/wp-content/uploads/2024/07/Reassembly2d_Sources.zip got TimeoutError: **Request took too long.**
6. Experiment threads number influence and add to report
7. Add output examples to the document
8. Finalize this document
9. Prepare slides for 30 minutes
10. Email - make it work.

    	
