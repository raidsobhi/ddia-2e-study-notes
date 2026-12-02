# Where Should a Company's Analytical Data Live?

## The question

Once analytical workloads need a platform of their own, where should the data live? A data warehouse, a data lake, and a lakehouse address overlapping needs, but they make different trade-offs around structure, governance, storage, and query flexibility.

## Build the mental model

### Data warehouse

A data warehouse is an analytical database that integrates data from operational systems and makes it available for reporting and analysis.

A typical pipeline:
1. Extract data from operational databases and other sources.
2. Transform it into a consistent analytical model.
3. Load it into warehouse tables.
4. Query it using SQL and business intelligence tools.

The warehouse usually emphasizes governed schemas, consistent definitions, query performance, and reliable access for analysts.

### Data lake

A data lake stores large amounts of data in relatively open-ended formats, often on object storage. It can hold structured, semi-structured, and unstructured data.

A lake is useful when teams want to retain source data before deciding every future analytical use. That flexibility does not automatically provide quality or governance: without cataloging, ownership, validation, and lifecycle policies, a lake can become difficult to navigate.

### Lakehouse

A lakehouse combines data-lake-style storage with table-management capabilities commonly associated with warehouses.

A typical architecture may include:
- Object storage for data files
- Columnar file formats such as Parquet
- A table format such as Apache Iceberg
- A catalog for table metadata
- Query and processing engines such as Trino or Spark

The table format and catalog add capabilities such as schema evolution, snapshots, and transactional table operations. The exact guarantees depend on the technologies and configuration used.

## Compare the approaches

| Decision factor | Data warehouse | Data lake | Lakehouse |
|---|---|---|---|
| Main emphasis | Governed analytics | Flexible data storage | Flexible storage with managed tables |
| Data organization | Curated schemas and tables | Files and datasets in varied formats | Managed tables over data files |
| Typical consumers | BI analysts and reporting systems | Data engineers, scientists, and processing jobs | BI, engineering, and data science teams |
| Governance | Often integrated into the platform | Must be deliberately designed | Depends on catalog, table format, and platform |
| Flexibility | Strong for modeled analytical data | High, including raw data | High, with stronger table semantics |
| Main operational challenge | Modeling, cost, and warehouse-specific operations | Discoverability, quality, and governance | Integration and operational complexity across components |

## Work through a marketplace example

An e-commerce marketplace may collect data from:
- Orders and payments in PostgreSQL
- Product catalog and inventory services
- Shipping-provider events
- Application logs and clickstream events

A warehouse can provide trusted business metrics such as gross merchandise value, cancellation rate, and delivery time.

A lake can retain raw clickstream events, provider payloads, and historical exports for future analysis or machine-learning work.

A lakehouse can provide managed analytical tables over object storage, allowing multiple processing engines to work with shared datasets.

The operational database should remain the authoritative source for live order and inventory state. Analytical copies are optimized for questions about the business, not for deciding whether a checkout can reserve the last unit of stock.

## ETL and ELT

**ETL** means extract, transform, load: data is transformed before it is loaded into the destination.

**ELT** means extract, load, transform: source data is loaded first, then transformed using the destination platform.

Neither pattern is universally superior. ETL can enforce structure before loading. ELT can preserve source data and use the destination's compute for transformations. Data quality checks and clear ownership matter in both.

## Trade-offs beyond storage

A platform decision also affects:
- **Freshness:** How long can the business wait for new data?
- **Governance:** Who owns definitions, access rules, and retention?
- **Quality:** How are invalid, duplicated, or late-arriving records handled?
- **Cost:** What are the storage, compute, and data-transfer costs?
- **Portability:** Can data be queried by multiple engines without being locked into one platform?
- **Operations:** Can the team monitor pipelines, recover failures, and evolve schemas?

Streaming ingestion can reduce freshness delays, but it adds complexity around ordering, duplicates, late events, and replay. Reverse ETL can send curated analytical results back into operational tools, but those writes should not silently replace the authoritative operational workflow.

## Questions to test understanding

- Why might a company keep raw source data in a lake even if it already has a warehouse?
- What does a table format add beyond storing Parquet files in object storage?
- Why is a data lake not automatically a well-governed analytical platform?
- When would a warehouse be simpler than assembling a lakehouse from separate components?
- Why should an analytical copy not be treated as the authority for live inventory?

## Source

*Designing Data-Intensive Applications*, 2nd Edition, Chapter 1, “Trade-Offs in Data Systems Architecture,” for the surrounding data-system context. The lakehouse concept is discussed later in the book; it is included here as a related architectural comparison, not as a claim about the chapter's sequence.
