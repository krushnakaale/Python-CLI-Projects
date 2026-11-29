<div align="center">

# Python CLI Projects

### 10 Command-Line Applications · Beginner to Intermediate

**Learn by building. Explore Python fundamentals, practical automation, data persistence and modular software development through real CLI projects.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Projects](https://img.shields.io/badge/Projects-10-2563EB?style=for-the-badge)](#project-catalog)
[![Beginner](https://img.shields.io/badge/Beginner-5-16A34A?style=for-the-badge)](#beginner-projects)
[![Intermediate](https://img.shields.io/badge/Intermediate-5-7C3AED?style=for-the-badge)](#intermediate-projects)
[![Platform](https://img.shields.io/badge/Platform-Windows_%7C_Linux-343434?style=for-the-badge&logo=gnubash&logoColor=white)](#quick-start)

[![View Source](https://img.shields.io/badge/View_Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale/Python-CLI-Projects)

**Created and maintained by [Krushna Kale](https://github.com/krushnakaale)**

</div>

---

## Overview

**Python CLI Projects** is a curated collection of ten terminal-based applications. It starts with simple, standalone scripts and progresses to multi-module tools that use command-line arguments, persistent storage, structured error handling and unit tests.

This is a **CLI-only repository**, not a collection of GUI applications. The screenshots below show terminal outputs supplied with the repository.

### What you'll practice

- **Beginner:** Python syntax, functions, loops, conditionals, user input, exceptions, random choices and JSON.
- **Intermediate:** CLI design with `argparse`, reusable modules, file operations, JSON/CSV storage, SQLite, encryption concepts and automated tests.
- **Software habits:** Clear project organization, documented commands, testing, input validation and safe handling of local files.

## Project Catalog

| Level | Project | Main concepts |
| --- | --- | --- |
| Beginner | [01 — Simple Calculator](#01--simple-calculator) | Functions, arithmetic, input validation |
| Beginner | [02 — Number Guessing Game](#02--number-guessing-game) | Random numbers, loops, scoring |
| Beginner | [03 — Rock Paper Scissors](#03--rock-paper-scissors) | Game logic, conditionals, score tracking |
| Beginner | [04 — Password Generator](#04--password-generator) | Strings, character sets, random selection |
| Beginner | [05 — To-Do List Manager](#05--to-do-list-manager) | Classes, CRUD, JSON persistence |
| Intermediate | [06 — Smart File Organizer](#06--smart-file-organizer) | File operations, hashing, dry run, undo |
| Intermediate | [07 — Personal Expense Tracker](#07--personal-expense-tracker) | Decimal, monthly budgets, CSV export |
| Intermediate | [08 — Secure Password Vault](#08--secure-password-vault) | Scrypt, Fernet, encrypted local storage |
| Intermediate | [09 — Website Status Monitor](#09--website-status-monitor) | HTTP checks, history, timed polling |
| Intermediate | [10 — Library Management System](#10--library-management-system) | SQLite, relational data, lending |

## Quick Start

### Requirements

- **Python 3.10 or newer**
- Windows PowerShell/Command Prompt or a Linux terminal (including Kali Linux)
- No external Python packages for the five beginner projects or four of the intermediate projects
- The **Secure Password Vault** requires the `cryptography` dependency specified in its `requirements.txt`

### 1. Clone

```bash
git clone https://github.com/krushnakaale/Python-CLI-Projects.git
cd Python-CLI-Projects
```

### 2. Run a beginner script

**Windows:**

```powershell
py beginner/calculator.py
```

**Kali Linux / other Linux:**

```bash
python3 beginner/calculator.py
```

Replace `calculator.py` with another beginner script from the catalog. On Windows, `python` can be used instead of `py` when configured.

### 3. Run an intermediate project

Each intermediate app has its own folder, entry point and project-specific documentation.

```bash
cd intermediate/library-management-system
python main.py --help
python -m unittest discover -s tests -v
```

Use `py` on Windows or `python3` on Linux if your Python executable is named differently. See each project's README for setup, subcommands and limitations.

For the password vault, install its dependency into a virtual environment first. **Use demo credentials only:** it is a learning implementation, not an independently audited password manager.

## Beginner Projects

Small, self-contained programs designed to reinforce core Python concepts.

### 01 — Simple Calculator

A terminal calculator for addition, subtraction, multiplication and division, with input validation and exception handling.

**Run:** `python beginner/calculator.py` · [View source](beginner/calculator.py)

![Terminal output from Simple Calculator](assets/previews/beginner/calculator.png)

### 02 — Number Guessing Game

Guess a random number between 1 and 100, receive higher/lower feedback and track your result across a maximum of ten attempts.

**Run:** `python beginner/number_guessing_game.py` · [View source](beginner/number_guessing_game.py)

![Terminal output from Number Guessing Game](assets/previews/beginner/number-guessing-game.png)

### 03 — Rock Paper Scissors

Play five rounds against the computer, with running scores and an overall result.

**Run:** `python beginner/rock_paper_scissors.py` · [View source](beginner/rock_paper_scissors.py)

![Terminal output from Rock Paper Scissors](assets/previews/beginner/rock-paper-scissors.png)

### 04 — Password Generator

Configure password length and character categories, then view a generated password with a simple strength estimate.

**Run:** `python beginner/password_generator.py` · [View source](beginner/password_generator.py)

![Terminal output from Password Generator](assets/previews/beginner/password-generator.png)

> **Learning-only warning:** This beginner example uses Python's `random` module. Its output and strength label should **not** be relied on for protecting real accounts. Prefer a cryptographically secure generator for real credentials.

### 05 — To-Do List Manager

Create, complete, remove and review tasks using local JSON persistence in `todos.json`.

**Run:** `python beginner/todo_list.py` · [View source](beginner/todo_list.py)

![Terminal output from To-Do List Manager](assets/previews/beginner/todo-list.png)

## Intermediate Projects

Modular Python CLI applications featuring their own `main.py`, package directories, unit tests, detailed READMEs and recorded example output.

### 06 — Smart File Organizer

Organize files by extension with a **dry-run preview**, collision-safe naming, an undo journal and SHA-256 exact-duplicate reporting. Duplicate discovery does not automatically delete files.

[Project guide](intermediate/smart-file-organizer/README.md) · [Source](intermediate/smart-file-organizer/smart_file_organizer/) · [Sample output](intermediate/smart-file-organizer/examples/sample-output.txt)

![Terminal output from Smart File Organizer](assets/previews/intermediate/smart-file-organizer.png)

**Try safely:**

```bash
cd intermediate/smart-file-organizer
python main.py organize demo-folder --dry-run
```

> Test against a disposable folder first. Do not organize system directories or valuable files without reviewing the preview.

### 07 — Personal Expense Tracker

Record income and expenses in INR, apply monthly budgets, view summaries and export CSV reports. Uses `Decimal` for monetary calculations and local JSON storage.

[Project guide](intermediate/personal-expense-tracker/README.md) · [Source](intermediate/personal-expense-tracker/expense_tracker/) · [Sample output](intermediate/personal-expense-tracker/examples/sample-output.txt)

![Terminal output from Personal Expense Tracker](assets/previews/intermediate/personal-expense-tracker.png)

### 08 — Secure Password Vault

A learning-focused local credential vault using **Scrypt** for password-based key derivation and **Fernet** for authenticated encryption. Supports adding, retrieving, updating and removing saved demo entries.

[Project guide and setup](intermediate/secure-password-vault/README.md) · [Source](intermediate/secure-password-vault/password_vault/) · [Sample output](intermediate/secure-password-vault/examples/sample-output.txt)

![Terminal output from Secure Password Vault](assets/previews/intermediate/secure-password-vault.png)

**Dependency:** `cryptography` · [Requirements](intermediate/secure-password-vault/requirements.txt)

> Do not store real passwords in this educational project. It is not security-audited and does not provide password recovery.

### 09 — Website Status Monitor

Check HTTP(S) status codes and response-header latency for websites you own or are authorized to monitor. Track historical samples, generate summaries and export CSV.

[Project guide](intermediate/website-status-monitor/README.md) · [Source](intermediate/website-status-monitor/website_monitor/) · [Sample output](intermediate/website-status-monitor/examples/sample-output.txt)

![Terminal output from Website Status Monitor](assets/previews/intermediate/website-status-monitor.png)

> Use only authorized endpoints. Sample-based availability is not a guarantee of continuous uptime.

### 10 — Library Management System

Manage books and members with **SQLite**, issue and return loans, review overdue items and view inventory statistics.

[Project guide](intermediate/library-management-system/README.md) · [Source](intermediate/library-management-system/library_system/) · [Sample output](intermediate/library-management-system/examples/sample-output.txt)

![Terminal output from Library Management System](assets/previews/intermediate/library-management-system.png)

## Repository Structure

```text
Python-CLI-Projects/
├── README.md
├── assets/
│   └── previews/
│       ├── beginner/              # Five terminal screenshots
│       └── intermediate/          # Five terminal screenshots
├── beginner/
│   ├── README.md
│   ├── calculator.py
│   ├── number_guessing_game.py
│   ├── rock_paper_scissors.py
│   ├── password_generator.py
│   └── todo_list.py
└── intermediate/
    ├── smart-file-organizer/
    ├── personal-expense-tracker/
    ├── secure-password-vault/
    ├── website-status-monitor/
    └── library-management-system/
```

Each intermediate project contains:

```text
project-name/
├── main.py
├── package_name/
│   ├── __init__.py
│   ├── cli.py
│   └── core.py
├── tests/
│   └── test_core.py
├── examples/
│   └── sample-output.txt
├── requirements.txt
└── README.md
```

## Testing & Project Notes

Run unit tests from an intermediate project's directory:

```bash
python -m unittest discover -s tests -v
```

- The five intermediate projects include unit-test source files; this README update does not claim the suites were executed.
- Most projects use only the Python standard library; the vault adds `cryptography`.
- Local JSON, SQLite, vault and history data should be backed up as appropriate and kept out of public commits.
- The terminal previews are tracked repository assets, not a demonstration of a fresh execution in this update.
- Project-specific limitations and command syntax are documented in each intermediate project's README.

## License

The **Smart File Organizer** includes an [MIT License](intermediate/smart-file-organizer/LICENSE). No repository-wide license file is present in the inspected project tree, so this document does not assert that the entire collection is MIT-licensed.

## About the Developer

<div align="center">

**Krushna Kale**

**Aspiring Developer | AI & Technology Enthusiast**

I enjoy building practical software tools that turn programming concepts into useful applications. This collection reflects my progression from Python fundamentals to modular command-line systems, data persistence, automation and automated testing.

**Technical interests:** Python · Automation · CLI Applications · Databases · Software Development

### Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krushnakaale/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/krushnakaale/)
[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=vercel&logoColor=white)](https://krushnakaale.vercel.app/)

---

**Built to learn. Improved through practice.**

</div>
