# Task API

A small in-memory CRUD API for managing a to-do list, built for the FlyRank
Backend Internship, Week 2, Assignment A1.

## Run it

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux

pip install -r requirements.txt
uvicorn main:app --port 8000
```

The server starts at `http://localhost:8000`. Interactive docs (Swagger UI)
are at `http://localhost:8000/docs`.

## Endpoints

| CRUD operation | Method | Path             | Description                     | Success | Errors             |
|-----------------|--------|------------------|----------------------------------|---------|---------------------|
| n/a             | GET    | `/`              | API info                        | 200     | none                |
| n/a             | GET    | `/health`        | Health check                    | 200     | none                |
| Read            | GET    | `/tasks`         | List all tasks                  | 200     | none                |
| Read            | GET    | `/tasks/{id}`    | Get one task                    | 200     | 404 unknown id      |
| Create          | POST   | `/tasks`         | Create a task                   | 201     | 400 empty/missing title |
| Update          | PUT    | `/tasks/{id}`    | Update a task's title and/or done | 200   | 400 invalid body, 404 unknown id |
| Delete          | DELETE | `/tasks/{id}`    | Delete a task                   | 204     | 404 unknown id      |
| n/a             | GET    | `/tasks?done=&search=` | Filter tasks by done status and/or title substring | 200 | none |
| n/a             | GET    | `/stats`         | `{total, done, open}` counts    | 200     | none                |
| n/a             | POST   | `/reset`         | Restore the 3 seed tasks        | 200     | none                |

## Example

```
$ curl -i http://localhost:8000/tasks/1
HTTP/1.1 200 OK
content-type: application/json

{"id":1,"title":"Buy milk","done":false}
```

## Swagger UI

![Swagger UI screenshot](swagger-screenshot.png)

## AI vs me (Stage 7 bonus)

Full prompts are in [`ai-version/prompt.md`](ai-version/prompt.md).

**Round 1:** I wrote a loose, from-memory prompt (`prompt.md`, "v1") that
only listed the five CRUD endpoints and said "store tasks in memory,"
without naming status codes or an error shape. The AI's output
(`ai-version/main_v1.py`) ran on the first try, but diffing it against my
Stage-4 checkpoints turned up real gaps:

- **What it did better / as well:** the route structure and use of
  Pydantic models for request bodies was clean, and it correctly used
  `HTTPException` for the 404 case, a perfectly idiomatic FastAPI pattern
  I'd have accepted from a teammate.
- **What it got wrong or silently ignored:** `POST /tasks` returned
  `200` instead of `201`; posting an empty `title` was accepted instead
  of rejected with `400` (I never told it to validate); `DELETE` returned
  `200 {"message": "Task deleted"}` instead of `204` with an empty body;
  and every error came back as `{"detail": "..."}` (FastAPI's default)
  instead of the `{"error": "..."}` shape my assignment actually needs.
- **What my prompt forgot to specify:** exact status codes per operation,
  the required error JSON shape, and that an empty/missing title is
  invalid. The AI didn't get any of that wrong; I never asked for it, so
  it fell back to FastAPI's defaults, which is a reasonable thing for it
  to have "silently decided" on my behalf.

**Round 2 (the rematch):** I rewrote the prompt (`prompt.md`, "v2")
naming the exact status code and error body for every endpoint. Regenerating
from that produced `ai-version/main_v2.py`, which now matches my hand-built
`main.py` on every Stage-4 checkpoint (`git diff --no-index main.py
ai-version/main_v2.py` shows only cosmetic differences: route-summary
strings and the optional extras I added afterward). The one sentence that
matters: **the gap between v1 and v2 wasn't the AI getting smarter, it was
me getting more precise.**

## Data

Tasks are stored in memory (a Python list), so all data is lost when the
server restarts. There is no database yet.

## The mortality experiment

Created a 4th task, restarted the server, then called `GET /tasks` again:
only the 3 original seed tasks came back, the new one was gone. This
happens because `tasks` is just a Python list living in the process's RAM;
when the process exits, that memory is freed and nothing on disk remembers
it existed. A database persists data to disk (or a separate process) so it
survives a restart, which is exactly what next week's assignment adds.
