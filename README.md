# Data Warehousing

Coursework for CMM531 Data Warehousing by Siddharth Bhalchandra Patil. It builds a small data warehouse for library loans: a SQL Server source database, an SSIS package that loads the dimensions, an SSAS cube called Riverside Loans, and four MDX queries.

## Files

| File | What it is |
| --- | --- |
| [Scripts_2618191.docx](Scripts_2618191.docx) | All SQL scripts, the XML and CSV book data, and screenshots of each step |
| [SSIS_2618191.zip](SSIS_2618191.zip) | Visual Studio project for the ETL package |
| [SSAS_2618191.zip](SSAS_2618191.zip) | Visual Studio project for the cube |
| [SSAS_1.mdx](SSAS_1.mdx) | All measures by member city |
| [SSAS_2.mdx](SSAS_2.mdx) | Late fees by year and branch, for members in Aberdeen |
| [SSAS_3.mdx](SSAS_3.mdx) | Loan count for each Technology book by year |
| [SSAS_4.mdx](SSAS_4.mdx) | Branch and genre pairs with more than 2 loans in 2025 |

## Warehouse design

A star schema in `library_destination`, with one row in the fact table per loan.

| Table | Rows | Contents |
| --- | --- | --- |
| `FactLoans` | 36 | Loan duration in days and late fee |
| `DimMember` | 8 | Full name, city, join date |
| `DimStaff` | 3 | Staff name, branch |
| `DimBook` | 10 | Title, genre, replacement cost, source |
| `DimDate` | 36 | Date, day, month, year, quarter |

Books come from three places: 4 from SQL Server, 3 from a CSV file and 3 from an XML file. The package converts the data types, joins the rows with a Union All, and records where each book came from in the `Source` column.

`FactLoans` is loaded by a SQL script after the package has run. For a book that has not been returned, loan duration is counted up to the due date.

## How to run it

You need SQL Server with Analysis Services, and Visual Studio with the Integration Services and Analysis Services extensions. The SSIS project targets SQL Server 2025.

1. Run the scripts for tasks 1.1 to 1.3 in `Scripts_2618191.docx` to create both databases and add the source data.
2. Save the book data from tasks 1.4 and 1.5 as `books_xml.xml` and `books_csv.csv`. The package also needs a schema file, `books_xml.xsd`, which the XML Source editor in SSIS can generate.
3. Unzip `SSIS_2618191.zip` and open the solution. The package looks for the book files in `H:\CMM531\Assessment\Data\`, so change those paths to match your folder.
4. Run the package, then run the `FactLoans` insert script from the document.
5. Unzip `SSAS_2618191.zip`, open the solution, and deploy and process the cube.
6. Run the `.mdx` files in SQL Server Management Studio.

Both projects connect to the local default SQL Server instance.
