# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy 2.1, PostgreSQL, and Alembic
migrations (Labs 4–7 of "Advanced Web Technologies").

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder:

```bash
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env               # Windows PowerShell: Copy-Item .env.example .env
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
alembic check
fastapi dev main.py
```

In a second terminal, `python try_errors.py` checks the error responses
(expected: `5 of 5 as expected`).

API documentation: http://localhost:8000/docs. The password `change-me` is for
teaching; in a real project, passwords are never put into the repository.

## What changed in the API

- The data now lives in PostgreSQL instead of Python lists, so likes, students,
  and enrollments survive a server restart. Before, everything reset every time.
- `POST /enrollments` now takes `studentId` (a number from the `students` table)
  instead of `studentName`. A student must be created first with `POST /students`
  and only then enrolled.
- New routes: `POST /students` (create a student) and `GET /stats/courses`
  (enrollments per course, including courses with zero). `GET /enrollments` now
  also returns `courseTitle` and `studentName`, brought in by a JOIN.
- Courses have a required `level` field (`beginner`, `intermediate`, or
  `advanced`), and `GET /courses?level=beginner` filters by it.
- Database constraint violations turn into responses by constraint name: a
  duplicate email or a repeated enrollment gives 409, a nonexistent course or
  student gives 404. An unknown violation stays a 500, because it is a bug.

## Migrations

| Command                                     | What it does                                                |
| ------------------------------------------- | ----------------------------------------------------------- |
| `alembic upgrade head`                      | applies all the missing migrations                          |
| `alembic downgrade -1`                      | rolls back the last migration                               |
| `alembic current`                           | shows the version of the database                           |
| `alembic history`                           | shows the chain of migrations                               |
| `alembic revision --autogenerate -m "text"` | writes a draft from models vs. database                     |
| `alembic check`                             | reports whether the models and the database have diverged   |
| `alembic upgrade 0001:0002 --sql`           | prints the SQL of a migration without running it            |
| `alembic stamp head`                        | marks the database as up to date without running migrations |

## Experiment log

| #   | Experiment                                                                                  | What I saw                                                                                                                                                                                       | Cause                                                                                                                                                                      | How I fixed it                                                                                                                             |
| --- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | the `uq` template in `naming_convention` changed                                            | `check_models.py` listed `students_email_unique` and `enrollments_course_id_unique` only in the models, and `students_email_key` and `enrollments_course_id_student_id_key` only in the database | the models named the constraints differently from the database, so the names no longer matched                                                                             | restored the template `%(table_name)s_%(column_0_N_name)s_key`; `check_models.py` printed `none` twice                                     |
| 2   | `min_length` removed from `StudentIn`, name `N`                                             | `POST /students` returned 500; the server log had `IntegrityError ... CheckViolation ... students_name_check`                                                                                    | the request reached the database; its CHECK refused the row (data stayed intact), but `students_name_check` is not in `CONSTRAINT_ERRORS`, so the code treated it as a bug | restored `Field(min_length=2)`; Pydantic answers 422 first, the CHECK stays as a second line of defense                                    |
| 3   | a typo in a constraint name in the dictionary (`students_email_uniq`)                       | a duplicate email gave 500; the log showed `UniqueViolation ... "students_email_key"`                                                                                                            | the response is chosen by an exact match of the constraint name, and the dictionary key did not match                                                                      | restored the key `students_email_key`                                                                                                      |
| 4   | `title` without `NOT NULL` in the database, then `title` as `varchar(100)`, `alembic check` | `Detected NOT NULL on column 'courses.title'` and `modify_nullable`; then `modify_type`; the command ended with `FAILED`                                                                         | the database was changed by hand and no longer matches the models; `alembic check` compares them                                                                           | put `SET NOT NULL` and `TYPE text` back in psql; `alembic check` printed `No new upgrade operations detected.`                             |
| 5   | automatic migration `0002` on existing data                                                 | `alembic upgrade head` failed with `NotNullViolation: column "level" of relation "courses" contains null values`; `alembic current` stayed at `0001`                                             | autogenerate wrote `ADD COLUMN level TEXT NOT NULL`; a required column without a default cannot be added to a table with rows, and Alembic compares schemas, not data      | rewrote the migration in three steps: add a nullable column, fill in the rows with `UPDATE`, then `SET NOT NULL`                           |
| 6   | `import models` commented out in `env.py`                                                   | `alembic revision --autogenerate` proposed `drop_table` for `enrollments`, `courses`, and `students`                                                                                             | without the import, the models are not loaded, `Base.metadata` is empty, and Alembic considers all three tables superfluous                                                | deleted `0003_oops.py` without applying it and restored `import models`                                                                    |
| 7   | a `phone` field in the model without a migration                                            | `alembic check` printed `Detected added column 'students.phone'` and `FAILED: New upgrade operations detected`                                                                                   | the model changed but no migration was written, so the database does not have the column                                                                                   | deleted the added line; `alembic check` was clean again                                                                                    |
| 8   | two migrations from one revision (`0003` and `0004` both from `0002`)                       | `alembic heads` showed two heads, and `alembic upgrade head` failed with `Multiple head revisions are present`                                                                                   | two branches each created a migration from the same parent, so Alembic cannot choose a head                                                                                | `alembic merge heads` created merge migration `0005`; afterwards I deleted all three experimental files, leaving `0002` as the single head |

## Decisions

- **Why the response is chosen by the constraint name, and why the error is
  caught after `commit` instead of a `SELECT` in advance.** The message text
  depends on the PostgreSQL version and language, and the SQLSTATE code is not
  specific enough: `23505` means "uniqueness violated" for every `UNIQUE`
  constraint (we have two). The constraint name tells exactly which rule was
  broken, which is why `naming_convention` makes the model names match the
  database. A `SELECT` check beforehand is unreliable: between the check and the
  insert another request can take the same email, so the check becomes stale.
  It is better to try the insert and handle the database's refusal, because the
  database is the only place that can decide atomically.
- **Why a like is `UPDATE courses SET likes = likes + 1`.** The database does
  the addition, using the freshest value under a row lock. If the program reads
  the number and writes back a new one, two simultaneous requests read the same
  value and write the same result, and one like is lost.
- **Why migration `0002` has three steps.** A `NOT NULL` column cannot be added
  to a table that already has rows: there is no value for them. So the migration
  first adds the column as nullable, then fills in the existing rows, and only
  then forbids `NULL`. The whole migration runs in one transaction, so a failure
  at any step leaves the database at version `0001`.

## Migration 0002 self-check

| What to check     | Result                                                                                                                                                                              |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Goal and steps    | Yes: one schema change (a required `level` column), split into three steps (add nullable, fill in, set `NOT NULL`); nothing else in this migration.                                 |
| Data              | Yes: the six existing rows are filled by an explicit rule (electives are `beginner`, the rest `intermediate`) before `NOT NULL` is applied.                                         |
| Renames and drops | Yes: no renames and no drops in `upgrade()`; the only drop is the column in `downgrade()`.                                                                                          |
| Rollback          | Yes: `downgrade()` drops the column. The values are recomputed by the rule on the next upgrade, but hand-chosen levels would be lost, so a rollback on production data is not free. |
| Verification      | Yes: SQL read with `alembic upgrade 0001:0002 --sql`, the cycle `downgrade -1` → `upgrade head` tested, and `alembic check` is clean.                                               |
| History           | Yes: a single head (`alembic heads` shows only `0002`); the migration is committed together with the model, schema, and `seed.sql` changes.                                         |
| Application       | Yes: the `level` field appears in course responses and `?level=` is a new filter; `CourseOut` and `seed.sql` were updated, and old clients simply see one extra field.              |
