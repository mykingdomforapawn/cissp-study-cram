A **database management system (DBMS)** stores, organizes, and controls access to data for applications. Databases hold an organization's most valuable data in one place, so both the structure and the connections to them matter for security.

## Database Models

| Model | Structure | Notes |
|---|---|---|
| **Relational** | Data in **tables** (rows and columns) linked by keys, queried with **SQL** | The dominant model; supports strong integrity rules |
| **Hierarchical** | A **tree**: each record has one parent and may have many children | Fast for fixed one-to-many data; rigid and cannot express many-to-many |
| **Network** | Records linked in a **graph**, allowing many-to-many relationships | Flexible links, complex to manage |
| **Object-oriented** | Stores objects (data and methods) directly | Fits object-oriented applications (see [[Object-Oriented Programming]]) |
| **NoSQL** | Non-relational stores built for scale and flexible structure | See below |
| **Distributed** | Data spread across multiple sites, often replicated | Availability and performance, but harder to keep consistent and secure |

## Relational Database Terms

- **Table (relation)** — rows are **records (tuples)**, columns are **fields (attributes)**. **Cardinality** is the number of rows; **degree** is the number of columns.
- **Primary key** — uniquely identifies each row. A **candidate key** could serve as the primary key, and the candidates not chosen are **alternate keys**. A **foreign key** in one table refers to the primary key of another, which links them and is what **enforces referential integrity**.
- **Schema** — the structure of the database: tables, fields, and relationships.
- **View** — a stored query presenting selected data as a virtual table, used to show a user only some rows or columns (see [[Database Security]]).
- **SQL** is made of a **data definition language (DDL)** that creates and changes structure and a **data manipulation language (DML)** that reads and changes data.

**Integrity rules** keep the data trustworthy:

- **Entity integrity** — every row has a unique, non-null primary key.
- **Referential integrity** — every foreign key matches an existing primary key, so there are no orphaned references.
- **Semantic integrity** — values obey the rules of their field: correct data type, allowed range, valid format.

## NoSQL

**NoSQL** databases give up the fixed relational structure for scale, speed, and flexibility. Main types:

- **Key-value** — a simple store of values looked up by key.
- **Document** — flexible, self-describing records (JSON-like).
- **Column-family** — wide tables optimized for very large datasets.
- **Graph** — nodes and relationships, for highly connected data.

Security concerns: many NoSQL systems shipped with **weak default security** (no authentication, open to the network), have **less mature access control and auditing**, often relax consistency, and are **still vulnerable to injection** through their own query languages.

## Data Warehouses and Data Mining

A **data warehouse** is a large central repository that combines data from many operational databases for analysis and reporting. Smaller subject-specific subsets are **data marts**. Data is loaded through **extract, transform, load (ETL)**. **Data mining** searches the warehouse for patterns and trends, and **metadata** describes the data. A warehouse concentrates sensitive data from many sources, so it needs the strictest access control and is the classic setting for aggregation and inference problems (see [[Database Security]]).

## Connecting Applications: ODBC

**Open Database Connectivity (ODBC)** is a standard interface that lets applications talk to **any supported database through a driver**, without being written for a specific DBMS. It acts as a **proxy** between the application and the back-end DBMS, which simplifies the programmer's work. The application is independent of the back end, so the database can be changed without rewriting it.

Security concern: ODBC lets a client connect **directly to the database**, which can **bypass the application's own access controls**, and the connection settings often hold stored credentials. Restrict direct database access, keep credentials out of client configuration, and give connecting accounts only the access they need. The same applies to similar interfaces such as JDBC.

## Key Points

- **Relational is the main model**: tables, primary and foreign keys, SQL. **Hierarchical** is a one-parent tree.
- **Integrity: entity (unique non-null key), referential (foreign keys match), semantic (valid values).**
- **NoSQL trades structure for scale** and has had weaker built-in security.
- **A data warehouse concentrates data** and raises aggregation and inference risk.
- **ODBC decouples applications from the DBMS** but can bypass application controls.
