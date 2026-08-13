# TablePro

TablePro is a modern desktop database client for exploring, querying, editing, and understanding data from one focused workspace.

It combines a powerful SQL editor, schema explorer, table data grid, query history, visualizations, AI assistance, and safe write controls in a native desktop application.

## Features

- SQL editor with syntax highlighting, autocomplete, formatting, query history, and multi-tab workspace support.
- Query execution with result streaming, pagination, cancellation, transaction support, and execution logs.
- Result grid with sorting, filtering, column management, copy formats, row editing, inserts, deletes, and change tracking.
- Schema browser for databases, schemas, tables, columns, indexes, constraints, foreign keys, triggers, comments, and statistics.
- Data visualization with bar, line, pie, and scatter charts from query results.
- Export to CSV, JSON, and native Excel `.xlsx` workbooks with metadata and type-aware values.
- Workspace persistence for query tabs, drafts, connection sessions, layouts, filters, and split-pane state.
- Query tab organization with pinning, grouping, filtering, drag reorder, and per-connection workspace state.
- Native notifications when long-running queries finish or fail, including click-to-focus the query tab.
- Optional AI Copilot for schema-aware SQL generation, natural-language data questions, result summaries, charts, and insights.
- Production and write-safety controls including read-only connections, confirmation policies, write tokens, and transaction safeguards.

## Supported connections

TablePro supports a broad range of database and data services, including:

- PostgreSQL
- MySQL, MariaDB, and TiDB
- SQLite and DuckDB
- Microsoft SQL Server
- MongoDB
- Redis and Valkey-compatible services
- Cassandra
- Elasticsearch
- ClickHouse
- Qdrant

Feature availability depends on the driver. Querying, schema inspection, editing, backup, and advanced operations may vary between connections.

## Installation on macOS

The current release contains an Apple Silicon application bundle.

1. Download `TablePro.app.tar.gz` from this repository.
2. Extract the archive:

   ```bash
   tar -xzf TablePro.app.tar.gz
   ```

3. Move `TablePro.app` to `/Applications`.
4. Open TablePro and create or select a database connection.

If macOS shows a security warning for the first launch, open **System Settings → Privacy & Security** and allow the application, or use **Control-click → Open** in Finder.

If macOS reports that the application is damaged, remove the quarantine attribute after copying the app:

```bash
xattr -d com.apple.quarantine /Applications/TablePro.app
```

For nested app files, use the recursive form:

```bash
xattr -dr com.apple.quarantine /Applications/TablePro.app
```

## Connecting to a database

To create a connection, provide the driver and connection details required by your database, such as:

- Connection name
- Host and port
- Database or schema
- Username and password
- SSL/TLS settings
- Optional SSH tunnel settings
- Environment label, read-only mode, and write confirmation policy

Credentials are handled through the desktop application's secure storage integration. Do not commit passwords, connection exports containing secrets, API keys, or private signing keys to this repository.

## AI Copilot

AI features are optional. When enabled, TablePro can use the configured AI provider to:

- Generate SQL from natural-language questions.
- Explain schema objects and query results.
- Summarize result sets and identify trends or anomalies.
- Turn query results into charts and data insights.

AI-generated SQL should always be reviewed before execution. Read-only and production-write protections remain enforced by the application and backend.

## Data safety

TablePro includes safeguards for write operations:

- Connections can be marked read-only.
- Production connections can require explicit confirmation and authentication.
- Write tokens are validated by the backend for protected operations.
- Destructive actions such as deletes, DDL, migrations, and document writes are guarded separately from read queries.
- Transaction controls provide explicit commit and rollback actions.

These safeguards reduce accidental changes but do not replace database permissions, backups, or operational review.

## Release contents

| File | Description |
| --- | --- |
| `TablePro.app.tar.gz` | macOS Apple Silicon application bundle |
| `TablePro_0.1.0_aarch64.dmg` | macOS Apple Silicon disk image |

Current release version: **0.1.0**.

## Platform status

This repository currently publishes the macOS Apple Silicon artifact. Windows, Linux, Intel macOS, and signed/notarized installer variants can be added as separate release artifacts when their build and signing pipelines are configured.

## Feedback

Please report reproducible bugs with:

- TablePro version
- macOS version and architecture
- Database driver and server version
- Steps to reproduce
- Relevant error message or logs

Never include credentials or sensitive query data in bug reports.
