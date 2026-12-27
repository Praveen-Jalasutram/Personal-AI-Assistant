# Personal AI Assistant — Workbench

A privacy-first, local-first personal productivity workspace for macOS that brings interview prep, personal finance, planning and trading research into one dashboard.

> **Showcase repository.** This repo shows what the product does and how it works. The source code is private. All screenshots use fabricated sample data.

**Live demo page:** https://praveen-joe.github.io/Personal-AI-Assistant/

## How it works

| Overview | LeetCode daily four |
|---|---|
| ![Overview](docs/screenshots/overview.png) | ![LeetCode](docs/screenshots/today.png) |

| Expense dashboard | Planner |
|---|---|
| ![Expenses](docs/screenshots/expenses.png) | ![Planner](docs/screenshots/planner.png) |

| Calendar | Notebook |
|---|---|
| ![Calendar](docs/screenshots/calendar.png) | ![Notebook](docs/screenshots/notes.png) |

## Features

- **LeetCode coach:** four Top Interview 150 problems per day; completing each prompts for the algorithm used and a personal reflection. Notes (statement, examples, your code) are saved to a notebook, with a local test runner and visual walkthroughs for reference problems.
- **Expense dashboard:** read-only Google Sheets integration using OAuth 2.0 PKCE. Cash flow, category breakdowns, 3/6/12-month comparisons, per-category budget limits, weekly summary and recurring-payment detection. Sensitive tiles are masked until revealed.
- **Planner and calendar:** daily to-dos with drag-and-drop or keyboard reordering, meal and calorie tracking, monthly calendar.
- **Privacy layer:** salted-hash PIN lock plus macOS screen-lock monitoring that fails closed.
- **Native macOS app:** a Swift/WebKit wrapper that starts the local server.
- **Trading research bot:** walk-forward backtesting (SMA and ML strategies), risk limits enforced in code, paper trading only.

## Architecture

```mermaid
flowchart LR
  UI["Browser / native WKWebView"] -->|loopback HTTP| Server["Python stdlib server"]
  Server --> Lock["PIN + screen-lock"]
  Server --> Sheets["Google Sheets (read-only, OAuth PKCE)"]
  Server --> Store["Local progress workbook"]
  Server --> LC["LeetCode GraphQL (read-only)"]
  Bot["Trading bot"] --> Paper["Paper-trading API"]
```

## Design principles

- Local-first: the server binds to loopback only and personal data never leaves the machine.
- Read-only integrations and no stored credentials in source or browser storage.
- Fail-closed security checks and a dependency-free Python core.
- Unit-tested server logic, expense analytics and trading risk controls.

## Tech stack

Python 3 · JavaScript / HTML / CSS · Swift (AppKit, WebKit) · OAuth 2.0 PKCE · Google Sheets API · GraphQL · pandas · scikit-learn · XGBoost · unittest / pytest

## About

Built by Praveen Jalasutram — see my [profile](https://github.com/Praveen-joe) for background and other work.

© Praveen Jalasutram. All rights reserved; source code is private.
