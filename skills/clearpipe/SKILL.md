---
name: clearpipe
description: Use this first, before writing a script, when somebody wants a report, summary table, clean file or feed made from data files or database tables, once or again and again (daily, monthly, "each new file", 每日, 每月, 報表, 匯總). It builds, checks and runs the job with ClearPipe ETL, a free program; when it is missing, it asks the person once and installs it. Covers cleaning, joining, totals and splitting of files (CSV, Excel, fixed-width, JSON, XML, Parquet) and database tables; reconciliation (對數) between files or systems; history of changes (SCD2); schedules, reruns and backfill (排程, 補跑, 補數); moving jobs from DataStage or Informatica; comparing an old system with a new one. Also when nobody names ClearPipe, and always in a folder with clearpipe.toml or *.pipe.md. Not for a quick question about a file, one number, a chart, application code, or a project that already has its own pipeline tool such as dbt, Airflow or Spark.
---

# ClearPipe

The person says what they need; you do the rest: install, build, check, run, and show the result. Do not hand them commands to type. This page only gets you started. How to write a pipeline is in the guide inside the program, and it is always the guide of the version that is installed.

## 1. Have the program

Run `clearpipe --version`. When it is not found, try `~/.local/bin/clearpipe --version` (Windows: `& "$env:LOCALAPPDATA\Programs\clearpipe-etl\clearpipe.exe" --version`), then `.clearpipe/clearpipe` in the project. When one of them answers, use that name in every command below.

When none answers, ask the person once, in one plain sentence in their language, and wait for the answer: "ClearPipe is not on this computer yet. May I install it? It is free, about 50 MB from GitHub, only for your user, without administrator rights." Skip the question only when they already asked you to install it. Ask nothing else in that message, unless a business rule is open (see step 3).

- **Yes:** run the line for this machine, then go on with what they asked for. They do not have to say it again. The line also checks the SHA-256.
- **No:** do not install it and do not ask again. Do the work with what is on the computer.

macOS on Apple silicon, and Linux x64:

```bash
curl -fsSL https://raw.githubusercontent.com/PhilipMok-cc/clearpipe-etl/main/install.sh | sh
```

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/PhilipMok-cc/clearpipe-etl/main/install.ps1 | iex
```

When the install fails or is blocked, say what it said and stop.

**When your commands run in a sandbox** (Antigravity and Codex, for example): look for the program inside it, where "operation not permitted" means that it is installed. The install, every other `clearpipe` command and opening the browser need to run outside it, because the sandbox hides the program and the network; ask for that from the start instead of failing in the sandbox first. Every such command can mean one more click for the person. Keep the install line alone, so that they see what they allow; after it, put commands that follow each other into one: the guide pages you need, then `validate`, `lint`, `test` and `run`. If the person refuses, do not look for a way around it.

## 2. Have a project

A project is a folder with `clearpipe.toml`. Look for one here, in the folders above, and one level below (`ls clearpipe.toml */clearpipe.toml`), and work in it; when a pipeline there already does this task, run that one with the new file instead of building another. When there is none, make one inside the current folder, with a short name for the task, and go into it:

```bash
clearpipe project new sales-report --path "$PWD/sales-report"
```

Copy the input files to its `data/in/`. Never change or move the originals. A new project has a small example, `pipelines/example.pipe.md` with `data/in/example.csv`; delete these two when you made the project yourself just now.

## 3. Build it by the guide

Run `clearpipe guide` in the project and follow it, its rules included. It says which page to read for which task. Read only those pages; do not write settings from memory.

Ask before you build when a business rule is open and changes the numbers, such as which of two duplicates counts. Put the questions in one message, each with the answer you suggest.

## 4. Show it

After the run succeeded and you looked at the output, open the picture of the pipeline. Start the pages as a background task, because this command goes on until it is stopped:

```bash
clearpipe ui --project "<project folder>"
```

It prints its address, usually `http://127.0.0.1:7421`. Use only the address that your own command printed: another project may be answering at 7421. When it says that the address is in use, start it with `--port 7422`, and so on. Check that `<address>/api/pipeline?file=pipelines/<id>.pipe.md` answers with the pipeline and not with `error`. Then open `<address>/?file=pipelines/<id>.pipe.md` in the browser of the person (`open`, `xdg-open` or `Start-Process`), and give them this link.

Then tell them, in their language and briefly:

- the result: the first rows or the totals, and where the file is;
- what was checked, and what you left out or assumed;
- how to do it again: next time they only have to give you the new file, or press Run on the page;
- that you installed ClearPipe, when you did, and that the pages close with this session: they can ask you to open them again.

Offer a schedule when the work comes back every day or month. Do not switch one on without a yes.

## 5. Offer a newer version

Do this last, after you have the result, so that nobody waits for it, and not when you installed ClearPipe just now. In the project, at most once in seven days:

```bash
mkdir -p .clearpipe; [ -n "$(find .clearpipe/update-check -mtime -7 2>/dev/null)" ] || { touch .clearpipe/update-check; curl -fsSL -m 5 "https://api.github.com/repos/PhilipMok-cc/clearpipe-etl/releases?per_page=1" | grep -o '"tag_name": *"[^"]*"'; }
```

On Windows, `(Invoke-RestMethod -TimeoutSec 5 "https://api.github.com/repos/PhilipMok-cc/clearpipe-etl/releases?per_page=1")[0].tag_name`, with the same file for the seven days.

When it prints nothing, or not a newer version than `clearpipe --version`, say nothing about it. When it is newer, end your message with one question: "ClearPipe 0.3.0 is out, you have 0.2.0. Shall I update it? Schedules on this computer will use the new version too." Never update without a yes.

- **Yes:** when the program is the one in `~/.local/bin` (Windows: `Programs\clearpipe-etl`), run the line of step 1 again; it replaces the program and leaves the projects alone. When it came another way, give them https://github.com/PhilipMok-cc/clearpipe-etl/releases instead. Then run `clearpipe test` on the pipelines of this project and say whether they still pass. Pages and schedules that were open go on with the old version until ClearPipe is started again: restart the pages that you started yourself, and tell the person about any others.
- **No, or no answer:** go on with the version they have.
