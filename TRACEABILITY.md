# RAM Traceability: Requirements and Design to Code

**Project:** Robotics Attendance Management (RAM) System, CNIT 280 Group 2
**Developers:** Madison Ault and Zaire Funches
**License:** Apache License 2.0

This document shows where each functional requirement, non-functional requirement, and design diagram is implemented in the code. The same tags (FR-01, NFR-SEC, and so on) appear as comments in `server.js` and `public/app.js`.

## Code structure

| File | Tier / module | What it contains |
|---|---|---|
| `public/index.html`, `public/styles.css` | Presentation tier | Login screen and the page layout for the student and manager workspaces |
| `public/app.js` | Presentation Interface module | Student dashboard, attendance history, manager dashboard, student accounts, reports, login and logout |
| `server.js` (login, `requireAuth`, `requireManager`, `/api/manager/students*`) | Authentication and User Management module | Login, sessions, role checks, creating, editing and deactivating students |
| `server.js` (`/api/attendance/*`, `/api/student/summary`) | Attendance Tracking module | Clock in, clock out, attendance history |
| `server.js` (clock-out route) | Hours Calculation module | Calculates elapsed hours when a student clocks out |
| `server.js` (`/api/manager/reports`) | Attendance Reporting module | Date-range attendance reports and totals |
| `server.js` (`saveDb`, `run`, `all`, `one`, `CREATE TABLE`) | Database Access / Persistence module | SQLite tables, indexes, queries, saving to `data/ram.sqlite` |

## Functional requirements

| ID | Requirement | Where it is implemented | How to verify |
|---|---|---|---|
| FR-01 | Student account login | `server.js`: `POST /api/login`, `verifyPassword()`, `requireAuth()`. `app.js`: login form handler, `showApp()` | Log in as `student@ram.local`; a wrong password is rejected |
| FR-02 | Student clock in/out | `server.js`: `POST /api/attendance/clock-in`, `POST /api/attendance/clock-out`. `app.js`: `#clockIn` and `#clockOut` handlers in `studentDashboard()` | Clock in, then clock out; the status and button change each time |
| FR-03 | Hour calculation | `server.js`: clock-out route calculates `total_hours` (rounded to 2 decimals); `/api/student/summary` totals completed hours | Clock out; the hours appear in the confirmation and history |
| FR-04 | Student attendance history | `server.js`: `GET /api/attendance/mine`, `GET /api/student/summary`. `app.js`: `studentHistory()`, recent table in `studentDashboard()` | Open **My attendance**; only that student's records appear |
| FR-05 | Manager account login | `server.js`: `POST /api/login` (role = Manager), `requireManager()`. `app.js`: `buildNav()` shows manager pages | Log in as `manager@ram.local`; manager menu appears |
| FR-06 | Attendance management | `server.js`: `GET/POST /api/manager/students`, `PUT /api/manager/students/:id`, `PATCH /api/manager/students/:id/status`, `GET /api/manager/reports`. `app.js`: `managerDashboard()`, `studentManagement()`, `openStudentDialog()`, `reports()`, `exportCSV()` | Add, edit and deactivate a student; generate a date-filtered report |

## Non-functional requirements

| ID | Requirement (acceptance criterion) | Where it is implemented | Evidence |
|---|---|---|---|
| NFR-SEC | Security: passwords securely hashed; access is role-based | `hashPassword()` / `verifyPassword()` use salted scrypt and `timingSafeEqual`; `requireAuth()` and `requireManager()` check every protected route on the server; `publicUser()` never sends the hash; parameterized queries; `session.regenerate()` on login; httpOnly cookie; `escapeHtml()` in `app.js` | A logged-in student calling `/api/manager/students` gets **403**; a wrong password gets **401** |
| NFR-INT | Accuracy and integrity: duplicate active sessions prevented | Clock-in route rejects a second active session (**409**); unique index `idx_one_active_session_per_student`; CHECK rules (clock-out after clock-in, hours ≥ 0); server time used for timestamps; unique email and student number; can't deactivate a clocked-in student | A second clock-in returns **409 "You are already clocked in."** |
| NFR-PERF | Performance: normal operations complete within about 2 seconds | Index `idx_attendance_user_clockin`; lightweight Express API; small JSON responses | Measured over 20 runs each on the local prototype: login averaged 36 ms (max 49 ms), student list 4 ms, report 3 ms |
| NFR-AVAIL | Availability and recovery: database backups available for restoration | `saveDb()` writes every change to `data/ram.sqlite`; data survives server restarts; error handler returns a message instead of crashing | Back up or restore by copying `data/ram.sqlite`. Automated scheduled backups are future work. |
| NFR-USE | Usability: clock in or out in no more than 3 main actions after login | Dashboard shows only the button that applies (Clock in **or** Clock out), a live status, and a toast confirmation; `setBusy()` prevents double-clicks | Clock in = 1 click; clock out = 1 click + confirm = 2 actions |

## Design artifacts to code

| Design artifact | Matching code |
|---|---|
| System context diagram | Student and Manager use the browser UI (`app.js`); RAM reads and writes the `users` and `attendance` tables (`server.js`) |
| Use case diagram | Log in / Log out → `/api/login`, `/api/logout`. Clock in / Clock out → `/api/attendance/clock-in`, `/clock-out`. View personal history → `/api/attendance/mine`. Manage student accounts → `/api/manager/students*`. View individual and program attendance → `/api/manager/reports` |
| Activity diagram (student attendance) | "Credentials valid and account active?" → login route check. "Already has active session?" → 409 in clock-in route. "Active session exists?" → 409 in clock-out route. "Calculate elapsed hours" → `hours` in clock-out route |
| Sequence diagram (clock in / clock out) | Each message matches a call: `POST /api/login` → `verifyPassword()`; `POST /api/attendance/clock-in` → active-session check, then INSERT; `POST /api/attendance/clock-out` → SELECT active row, calculate hours, UPDATE |
| State machine diagram (attendance) | Not Clocked In = no `Active` row; Clocked In = `status = 'Active'`; Clocked Out = `status = 'Completed'`. Rejected transitions return 409 |
| Class diagram | `User` → `users` table (`role` separates `Student` and `Manager`). `Student.clockIn()`, `clockOut()`, `viewAttendanceHistory()` → attendance routes. `Manager.createStudent()`, `editStudent()`, `deactivateStudent()`, `viewAttendanceReports()` → manager routes. `Attendance` → `attendance` table; `calculateHours()` → clock-out route |
| Logical ERD | `USER` and `ATTENDANCE` tables in `server.js`, linked by `attendance.user_id REFERENCES users(id)` (one user has zero or many attendance records) |
| Module / component diagram | See "Code structure" above; every module reaches the database only through the Database Access helpers |
| Deployment diagram | Client tier = browser running `public/`; application tier = Node.js + Express (`server.js`); data tier = SQLite file `data/ram.sqlite` |
| CRUD matrix | User Management: C/R/U on USER (create, edit, activate/deactivate). Attendance Tracking: C/R/U on ATTENDANCE. Hours Calculation: U on ATTENDANCE (`total_hours`). Reporting: R on both |
| GUI design (Student and Manager Dashboards) | `studentDashboard()` and `managerDashboard()` in `app.js` |

## Pivots from earlier deliverables

1. **MySQL → SQLite.** The design proposed MySQL. The prototype uses SQLite (through `sql.js`) so it runs on any computer without a database server. The tables and relationships are the same and can move to MySQL later.
2. **Browser-only prototype → client-server.** Our first mockup stored data in browser `localStorage`. The final prototype uses a Node.js server and database, which was needed to meet the security and integrity requirements.
3. **Delete student → deactivate student.** Instead of deleting accounts, managers deactivate them, so past attendance records are kept for reporting.
4. **Deferred features.** Audit logging, a "missing clock-out" state with manager correction, and automated backups were in earlier designs and are left as future work. CSV export was added beyond the MVP.
