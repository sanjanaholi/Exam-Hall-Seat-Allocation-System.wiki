Welcome to the Exam-Hall-Seat-Allocation-System wiki!

> An Automated exam hall seat allocation system with room, capacity, and clash-free assignment logic.

A web-based examination management system for scheduling exams, allocating halls and seats, detecting allocation conflicts, assigning invigilators, and generating printable seating plans.

## Project Metadata

- **Course:** Mini-Project (`25ECSW301`)
- **Institution:** KLE Technological University, Dr. M. S. Sheshgiri Campus, Belagavi
- **Department:** Department of Computer Science and Engineering
- **Project Team (B 16):** Shreyas.K 
Kartik.j
Sanjana Holi
Rahul L
- **Project Guide:** Laxmi P
- **Repository:** [sanjanaholi/Exam-Hall-Seat-Allocation-System](https://github.com/sanjanaholi/Exam-Hall-Seat-Allocation-System)

---

## Problem Analysis

Allocating hundreds of students across multiple halls manually creates duplicate seats, capacity violations, roll-number disorder, and difficult last-minute changes.

### Examination Complexity & Shared Resources
- **Multiple Exams:** Different subjects may run in parallel across departments.
- **Student Batches:** Large candidate lists with roll numbers, sections, and departments.
- **Hall Constraints:** Varying capacities, benches, rows, columns, and accessibility requirements.
- **Invigilator Availability:** Faculty must be assigned without overlapping duties.
- **Seat Rules:** Adjacent or same-class students may need separation to reduce malpractice.

### Manual Failure Points & Operational Risks
- **Duplicate Seat Allocation:** Two students accidentally assigned the same seat.
- **Capacity Overflow:** Assigning more students than a hall can safely accommodate.
- **Roll-Number Disorder:** Slow and confusing student lookups.
- **Invigilator Overlap:** One faculty member assigned to two halls simultaneously.
- **Last-Minute Changes:** Absentees, room changes, and extra halls requiring repeated manual rework.

### Canonical Problem Statement
Colleges need a reliable system that assigns every eligible student to exactly one valid seat, respects hall capacity and exam constraints, avoids conflicts, and produces clear hall-wise and student-wise seating plans.

---

## Need Statement & Core Objective

- **Centralized Exam Data:** Single source of truth for students (roll number, name, class, department, semester, exam registration), exams (subject, date, session, duration, registered candidates), halls (capacity, rows, columns, building, floor, accessibility), seats, and invigilators.
- **Proactive Constraint Validation:** Capacity checks, duplicate prevention, invigilator overlap checks, and seating rule validation (separation, row/column limits, reserved seats) before publishing.
- **Smart Allocation & Recovery:** DSA-based automatic assignment, capacity/availability-based hall recommendations, and quick reallocation for absentees or hall changes.
- **Core Objective:** Build a web-based examination system that manages exam data, allocates halls and seats automatically, detects conflicts, assigns invigilators, and generates student-wise and hall-wise seating plans.

---

## Proposed Solution

Transitions from manual practices (paper seating charts, spreadsheets, manual counting, repeated corrections) to an integrated web artifact:

1. **Exam Management Portal:** Import/register candidates, configure exam sessions, and maintain hall inventory.
2. **Seat Allocation Engine (Core Engine):** Sorts candidates by roll number/class, performs greedy allocation with separation rules, and enforces constraint checks prior to confirmation.
3. **Seating Plan & Reporting (Core Output):** Hall-wise row/column seat maps, student seat lookup (hall, row, column, seat number), printable hall charts, attendance sheets, and invigilator duty lists.

---

## Stakeholders & Core Modules

### Roles
- **Student:** Logs in, views exam schedule, checks assigned hall and seat.
- **Exam Coordinator:** Creates exams, imports candidates, selects allocation rules, generates seating plans, publishes results.
- **Invigilator:** Views assigned hall, duty time, seat map, and attendance sheet.
- **Administrator:** Manages users, halls, departments, master data, permissions, and audit records.

### Six Core System Modules
1. **Student Module:** Authentication, exam timetable, seat lookup, downloadable hall info.
2. **Exam Management Module:** Subject setup, candidate registration, sessions, exam status.
3. **Hall Management Module:** Capacity, rows, columns, availability, reserved seats.
4. **Seat Allocation Module (Core):** Automatic assignment, sorting, separation rules, reallocation.
5. **Conflict Detection Module (Core):** Duplicate, capacity, hall, student, and invigilator conflict checks.
6. **Reports & Invigilation Module:** Seating charts, attendance sheets, hall reports, duty allocation.

---

## System Architecture

Three-tier layered technical architecture:

- **Tier 1 — Presentation Layer (Responsive Web Interface):** Role-based dashboards, interactive workflows, visual seat maps, alerts, and report downloads using HTML, CSS, and JavaScript.
- **Tier 2 — Application & Allocation Logic Layer:** Seat Allocation Engine, Conflict Detection Engine, DSA services (sorting, hashing, greedy selection, searching, optional graph-based separation), and concurrency control.
- **Tier 3 — Data Persistence Layer (Relational Database):** Normalized schema (students, exams, registrations, halls, seats, allocations, invigilators, duties), keys/constraints/indexes, and atomic transactions.

---

## End-to-End System Workflow

```text
Exam Setup -> Candidate Validation -> Hall Selection -> Seat Allocation -> Conflict Detection -> Coordinator Confirmation -> Database Save -> Reports & Student Seat Lookup