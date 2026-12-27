# SQL Data Warehouse

A SQL Server warehouse that combines sales data from two business systems, a CRM and an ERP, into one clean model that is ready for analysis.

![Data architecture](docs/data_architecture.png)

## What it does

The data moves through three layers:

| Layer | Purpose | Scripts |
| --- | --- | --- |
| Bronze | Load six CSV files exactly as they arrive | `scripts/bronze/` |
| Silver | Clean and standardize the data | `scripts/silver/` |
| Gold | Present a star schema for analysis | `scripts/gold/` |

The gold layer has one fact view, `fact_sales`, and two dimension views, `dim_customers` and `dim_products`. Every column is described in the [data catalog](docs/data_catalog.md).

![Data model](docs/data_model.png)

## Data problems it fixes

- **Duplicate customers:** keeps only the newest record for each customer.
- **Mixed codes:** turns values such as `M`, `F`, `DE` and `USA` into full words.
- **Invalid dates:** replaces order, shipping and due dates that are zero or the wrong length with empty values.
- **Wrong sales amounts:** recalculates sales when they are missing, not positive, or do not equal quantity times price.
- **Mismatched IDs:** removes extra prefixes so that CRM and ERP customers can be joined.
- **Conflicting gender values:** trusts the CRM first and uses the ERP only to fill gaps.

The scripts in [`tests/`](tests) check for duplicate keys, extra spaces, invalid values and sales rows that match no customer or product.

## How to run it

You need SQL Server and SQL Server Management Studio.

> **Warning:** `init_database.sql` deletes any existing database named `DataWarehouse`.

1. Run `scripts/init_database.sql`.
2. Run `scripts/bronze/ddl_bronze.sql`, then `scripts/bronze/proc_load_broze.sql`.
3. Change the file paths in the bronze load procedure to where your CSV files are, then run `EXEC bronze.load_bronze;`.
4. Run `scripts/silver/ddl_silver.sql`, then `scripts/silver/proc_load_silver.sql`, then `EXEC silver.load_silver;`.
5. Run `tests/quality_checks_silver.sql` and review the results.
6. Run `scripts/gold/ddl_gold.sql`, then `tests/quality_checks_gold.sql`.

The original CSV files are not in this repository.

## What the data shows

The analysis built on this model is in [sql-explore-analytics-toolkit](https://github.com/saeedengai/sql-explore-analytics-toolkit).

## More documentation

[ETL methods](docs/ETL.png) · [Data flow](docs/data_flow.png) · [How the sources connect](docs/data_integration.png) · [Naming rules](docs/naming_conventions.md)

## Credit

Built during the Udemy course taught by Baraa Khatib Salkini. Course materials © their owners.

## License

[MIT](LICENSE)

Built by [Saeed Hosseinzadeh](https://github.com/saeedengai)
