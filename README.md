# Database-simple-information-system

Oracle SQL schema and a C++ ODBC console information system for university professor records.

## Overview

This repository implements a simple relational database information system for managing university courses, prerequisites, professors, phone numbers, offerings, and teaching assignments. It pairs SQL schema/seed/query scripts written for Oracle SQL with a Windows C++ console client (`main.cpp`) that connects via ODBC to let professors log in and query teaching, supervision, and administrative data.

## Tech Stack

![SQL](https://img.shields.io/badge/Database-Oracle%20SQL-F80000?logo=oracle&logoColor=white)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![ODBC](https://img.shields.io/badge/API-ODBC-blue)
![Course](https://img.shields.io/badge/Course-COMP3311-orange)

## Features / Modules

- **Relational Schema (`create_tables-1.sql`)**: Defines tables for `course`, `prof`, `prof_phone`, `prerequisite`, `offering`, `prof_teach`, and related entities with primary and foreign key constraints.
- **Sample Data (`insert_records.sql`)**: Populates the schema with sample university records for testing queries and the CLI application.
- **SQL Queries (`query.sql`)**: Contains standalone SQL queries exercising the relational schema.
- **Schema Cleanup (`drop_tables-1.sql`)**: Drops the database tables in dependency order for clean resets.
- **C++ Console CLI (`main.cpp`)**: Connects to Oracle via ODBC, authenticates professors via `userLogin()`, and provides menus to view course offerings (`showTeach`), TAs (`showTAs`), prerequisites (`showPre`), supervised students (`showSuper`, `showSuperGroup`), and add phone numbers (`addPhone`).

## Project Structure

```text
Database-simple-information-system/
├── create_tables-1.sql   # Table creation DDL (run first)
├── insert_records.sql    # Sample data DML (run second)
├── query.sql             # Sample SQL queries (run third)
├── drop_tables-1.sql     # Cleanup script to drop tables
└── main.cpp              # C++ ODBC console client (Windows / VS 2019)
```

## How to Run

### 1. Set Up the Database (Oracle SQL)

Execute the SQL scripts in order:

```text
create_tables-1.sql  →  insert_records.sql  →  query.sql
```

Use `drop_tables-1.sql` when you need to reset the database tables.

### 2. Compile and Run `main.cpp`

`main.cpp` uses Windows ODBC headers (`<windows.h>`, `<sql.h>`, `<sqlext.h>`, `<conio.h>`) and targets Visual Studio 2019. You can build it in VS 2019 or via `g++` on Windows (MinGW) by linking `odbc32`:

```bash
g++ main.cpp -o info_system.exe -lodbc32
./info_system.exe
```

Configure your Oracle ODBC Data Source Name (DSN) and credentials in `ConnectDB()` before running. See source for details.

## Example Usage / Output

Upon successful connection and login, the console displays:

```text
============ Information System for Professors ===============
```

From there, navigate the teaching, supervision, and administrative menu options. See source for details.

## Course / Author

- **Course**: COMP3311 (Database Management Systems) — HKUST
- **Author**: GrassHenry (Wong Hei Hung)

## License

MIT
