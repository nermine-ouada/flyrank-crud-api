# Prompt v1 (written from memory, before looking at anything I'd already built)

Build a REST API in Python using FastAPI for managing a to-do list. Each
task has an id, a title, and a done flag. Store the tasks in memory (a
plain list is fine, no database). Add endpoints to:

- create a new task
- list all tasks
- get a single task by id
- update a task
- delete a task

Also enable the automatic Swagger docs FastAPI provides.

---

# Prompt v2 (the rematch, after comparing v1's output to my hand-built API)

Build a REST API in Python using FastAPI for managing a to-do list.

- Each task is `{id: int, title: str, done: bool}`.
- Store tasks in memory as a plain Python list, seeded with 3 example tasks.
- Endpoints, with EXACT status codes:
  - `GET /tasks` -> 200, full list
  - `GET /tasks/{id}` -> 200 with the task, or 404 with body
    `{"error": "Task <id> not found"}` if it doesn't exist
  - `POST /tasks` -> 201 with the created task (body: `{"title": str}`);
    if `title` is missing or empty/whitespace, return 400 with body
    `{"error": "..."}`
  - `PUT /tasks/{id}` -> 200 with the updated task (body may contain
    `title` and/or `done`); 404 if the id doesn't exist, 400 if the body
    is empty or `title` is blank
  - `DELETE /tasks/{id}` -> 204 with an empty body; 404 if the id doesn't
    exist
- All error responses must use the JSON shape `{"error": "message"}`,
  do NOT use FastAPI's default `{"detail": "..."}` shape.
- Serve interactive docs at `/docs`.
- Run on port 8000.
