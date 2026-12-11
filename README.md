# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy 2.1, PostgreSQL, Alembic and
GraphQL on Strawberry as a second entrance (Labs 4–8, "Advanced Web Technologies").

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

In a second terminal, the check scripts (each prints what it expects):

```bash
python try_errors.py       # 5 of 5 as expected
python try_graphql.py      # 8 of 8 as expected
python try_n_plus_1.py     # 3 and 3 SQL queries
python measure.py          # REST: 5 requests, GraphQL: 1 request
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.
The password `change-me` is for training; real projects don't commit passwords.

## What changed in the API

- REST errors now use the Problem Details format (RFC 9457): the content type is
  `application/problem+json` and the body has `type`, `title`, `status`, `detail`,
  and `instance`. The `type` field names the kind of error
  (`.../already-enrolled`, `.../course-not-found`). The rules and their error
  codes live in `services.py`; `problem.py` translates a code into a status and a
  body. Starlette's own errors (an unknown address, a wrong method) use the same
  format with `type: about:blank`. Pydantic's 422 answers are still in the old
  FastAPI format.
- A new `/graphql` address works alongside REST on the same database and the same
  services layer. A GET from a browser opens GraphiQL, an interactive query
  editor with schema documentation; ordinary clients send a POST with a JSON body
  that has `query` and, optionally, `variables`.
- Mutations (`enroll`, `likeCourse`) take one `input` argument and return a
  payload with `userErrors`. An expected rule error (a repeated enrollment, an
  unknown course) arrives in `data.….userErrors` with the same codes the services
  layer gives, and the status is 200. An unexpected error or a mistake in the
  query text arrives in the top-level `errors` key (also with status 200, and
  `data` is `null` when the query could not run at all).
- Every response has an `X-SQL-Queries` header: the number of SQL queries the
  server ran for that HTTP request. It is a measuring instrument for finding the
  N+1 problem; it counts queries on the engine, so it works for REST and GraphQL
  alike.
- Protection of `/graphql`: query depth is at most 5, at most 10 aliases per
  query, `limit` must be 1..100, an `id` must be a number, and the text of
  unexpected errors is replaced with `Unexpected error.` (the real cause stays in
  the server log). Introspection is on by default and is turned off by setting
  `GRAPHQL_INTROSPECTION=false` in `.env` (the server must be restarted).
- New REST routes: `GET /students/{id}` and `GET /students/{id}/enrollments`.
  A missing student answers 404 in the Problem Details format.

## Example queries

The "My courses" query (in the GraphiQL Variables panel: `{"id": "2"}`):

```graphql
query MyCourses($id: ID!) {
  student(id: $id) {
    name
    enrollments {
      id
      course {
        title
        credits
        level
      }
    }
  }
}
```

The `enroll` mutation (Variables: `{"input": {"courseId": "web-security", "studentId": "3"}}`):

```graphql
mutation Enroll($input: EnrollInput!) {
  enroll(input: $input) {
    enrollment {
      id
      enrolledAt
      course {
        title
      }
    }
    userErrors {
      code
      message
    }
  }
}
```

The answer when the student is already enrolled (status 200, no `errors` key):

```json
{
  "data": {
    "enroll": {
      "enrollment": null,
      "userErrors": [
        {
          "code": "ALREADY_ENROLLED",
          "message": "Student is already enrolled in this course"
        }
      ]
    }
  }
}
```

## REST vs GraphQL comparison

The "My courses" screen of student 2; numbers from `measure.py`, starting data.

| Criterion                                 | REST                                                                                                                                              | GraphQL                                                                                                                                                | Source                             |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------- |
| Requests and rounds per screen            | 5 requests in 2 rounds (the course codes are known only after round 1)                                                                            | 1 request in 1 round                                                                                                                                   | `measure.py`, step 8               |
| Bytes in the responses                    | 1160 (whole courses, names, and times; the screen needs only titles, credits, and level)                                                          | 339 (only the fields the query lists)                                                                                                                  | `measure.py`, step 8               |
| SQL queries per screen                    | 5 (student, enrollments, and one query per course)                                                                                                | 3 (student, enrollments, all courses in one `IN`)                                                                                                      | `measure.py`, `X-SQL-Queries`      |
| SQL growth with more students             | the per-screen count grows with the number of the student's courses (one query per course); each route has a known shape and is tuned with a JOIN | with lazy loading: 7 → 27 and 7 → 24 queries for 3 → 20 students (N+1); with DataLoaders: 3 and 3 regardless of the number of students                 | `try_n_plus_1.py`, experiments 4–5 |
| Error in the query text                   | an unknown address is 404 and invalid parameters are 422, with a real status                                                                      | status 200, `data: null`, the `errors` key with `Did you mean …`; the client must check `errors`                                                       | experiments 1 and 8                |
| Expected rule error (repeated enrollment) | 409, `application/problem+json`, type `…/already-enrolled`                                                                                        | 200, `userErrors[0].code = ALREADY_ENROLLED`                                                                                                           | steps 1 and 4                      |
| HTTP cache                                | each resource has its own address, so GET answers can be cached by browsers, proxies, and CDNs with ETag and `Cache-Control`                      | one address and usually POST, so the HTTP cache does not help; GET queries and persisted queries are possible, otherwise caching moves into the client | lecture section 14                 |
| Protection from "expensive" queries       | every route has its own query and limit; a rate limiter counts requests and works as is                                                           | the client writes the query: depth, alias, argument, and error-text limits are needed (12 likes fit in one POST until `MaxAliasesLimiter` is on)       | experiments 6 and 7                |

**Conclusion.** I would leave simple resources and operations on REST: reading one
course, creating a student, and anything that benefits from HTTP caching or a
plain rate limiter, because each route has a known shape and a cheap query. I
would choose GraphQL for screens that combine several related objects and where
the clients need different fields: "My courses" took 1 request, 1 round, and 339
bytes instead of 5 requests, 2 rounds, and 1160 bytes, and 3 SQL queries instead
of 5. The price is that GraphQL needs its own protection (depth, aliases,
argument checks, masked errors) and DataLoaders; without loaders the same query
cost 27 SQL queries on 20 students instead of 3.

## Experiment log

| #   | Experiment                                                      | What I saw                                                                                                                                                                                                                                                                                                                                         | Cause                                                                                                                                                                                                  | How I fixed it                                                                                                                      |
| --- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| 1   | a typo in a field name, an argument name in `snake_case`        | status 200 with `data: null` and `errors`: `Cannot query field 'titel' on type 'Course'. Did you mean 'title', 'level', or 'likes'?` and `Unknown argument 'is_elective' … Did you mean 'isElective'?`; REST gives 404 for `/courses/no-such`                                                                                                      | the engine checks the query against the schema before running it and refuses; GraphQL reports query errors inside the body, not in the status                                                          | wrote `title` and `isElective`; client code must check `errors`, not the status                                                     |
| 2   | `\| None` removed from the `course` query, a nonexistent course | `Cannot return null for non-nullable field Query.course.`; with two aliases (`a` and `b`) the answer for `a` vanished too and `data` was `null`; the server log had a `TypeError`                                                                                                                                                                  | the schema promised `Course!`, so the null "lifted" to the nearest nullable parent, the whole `data`                                                                                                   | put `\| None` back: `{"a": {...}, "b": null}`; `!` is a promise to the client                                                       |
| 3   | a mutation with the GET method                                  | the same `likeCourse` link answered `400 Bad Request`, `mutations are not allowed when using GET`, plain text; the query link worked and `likes` stayed 12                                                                                                                                                                                         | GET must be safe (it can be repeated, prefetched, cached), so Strawberry accepts mutations only in POST                                                                                                | nothing to fix: the refusal is correct                                                                                              |
| 4   | `more_students.sql`: 3 and 20 students, the SQL counter         | `try_n_plus_1.py`: 7 and 7 on 3 students, 27 and 24 on 20 students; the SQL log showed the same `enrollments` query repeated per student                                                                                                                                                                                                           | N+1: one query for the list plus one for each element (lazy loading in resolvers): 1 + N + distinct courses; GraphiQL stays fast because every query is quick                                          | removed in step 6 with DataLoaders (3 and 3); `seed.sql` restored 3 students                                                        |
| 5   | a DataLoader batch function that doesn't sort rows by key       | `WrongNumberOfResultsReturned: expected: 3, received: 6` for students; for enrollments no error but four of six enrollments showed someone else's course                                                                                                                                                                                           | the function returned rows in database order, and the loader hands out results by position; the length matched by accident in the second case                                                          | `git restore graphql_api.py`; the original groups rows by key value and rebuilds the result in key order                            |
| 6   | six dangerous queries without protection and with it            | before: depth 6 and 12 aliases executed (12 likes in one POST, 24 SQL queries), `limit -1`, `abc`, and a 20-digit id returned database errors with SQL and parameters; after: `exceeds maximum operation depth of 5`, `12 aliases found. Allowed: 10` (0 SQL queries), `limit must be between 1 and 100`, `Invalid ID: 'abc'`, `Unexpected error.` | the client writes the query, so it chooses depth, alias count, and arguments; unhandled exceptions went to `errors` with all of their text                                                             | turned on `QueryDepthLimiter`, `MaxAliasesLimiter`, `check_limit`, `parse_id`, and `MaskErrors`; restored the likes with `seed.sql` |
| 7   | introspection off, a typo in a field name                       | `GraphQL introspection has been disabled …` for `__schema`; ordinary queries and `try_graphql.py` (8 of 8) still worked; the typo `cours` still got `Did you mean 'course' or 'courses'?`                                                                                                                                                          | introspection only hides the schema map; the validator still suggests real field names                                                                                                                 | set `GRAPHQL_INTROSPECTION=true` again; introspection is not authorization                                                          |
| 8   | client failures: a typo, no `errors` check, the API stopped     | `GraphQLRequestError: Cannot query field 'titel' …`; then `TypeError: Cannot destructure property 'student' … null`; then `TypeError: fetch failed`                                                                                                                                                                                                | with the check, the engine's message is named; without it `data` is `null` and only the consequence shows (status was 200, so `res.ok` would not help); with the API stopped there is no answer at all | restored the check in `gql` and `git restore .` in `course-catalog`                                                                 |

## Decisions

- **Rules in `services.py`, translated per layer.** The rules (a repeated
  enrollment, an unknown course) and the mapping from a violated constraint to an
  error code are written once. REST needs a status and a body, GraphQL needs an
  entry in `userErrors`, so each layer only translates the code. If both layers
  checked everything themselves, the dictionaries and `try/except` blocks would
  be copied, and in a month the copies would drift apart: the same event would
  get different codes in REST and in GraphQL.
- **Loaders per request, matched by value.** A loader caches results by key. A
  single one for the whole application would hand one user's data to another and
  would never notice changes in the database, so the loaders live in `Context`,
  which is created for every request. The batch function must match rows to keys
  by value (the `groups` dictionary) because the database returns rows in its own
  order; matching by position gave four wrong courses without any error in
  experiment 5.
- **Two layers of protection.** `check_limit` and `parse_id` handle the cases we
  foresaw and give the client a message it can act on (`Invalid ID: 'abc'` tells
  how to fix the query). `MaskErrors` handles everything we did not foresee
  (a 20-digit id reaching the database) and shows only `Unexpected error.`, so
  table names, SQL, and parameters do not leak, while the full text stays in the
  server window for the developer. Masking alone would hide useful messages from
  honest clients; checks alone would leak the unforeseen.
