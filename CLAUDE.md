# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Larissa is a Django 5.0 app for recording firearm drills and scoring shooters' attempts at them. All application code is in the single `scoring` app.

larissa/settings.py reads its database settings from environment variables, loaded from a gitignored .env. They normally point at a remote PostgreSQL server.

## The database is local

`larissa/settings.py` points at a PostgreSQL server on `localhost:5432`: database `larissa`, role `larissa_user`. Each developer runs their own copy, so data is not shared between machines. There is no environment-based override; `migrate`, `runserver`, `shell`, `test`, and the baseline data scripts all use this database by default. The remote host that appears in older commits was never set up.

Ask the user before running anything that writes to the database (`migrate`, `test`, baseline scripts, ORM writes in `shell`): it may hold scores that exist nowhere else.

To use a different database, put a settings module outside the repo (or in the gitignored `local_settings.py`) that does `from larissa.settings import *` and overrides `DATABASES`, then set `DJANGO_SETTINGS_MODULE` to it. `manage.py` and the baseline scripts both respect that variable. If the module is outside the repo, add its folder to `PYTHONPATH` too (for the baseline scripts, alongside the repo root).

`manage.py test` needs a role that can create databases. If it fails with a permission error, run `sudo -u postgres psql -c 'ALTER ROLE larissa_user CREATEDB'`.

It must be PostgreSQL. SQLite does not work: `FirearmType.type` is a `CharField` without `max_length`, and migration 0022 fails on SQLite.

## Commands

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt   # psycopg needs the system libpq
source .venv/bin/activate

python manage.py check
python manage.py runserver
python manage.py makemigrations scoring
python manage.py makemigrations --check --dry-run    # detect model/migration drift
python manage.py migrate

python manage.py test                                # creates and drops a test_* database; the role needs CREATEDB
python manage.py test scoring.tests.SomeTestCase.test_name

# Baseline data: run from the repo root; PYTHONPATH is required
PYTHONPATH=. python scoring/baseline_data/10_skill_data.py
```

`scoring/tests.py` is currently an empty stub. No linter or formatter is configured.

## Data model

`scoring/models.py` is the heart of the project; views and templates are minimal. There are three groups of models:

- **Drill definitions**: `Drill` has many `DrillString`s, numbered by `seqno`. No model sets a default ordering, so use `order_by('seqno')` when order matters. A string is one timed component of a drill. Each string has its own `DrillStringPar` (par times, optionally per `FirearmType`) and `DrillStringDistance` rows. `Drill` is many-to-many with `Skill` and `TargetType`.
- **Firearms**: `Firearm` references `FirearmType`, `Caliber`, and optionally `FirearmDetails`. A `FirearmDetails` row is a shared, unique combination of sight, suppressor and magazine capacity, not a per-firearm record.
- **Results**: `Score` is one attempt, linking `Drill`, `DrillString`, `Shooter`, `Firearm` and `Event` (a range day). Nothing enforces that `Score.string` belongs to `Score.drill`.

Conventions:

- Models set an explicit `db_table` (e.g. `drill_string`), which the raw SQL in `common_queries.sql` relies on. `Event` is the exception and uses the default `scoring_event`.
- Foreign keys use `on_delete=PROTECT`.
- `DrillStringPar` needs four unique constraints because its `par` and `firearm_type` are nullable and Postgres treats NULLs as distinct. Keep them in mind when changing those fields.

## Baseline data scripts

`scoring/baseline_data/` holds standalone scripts, not fixtures or management commands. The numeric prefix is the dependency order, so run them numerically (`10` … `90`, `100`, `110`), not in shell glob order (`ls ... | sort -V`). Later scripts look up earlier rows by name with `.objects.get(...)`, so renaming a drill, skill, target or caliber means updating the later scripts too.

Most scripts skip existing rows by catching `IntegrityError`, but `50_firearm_type_data.py` and `110_shooter_data.py` populate tables with no unique constraint. Re-running them inserts duplicates, and duplicate firearm types then make `60` and `90` crash with `MultipleObjectsReturned`.

`TargetType.picture` values are paths such as `target_images/A-17.jpg`, relative to `scoring/`. Five values in `20_target_data.py` match no file: `B-21_E.jpg` (the file is `.png`), `B-29_Orange.jgp` and `B-29_REVRC.jgp` (typos for `.jpg`), `B-34_REVRC` (missing `.jpg`), and `B-34.jpg` (no such image). `MEDIA_ROOT` and `MEDIA_URL` are not configured, so these images are not currently served.

## Unfinished pieces

- `DrillDetails` in `scoring/views.py` has no route and points at `drill_list.html`. `drill_detail.html` has an unclosed `{{ }}` tag and extends `base.html` instead of `scoring/base.html`.
- No models are registered in `scoring/admin.py`.
