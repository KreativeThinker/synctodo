# SyncTODO

SyncTODO is a deliberately minimal, offline-first TODO and reminder system built in Go.
It is designed to work locally with zero dependencies and optionally sync across devices using a simple server. No cloud lock-in, no proprietary formats, no background magic.

The core idea is **directory-scoped task visibility** with a **global hierarchical view** at the root.

---

## Design Goals

* Offline-first. Sync is optional, never required.
* Deterministic data model. No implicit state.
* Fast local operations (SQLite).
* Simple sync model that does not corrupt data.
* Clients are dumb; the data model is authoritative.
* Everything should work on Linux, macOS, Windows, and mobile.

---

## Core Concepts

### Projects, Topics, Tasks

* **Project**
  Maps directly to a directory on disk.
* **Topic**
  A logical grouping (tag-like) within a project.
* **Task**
  The atomic unit. Has metadata, state, reminders, and sync info.

Hierarchy:

```
Project (directory)
 ├─ Topic
 │   ├─ Task
 │   └─ Task
 └─ Topic
     └─ Task
```

---

## Directory-Scoped Visibility Model

This is non-negotiable and intentional.

### Inside a Project Directory

If you run SyncTODO inside a directory:

```
/work/project-a
```

You only see:

* Tasks belonging to `project-a`
* Topics under `project-a`

This makes SyncTODO usable as a **context-aware task tool**, not a global junk drawer.

### At Root (Global View)

If you run SyncTODO at the configured root directory:

```
/work
```

You see a **global aggregated view**:

```
project-a
 ├─ topic-x
 │   └─ task-1
 └─ topic-y
     └─ task-2

project-b
 └─ topic-z
     └─ task-3
```

This is a read/write view, not just a dashboard.

---

## Data Model

* SQLite database per root (or per workspace)
* Deterministic IDs (UUIDv7 or ULID)
* Tasks are immutable events with mutable state fields
* No filesystem parsing at runtime; directory association is metadata

### Task Fields (Example)

* id
* title
* description
* project_path
* topic
* status (todo / done / cancelled)
* due_at
* remind_at
* created_at
* updated_at
* deleted_at (tombstone for sync)
* sync_revision

---

## Offline-First Sync Model

* Local database is always authoritative
* Sync is **pull + push**, not real-time
* Conflict resolution is deterministic:

  * Last-write-wins by revision + timestamp
  * Deleted tasks propagate via tombstones
* No background sync assumptions

### Sync Targets

* Local filesystem (manual export/import)
* Sync server (optional)
* Mobile clients

---

## Notifications

SyncTODO does **not** implement notifications itself.

Instead, it integrates with:

* `gotify`
* `ntfy.sh`

Design:

* SyncTODO emits reminder events
* A notifier module sends messages
* Providers are pluggable and optional

No notifier configured → reminders still exist, nothing breaks.

---

## Clients

### Terminal UI (Primary)

* Built with Charm TUI libraries
* Fully functional offline
* Persistent state
* Fast navigation by project/topic
* No mouse dependency

### Mobile / Web Client

* Thin client
* Talks to the sync server
* No local business logic
* Same data model as CLI

---

## Persistence & Storage

* SQLite for structured data
* Optional plaintext export (JSON) for backup
* No proprietary formats

---

## Tag / Folder Based Sync

* Tasks are scoped by `project_path`
* Sync can be filtered by:

  * Project
  * Topic
  * Explicit task selection
* Enables partial sync for constrained devices

---

## Stack

* Go (core, server, CLI)
* SQLite (storage)
* Charm (TUI)
* Optional:

  * Gotify / ntfy.sh
  * HTTP sync server

---

## Non-Goals

Explicitly not supported:

* AI task generation
* Cloud-only operation
* Realtime collaboration
* Vendor-specific services
* Hidden background daemons

---

## Why This Exists

Most TODO apps fail in one of three ways:

1. They require the cloud
2. They mix all contexts together
3. They hide state and break offline

SyncTODO is intentionally boring, predictable, and inspectable.
