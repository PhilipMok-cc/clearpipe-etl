# ClearPipe ETL

**Batch ETL that refuses to publish wrong numbers. One executable file, nothing else to install. Pipelines you can read.**

This repository has the program: the source, the tests, the guide and the [releases](https://github.com/PhilipMok-cc/clearpipe-etl/releases).

**Films, examples and a three-minute start: [clearpipe-etl-demo](https://github.com/PhilipMok-cc/clearpipe-etl-demo).** It simulates the RWA report of a bank on a laptop, and a credit RWA calculation for 10 million generated facilities that takes 12.9 seconds on one Mac (Apple M6, 32 GB; our own exercise, median of five runs).

**Download 0.2.0:** [macOS, Apple silicon](https://github.com/PhilipMok-cc/clearpipe-etl/releases/download/v0.2.0/clearpipe-etl-0.2.0-macos-arm64.zip) · [Windows, 64-bit](https://github.com/PhilipMok-cc/clearpipe-etl/releases/download/v0.2.0/clearpipe-etl-0.2.0-windows-x64.zip) · [Linux, x64, glibc 2.28 or newer](https://github.com/PhilipMok-cc/clearpipe-etl/releases/download/v0.2.0/clearpipe-etl-0.2.0-linux-x64.tar.gz) ([how to use it](docs/LINUX.md)) · Intel Macs: [build it](#build-it-yourself)

**Or install it with one line.** macOS on Apple silicon, and Linux x64:

```bash
curl -fsSL https://raw.githubusercontent.com/PhilipMok-cc/clearpipe-etl/main/install.sh | sh
```

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/PhilipMok-cc/clearpipe-etl/main/install.ps1 | iex
```

It checks the SHA-256, installs for your own user without administrator rights, and says how to start and how to remove it: [install.sh](install.sh), [install.ps1](install.ps1).

> **Early version.** The downloads are not signed ([how to open them](https://github.com/PhilipMok-cc/clearpipe-etl-demo#the-first-time-you-open-it)), and the Windows and Linux versions are tested on machines of GitHub, not on servers in use. See [Status](#status).

## Let your AI assistant do it

Add the ClearPipe Skill once. It is one text file, [SKILL.md](skills/clearpipe/SKILL.md). In Claude Code or Antigravity, ask for it:

```text
Add this Skill for all my projects: https://github.com/PhilipMok-cc/clearpipe-etl/blob/main/skills/clearpipe/SKILL.md
```

Or add it in a terminal. For Claude Code:

```bash
curl -fsSL --create-dirs -o ~/.claude/skills/clearpipe/SKILL.md https://raw.githubusercontent.com/PhilipMok-cc/clearpipe-etl/main/skills/clearpipe/SKILL.md
```

For Antigravity:

```bash
curl -fsSL --create-dirs -o ~/.gemini/config/skills/clearpipe/SKILL.md https://raw.githubusercontent.com/PhilipMok-cc/clearpipe-etl/main/skills/clearpipe/SKILL.md
```

Then open a new conversation in the folder with your files and say what you want, for example `/clearpipe Total sales by country from orders.csv, highest first`. When ClearPipe is missing, the assistant asks once whether it may install it. Then it builds the pipeline, checks it, runs it and shows you the picture and the result. Your assistant may ask you to allow commands; that is its own protection.

Tried on a Mac with Claude Code and with the command line of Antigravity; not yet on Windows or Linux.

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

It shows what is in your data before you start, lets you look at every row with SQL, and compares an old system with a new one day by day.

It reads and writes files (CSV, fixed-width, EBCDIC, JSON, XML, Excel, Parquet), databases, S3, SFTP and Kafka; keeps history (SCD2); has state machines and waterfall allocation; and brings its own schedules, services, accounts, history and data dictionary.

## Status

Early, version 0.2.0. Nobody uses it in production yet, as far as we know.

- Each job runs on one machine. [Several machines can share the jobs](docs/WORKERS.md), and Kubernetes can open and close them, but that was only tried with several virtual machines on one Mac.
- **macOS** on Apple silicon is where it is made and tested. The **Windows** version is compiled on Linux. Most tests also run on Windows Server 2025, on a machine of GitHub, where the download is opened as well; those of schedules, services and Workers only run on macOS and Linux; version 0.1.0 was also tried by hand on one Windows computer. The **Linux** version (x64, glibc 2.28 or newer; not ARM, not Alpine) is tested in the same way on Ubuntu 24.04, and opened in a container of AlmaLinux 8; never on a server in use.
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

- [Guide to pipelines](docs/ai/flow.md), short, with examples that run. It was written for AI assistants and works for people too; [AGENTS.md](AGENTS.md) lists its pages. It is also inside the program: `clearpipe guide`.
- [Every step and its settings](docs/NODES.md) · [Schedules](docs/SCHEDULES.md) · [Services](docs/SERVICES.md) · [Commands](docs/CLI.md)
- [On a Linux server](docs/LINUX.md) · [Projects](docs/PROJECTS.md) · [Settings](docs/SETTINGS.md) · [Accounts](docs/LOGIN.md) · [Baselines and packages](docs/BASELINE.md) · [Backup and restore](docs/BACKUP.md) · [Data dictionary](docs/DICTIONARY.md)

These pages were translated from Chinese by a program and may read oddly in places. Please report what is wrong.

[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[Apache-2.0](LICENSE). Keep the [NOTICE](NOTICE) when you pass it on. [Third-party software](THIRD_PARTY_LICENSES.md) has its own licences.

DataStage and other names belong to their owners. ClearPipe ETL is not connected with them.
