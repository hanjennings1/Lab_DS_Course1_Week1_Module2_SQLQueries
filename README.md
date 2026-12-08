# SQL Queries Lab: Filtering, Ordering, Limiting, and Grouping

Flatiron School Data Science lab in which I wrote SQL queries with Python (`pandas` + `sqlite3`) against three SQLite databases.

## Databases

| File | Table | Contents |
|---|---|---|
| `planets.db` | `planets` | Planets in our solar system |
| `dogs.db` | `dogs` | Famous fictional dogs |
| `babe_ruth.db` | `babe_ruth_stats` | Babe Ruth's season-by-season hitting stats |

## What I practiced

| Part | Topic | SQL used |
|---|---|---|
| 1 | Basic filtering | `WHERE`, `LENGTH()` |
| 2 | Advanced filtering | `AND`, comparison operators, `LIKE '%...%'` |
| 3 | Ordering and limiting | `ORDER BY ... ASC/DESC`, `BETWEEN`, `LIMIT`, subquery |
| 4 | Aggregation | `COUNT(DISTINCT ...)`, `SUM()` |
| 5 | Grouping and aggregation | `GROUP BY`, `AVG()`, `HAVING`, `AS` aliases |

## Key takeaways

- `WHERE` filters rows before grouping. `HAVING` filters groups after aggregation.
- `ORDER BY` runs before `LIMIT`. To take the "top N" and then re-sort them, wrap the query in a subquery.
- A database file name (`babe_ruth.db`) is not the same as the table name inside it (`babe_ruth_stats`).
- `LIKE '%blue%'` matches any value that contains "blue".

## How to run

1. Clone the repo and open `SQLFilterOrderGroupLab.ipynb` in Jupyter or VS Code.
2. Use a Python 3 environment with `pandas` installed (`sqlite3` is part of the standard library).
3. Run all cells from top to bottom. The `.db` files must be in the same folder as the notebook.

## Environment

WSL Ubuntu · VS Code · Jupyter · Python 3.12
