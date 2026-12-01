# VTYS (Database Systems Coursework)

## Project Overview

Assignments for a database systems course ("Veri Tabanı Yönetim Sistemleri"), written in Turkish. The repository contains SQL scripts and a PDF document. It is coursework, not an application.

## Features

- `veritabanikutuphanesorgusu`: a T-SQL script that creates the `dbkutuphane` library database with the tables `Adresler`, `Uyeler`, `Kutuphane`, `Kitaplar`, `Kategoriler`, `Yazarlar` and `Emanet`.
- `odev 3` and `odev 4`: assignment questions with SQL queries for a vehicle trading scenario (customers, purchases and sales), using joins, grouping and subqueries.
- `VeriTabanıÖdevi.pdf`: a 3-page assignment document.

## Technologies Used

- SQL (Transact-SQL / SQL Server syntax, e.g. `dbo.` schema prefix)

## Project Structure

```
VTYS/
├── veritabanikutuphanesorgusu   Library database creation script
├── odev 3                       Assignment 3 (SQL queries)
├── odev 4                       Assignment 4 (SQL queries)
└── VeriTabanıÖdevi.pdf          Assignment document
```

The files have no `.sql` extension, but they are plain text.

## Installation

No installation is needed. To try the scripts, use SQL Server (or SQL Server Management Studio) and run `veritabanikutuphanesorgusu`. The queries in `odev 3` and `odev 4` refer to tables (such as `musteri`, `satislar`) whose creation script is not included in this repository.

## Configuration

None.

## Usage

Open the files in a text editor or run them in a SQL Server query window.

## Testing

There are no tests.

## Future Improvements

- Rename the files with a `.sql` extension and descriptive names.
- Add the table creation script for the vehicle trading assignments.

## License

No license has been specified for this repository.
