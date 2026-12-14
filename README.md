# Notes Making CRUD App Using Flask

A small to-do and notes web app built with Flask. You can add a task, see all tasks with the date they were added, edit a task and delete it. That covers the four CRUD actions: create, read, update and delete. Tasks are stored in a local SQLite database through Flask-SQLAlchemy, and the page is styled with SCSS compiled by Flask-Scss.

The page title in the browser is "Task Worker".

## How it works

The whole app is in `app.py`.

- **Model.** `MyTask` is one database table with four columns: `id`, `content` (the task text, up to 100 characters), `complete` (a number, default 0, not used by the pages yet) and `created` (the time it was added).
- **Database.** SQLite, in a file called `database.db`.
- **Routes:**

| Route | Method | What it does |
| --- | --- | --- |
| `/` | GET | Lists all tasks, oldest first |
| `/` | POST | Adds a task from the form, then goes back to `/` |
| `/edit/<id>` | GET | Shows a form with the task's current text |
| `/edit/<id>` | POST | Saves the new text, then goes back to `/` |
| `/delete/<id>` | GET | Deletes the task, then goes back to `/` |

If a database step fails, the page shows the error text.

## Requirements

- Python 3
- The packages in `requirements.txt` (Flask 3.1, Flask-SQLAlchemy 3.1, Flask-Scss 0.5 and their dependencies)

## Install

```bash
git clone https://github.com/sathvik8317/Notes-Making-crud-app-using-Flask
cd Notes-Making-crud-app-using-Flask
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Create the database (first run only)

`app.py` does not create the table by itself, and `database.db` is not in the repo. Create it once before you start the app:

```bash
python -c "from app import app, db; app.app_context().push(); db.create_all()"
```

This makes `database.db` (in the `instance/` folder, where Flask-SQLAlchemy 3 puts relative SQLite paths) with the `my_task` table.

## Run

```bash
python app.py
```

Flask starts in debug mode at `http://127.0.0.1:5000`. Open it in a browser:

1. Type a task in the box and press **Add Task**.
2. The task shows up in the table with today's date.
3. Use **Edit** to change its text or **Delete** to remove it.

## Project layout

```
Notes-Making-crud-app-using-Flask/
├── app.py               Flask app: database model and the three routes
├── requirements.txt     pinned package versions
├── templates/
│   ├── base.html        shared page shell, links styles.css
│   ├── index.html       task table and the "Add Task" form
│   └── edit.html        "Update task" form
└── static/
    ├── styles.scss      source styles
    ├── styles.css       compiled CSS
    └── styles.css.map   source map
```

## Notes

- Debug mode is on (`app.run(debug=True)`), which is fine for local use but not for a public server.
- Delete works through a plain link (a GET request), so there is no "are you sure?" step.
