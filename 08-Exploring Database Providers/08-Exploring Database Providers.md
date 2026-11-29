# Republic of the Philippines
## Sorsogon State University
**COLLEGE OF INFORMATION COMMUNICATIONS TECHNOLOGY**  
Bulan Campus | Zone 8, Bulan, Sorsogon  
Tel. No.: 056 311-0103 | Email Address: cict@sorsu.edu.ph  

---

**ASSIGNMENT: EXPLORING DATABASE PROVIDERS**  
**CC 101 - Introduction to Computing**  

* **Name:** MICA ROSE D. MERJUDIO  
* **Block:** BSCS 1-1  
* **Date:** NOVEMBER 19, 2026  
* **Instructor:** Prof. John Mark Gabrentina  

---

### Assignment Overview

In the lecture, you learned what a database and a Database Management System (DBMS) are, and that databases can be relational or NoSQL. In this assignment, you will research real database products used by companies, government offices, schools, and app developers. You will find out who provides each one, what type of database it is, and what kind of work it is best for.

#### General Instructions
* This is an individual assignment.
* Write your answers in your own words. Copying text directly from a website without quotation marks and citation is plagiarism and will receive zero points for that part.
* Use credible sources such as the official website or documentation of each database product, and reputable technology publications. Wikipedia may help you find leads, but do not use it as one of your cited sources.
* Submit one file in PDF format.

---

## What You Will Do

### Part A. Choose Five Database Products

Choose five (5) database products to research. Your list must include:
* at least three (3) relational databases, and
* at least two (2) NoSQL databases.

You may choose from the list below or research other products not listed.

#### Table 1. Suggested database products

| Relational | NoSQL |
| :--- | :--- |
| MySQL | MongoDB |
| MariaDB | Firebase Cloud Firestore |
| PostgreSQL | Redis |
| Microsoft SQL Server | Apache Cassandra |
| Oracle Database | Neo4j |
| SQLite | Amazon DynamoDB |
| IBM Db2 | Apache CouchDB |

---

### Part B. Complete the Comparison Table

Make a table like the one below and fill it in for your five database products. Use these columns:
* **Database (Developer)** – the product name and the company or organization that develops it (e.g., MySQL (Oracle Corporation)).
* **Type** – relational or NoSQL. For NoSQL, also state the kind: document, key-value, wide-column, or graph.
* **License** – open-source, commercial (paid), or free with paid editions.
* **Best For** – the kind of system or work the database is most suitable for.

#### Table 2. Comparison table format (with example row)

| No. | Database (Developer) | Type | License | Best For |
| :---: | :--- | :--- | :--- | :--- |
| **Ex.** | Microsoft Access (Microsoft) | Relational, desktop | Commercial (part of Microsoft 365) | Small personal or office databases used on one computer or by a few users |
| **1** | MySQL (Oracle Corporation) | Relational | Open-source (GPL) with commercial editions | Web applications, e-commerce transactions, and multi-user systems needing reliable relational storage |
| **2** | PostgreSQL (PostgreSQL Global Development Group) | Relational | Open-source (PostgreSQL License) | Data integrity, complex queries, analytics, enterprise apps, and mixed relational/JSON workloads |
| **3** | SQLite (D. Richard Hipp / SQLite development team; Hwaci) | Relational (embedded) | Public domain (free to use without a license) | Local single-file storage, mobile/desktop apps, embedded devices, and offline tools with no server setup |
| **4** | MongoDB (MongoDB, Inc.) | NoSQL (Document) | Open-source-style (SSPL v1.0 for recent versions) with commercial editions | Flexible, document-based application data, catalogs, content management, and scalable modern apps |
| **5** | Firebase Cloud Firestore (Google) | NoSQL (Document) | Free tier (Spark plan) with paid usage tier (Blaze plan) | Real-time mobile and web apps, chat/collaborative tools, and apps needing offline sync without managing servers |

---

### Part C. Write a Short Profile for Each Database

For each of your five database products, write a short profile using the headings below. Keep each item to one to three sentences.

#### 1. MySQL
* **Name and Developer:** MySQL is developed and maintained by Oracle Corporation. It is a widely used relational database management system that stores structured data in rows and columns while also supporting JSON data.
* **Deployment:** MySQL can be deployed on-premises on local servers or run in the cloud as a managed service or virtual machine instance. It can also be embedded inside software applications.
* **Real-World User:** Uber uses MySQL to power transactional systems. *(Source: Oracle ASEAN, "MySQL: Understanding What It Is and How It's Used")*.
* **One Strength:** MySQL is straightforward to set up and manage while supporting ACID transactions and high numbers of concurrent connections. This makes it dependable for growing web and transactional applications.
* **One Limitation:** Distributing commercial software bundled with MySQL outside GPL terms requires purchasing a commercial license from Oracle. Teams also have to plan replication and architecture carefully when scaling massive workloads.

#### 2. PostgreSQL
* **Name and Developer:** PostgreSQL is developed by a community of contributors overseen by the PostgreSQL Global Development Group. It is an extensible open-source relational database system that supports SQL and JSON querying.
* **Deployment:** PostgreSQL can be installed on-premises on servers or desktops and deployed across cloud environments. It can also be integrated into custom application stacks and embedded setups.
* **Real-World User:** Instagram relies on PostgreSQL to store core relational data such as users, posts, follows, and stories. *(Source: DEV Community, "Designing Instagram at Scale: A Complete System Design Deep Dive")*.
* **One Strength:** PostgreSQL emphasizes strict data integrity, ACID compliance, and standards-compliant SQL alongside rich data types and extensibility. It handles complex queries and analytical workloads smoothly.
* **One Limitation:** Because it is a full-featured client/server database engine, setting up, tuning, and maintaining it takes more administration than a lightweight embedded database. High connection counts can also require connection pooling tools.

#### 3. SQLite
* **Name and Developer:** SQLite is developed by its core SQLite development team (with developers employed through Hwaci). It is a self-contained, serverless, transactional SQL database engine that stores an entire database in a single disk file.
* **Deployment:** SQLite is embedded directly inside host applications rather than running as a separate server process. It runs locally on desktops, mobile devices, and embedded hardware.
* **Real-World User:** Adobe uses SQLite as an application file format in Photoshop Lightroom. *(Source: SQLite.org, "Well-Known Users Of SQLite")*.
* **One Strength:** SQLite requires zero server administration and keeps all tables, indexes, triggers, and views inside a single portable file. It provides ACID transactions and reliable local performance even without network access.
* **One Limitation:** Because it is designed as an embedded single-file engine rather than a central client/server system, it is not ideal for heavy concurrent writes across many networked users. Its main strength is local or embedded storage rather than multi-user server hosting.

#### 4. MongoDB
* **Name and Developer:** MongoDB is developed by MongoDB, Inc. It is a NoSQL document database that stores flexible JSON/BSON-style documents instead of rigid relational tables.
* **Deployment:** MongoDB can be self-managed on-premises or run as a fully managed cloud service through MongoDB Atlas. Developers can run it locally during development or scale it across distributed clusters.
* **Real-World User:** eBay uses MongoDB to store user shopping cart contents. *(Source: Mingo, "Which companies are using MongoDB")*.
* **One Strength:** MongoDB's document model adapts easily when application records have varying fields or evolving structures. It also scales smoothly for modern applications and content-heavy workloads.
* **One Limitation:** Its recent versions use the Server Side Public License (SSPL), which has specific conditions if someone offers the database as a service, requiring commercial licensing when those terms do not fit. Projects that depend heavily on strict relational joins across normalized tables may fit a relational database better.

#### 5. Firebase Cloud Firestore
* **Name and Developer:** Cloud Firestore is a NoSQL document database offered by Google as part of Firebase. It organizes data into collections and documents for web, mobile, and server applications.
* **Deployment:** Cloud Firestore is offered as a fully managed, serverless cloud service. Its client SDKs also cache data locally on devices so apps can read and write while offline and sync later.
* **Real-World User:** Duolingo uses Firebase infrastructure across its app ecosystem for cloud storage, functions, and messaging. *(Source: Career Karma, "Top 10 Big Companies Using Firebase")*.
* **One Strength:** Cloud Firestore provides real-time data synchronization across connected devices and offline support on mobile and web SDKs. It also removes server management overhead so teams can build features faster.
* **One Limitation:** Because it is a hosted cloud service billed by usage (reads, writes, deletes, storage, and network egress above free quotas), heavy read/write patterns can increase costs as traffic grows. It also ties applications closely to Google's cloud ecosystem and requires careful security rule setup.

---

### Part D. Recommend a Database

Read each situation below. Recommend one database product for each situation. It may be from your five or from Table 1. Explain your choice in three to five sentences, connecting your answer to the database's type and what it is best for.

1. **A campus library needs a system to record books, borrowers, and loans. Several library staff will use it at the same time from different computers.**  
   * **Recommendation & Explanation:** For the campus library system, I recommend MySQL. Library records, such as books, borrowers, and borrowed items, fit neatly into organized tables that link together, which is what a relational database is made for. MySQL is great at handling multiple users at the same time, so several library staff members can check books in and out from different computers without mixing up the records. It can run on a shared campus computer or online, making it a dependable and free option for tracking library activity accurately.

2. **A startup is building a mobile chat app. Messages must appear on thousands of users' phones in real time, and the data for each message can vary (text, photos, stickers).**  
   * **Recommendation & Explanation:** For the mobile chat startup, I recommend Firebase Cloud Firestore. In a chat app, messages can look different from one another, some are just plain text, while others include photos or stickers, and a NoSQL document database handles these changing formats without strict table rules. Cloud Firestore is built for instant updates, meaning new messages appear right away on thousands of phones as soon as they are sent. Since it runs in the cloud and saves recent data on the phone automatically, the startup does not have to set up its own servers.

3. **A sari-sari store owner wants a simple inventory program on a single laptop. There is no internet connection and no separate server.**  
   * **Recommendation & Explanation:** For the sari-sari store owner's inventory program, I recommend SQLite. Because the owner only uses one laptop and has no internet or separate server, an embedded relational database that works right inside the app is the easiest fit. SQLite saves all product names, stock counts, and prices in one simple file directly on the laptop without needing any extra setup. It keeps the store's records neat and reliable offline while remaining completely free to use.

---

### Part E. List Your References

* Career Karma. (2022, February 10). *Top 10 big companies using Firebase*. https://careerkarma.com/blog/companies-that-use-firebase/
* DEV Community. (2026, April 3). *Designing Instagram at scale: A complete system design deep dive*. https://dev.to/hungryformore/designing-instagram-at-scale-a-complete-system-design-deep-dive-49ef
* Firebase. (n.d.). *Firebase pricing*. Google. https://firebase.google.com/pricing
* Firebase. (n.d.). *Firebase pricing plans*. Google. https://firebase.google.com/docs/projects/billing/firebase-pricing-plans
* Mingo. (2023, June 13). *Which companies are using MongoDB*. https://mingo.io/blog/which-companies-are-using-mongodb
* MongoDB. (n.d.). *MongoDB licensing*. https://www.mongodb.com/legal/licensing/community-edition
* Oracle. (2024, August 29). *MySQL: Understanding what it is and how it's used*. Oracle ASEAN. https://www.oracle.com/asean/mysql/what-is-mysql/
* Oracle. (n.d.). *Commercial license for OEMS, ISVs and VARs*. MySQL. https://www.mysql.com/about/legal/licensing/oem/
* PostgreSQL Global Development Group. (n.d.). *License*. PostgreSQL. https://www.postgresql.org/about/licence/
* SQLite. (2025, May 31). *Appropriate uses for SQLite*. https://www.sqlite.org/whentouse.html
* SQLite. (2025, November 13). *About SQLite*. https://www.sqlite.org/about.html
* SQLite. (2026, January 12). *SQLite copyright*. https://www.sqlite.org/copyright.html
* SQLite. (n.d.). *Well-known users of SQLite*. https://www.sqlite.org/famous.html

---

### Format and Submission Requirements

* Write your full name, program and section, and date of submission at the top of the first page.
* Use Century Gothic, 11 pt, on $8.5 \times 13\text{ in}$ (long) paper with 1-inch margins.
* Organize your work using the headings Part B, Part C, Part D, and Part E.
* Save your file as `Lastname_Firstname_DatabaseProviders.pdf` (e.g., `Dela Cruz_Juan_DatabaseProviders.pdf`).

---

### Grading Rubric

#### Table 3. Grading rubric

| Criteria | Description | Points |
| :--- | :--- | :---: |
| **Completeness & Accuracy** | Five database products are researched (at least three relational and two NoSQL). All columns in the comparison table and all five profile items are filled in. The developer, type, license, and best use of each database are correct and match the cited sources. | 15 / 15 |
| **Recommendations** | Each of the three situations has a suitable database with a clear explanation linked to its type and best use. | 10 |
| **References** | At least five credible sources are listed in APA format. | 5 |
| **Format and Originality** | Follows the required format and headings, is written in the student's own words, and is free of copied text. | 5 |
| **Total** | | **50** |

*Note: Partial points are given for work that is incomplete or only partly correct in a criterion.*