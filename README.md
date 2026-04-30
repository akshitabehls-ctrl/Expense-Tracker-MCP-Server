# Expense Tracker MCP Server

A simple expense tracker powered by `FastMCP`. This app stores expense records in a local SQLite database and exposes three MCP tools:

- `add_expense(date, amount, category, subcategory, note)`
- `list_expenses(start_date, end_date)`
- `summarize(start_date, end_date, category)`

## Requirements

- Python 3.14 or newer
- `fastmcp` Python package

## Setup

1. Open a terminal in the project folder.
2. Install dependencies:

```powershell
py -m pip install fastmcp
```

## Run

Start the MCP server by running:

```powershell
py main.py
```

The server will create `expenses.db` automatically and read category definitions from `categories.json`.

## Use

This project is designed for MCP-compatible clients and agents.

Examples of the exposed tools:

- Add an expense:
  - `add_expense("2026-04-30", 19.99, "food", "coffee_tea", "latte")`
- List expenses in a date range:
  - `list_expenses("2026-04-01", "2026-04-30")`
- Summarize expenses by category:
  - `summarize("2026-04-01", "2026-04-30")`

## Notes

- `categories.json` contains available categories and subcategories.
- The database file `expenses.db` is created in the project folder.
- If you want to edit categories, update `categories.json` and restart `main.py`.
