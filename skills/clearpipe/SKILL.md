---
name: clearpipe
description: Builds, checks and runs data jobs with ClearPipe ETL, a free program; when it is missing, asks the person once and installs it. Use this before writing a script when somebody wants a report, summary table, clean file or feed made from data files (CSV, Excel, fixed-width, JSON, XML, Parquet) or database tables, once or regularly (每日, 每月, 報表, 匯總). Also for reconciliation (對數), history of changes (SCD2), schedules, reruns and backfill (排程, 補跑, 補數), moving jobs from DataStage or Informatica, comparing an old system with a new one, and always in a folder with clearpipe.toml or *.pipe.md. Not for a quick question about a file, one number, a chart, a script or code that somebody asks for, or a project with its own pipeline tool such as dbt, Airflow or Spark.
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

There is no download for Macs with an Intel processor or for Linux on ARM. There, do not ask: say so in one sentence and do the work with what is on the computer.

When the install fails or is blocked, say what it said and stop.

**When your commands run in a sandbox** (Antigravity and Codex, for example): "no such file" means that the program is not there; "operation not permitted" does not tell, so look once outside. The install needs the network, and `clearpipe` needs its own folder in `~/.local`. A sandbox hides both, so these commands fail in it, and so do a look at the address of the page and `open`: run them outside from the start, and give that as the reason when you ask. To keep the clicks few:

- run the install line alone, so that the person sees what they allow;
- join `clearpipe` commands that follow each other with `&&`, such as the guide pages you need, or `validate`, `lint`, `test` and `run`;
- put nothing else between them, not even `echo`: with another command in the line, a permission for `clearpipe` may not count. Copy and delete files in a command of its own, which can stay in the sandbox.

If the person refuses, do not look for a way around it.

## 2. Have a project

A project is a folder with `clearpipe.toml`. Look for one here and one level below (`find . -maxdepth 2 -name clearpipe.toml`) and in the folders above, and work in it; when a pipeline there already does this task, run that one with the new file instead of building another. When there is none, make one inside the current folder, with a short name for the task, and go into it:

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

It prints its address, usually `http://127.0.0.1:7421`. Use only the address that your own command printed: another project may be answering at 7421. When it says that the address is in use, start it with `--port 7422`, and so on. Check that `<address>/api/pipeline?file=pipelines/<id>.pipe.md` answers with the pipeline and not with `error`. Then open `<address>/?file=pipelines/<id>.pipe.md` where the person sees it: in the browser of your app when it has one, otherwise in their own (`open`, `xdg-open` or `Start-Process`). Always give them this link too.

Then tell them, in their language and briefly:

- the result: the first rows or the totals, and where the file is;
- what was checked, and what you left out or assumed;
- how to do it again: next time they only have to give you the new file, or press Run on the page;
- that you installed ClearPipe, when you did, and that the pages close with this session: they can ask you to open them again.

Offer a schedule when the work comes back every day or month. Do not switch one on without a yes.

## 5. Offer a newer version

Do this last, after you have the result, so that nobody waits for it, and not when you installed ClearPipe just now. At most once in seven days. First run this alone, in the project:

```bash
mkdir -p .clearpipe; find .clearpipe -name update-check -mtime -7 | grep -q . || { touch .clearpipe/update-check; echo "time to look"; }
```

Only when it says "time to look", run this as a second command, which needs the network:

```bash
curl -fsSL -m 5 "https://api.github.com/repos/PhilipMok-cc/clearpipe-etl/releases?per_page=1" | grep -o '"tag_name": *"[^"]*"'
```

On Windows, keep the seven days with the same file, and the second command is `(Invoke-RestMethod -TimeoutSec 5 "https://api.github.com/repos/PhilipMok-cc/clearpipe-etl/releases?per_page=1")[0].tag_name`.

When it prints nothing, or not a newer version than `clearpipe --version`, say nothing about it. When it is newer, end your message with one question: "ClearPipe 0.3.0 is out, you have 0.2.0. Shall I update it? Schedules on this computer will use the new version too." Never update without a yes.

- **Yes:** when the program is the one in `~/.local/bin` (Windows: `Programs\clearpipe-etl`), run the line of step 1 again; it replaces the program and leaves the projects alone. When it came another way, give them https://github.com/PhilipMok-cc/clearpipe-etl/releases instead. Then run `clearpipe test` on the pipelines of this project and say whether they still pass. Pages and schedules that were open go on with the old version until ClearPipe is started again: restart the pages that you started yourself, and tell the person about any others.
- **No, or no answer:** go on with the version they have.
