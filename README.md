# ClearPipe ETL

**Batch ETL that refuses to publish wrong numbers. One executable file, nothing else to install. Pipelines you can read.**

This repository has the program: the source, the tests, the guide and the [releases](https://github.com/PhilipMok-cc/clearpipe-etl/releases).

**Films, examples and a three-minute start: [clearpipe-etl-demo](https://github.com/PhilipMok-cc/clearpipe-etl-demo).** It simulates the RWA report of a bank on a laptop, and a credit RWA calculation for 10 million generated facilities that takes 12.6 seconds on one Mac (Apple M6, 32 GB; our own exercise, median of three runs).

**Download 0.1.0:** [macOS, Apple silicon](https://github.com/PhilipMok-cc/clearpipe-etl/releases/download/v0.1.0/clearpipe-etl-0.1.0-macos-arm64.zip) · [Windows, 64-bit](https://github.com/PhilipMok-cc/clearpipe-etl/releases/download/v0.1.0/clearpipe-etl-0.1.0-windows-x64.zip) · [Linux, x64, glibc 2.28 or newer](https://github.com/PhilipMok-cc/clearpipe-etl/releases/download/v0.1.0/clearpipe-etl-0.1.0-linux-x64.tar.gz) ([how to use it](docs/LINUX.md)) · Intel Macs: [build it](#build-it-yourself)

> **Early version.** The downloads are not signed ([how to open them](https://github.com/PhilipMok-cc/clearpipe-etl-demo#the-first-time-you-open-it)), the Windows version has been tried on one Windows computer, and the Linux version only in containers. See [Status](#status).

## A pipeline is a Markdown file

The steps, the tests and the reconciliations are in one file. You can review it like code and edit it as text or in the browser.

`````markdown
~~~~toml pipeline
id = "orders"
version = "1.0.0"
~~~~

~~~~toml node
id = "src_order"
type = "source.file"
uri = "data/in/orders.csv"

[schema]
order_id = "string!"
currency = "string!"
amount = "decimal(18, 2)!"
~~~~

~~~~toml node
id = "snk_order"
type = "sink.file"
input = "src_order"
uri = "data/out/orders.parquet"
~~~~

~~~~toml test
id = "totals_tie"
type = "contract"
assert = "src_order.GROUP_BY(currency).SUM(amount) == snk_order.GROUP_BY(currency).SUM(amount)"
~~~~
`````

If the totals differ, nothing is published and the last good output stays in place.

It reads and writes files (CSV, fixed-width, EBCDIC, JSON, XML, Excel, Parquet), databases, S3, SFTP and Kafka; keeps history (SCD2); has state machines and waterfall allocation; and brings its own schedules, services, accounts, history and data dictionary.

## Status

Early, version 0.1.0. Nobody uses it in production yet, as far as we know.

- Each job runs on one machine. Several machines can share the jobs, but that was only tried with several processes on one machine.
- **macOS** on Apple silicon is where it is made and tested. The **Windows** version is compiled on Linux. It has been tried there with Wine, and on one Windows computer. The **Linux** version (x64, glibc 2.28 or newer; not ARM, not Alpine) has only been tried in containers of AlmaLinux 8 and Ubuntu 20.04, never on a real server.
- PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, Db2, SFTP, Kafka and S3-compatible storage were tried against test servers, some of them without encryption; never against AWS itself, and never in production. Db2 needs IBM's client, which you download from IBM.
- E-mail and Teams alerts were never sent for real. Mainframe files were tried with files we made ourselves.
- Much of the code was written with AI assistants. The tests are in the repository.

## Build it yourself

You need Rust 1.95 or newer, a C and C++ compiler, CMake and Perl.

```bash
git clone https://github.com/PhilipMok-cc/clearpipe-etl
cd clearpipe-etl/dev
cargo build --release -p cli
./target/release/clearpipe
```

The first build takes a while. Tests: `cargo test --workspace`.

## Documentation

- [Guide to pipelines](docs/ai/flow.md), short, with examples that run. It was written for AI assistants and works for people too; [AGENTS.md](AGENTS.md) lists its pages.
- [Every step and its settings](docs/NODES.md) · [Schedules](docs/SCHEDULES.md) · [Services](docs/SERVICES.md) · [Commands](docs/CLI.md)
- [On a Linux server](docs/LINUX.md) · [Projects](docs/PROJECTS.md) · [Settings](docs/SETTINGS.md) · [Accounts](docs/LOGIN.md) · [Baselines and packages](docs/BASELINE.md) · [Data dictionary](docs/DICTIONARY.md)

These pages were translated from Chinese by a program and may read oddly in places. Please report what is wrong.

[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[Apache-2.0](LICENSE). Keep the [NOTICE](NOTICE) when you pass it on. [Third-party software](THIRD_PARTY_LICENSES.md) has its own licences.

DataStage and other names belong to their owners. ClearPipe ETL is not connected with them.
