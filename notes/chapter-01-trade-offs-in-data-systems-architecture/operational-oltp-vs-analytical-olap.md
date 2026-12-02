# Why Should an Application Database Not Also Be the Company's Analytics Engine?

## The question

An application database is optimized to serve the application's current users and workflows. An analytics workload asks a different class of questions: how did the business perform across millions of events, products, customers, or time periods?

Using one database for both can be reasonable at small scale, but the workloads have different access patterns and resource requirements.

## Build the mental model

**OLTP (Online Transaction Processing)** supports operational workflows:
- Look up or update a small number of records.
- Insert orders, update inventory, record payments, and manage user accounts.
- Preserve correctness under concurrent reads and writes.
- Keep latency predictable for interactive requests.

**OLAP (Online Analytical Processing)** supports analysis:
- Scan and aggregate large amounts of historical data.
- Compare metrics across dimensions such as time, product, region, and customer segment.
- Run exploratory queries that may touch millions or billions of rows.
- Optimize for throughput over large datasets rather than tiny per-record operations.

## Compare the workloads

| Dimension | OLTP | OLAP |
|---|---|---|
| Primary question | What is happening in the application now? | What has happened, and what patterns can we find? |
| Typical operation | Read or update a few records | Scan, join, and aggregate many records |
| Data scope | Current operational state | Historical and integrated data |
| Query shape | Known, short, selective queries | Exploratory, analytical queries |
| Performance goal | Low and predictable latency | High throughput for large scans |
| Typical users | Application users and services | Analysts, data scientists, decision-makers |

## Work through an example

Consider an e-commerce marketplace.

An OLTP query might retrieve a customer's current order:

```sql
SELECT id, status, total, created_at
FROM orders
WHERE customer_id = $1
ORDER BY created_at DESC
LIMIT 20;
```

An analytical query might calculate monthly revenue by product category:

```sql
SELECT
    date_trunc('month', created_at) AS month,
    category,
    SUM(total) AS revenue
FROM order_facts
GROUP BY 1, 2
ORDER BY 1, 2;
```

The first query needs a fast response for one customer. The second may scan a large historical dataset and perform substantial aggregation.

## Why not run everything on one database?

The main risk is resource contention. A large analytical scan can consume CPU, memory, storage bandwidth, and cache capacity that operational queries also need. The result may be slower checkout, delayed order updates, or unstable API latency.

There are also different data-modeling needs. Operational schemas are often normalized to reduce duplication and preserve consistency. Analytical systems frequently use denormalized or dimensional models that make aggregation easier.

## Does this mean analytics must always be separate?

No. A small system may run both workloads on one database successfully. Separation becomes more valuable when analytical queries interfere with operational performance, when historical data grows substantially, or when analytics needs a different model or refresh cadence.

Possible approaches include:
- Read replicas for workloads that are mostly read-only, while recognizing that replicas still have finite resources and replication lag.
- Periodic ETL/ELT pipelines into a warehouse.
- Change data capture or event streams for lower-latency analytical updates.
- HTAP systems that attempt to support transactional and analytical workloads together.

Each approach has operational costs. A separate analytical platform introduces data pipelines, monitoring, schema management, and freshness considerations.

## A practical decision checklist

1. Are analytical queries affecting application latency?
2. Do analysts need historical data that the operational system should not retain indefinitely?
3. Do analytical queries need different indexes or data models?
4. How fresh must analytical data be: seconds, minutes, or hours?
5. Can the team operate and monitor a separate data pipeline reliably?

## Questions to test understanding

- Why can a full table scan interfere with an interactive checkout request?
- Why might a normalized operational schema be inconvenient for business reporting?
- When could a read replica be sufficient, and when would a warehouse be more appropriate?
- What trade-offs are introduced when analytics is updated asynchronously?

## Source

*Designing Data-Intensive Applications*, 2nd Edition, Chapter 1, “Trade-Offs in Data Systems Architecture,” and the related discussion of analytical data systems.
