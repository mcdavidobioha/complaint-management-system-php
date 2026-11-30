# Complaint Management System

<p align="center">
  <img src="docs/banner.png" alt="Complaint Management System — user, staff and admin portals" width="100%">
</p>

<h3 align="center">A PHP/MySQL helpdesk where users lodge complaints, staff resolve assigned cases, and admins run the queue.</h3>

<p align="center">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-procedural-777BB4?logo=php&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-mysqli-4479A1?logo=mysql&logoColor=white">
  <img alt="Bootstrap 4" src="https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white">
  <img alt="Apache" src="https://img.shields.io/badge/Apache-mod__rewrite-D22128?logo=apache&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/status-legacy%20demo-f59e0b">
</p>

> **Status: legacy demo.** No schema dump is included in this repository (see [Database](#database)), passwords are MD5-hashed and queries are built by string concatenation. It is published as a reference implementation, not as deployable software.

## What it is

A complaint/helpdesk portal split into three role-based front ends:

| Role | Entry point | What they can do |
| --- | --- | --- |
| User | `app/cpanel/` | Register, lodge a complaint with category, priority and attachment, track status and remarks, change password |
| Staff | `app/staff/` | See assigned cases, update status and remarks, submit a resolution report with a file, review closed cases |
| Admin | `app/admin/` | Dashboard counts, assign cases to staff, manage departments, staff and users, review staff reports, answer contact mail |

## How it works

```mermaid
flowchart LR
  U[User] -->|new.php| C[(tblcomplaints)]
  C -->|status: open| A[Admin queue]
  A -->|assign-case.php| S[Staff member]
  S -->|update-complaint.php| R[(complaintremark)]
  S -->|reports.php| RP[(comreport)]
  R -->|status visible| U
  RP -->|review| A
```

Complaints move through `tblcomplaints` (the case), `complaintremark` (status history) and `comreport` (staff reports). Assignment details live in `ascomplaints`.

## Features

- Three separate auth areas (user, staff, admin) with their own sessions and dashboards
- Complaint intake: department/category, title, organisation, date of incident, priority, description, optional attachment
- Human-readable complaint numbers and a status timeline visible to the user
- Admin case assignment to staff, with status and remarks
- Staff resolution reports with file uploads, reviewable by admins
- Department, staff and user management
- Contact form stored in the database with an admin reply flow
- Password change for every role
- Responsive Bootstrap 4 / Mobirise-based UI, DataTables, jQuery

## Stack

| Layer | Choice |
| --- | --- |
| Backend | PHP (procedural), `mysqli`, sessions |
| Database | MySQL |
| Routing | Apache `.htaccess` with extensionless URLs |
| Frontend | Bootstrap 4, Mobirise theme, jQuery, DataTables |
| Mail | PHPMailer (vendored) |

The `framework/` directory is a local set of config, includes and vendored assets — not a third-party framework.

## Database

**The repository does not include a `.sql` dump.** Tables are inferred from the queries; you must create them yourself. The shape used by the code:

<details>
<summary>Tables and columns referenced by the app</summary>

| Table | Columns used by the code |
| --- | --- |
| `users` | `id`, `fullName`, `userEmail`, `password`, `contactNo`, `address`, `status`, `updationDate` |
| `staff` | `id`, `fullName`, `email`, `phone`, `username`, `password`, `department`, `updationDate` |
| `admin` | `id`, `username`, `password`, `updationDate` |
| `category` | `id`, `categoryName`, `categoryDescription` |
| `priority` | `priorityName` |
| `tblcomplaints` | `complaintNumber`, `userId`, `category`, `noc`, `complaintDetails`, `nameorg`, `addorg`, `dateoc`, `priority`, `complaintFile`, `status`, `astatus`, `astaff`, `regDate`, `lastUpdationDate`, `complaintType` |
| `ascomplaints` | `acomplaintNumber`, `aremark`, `astatus`, `astaff`, `cstatus`, `premark` |
| `complaintremark` | `complaintNumber`, `status`, `remark`, `remarkDate` |
| `comreport` | `rcomplaintNumber`, `rstaff`, `rname`, `rstatus`, `rremark`, `rfile`, `rdate` |
| `userlog` | `uid`, `username`, `userip`, `status`, `logout` |
| `mails` | `mailid`, `sender`, `email`, `subject`, `message`, `maildate`, `receiver` |

</details>

## Getting started

**Requirements:** Apache with `mod_rewrite`, PHP with `mysqli`, MySQL.

1. **Configure the database** — `framework/library/config/config.php`:

   ```php
   define('DB_SERVER', '127.0.0.1');
   define('DB_USER',   'root');
   define('DB_PASS',   '');
   define('DB_NAME',   'complaints');
   ```

2. **Create the schema** using the table list above (or import a dump you keep privately).

3. **Set site constants** in `framework/library/config/constant.php` (base URL, labels).

4. **Create the upload directories** referenced by the code and make them writable:

   ```bash
   mkdir -p framework/assets/files/_uploads framework/assets/files/report
   chmod -R 775 framework/assets/files
   ```

5. **Serve the folder** with Apache and browse to it. `.htaccess` files in the root and in each `app/` folder remove `.php` from URLs; `mod_rewrite` must be enabled.

6. **Create accounts.** There is no seed data. Insert staff and admin rows directly, or temporarily grant a user row and reuse it. Passwords must be `md5()` values unless you change the login code.

## Security notes

This is a 2021-era learning project. Do not expose it to the internet as-is:

- **MD5 passwords, unsalted.** Replace with `password_hash()` / `password_verify()`.
- **SQL injection on nearly every input** — `$_POST` and `$_GET` are concatenated into queries (login, register, assignment, status updates). Move to prepared statements.
- **No CSRF protection** on any state-changing form, including deletes.
- **State changes over GET** (delete staff/user/category via link).
- **Unrestricted uploads** stored with the original filename in a web-served folder.
- **Inconsistent role guards** — at least one admin page checks the user session key instead of the admin key, and some guard blocks do not stop execution.
- **Database credentials and `display_errors` are committed** in `framework/library/config/config.php`. Rotate the password if that host still exists.
- Admin mail replies use `mail()` with unsanitised headers.

Hardening order if you want to keep it: prepared statements → password hashing → CSRF tokens → role guard audit → upload validation → error reporting off.

## Known limitations

- No schema dump, no migrations, no seed script.
- PHPMailer include path does not match the vendored layout.
- Missing upload directories and a broken report-details join.
- `.idea/` and host metadata are committed.

## License

No license is declared. Published for reference and learning.
