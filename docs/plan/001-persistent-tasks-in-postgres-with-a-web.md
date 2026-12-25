---
plan_id: 001-persistent-tasks-in-postgres-with-a-web
spec: 001-persistent-tasks-in-postgres-with-a-web
feature: Tasks kept in the system's Postgres, and a web start page to list and create them
gitops_app: ika100-demo/taskboard53-gitops
status: draft
repos:
  - id: taskboard53-gitops
    shape: system
    summary: In-cluster Postgres for the Task API, two API instances in dev, web UI wired to the API
    acs: [AC-001.1, AC-001.2]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard53-api}
      - {replicas: 2, component: taskboard53-api, instance: dev}
      - {env: {TASK_API_URL: 'http://taskboard53-api'}, component: taskboard53-web}
    depends_on: []
    done: false
  - id: taskboard53-api
    shape: service-python
    summary: Keep tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.5]
    criteria:
      - "Given tasks created with POST /tasks, when every instance of the service is restarted against the same database (DATABASE_URL), then GET /tasks answers 200 with each task with the same id, title and due_date as returned on creation, in creation order (oldest first) (system AC-001.1)"
      - "Given an empty database, when a client sends GET /tasks, then the response is 200 with the empty JSON array [] (system AC-001.1) (replaces AC-001.4)"
      - "Given two instances of the service using the same DATABASE_URL, when a task is created with POST /tasks on one of them, then every following GET /tasks on either instance contains that task (system AC-001.2)"
      - "Given the database is unreachable, also while the service starts, when a client sends POST /tasks or GET /tasks, then the response is 503 with the JSON body {\"detail\": \"database unavailable\"} within 5 seconds, no task is created, /ready answers 503 and /health still answers 200 (system AC-001.3)"
      - "Given tasks created before a database outage, when the database is reachable again, then /ready answers 200 and GET /tasks lists exactly those tasks, without any request that failed during the outage (system AC-001.3)"
      - "Given a valid POST /tasks with a title and a due_date (or no due_date), when it answers 201, then a following GET /tasks contains a task with that id, title and due_date (null when none was sent), and invalid input still answers 422 as before (system AC-001.5)"
    arguments: |
      DATABASE_URL (and PG*) come from the `postgres` resource (rendered connection Secret). The schema is
      created idempotently by the service (on first use or startup) and the service must start even when the
      database is down. Creation order is kept by a server-side insertion sequence, not by id.
    depends_on: []
    done: false
  - id: taskboard53-web
    shape: web-nextjs
    summary: Task list and create form on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given the Task API at TASK_API_URL answers GET /tasks with 200 and tasks, when a person opens the start page /, then it lists every task with its title and its due date as YYYY-MM-DD, or \"No due date\" when due_date is null, in the order the API returns (oldest first) (system AC-001.4)"
      - "Given GET /tasks answers 200 with [], when a person opens the start page, then it shows \"No tasks yet\" (system AC-001.4)"
      - "Given the start page, when a person enters a valid title, optionally picks a due date in the date field and presses \"Add task\", then POST /tasks is sent to the Task API with {title, due_date (YYYY-MM-DD or null)}, and on 201 the returned task appears at the end of the list without a reload and the form is emptied (system AC-001.5)"
      - "Given the form, when a person presses \"Add task\" with a title that is empty, whitespace only or longer than 200 characters, then \"Title must be 1 to 200 characters\" is shown at the title field, the entered title and due date stay in the form, and no POST /tasks is sent (system AC-001.6)"
      - "Given the Task API answers POST /tasks with 422 naming the field title, when a person presses \"Add task\", then \"Title must be 1 to 200 characters\" is shown at the title field and the entered values stay in the form (system AC-001.6)"
      - "Given GET /tasks is unreachable, slower than 5 seconds, or answers anything other than 200 with a JSON array, when a person opens the start page, then the page loads with status 200 and shows \"Tasks could not be loaded. Please try again later.\" instead of the list (system AC-001.7)"
      - "Given POST /tasks is unreachable, slower than 5 seconds, or answers anything other than 201 or a 422 naming title, when a person presses \"Add task\" with a valid title, then the page shows \"The task could not be saved. Please try again.\" and the entered title and due date stay in the form (system AC-001.7)"
    arguments: |
      The browser never calls the Task API: the page fetches the list on the server, and the form submits
      through the web app's own server (server action or route handler) that calls TASK_API_URL. Local default
      for TASK_API_URL: http://localhost:8080; document it in docs/env-vars.md.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard53-api
    overlay: dev
    apply_after: taskboard53-api
    note: the Postgres-backed API image, once the before-merge entry has created postgres and wired DATABASE_URL
  - service: taskboard53-web
    overlay: dev
    apply_after: merge_of_all
    note: the task page goes live once the persistent API is pinned, so a created task survives a redeploy
---

## taskboard53-gitops — In-cluster Postgres for the Task API, two API instances in dev, web UI wired to the API

**Shape:** `system` · **Criteria:** AC-001.1, AC-001.2 · **Depends on:** []

The approved spec (A7) puts tasks in the system's in-cluster Postgres, declared in every environment the Task API
runs in (today: dev only). This entry lands before the component PRs merge: it adds the `postgres` database
resource, lets `taskboard53-api` use it (it gets `DATABASE_URL`, `PGHOST`, ... from the rendered connection
Secret), runs the API with 2 replicas in dev so that AC-001.2 holds where it is checked, and gives
`taskboard53-web` the in-cluster address of the API as `TASK_API_URL`. Both components are already exposed, so no
`expose` operation is needed. The in-memory API that runs until its PR merges ignores `DATABASE_URL`; its two
replicas briefly see different tasks, which the spec accepts (A2: no carry-over of in-memory tasks).

## taskboard53-api — Keep tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.5 · **Depends on:** []

The task store moves from memory to Postgres; the HTTP contract stays as it is (spec non-goal, A1). The API owns
durability and order (AC-001.1), sharing across instances (AC-001.2), the 503 answer and readiness during a
database outage (AC-001.3), and the server half of AC-001.5 (a created task is in `GET /tasks`). Its criterion
AC-001.4 of spec 001 ("freshly started service ... `[]`") no longer holds once tasks survive a restart, so the
"empty database" criterion replaces it.

## taskboard53-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The start page (A4: one page) replaces the template's landing content with the task list and the create form,
with the English texts of A8. The web owns every page-visible part of AC-001.4 to AC-001.7. It needs no code of
the API, only the contract below, so it builds in parallel with the API.

**Decomposition:** three entries, no new repo and no shared library: the only shared type is the three-field task,
which the contract fixes; a library would cost a spec and a build for no reuse beyond these two repos (and they
are in different languages).

## Contract

The Task API (`taskboard53-api`) is called only by the web app's server (never by the browser), at the base URL
in `TASK_API_URL` (in-cluster `http://taskboard53-api`, Service port 80). JSON over HTTP, `Content-Type:
application/json`, no authentication (spec non-goal). The paths, fields and 422 answers are unchanged from the
API's spec 001.

**Task** object: `{"id": string (opaque, non-empty), "title": string (1 to 200 characters, not whitespace only, returned exactly as sent), "due_date": string "YYYY-MM-DD" | null}`.

### `GET /tasks`

| Status | Body | Meaning |
|---|---|---|
| 200 | JSON array of Task, oldest first (creation order), no paging | the list; `[]` when there are none |
| 503 | `{"detail": "database unavailable"}` | the database is unreachable |

### `POST /tasks`

Request body: `{"title": string, "due_date": "YYYY-MM-DD" | null}` (`due_date` may be left out; other fields are
ignored). The web sends `due_date: null` when no date is picked.

| Status | Body | Meaning |
|---|---|---|
| 201 | the created Task | stored; it is in every following `GET /tasks`, on any instance |
| 422 | FastAPI validation error (see Errors) | invalid input; nothing stored |
| 503 | `{"detail": "database unavailable"}` | the database is unreachable; nothing stored |

### Probes (platform, not the web)

`/health` answers 200 while the process runs, also during a database outage; `/ready` answers 503 while the
database is unreachable and 200 once it is reachable again.

No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard53-api
    consumers: [taskboard53-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard53-api
    consumers: [taskboard53-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard53-api
    consumers: [taskboard53-web]
```

Prose rules no tool checks:

- A title of whitespace only is rejected by the API with 422, `loc: ["body", "title"]`, `type: value_error`; the
  web rejects it before sending (spec A5).
- `due_date` is a real calendar date `YYYY-MM-DD` (past dates accepted) or null; otherwise the API answers 422 at
  `due_date`. The web picks it with a date field, so only valid dates are sent.
- The title is stored and returned exactly as sent (no trimming), on both sides.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard53-web: fixed}
```

The web keeps its own messages (`shown: fixed`): a 422 whose `detail[].loc` ends in `title` shows "Title must be 1
to 200 characters" at the title field. Every other answer to `POST /tasks` the contract does not map to a field
(503, a 422 not naming `title`, any other status, a body that is not JSON, a timeout, a refused connection) shows
"The task could not be saved. Please try again." and keeps the entered values. For `GET /tasks`, anything other
than 200 with a JSON array (503, other status, invalid body, timeout, refused connection) shows "Tasks could not be
loaded. Please try again later." in place of the list, and the page itself still answers 200. The web never shows
the API's `detail` text to the person.

### Timeouts

- Web server -> `GET /tasks`: 5 s total, no retry; on timeout the page renders with the load error above.
- Web server -> `POST /tasks`: 5 s total, never retried (a retry could create the task twice); on timeout the save
  error above is shown.
- Task API -> Postgres: connect timeout 3 s and statement timeout 3 s, so that the API answers 503
  `database unavailable` within 5 s when the database is down or hangs; the API reconnects on the next request
  (no restart needed) and `/ready` turns 200 again by itself.
- When every API instance is not ready (database down), the in-cluster Service has no endpoints and the web sees a
  refused connection or timeout; it treats that like any other failure above.

## System repo PR

1. Before any component PR merges, the `taskboard53-gitops` entry PR lands: `postgres` resource (CloudNativePG
   cluster in dev), `uses` for `taskboard53-api`, 2 API replicas in dev, `TASK_API_URL` for `taskboard53-web`.
   Verify after Argo reconciles: the `postgres` cluster is healthy in dev and the API pods carry `DATABASE_URL`.
2. After `taskboard53-api` merges: pin its image in `overlays/dev`. Verify: both API pods ready, a task created with
   `POST /tasks` is listed by repeated `GET /tasks` (both replicas), and still listed after
   `kubectl rollout restart` of the API deployment.
3. After both merge: pin `taskboard53-web` in `overlays/dev`. Verify: the start page at
   `taskboard53-web.taskboard53-dev.localhost` lists the tasks, and a task added in the form appears without reload
   and in `GET /tasks`.
