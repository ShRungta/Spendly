# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Spendly** is a Flask-based personal expense tracker. This is a structured training project — the codebase is partially scaffolded, with students implementing features step by step.

## Running the App

```bash
pip install -r requirements.txt
python app.py
# Runs on http://localhost:5001
```

## Running Tests

```bash
pytest                        # all tests
pytest tests/test_foo.py      # single file
pytest tests/test_foo.py::test_bar  # single test
```

## Architecture

- **`app.py`** — Flask application entry point. Defines all routes. Currently mixes fully-implemented routes (`/`, `/register`, `/login`) with placeholder routes that students fill in per step.
- **`database/db.py`** — Students write this file in Step 1. Must expose three functions:
  - `get_db()` — returns a SQLite connection with `row_factory` and foreign keys enabled
  - `init_db()` — creates all tables using `CREATE TABLE IF NOT EXISTS`
  - `seed_db()` — inserts sample data for development
- **`database/__init__.py`** — empty package marker
- **`templates/`** — Jinja2 templates extending `base.html`. All pages inherit the shared navbar and footer from `base.html`.
- **`static/css/style.css`** — all styling (no CSS framework; custom styles only)
- **`static/js/main.js`** — students add JS here as features are built

## Step-by-Step Feature Map

The placeholder routes in `app.py` correspond to future implementation steps:

| Route | Step |
|---|---|
| `GET/POST /register` | Step 2 |
| `GET/POST /login` | Step 3 |
| `/logout` | Step 3 |
| `/profile` | Step 4 |
| `/expenses/add` | Step 7 |
| `/expenses/<id>/edit` | Step 8 |
| `/expenses/<id>/delete` | Step 9 |

## Key Conventions

- SQLite is the database (no ORM — raw SQL via `sqlite3`)
- Passwords must be hashed with `werkzeug.security` (`generate_password_hash` / `check_password_hash`)
- Sessions are managed with Flask's built-in `session` (requires `app.secret_key` — students set this)
- Templates use `{{ url_for('route_name') }}` for all internal links
- Currency is Indian Rupees (₹)
