# Office Booking App

A small team can use this web app to find a free desk or meeting room, book a time slot and see the day's reservations in one place. The interface is in German.

**Frontend:** Vue 3, JavaScript, Vite · **Backend:** Python, FastAPI, SQLModel, SQLite · **Tests:** pytest

[Booking logic](backend/app/services/availability_service.py) · [Test cases](backend/tests/test_availability_service.py) · [Run locally](#run-locally)

![Availability search and booking form for desks and meeting rooms](docs/Screenshot%202026-05-13%20205607.png)

## Can two meetings share a boundary?

Yes. The [availability service](backend/app/services/availability_service.py) checks reservations for the same resource on the same day. If Meeting Room A is booked from **09:00 to 10:00**, these requests have different outcomes:

| Requested time | Result | Reason |
| --- | --- | --- |
| 09:15–09:45 | Conflict | Entirely inside the existing booking |
| 09:30–10:30 | Conflict | Overlaps the last 30 minutes |
| 10:00–11:00 | Available | Starts exactly when the first meeting ends |

The interval check is a standalone Python function. Its tests need neither a browser nor a running server.

<details>
<summary>See the daily schedule with two different rooms booked at overlapping times</summary>

![Meeting room A booked from 09:00 to 10:00 and B from 09:30 to 10:30](docs/Screenshot%202026-05-13%20205628.png)

</details>

## Run locally

Start both terminals in the repository root. Use Python with venv and Node.js 22.12+ with npm.

### 1. API

```sh
cd backend
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS/Linux or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```sh
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

The API creates the SQLite tables and seeds example resources on first startup. Explore the [interactive API docs](http://127.0.0.1:8000/docs).

### 2. Web interface

```sh
cd frontend
npm install
npm run dev -- --port 5173 --strictPort
```

Open [localhost:5173](http://localhost:5173). Choose a date and time, click **Verfügbarkeit prüfen**, select a room, enter a name and title, then click **Reservieren**.

### 3. Tests

From `backend` with the virtual environment active:

```sh
python -m pytest tests/test_availability_service.py
```

## Scope

This prototype focuses on availability and reservations. It does not include user accounts or calendar synchronization. Before deploying it to a shared office, I would add a database-level safeguard against simultaneous requests for the same slot.
