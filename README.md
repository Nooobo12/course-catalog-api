# Course Catalog API

A FastAPI backend that serves the course catalog (list, single course, filtering, sorting, pagination) described with Pydantic models.

## How to run

Create and activate a virtual environment, install the dependencies, and start the dev server.

**Windows (PowerShell)**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
fastapi dev main.py
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
fastapi dev main.py
```

The server starts at http://127.0.0.1:8000. Interactive documentation is at `/docs` (Swagger) and `/redoc`; the machine-readable schema is at `/openapi.json`.

### Routes

| Method | Path                   | Description                                         |
| ------ | ---------------------- | --------------------------------------------------- |
| GET    | `/`                    | Checks that the server is alive                     |
| GET    | `/courses`             | Course list with filtering, sorting, and pagination |
| GET    | `/courses/{course_id}` | A single course, or 404                             |

Query parameters of `GET /courses`: `is_elective` (`true` / `false`), `sort` (`popular` by default, or `title`), `page` (default 1), `page_size` (default 20).

## What was verified

All requests were run through `/docs` (Try it out) and in the browser.

| Request                       | Result                                                                                                                                          |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`                           | `{"message": "Course Catalog API is running"}`                                                                                                  |
| `/courses`                    | 6 courses; `ai-integration` first (32 likes), `api-design` last (11)                                                                            |
| `/courses/web-security`       | 200, the single course `web-security`                                                                                                           |
| `/courses/nope`               | 404, body `{"detail": "Course not found"}`                                                                                                      |
| `/courses?is_elective=true`   | 2 courses: `ai-integration`, `api-design`                                                                                                       |
| `/courses?is_elective=false`  | 4 courses: `modern-frontend`, `web-security`, `backend-fastapi`, `databases-postgresql`                                                         |
| `/courses?sort=title`         | 6 courses alphabetically by title: `ai-integration`, `api-design`, `backend-fastapi`, `modern-frontend`, `databases-postgresql`, `web-security` |
| `/courses?page=1&page_size=2` | `ai-integration`, `modern-frontend`                                                                                                             |
| `/courses?page=2&page_size=2` | `web-security`, `backend-fastapi`                                                                                                               |
| `/courses?page=3&page_size=2` | `databases-postgresql`, `api-design`                                                                                                            |
| `/courses?page=4&page_size=2` | `[]` (empty list)                                                                                                                               |
| `/docs`                       | exactly three routes: `GET /`, `GET /courses`, `GET /courses/{course_id}`; the `Course` model is listed under Schemas                           |

## What Changed

### 1. CORS Middleware Configuration

- **Allowed Origin:** `http://localhost:3000`
- **Why it's needed:** Browsers enforce the Same-Origin Policy, which blocks web applications running on one origin (the Next.js frontend at port 3000) from communicating with a server on a different port or domain (the FastAPI backend at port 8000) unless explicitly allowed. Adding `CORSMiddleware` permits secure communication between the two local servers.

### 2. CamelCase JSON Serialization

- **Implementation:** Configured a custom base model (`CamelModel`) that automatically serializes Python's `snake_case` field names (e.g., `is_elective`, `course_id`) into JavaScript-friendly `camelCase` keys (`isElective`, `courseId`). This ensures seamless type compatibility between the FastAPI backend and TypeScript frontend.

### 3. New API Routes & Example Responses

- **`POST /courses/{id}/like`**
  - _Description:_ Increments the like counter for a specific course and returns the updated course object.
  - _Example Response:_
    ```json
    {
      "id": "ai-integration",
      "title": "AI Integration",
      "description": "Advanced workflows with modern LLMs and APIs.",
      "credits": 5,
      "isElective": true,
      "likes": 14
    }
    ```

- **`POST /enrollments`**
  - _Description:_ Registers a student enrollment for a given course ID and student name.
  - _Example Response:_
    ```json
    {
      "id": 1,
      "courseId": "ai-integration",
      "studentName": "Zhanat Koldas"
    }
    ```

- **`GET /courses` (with query filtering)**
  - _Description:_ Fetches all courses, supporting dynamic query parameters like `?is_elective=true`.
  - _Example Response:_
    ```json
    [
      {
        "id": "ai-integration",
        "title": "AI Integration",
        "description": "Advanced workflows with modern LLMs and APIs.",
        "credits": 5,
        "isElective": true,
        "likes": 14
      }
    ]
    ```
