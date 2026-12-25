---
spec_id: 001-persistent-tasks-in-postgres-with-a-web
title: Persistent tasks in Postgres with a web task list
status: done
priority: P1
shape: system
---

# 001 — Persistent tasks in Postgres with a web task list

## Problem

The Task API of taskboard53 keeps tasks in its memory only: every restart or redeploy loses them, and two running instances each see different tasks. People also have no way to use the system except by calling the API directly; the web UI exists but shows nothing. This spec makes tasks durable in a Postgres database shared by every API instance, and gives people a page in the web UI to see all tasks and create new ones.

## Stories

As a user of the taskboard53 system, I want tasks I created to still be there after the system was restarted or redeployed, so that I can rely on the task list.
**Repos:** taskboard53-api, taskboard53-gitops

As a person using the web UI, I want to see all tasks with their due dates on one page, so that I know what has to be done without calling an API.
**Repos:** taskboard53-web, taskboard53-api, taskboard53-gitops

As a person using the web UI, I want to create a task with a title and an optional due date in a form, so that I can record work without calling an API.
**Repos:** taskboard53-web, taskboard53-api

## Acceptance criteria

- **AC-001.1** Given a task created with `POST /tasks` on the Task API, when every instance of the Task API is restarted or redeployed, then `GET /tasks` still contains that task with the same `id`, `title` and `due_date`, in creation order (oldest first).
- **AC-001.2** Given the Task API runs with 2 instances, when a task is created through one request, then every following `GET /tasks`, whichever instance answers it, contains that task.
- **AC-001.3** Given the database is unreachable, when a client sends `POST /tasks` or `GET /tasks`, then the response is 503 with a JSON body holding `"detail": "database unavailable"`, `/ready` answers 503, and once the database is reachable again `GET /tasks` lists exactly the tasks created before the outage.
- **AC-001.4** Given tasks exist, when a person opens the start page of the web UI, then it lists every task with its title and its due date (written `YYYY-MM-DD`, or "No due date" when it has none), oldest first; given no task exists, the page shows "No tasks yet".
- **AC-001.5** Given the start page of the web UI, when a person enters a title and optionally picks a due date in the form and presses "Add task", then the new task appears at the end of the list without a manual reload, the form is emptied, and `GET /tasks` on the Task API contains the task with that title and due date.
- **AC-001.6** Given the form on the start page, when a person submits a title that is empty, whitespace only or longer than 200 characters, then the page shows "Title must be 1 to 200 characters" at the title field, the entered values stay in the form, and no task is created.
- **AC-001.7** Given the Task API is unreachable or answers with an error, when a person opens the start page, then the page still loads and shows "Tasks could not be loaded. Please try again later." instead of the list; when a person submits the form in that state, the page shows "The task could not be saved. Please try again." and the entered values stay in the form.

## Non-goals

- Editing, completing or deleting tasks, in the API or in the web UI.
- Filtering, sorting options, search or paging of the list.
- Authentication, users or per-user task lists (as decided for the Task API: no authentication for now in any environment).
- Carrying over tasks that the in-memory Task API holds at the time of the switch.
- Database backups and restore; a later spec.
- Changes to the Task API's request and response contract (paths, fields, validation and its 422 answers stay as they are).

## Assumptions

- **A1** The Task API keeps its existing contract (`POST /tasks`, `GET /tasks`, fields `id`, `title`, `due_date`, 422 on invalid input); only where tasks are kept changes (other option: a new versioned API; affects AC-001.1, AC-001.2, AC-001.5).
- **A2** Tasks held in memory at the moment of the switch are not migrated; they were documented as lost on every restart (other option: export and import them once; affects AC-001.1).
- **A3** The web UI is open to anyone who can reach it, in every environment, matching the Task API's answered decision of no authentication for now (other option: a login before the page; affects AC-001.4, AC-001.5).
- **A4** The web UI is a single start page holding both the list and the create form (other option: a separate "new task" page; affects AC-001.4, AC-001.5).
- **A5** The web UI checks the title (1 to 200 characters, not whitespace only) before sending, and a 422 from the Task API is shown with the same message; the due date is picked with a date field, so only valid calendar dates can be sent, and past dates are accepted (other option: free text date input with its own error message; affects AC-001.5, AC-001.6).
- **A6** A database outage answers 503 with `"detail": "database unavailable"` and `/ready` reports not ready, so that the platform stops routing to an instance without a database (other option: 500, or keep `/ready` green; affects AC-001.3).
- **A7** The database is the system's in-cluster Postgres resource (no paid external service) and is declared in every environment the Task API runs in (other option: a managed cloud database; affects AC-001.1, AC-001.2).
- **A8** The page texts are English: "No tasks yet", "No due date", "Add task", "Title must be 1 to 200 characters", "Tasks could not be loaded. Please try again later.", "The task could not be saved. Please try again." (other option: other wording or language; affects AC-001.4 to AC-001.7).

## Open questions

none

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-25 created
- 2026-12-25 priority P1 proposed: P1: normal bug or feature
- 2026-12-25 approved
- 2026-12-25 building
- 2026-12-25 done
