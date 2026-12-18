Welcome to the Exam-Hall-Seat-Allocation-System wiki!

# API Contracts (Draft · Gate 1)

All write endpoints require an authenticated **Coordinator / Admin** session (`NFR-02`, `K10`). Read-only lookup and roster views enforce role scoping.

## Exam Sessions (`FR-01`)
- `POST /api/sessions` — Create session (`session_id`, `subject_code`, `exam_date`, `start_time`, `end_time`).
- `GET /api/sessions` — List configured sessions.

## Candidates & Halls (`FR-02`, `FR-03`)
- `POST /api/sessions/{session_id}/candidates` — Bulk upload candidate IDs; rejects duplicates/invalid IDs (`AC-02`).
- `PUT /api/halls/{hall_id}/layout` — Configure `rows`, `cols`, `capacity`, and `blocked_seats` (`AC-03`).

## Allocation, Validation & Publication Gate (`FR-04`, `FR-05`, `FR-06`, `FR-10`)
- `POST /api/sessions/{session_id}/allocate` — Run E1 greedy/separation placement and return draft seat map (`AC-04`).
- `POST /api/sessions/{session_id}/validate` — Run E2 mutex/interval checks + E3 constraint checks; returns pass/fail conflict report (`AC-05`, `AC-06`).
- `POST /api/sessions/{session_id}/publish` — Commits inside an ACID transaction only if zero conflicts remain.
- `POST /api/sessions/{session_id}/reallocate` — Applies late absence/hall edits, revalidates all rules, and republishes (`AC-10`).

## Invigilator Duties (`FR-07`)
- `POST /api/duties` — Assign faculty to a hall/time slot; rejects overlapping intervals with `409 Conflict` (`AC-07`).

## Lookup & Exports (`FR-08`, `FR-09`)
- `GET /api/lookup?session_id={id}&candidate_id={id}` — Indexed lookup returning hall, row, column, and seat (`AC-08`, `K11`).
- `GET /api/sessions/{session_id}/reports/{type}` — Export `seating-chart`, `attendance-list`, or `duty-roster` (`AC-09`, `K12`).