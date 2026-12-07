# Control Group Consortium

A database-backed information system for institutions that share laboratories,
instruments and technical staff. It records access requests, decisions,
schedules, actual use and the resulting costs, and reports on them.

CSCI-UA.0060 group project by Amber Liu, Nicole Wang, Camille Cai and Eloise Chen.

## Run the website

```
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:8080. The database needs SQLite 3.38 or newer. To check:
`python -c "import sqlite3; print(sqlite3.sqlite_version)"`

## Pages

| Page | Address | What it shows |
|---|---|---|
| Resources | `/` | Search, filter and sort the equipment and facilities |
| Details | `/equipment/1`, `/facility/1` | One resource: access requirements, location and recent reservations |
| Results | `/results/1` to `/results/8` | Key figures and the results of Q1-Q8: a summary and a table, with a chart for all except Q6 |

## Rebuild the database

`consortium.db` is ready to use. This command recreates it from the SQL files
and replaces its current contents.

```
sqlite3 -bail consortium.db ".read create.sql" ".read seed.sql"
```

## Files

| File | Contents |
|---|---|
| `ControlGroupConsortium_ERD.pdf` | Entity relationship diagram, 28 tables |
| `ControlGroupConsortium_AnalysisReport.docx` | Design decisions, assumptions, limitations |
| `ControlGroupConsortium_QueryResults.txt` | Output and explanation of each query |
| `create.sql`, `seed.sql` | Schema (DDL) and data (DML) |
| `consortium.db` | The database built from those two files |
| `queries.sql` | Q1-Q8, also read by the website |
| `interpretation.md` | What each query result means |
| `app.py`, `templates/`, `static/` | Flask application |
