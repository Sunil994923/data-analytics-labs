# data-analytics-labs

[![snowflake-pocs](https://github.com/Sunil994923/data-analytics-labs/actions/workflows/snowflake-pocs.yml/badge.svg)](https://github.com/Sunil994923/data-analytics-labs/actions/workflows/snowflake-pocs.yml)
![Snowflake](https://img.shields.io/badge/Snowflake-SQL-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-warehouse-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

> 📚 Part of my [knowledge & labs](https://github.com/Sunil994923#knowledge--labs) · projects: [order-integration-hub](https://github.com/Sunil994923/order-integration-hub) · [camel-integration-patterns](https://github.com/Sunil994923/camel-integration-patterns) · [python-order-integration-platform](https://github.com/Sunil994923/python-order-integration-platform) · [all projects](https://github.com/Sunil994923)

Guided labs for the analytics side of an order platform: what happens to order data **after** the integrations have delivered it. Both labs use synthetic retail data and free or trial tools.

| Lab | What it covers | Start here |
|---|---|---|
| [snowflake-pocs](snowflake-pocs/) | 8 Snowflake labs around one retailer: warehouses and RBAC, `COPY INTO`, JSON, Streams & Tasks (SCD2), Time Travel, masking and row access, performance, dynamic tables. Expected outputs are computed independently and checked in CI | [snowflake-pocs/README.md](snowflake-pocs/README.md) |
| [powerbi-developer-guide](powerbi-developer-guide/) | SQL Server warehouse → Power Query → star schema → DAX → RLS → Power BI Service, in 13 hands-on POCs, plus 94 interview Q&As | [powerbi-developer-guide/README.md](powerbi-developer-guide/README.md) |

## Where this fits

```mermaid
flowchart LR
    HUB[order-integration-hub<br/>orders over Kafka] --> DB[(MySQL orders)]
    DB --> PIPE[mysql-snowflake-pipeline<br/>Airbyte CDC · dbt]
    PIPE --> SF[(Snowflake)]
    SF -.->|warehouse features| LAB1[snowflake-pocs]
    SF -.->|reporting| LAB2[powerbi-developer-guide]
```

The production-style pipeline lives in its own repository: [mysql-snowflake-pipeline](https://github.com/Sunil994923/mysql-snowflake-pipeline). These labs go deeper into the warehouse and reporting layers.

## History

Both folders were separate repositories (`snowflake-data-engineering/snowflake-pocs` and `powerbi-developer-guide`). Their full commit history was kept when they were merged here in December 2026.

## License

[MIT](LICENSE)
