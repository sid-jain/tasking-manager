# Understanding the Tasking Manager Code

This document gives contributors a mental model of how the Tasking Manager is structured and how its pieces fit together. It focuses on architecture and concepts that remain stable across releases, not on specific file names or library versions. For environment setup, see [development-setup.md](development-setup.md).

---

## What the Tasking Manager Does

The Tasking Manager (TM) is a web application that coordinates large-scale collaborative mapping on [OpenStreetMap](https://www.openstreetmap.org/). It solves a coordination problem: when dozens or hundreds of volunteers need to map the same region simultaneously, how do you prevent duplicate work and ensure complete coverage?

The solution is task-based parallelism:

1. A **Project Manager** defines an Area of Interest (AOI) as a polygon and sets what needs to be mapped.
2. The system divides the AOI into a grid of smaller **Tasks** — each small enough for one person to complete in a single sitting.
3. **Mappers** lock individual tasks, edit in an OSM editor, and mark them done.
4. **Validators** review completed tasks for quality and either approve or send them back for rework.

These three roles — Project Manager, Mapper, and Validator — are the conceptual backbone of the entire application. Most features and code paths exist to serve one or more of them.

---

## System Architecture

At the highest level, the TM is two separate applications that communicate over HTTP:

```
┌─────────────────────────────┐       ┌──────────────────────────────┐
│        Browser (React)      │◄─────►│     Backend (Python API)     │
│                             │  API  │                              │
│  MapLibre GL maps           │       │  RESTful endpoints (/api/v2) │
│  iD / Rapid / Sandbox iD    │       │  Business logic              │
│  Redux + React Query state  │       │  PostgreSQL + PostGIS DB     │
└─────────────────────────────┘       └──────────────────────────────┘
```

The frontend is a static single-page application (SPA) that can be served from a CDN. The backend is a Python application that exposes a REST API. They are independently deployable. See [architecture.md](../sysadmins/architecture.md) for the production infrastructure diagram.

---

## Tech Stack Summary

| Concern | Approach |
|---------|----------|
| Backend language | Python |
| Backend web framework | FastAPI (async) |
| Database | PostgreSQL with PostGIS for geospatial support |
| ORM / query layer | SQLAlchemy |
| DB schema migrations | Alembic |
| Frontend framework | React (single-page application) |
| Global/persistent state | Redux |
| Server-fetched data | React Query (with caching and background refetch) |
| Map rendering | MapLibre GL |
| OSM editors (embedded) | iD Editor, Rapid Editor, Sandbox iD (practice mode) |
| Authentication | OAuth2 via OpenStreetMap |
| Internationalisation | react-intl |
| Background jobs | APScheduler |
| Error tracking | Sentry (frontend and backend, production only) |

---

## Repository Layout

```
tasking-manager/
├── backend/        # Python REST API and all business logic
│   ├── api/        # HTTP route handlers, organized by domain
│   ├── services/   # Business logic layer
│   └── models/     # ORM models and data transfer objects (DTOs)
├── frontend/       # React single-page application
│   └── src/
│       ├── api/        # Functions that call the backend API
│       ├── components/ # Reusable UI building blocks
│       ├── views/      # Page-level components (one per route)
│       ├── store/      # Redux store (actions and reducers)
│       ├── hooks/      # Custom React hooks
│       └── locales/    # Translation strings (one JSON file per locale)
├── tests/          # Backend test suite (pytest)
├── migrations/     # Alembic database migration scripts
├── docs/           # Project documentation
└── scripts/        # Utility and maintenance scripts
```

---

## Backend Architecture

The backend follows a three-layer architecture. A request flows through each layer in sequence:

```
 Incoming HTTP request
        │
        ▼
┌───────────────────────────────────────────────────────────────┐
│ API Layer  (backend/api/)                                     │
│                                                               │
│  • Route definitions, URL parameters, authentication checks   │
│  • Input validation and serialisation/deserialisation         │
│  • Delegates all work to the service layer                    │
│  • Returns HTTP responses                                     │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Service Layer  (backend/services/)                            │
│                                                               │
│  • All business logic lives here                              │
│  • Enforces rules (e.g. a mapper cannot validate their own    │
│    tasks; a locked task cannot be locked by another user)     │
│  • Orchestrates cross-domain operations                       │
│  • No knowledge of HTTP — works with plain Python objects     │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────┐
│ Data Layer  (backend/models/)                                 │
│                                                               │
│  • ORM models that map to database tables                     │
│  • Data Transfer Objects (DTOs) for passing data between      │
│    layers without exposing raw database rows                  │
│  • Geospatial types handled by PostGIS via GeoAlchemy2        │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
                    PostgreSQL + PostGIS
```

### Domain organisation

All three layers are organised by the same set of domains. The core ones are:

| Domain | What it covers |
|--------|---------------|
| **projects** | Creating, configuring, and managing mapping projects |
| **tasks** | Locking, mapping, validating, and resetting individual tasks |
| **users** | Accounts, profiles, permissions, and experience levels |
| **teams** | Grouping users for project assignment |
| **organisations** | Top-level entities that own projects |
| **campaigns** | Thematic groupings that span multiple projects |
| **notifications** | In-app messages and alerts |
| **comments** | Discussion threads on tasks and projects |
| **partners** | External organisations running mapathons |
| **system** | Auth, banner messages, image upload, general health |

Additional domains (licenses, interests, mapping levels and badges, issues, annotations, countries, and others) follow the same pattern. The full list is visible in `backend/api/`.

When adding a feature in one domain, you will typically need to touch the API, service, and model layers for that domain — but not others.

### API versioning and documentation

All endpoints are prefixed with `/api/v2`. A live, interactive API reference (powered by OpenAPI / Swagger UI) is available at `/api/docs` on any running instance. This is the fastest way to understand what endpoints exist and what they accept.

### Background jobs

Some work cannot happen synchronously with a request — for example, recalculating project-level statistics or expiring stale task locks. These are handled by a scheduler that runs background tasks independently of the request cycle.

---

## Frontend Architecture

The frontend is a React SPA. Here is how its major concepts relate:

```
 Browser
    │
    ▼
App  (bootstraps auth, routing, and global providers)
    │
    ├── Router → Views  (one per page: project list, project detail, task selection, task action, etc.)
    │                └── Components  (reusable pieces: project cards, map controls, user info, etc.)
    │
    ├── Redux Store  (auth token, user preferences, UI state — persists across navigation)
    │
    └── React Query  (server data: projects list, task details, user stats — cached and auto-refreshed)
```

### State management

The frontend uses two complementary state systems that serve different purposes:

- **Redux** holds state that is global and long-lived: the authenticated user's token, user preferences, and any UI configuration that should survive page navigation. This state is typically persisted to localStorage.
- **React Query** handles all server-fetched data. When a view needs project data or task status, it issues a query. React Query handles caching, background re-fetching when data goes stale, loading and error states, and cache invalidation after mutations. Most data fetching goes through this layer.

### Mapping

The interactive map is central to the mapper and validator experience. MapLibre GL renders task grids, project boundaries, and task status as vector layers. Task state (available, locked, mapped, validated, etc.) is encoded in colour on the map.

When a mapper starts editing a task, the TM hands control to an embedded OSM editor — iD, Rapid, or Sandbox iD (for practice with no real OSM edits). The TM monitors the editing session and resumes its own flow when the user returns.

### Internationalisation

All user-facing strings are wrapped with react-intl's `<FormattedMessage>` (or its `intl.formatMessage` equivalent) and stored in JSON locale files under `frontend/src/locales/` (one per locale, including regional variants like `pt_BR` and `zh_TW`). When adding a new UI string, mark it for translation and run the locale-refresh command (documented in [contributing-guidelines.md](contributing-guidelines.md)) before committing.

---

## Core Data Flow

The diagrams in [dataflow.md](../dataflow.md) show the full activity flow, component map, and information exchange with external systems. The narrative version:

```
[Disaster notification]
        │
        ▼
Project Manager creates a Project
  • Draws an AOI polygon
  • Writes mapping instructions
  • System generates a task grid from the AOI
        │
        ▼
Project is published
        │
        ▼
Mapper selects a Task
  • Task is locked (other mappers cannot take it)
  • Mapper edits in iD / Rapid / Sandbox iD
  • Mapper submits → task is marked "Mapped"
        │
        ▼
Validator reviews the Task
  • Checks the edit quality against the project requirements
  ┌─────┴─────┐
  │           │
  ▼           ▼
Validated  Invalidated
              │
              ▼
         Task returns to "Ready" for another mapper
```

One important implementation detail: **task locking is the concurrency mechanism**. Only one user can hold a lock on a task at a time. Locks expire automatically after a period of inactivity so that abandoned tasks don't get stuck.

---

## External Integrations

The TM exchanges data with several external systems:

![Information Flow](../images/information_flow.png)

| System | Integration point |
|--------|------------------|
| **OpenStreetMap** | OAuth2 authentication; all map edits made in the embedded editors are committed directly to OSM |
| **ohsome Now** | Queried to show per-project contribution statistics (features added, modified, etc.) |
| **HOT Raw Data API** | Used to generate downloadable data exports (GeoJSON, Shapefile, etc.) for completed projects |
| **OpenAerialMap** | Provides high-resolution aerial imagery that mappers can use as a background layer |
| **Sentry** | Receives error reports and performance traces from both the frontend and backend in production |

---

## Database Migrations

The database schema is managed with Alembic. Migration scripts live in `migrations/` and are run in sequence to bring any database up to date.

**If you change a model, you must also create a migration script.** Pull requests that change database models without an accompanying migration will not work on existing deployments. See [development-setup.md](development-setup.md) for how to generate and apply migrations locally.

---

## Testing

| Layer | Framework | Notes |
|-------|-----------|-------|
| Backend | pytest | Integration tests connect to a real database — not mocks — to catch divergence between code and schema |
| Frontend | Jest + React Testing Library | Tests live in `tests/` subdirectories within each module (components, views, hooks, utils) |

Run both suites locally before opening a pull request.

---

## Where to Start for Common Changes

| What you want to do | Where to look |
|---------------------|--------------|
| Add or modify an API endpoint | API layer for the relevant domain → corresponding service |
| Add or change business logic or a rule | Service layer for the relevant domain |
| Change the database schema | Data layer model + create an Alembic migration script |
| Add a new page | Frontend views directory + wire it into the router |
| Add a reusable UI component | Frontend components directory |
| Add a new user-facing string | Mark with react-intl, then run the locale-refresh command |
| Change task locking or state transitions | Task domain across all three backend layers |
| Change how statistics are calculated | Stats service + ohsome integration |
| Change authentication behaviour | System domain (backend) + auth handling (frontend) |

The codebase is consistently organised by domain, so once you know which domain your change belongs to, navigating to the right layer is straightforward.

---

## Further Reading

- [Development setup](development-setup.md) — how to run the TM locally
- [Contributing guidelines](contributing-guidelines.md) — coding standards and PR process
- [Dataflow diagrams](../dataflow.md) — visual diagrams of the mapping workflow
- [System architecture](../sysadmins/architecture.md) — production deployment and infrastructure
- [Versions and releases](versions-and-releases.md) — how releases are structured
