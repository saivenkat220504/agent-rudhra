# 📚 Plan & Study — Complete Working Explanation

---

## 🗺️ Big Picture Overview

```
USER (Browser UI)
     ↕  HTTP (Next.js Proxy)
FastAPI Server (api_server.py)  ←→  plan_study_db.py
                                         ↕              ↕
                                    LOCAL Postgres   REMOTE Postgres
                                    (localhost:5432) (Railway Cloud)
                                                          ↑
                                              Railway Cron Server
                                              (Checks deadlines every cycle)
                                                          ↓
                                              Telegram Bot → You get notified
```

---

## 1️⃣ The Database Schema (What gets stored)

Only **one table** is used. Everything maps into it.

```sql
CREATE TABLE IF NOT EXISTS tasks (
    id            SERIAL PRIMARY KEY,
    subject_name  VARCHAR(100) NOT NULL,   -- e.g. "Physics"
    topic_name    VARCHAR(100) NOT NULL,   -- e.g. "Chapter 3 - Optics"
    deadline      TIMESTAMP NOT NULL       -- e.g. 2026-05-15 18:00:00
);
```

> **Key insight:** There is no separate "Plan" or "Subject" table.
> Plans and subjects are **virtual groupings** constructed in Python from this single flat table.

---

## 2️⃣ Dual-DB Write Strategy (LOCAL + REMOTE)

Every write operation (create / delete) **hits BOTH databases** in a loop:

```python
for url, label in [(LOCAL_DB, "LOCAL"), (REMOTE_DB, "REMOTE")]:
    conn = _connect(url, label)
    # perform insert/delete
    conn.commit()
```

- **LOCAL** = `postgresql://postgres:venkat@localhost:5432/DB_Rudhra` (your machine)
- **REMOTE** = `postgresql://postgres:...@shinkansen.proxy.rlwy.net:29153/railway` (Railway cloud)

**Why both?** If you're offline, LOCAL still works. When the Railway server runs its cron job, it reads from REMOTE (which is always online).

---

## 3️⃣ Read Strategy (REMOTE First, LOCAL Fallback)

When **fetching plans to display**, REMOTE is tried first:

```python
for url, label in [(REMOTE_DB, "REMOTE"), (LOCAL_DB, "LOCAL")]:
    conn = _connect(url, label)
    if not conn: continue
    # fetch and return data
```

This ensures you always see the most up-to-date data (since Railway cron may have modified deadlines).

---

## 4️⃣ How the UI Builds the Plan Tree

The raw DB rows are flat (just rows of tasks). `db_get_all_plans()` **reconstructs** the hierarchy in memory:

```
Raw DB rows:
  id=1, subject_name="Physics", topic_name="Optics",     deadline=2026-05-15 18:00
  id=2, subject_name="Physics", topic_name="Waves",      deadline=2026-05-16 18:00
  id=3, subject_name="Maths",   topic_name="Integration", deadline=2026-05-17 20:00

After grouping in Python:
  Plan: "My Study Plan"
    └── Subject: "Physics"
          ├── Chapter: "Optics"     → deadline: 15 May 6 PM
          └── Chapter: "Waves"     → deadline: 16 May 6 PM
    └── Subject: "Maths"
          └── Chapter: "Integration" → deadline: 17 May 8 PM
```

The frontend receives this structured JSON and renders it as a collapsible tree.

---

## 5️⃣ API Endpoints (FastAPI → `api_server.py`)

| Method | Route | What it does |
|--------|-------|--------------|
| `GET` | `/api/plans` | Fetch all tasks, grouped into a virtual plan tree |
| `POST` | `/api/plans` | Create plan → inserts all subject+chapter rows into `tasks` |
| `DELETE` | `/api/plans/{id}` | Deletes **ALL** tasks (`DELETE FROM tasks`) |
| `POST` | `/api/subjects` | Adds new subject+chapters to existing plan |
| `DELETE` | `/api/subjects/{name}` | Deletes all tasks where `subject_name = name` |
| `POST` | `/api/chapters` | Inserts a single chapter (validates deadline is future) |
| `DELETE` | `/api/chapters/{id}` | Deletes one task by `id` |

---

## 6️⃣ Frontend Flow (Next.js Components)

### When you open Plan & Study:
```
PlanTree.js
  → useEffect() fires on mount
  → fetch("/api/plans")
  → Next.js proxy forwards to FastAPI
  → FastAPI calls db_get_all_plans()
  → Reads from Railway REMOTE Postgres
  → Returns grouped JSON
  → Renders expandable tree UI
```

### When you click "Add New Plan":
```
AddPlanModal.js
  → You fill: Plan Name, Num Days, Subjects + Chapters with deadlines
  → Validates: all fields filled, deadlines are in the future
  → POST /api/plans with JSON body
  → FastAPI → db_create_plan()
  → Inserts rows into LOCAL + REMOTE postgres tasks table
  → Modal closes, PlanTree refreshes
```

### When you add a subject inline:
```
PlanTree.js → addSubject()
  → POST /api/subjects
  → FastAPI → db_create_subject()
  → Inserts chapter rows for that subject into both DBs
```

### When you delete a chapter:
```
SubjectNode.js → DELETE /api/chapters/{id}
  → FastAPI → db_delete_chapter(id)
  → DELETE FROM tasks WHERE id = {id}  (on both DBs)
```

---

## 7️⃣ The Railway Notification Server (Your Logic Explained)

This is a **separate process** running on Railway (not the main FastAPI).
It runs on a **cron schedule** (e.g. every 30 mins or hourly).

### What it does — step by step:

```
FOR EACH task in the tasks table:

    current_time = now()
    deadline     = task.deadline

    IF current_time >= deadline:
        ┌──────────────────────────────────────────────────────┐
        │  STEP 1: Fire a Telegram notification                │
        │  "⚠️ Hey! Physics - Optics deadline has passed!"     │
        └──────────────────────────────────────────────────────┘

        ┌──────────────────────────────────────────────────────┐
        │  STEP 2: Decide what to do with the deadline         │
        │                                                      │
        │  new_deadline = deadline + 1.5 hours                 │
        │                                                      │
        │  IF new_deadline is on the SAME day as deadline:     │
        │      UPDATE tasks SET deadline = new_deadline        │
        │      (Give you 1.5 more hours, keep the row alive)   │
        │                                                      │
        │  ELSE (new_deadline crosses into next day):          │
        │      DELETE FROM tasks WHERE id = task.id            │
        │      (Day is over — remove the task entirely)        │
        └──────────────────────────────────────────────────────┘
```

### Why this design?

| Scenario | Example | Result |
|----------|---------|--------|
| You missed the 6:00 PM deadline | Cron runs at 6:30 PM | Notifies you + sets deadline to 7:30 PM |
| You still haven't done it at 7:30 PM | Cron runs at 8:00 PM | Notifies you + sets deadline to 9:00 PM |
| You miss the 10:30 PM slot → 12:00 AM crosses midnight | Next day boundary hit | Task is **deleted** — day is considered done |

> **Key rule:** If `deadline + 1.5hrs` would land on the **next calendar day**, the task is deleted.
> This prevents indefinite notification spam beyond the end of the day.

---

## 🔄 Full End-to-End Lifecycle of One Task

```
1. User creates "Physics - Optics, deadline: May 15, 6:00 PM"
       ↓
2. INSERT into tasks table (LOCAL + REMOTE)
       ↓
3. Railway cron runs at 6:30 PM
   → current_time (6:30 PM) >= deadline (6:00 PM) ✅
   → Fires Telegram: "Physics - Optics is overdue!"
   → 6:00 PM + 1.5hrs = 7:30 PM → still May 15 ✅
   → UPDATE deadline = 7:30 PM
       ↓
4. Railway cron runs at 8:00 PM
   → 8:00 PM >= 7:30 PM ✅
   → Fires Telegram again
   → 7:30 PM + 1.5hrs = 9:00 PM → still May 15 ✅
   → UPDATE deadline = 9:00 PM
       ↓
5. Railway cron runs at 9:30 PM
   → 9:30 PM >= 9:00 PM ✅
   → Fires Telegram
   → 9:00 PM + 1.5hrs = 10:30 PM → still May 15 ✅
   → UPDATE deadline = 10:30 PM
       ↓
6. Railway cron runs at 11:00 PM
   → 11:00 PM >= 10:30 PM ✅
   → Fires Telegram
   → 10:30 PM + 1.5hrs = 12:00 AM → CROSSES to May 16 ❌
   → DELETE FROM tasks WHERE id = X
   → Task is gone. No more notifications for today.
```

---

## 📋 Summary of All Files Involved

| File | Role |
|------|------|
| `plan_study_db.py` | Pure DB layer — connects to LOCAL + REMOTE, CRUD on `tasks` table |
| `api_server.py` | FastAPI routes — exposes `/api/plans`, `/api/subjects`, `/api/chapters` |
| `PlanStudy/AddPlanModal.js` | UI modal to create a new plan with subjects + chapters |
| `PlanStudy/PlanTree.js` | Renders the collapsible plan tree, handles add/delete subject |
| `PlanStudy/SubjectNode.js` | Renders one subject + its chapters, handles chapter delete |
| Railway Cron Server | Separate process — reads REMOTE DB, fires Telegram, rolls deadlines |
