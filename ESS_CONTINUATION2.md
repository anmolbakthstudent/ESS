Current Step: C6 / Next Step: C7 / Completed: C1, C2, C3, C4, C5

I'll produce the full v3.0 continuation file content below. One important architectural note before you paste it: the file is large (~600 lines). I'm delivering it as a single code block you save locally, then git add/commit/push — not as a chat-paste. That way nothing gets truncated.

Save instructions (terminal-only, per your preference)
Since you're on terminal-only now, I'll give you a PowerShell here-string write (same safe pattern used in C5 Step 9 — literal @'...'@, no -replace, no backticks). It's long but reliable.

Run this from C:\projects\ess:

powershell
$content = @'
[PASTE THE FULL v3.0 CONTENT FROM THE CODE BLOCK BELOW]
'@
Set-Content -Path "ESS_CONTINUATION.md" -Value $content -Encoding UTF8
Write-Host "WROTE ESS_CONTINUATION.md"
Then verify:

powershell
Get-Content "ESS_CONTINUATION.md" | Measure-Object -Line
Then you commit & push (I'm not running git commands without your explicit go-ahead per project rules — but the commands are below):

powershell
git add ESS_CONTINUATION.md
git commit -m "C5 complete: continuation file v3.0 (post-C5, ready for C6)"
git push origin main
The v3.0 content (copy everything inside the fence, replacing the placeholder in the here-string above)
markdown
# ESS_CONTINUATION.md

## Version 3.0 — Post-C5 — Ready for C6

Document version: 3.0
Date: 2026-11-30
Last updated at: C5 completion
Next update: After C6 completes (v3.1)
Project progress: 5 of 32 code steps (~15.6%)

---

## PART 1 — THE PROMPT FOR NEW CHAT

Copy and paste this exact prompt to the new chat:

PROMPT START

Hi, I am continuing the ESS Enterprise Portal project from a previous chat
that reached its limit. The complete continuation file is on my GitHub repo.

Please READ THE FILE COMPLETELY FIRST before doing anything else:

  https://github.com/anmolbakthstudent/ESS/blob/main/ESS_CONTINUATION.md

If that URL fails to fetch, tell me immediately — I will paste the raw
content or give you a raw.githubusercontent.com URL instead. Do not guess
or proceed without reading the file.

After reading, confirm:
- You have read ESS_CONTINUATION.md (v3.0 — Post-C5) completely
- You understand C1–C5 are COMPLETE & VERIFIED
- You will START EXACTLY FROM C6 and will NOT redo C1–C5

Then show the progress tracker at the top of your reply:

  Current Step: C6 / Next Step: C7 / Completed: C1, C2, C3, C4, C5

Then present the C6 plan (User + Role + Permission + RolePermission
models + migrations) for my approval, INCLUDING the AUTH_USER_MODEL
swap strategy options. After I approve, give me the FIRST single
command for C6.

CRITICAL PROJECT RULES (all detailed in the continuation file — summary):

1. No code without my explicit confirmation at each step.
2. One small step at a time — ONE command or ONE file at a time.
   I run it, I paste output, you confirm, then next.
3. Do NOT dump large files — break into one file per message.
4. TERMINAL-ONLY workflow (no VSCode line-count checks — they caused
   confusion in C5). Use Get-Content / Select-String for verification.
5. For programmatic file edits, use the SAFE LINE-ARRAY approach
   (Get-Content -> array ops -> Set-Content) or literal here-strings
   (@'...'@). NEVER use -replace with backtick-r-backtick-n escapes
   (that bug corrupted a file in C3).
6. After each step (C6, C7, ...) completes — produce a full completion
   handout (Part 7.4 format).
7. Track progress at top of EACH reply:
   Current Step: CX / Next Step: CY / Completed: C1..C(X-1)
8. All 8 documentation steps (Steps 1–8) are FROZEN. Do NOT change any
   decisions without my explicit approval.
9. Current folder: C:\projects\ess
   Terminal: Windows Terminal (PowerShell default). Win11.
   Docker containers: ess_db (healthy), ess_web, ess_nginx.
10. Do NOT redo C1–C5. Do NOT re-verify C1–C5 unless I specifically ask.

I need you to START EXACTLY FROM C6. Confirm you've read the file,
then present the C6 plan for my approval.

PROMPT END

---

## PART 2 — PROJECT SUMMARY

### 2.1 What This Project Is

ESS Enterprise Portal — a modular, role-based Employee Self-Service portal
for a company with 4 sites (HO, Factory, Warehouse, Lab) and ~300 employees.
Built for offline-first deployment, with a stealth Super Admin layer,
licensed in your name.

| Item | Value |
|---|---|
| Owner / Sole Developer | [Your Name] |
| Organization | Your company (4 sites) |
| Sites | HO (25–35), FAC (125–150), WH (10–15), LAB (50–60) |
| Total users | ~250–300 |
| Deployment path | Win11 (dev) → Linux Mint (staging) → Cloud (prod) |
| Mode | Offline-first |
| Language | English native + Urdu full UI toggle |
| License | Sole developer, non-transferable |

### 2.2 Tech Stack (LOCKED)

| Layer | Choice |
|---|---|
| Backend | Django 5.0.9 + Django REST Framework |
| DB | PostgreSQL 16 (Docker) — single DB, module-prefixed tables |
| Frontend | Django Templates + Bootstrap 5 + HTMX + Alpine.js |
| i18n | Django i18n — English + Urdu (RTL) |
| Auth | Django auth + custom RBAC |
| Workflow | Custom reusable approval engine |
| Containers | Docker Compose (web, db, nginx) |
| Dev env | Win11 + Python 3.12 + Windows Terminal + Docker |

### 2.3 Current Progress

| Category | Status |
|---|---|
| Steps 1–8 (Documentation) | ✅ ALL FROZEN |
| Step 9 (Build Plan, C1–C32) | ✅ APPROVED |
| C1 — Docker + project skeleton | ✅ COMPLETE & VERIFIED |
| C2 — Django settings + apps verification + migrate + superuser | ✅ COMPLETE & VERIFIED |
| C3 — PostgreSQL connection hardened + first migration | ✅ COMPLETE & VERIFIED |
| C4 — Core apps refined (apps.py + models.py stubs) | ✅ COMPLETE & VERIFIED |
| C5 — Site + Department + Designation models + migrations + seed | ✅ COMPLETE & VERIFIED |
| C6 — User + Role + Permission + RolePermission models | ⏳ NEXT |
| C7–C32 | ⏳ Pending |

---

## PART 3 — THE 9 FROZEN DOCUMENTS (SUMMARY REFERENCE)

### 3.1 Step 1 — Vision & Initial Requirements
- Modular ESS portal
- Build machine first (Core + Admin Portal), then plug in modules
- Profile = first module
- Step-by-step, no code until documentation complete

### 3.2 Step 2 — Tech Stack + Folder Structure + Licensing Draft
- Tech stack as above
- Folder structure per C:\projects\ess\ (see Part 4)
- Module folder rule: strict isolation, no cross-module imports
- Licensing: Trial (7d, 3 phones) / Monthly (30d, 2 emails) /
  Permanent (365d, phone+email pair)

### 3.3 Step 3 — Project Charter + Topics A–Z (All Locked)

| Topic | Key Decisions |
|---|---|
| A — Authentication | Configurable login field, 15-min timeout, 3-attempt lockout, max 2 sessions, hybrid AES-256 password storage, no one sees passwords except SU |
| B — Employee Data Model | Full field set, per-site extras via Form Builder, soft delete only, auto employee ID with prefix |
| C — Role Assignment | Multi-role per site, Admin assigns, no time-limited roles in Phase 1 |
| D — Permission Matrix | 15 standard actions (view_self/team/site/all, create, edit_own/team/all, accept, approve, reject, delete, export, import, configure) |
| E — Workflow Engine | Reusable, per-module per-site chains, skip rules, delegation, escalation |
| F — Form Builder | 18 field types, EN/UR labels, conditional visibility, version history |
| G — Theme Editor | Per-module theme.json, live preview, reset to default |
| H — Profile Module | Employee screens + Admin screens |
| I — Admin Portal | 22 screens |
| J — Notifications | In-app only Phase 1, email Phase 2, SMS Phase 3 |
| K — Audit Log | Admin sees normal user actions, SU actions NEVER appear, 2-year retention |
| L — Backup & Restore | Manual + daily auto, 30 daily + 12 monthly, restore with maintenance mode |
| M — File Storage | Docker volume media/, max 5MB, PDF/JPG/PNG, RBAC-checked |
| N — Security | Hybrid AES-256 passwords, CSRF/XSS/SQL injection protection, HTTPS Phase 2, secrets in .env |
| O — Urdu Translation | Django i18n, EN source + UR translation, RTL support |
| P — Site Scoping | SU/Admin all sites, HO HOD all sites, others own scope only |
| Q — Initial Setup | /sys-init-x9 one-time creates SU + Admin + Permanent license |
| R — UI/UX | Sidebar + top bar, Bootstrap 5, WCAG AA, no dark mode Phase 1 |
| S — Error Handling | UI language errors, inline validation, 30-day log rotation |
| T — Testing | Unit + integration + manual, 70%/50% coverage targets |
| U — Documentation | USER_GUIDE, ADMIN_GUIDE, SUPER_ADMIN_GUIDE, DEPLOYMENT_GUIDE, LICENSING_GUIDE |
| V — Phase 2 Backlog | Leave, Attendance, Payroll, Company/Support, Mobile, Cloud, Online sync, Email/SMS, 2FA, Dark mode, Virus scan |
| W — Naming | ESS Enterprise Portal, footer "Developed by [Your Name]", only SU can change |
| X — Timeline | 32 coding steps (C1–C32), no date pressure |
| Y — Git | Private GitHub ess-portal, branches main/dev/feature/* |
| Z — Support | Sole developer, complete docs, license non-transferable |

**Phase 1 Scope — In:**
- Core — Auth, Stealth SU, RBAC, Sites, Theming, Module Registry, Licensing, i18n, Form Builder skeleton, Workflow skeleton
- Admin Portal — Users, Roles, Permissions, Modules, Themes, Sites, Forms, Workflows, Audit, License Console, Settings, Reports, Backup, Notifications
- Profile Module — View/Edit profile, Change requests, Documents, Team view, Admin view

**Out of Scope (Phase 2+):**
- Leave, Attendance, Payroll, Company/Support, Mobile, Cloud, Online sync, Biometric/GPS, Email/SMS notifications

### 3.4 Step 4 — Requirements Specification (22 screens)
- Core: Login, License Activation, Locked, Dashboard, Language Switch, Session Timeout, Profile Menu, Change Password, Forgot Password, Notifications Center, Secret SU URL, Initial Setup — 12 screens
- Admin Portal: Dashboard, Users List, Create User, User Detail, Roles List, Create/Edit Role, Permissions Matrix, Modules List, Module Config, Theme Editor, Form Builder, Workflow Editor, Sites, Departments, Designations, Audit Log, License Status, Settings, Reports, Backup, Notification Templates, SU Console — 22 screens
- Profile Module: Profile View, Profile Edit, Change Requests (Employee), Documents (Employee), Team View, Admin All View, Change Requests Admin, Documents Admin, Custom Fields Admin — 9 screens

### 3.5 Step 5 — Data Model (25 tables)

Core (18):
- site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme

Additional:
- form_definition, workflow_definition, backup_record

Profile (7):
- employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

Key rules:
- SU zero trace
- Module isolation via profile_* prefix
- Soft delete only
- File paths relative

### 3.6 Step 6 — RBAC Matrix + Super Admin Spec

Full matrix per role × module × action. SU has all permissions; Admin has
all except license.manage; HOD site-level; others scoped.

SU Spec:
- Access: /sys-console-x9 secret URL only
- Zero trace in DB/UI/audit/logs
- Only trace: /var/log/ess-su.enc (AES-256, root SSH)
- Powers: unlock, unburn, change pair, extend, impersonate, view passwords, toggle online, system health
- Always works when locked
- CLI tool: ess_license.py

### 3.7 Step 7 — Module Registry, Theme, Form Builder, Workflow

- module_config.py declares: NAME, VERSION, MENU_POSITION, PERMISSIONS, DEFAULT_THEME, TABLES
- States: not_installed → installed → enabled ↔ disabled
- Theme JSON structure: colors, fonts, logo, sidebar_style, layout, border_radius, button_style
- Form Builder: 18 field types, schema_json with sections/fields/validation/conditional
- Workflow: steps_json with order, role, action, escalation_days, skip_if

### 3.8 Step 8 — Licensing Engine Spec

- Trial: 7d, phone only, 3 different phones (each used once → burned)
- Monthly: 30d, email only, 2 different emails (each used once → burned)
- Permanent: 365d, phone+email pair, renewable with same pair (SU can change pair anytime)
- Auto-lock on expiry (no grace)
- Locked = everything locked except SU secret URL
- Offline-first — local signed license file
- Key generation: UI + CLI
- Burn list: identifiers burned at activation
- Permanent pair: never burned, locked to installation

---

## PART 4 — CURRENT FOLDER STRUCTURE (After C5)

```
C:\projects\ess
│
├── .env                          ✅ (DJANGO_SECRET_KEY placeholder — C32)
├── .env.example                  ✅
├── .gitignore                    ✅
├── Dockerfile                    ✅
├── docker-compose.yml            ✅
├── nginx.conf                    ✅
├── manage.py                     ✅
├── README.md                     ✅
├── ESS_CONTINUATION.md           ✅ (this file — v3.0)
│
├── requirements/
│   ├── base.txt                  ✅
│   └── dev.txt                   ✅
│
├── config/
│   ├── __init__.py               ✅
│   ├── urls.py                   ✅
│   ├── wsgi.py                   ✅
│   ├── asgi.py                   ✅
│   └── settings/
│       ├── __init__.py           ✅
│       ├── base.py               ✅ (C3+C4 edits — CONN_MAX_AGE, AppConfigs)
│       ├── base.py.bak           ✅ (safe to delete)
│       ├── base.py.bak2          ✅ (safe to delete)
│       ├── dev.py                ✅
│       └── prod.py               ✅
│
├── core/
│   ├── __init__.py               ✅
│   ├── apps.py                   ✅ (CoreConfig)
│   ├── authentication/
│   │   ├── __init__.py           ✅
│   │   ├── apps.py               ✅ (C4)
│   │   └── models.py             ✅ (C4 docstring stub — C6 will fill)
│   ├── rbac/
│   │   ├── __init__.py           ✅
│   │   ├── apps.py               ✅ (C4)
│   │   └── models.py             ✅ (C4 docstring stub — C6 will fill)
│   ├── sites/
│   │   ├── __init__.py           ✅
│   │   ├── apps.py               ✅ (C4)
│   │   ├── models.py             ✅ (C5 — Site/Department/Designation, 110 lines)
│   │   ├── admin.py              ✅ (C5 — 3 × @admin.register, 31 lines)
│   │   └── migrations/
│   │       ├── __init__.py       ✅ (C5)
│   │       ├── 0001_initial.py   ✅ (C5)
│   │       └── 0002_seed_sites.py ✅ (C5 — 4 sites, idempotent)
│   ├── theming/                  ✅ (init, apps, models stub)
│   ├── forms_engine/             ✅ (init, apps, models stub)
│   ├── workflow/                 ✅ (init, apps, models stub)
│   ├── licensing/                ✅ (init, apps, models stub)
│   ├── module_registry/          ✅ (init, apps, models stub)
│   ├── audit/                    ✅ (init, apps, models stub)
│   ├── notifications/            ✅ (init, apps, models stub)
│   └── i18n/                     ✅ (init, apps, models stub)
│
├── modules/
│   ├── __init__.py               ✅
│   ├── admin_portal/
│   │   ├── __init__.py           ✅
│   │   └── apps.py               ✅ (AdminPortalConfig)
│   └── profile/
│       ├── __init__.py           ✅
│       └── apps.py               ✅ (ProfileConfig)
│
├── templates/                    ✅ (empty)
├── static/                       ✅ (css/, js/, img/)
├── media/                        ✅ (.gitkeep)
├── backups/                      ✅ (.gitkeep)
├── logs/                         ✅ (.gitkeep)
├── locale/
│   ├── en/LC_MESSAGES/.gitkeep   ✅ (C2)
│   └── ur/LC_MESSAGES/.gitkeep   ✅ (C2)
└── docs/                         ⏳ (not created yet — C32)
```

---

## PART 5 — WHAT WAS BUILT IN C1–C5 (COMPLETE)

### 5.1 C1 — Docker + Project Skeleton (COMPLETE)
Files created: 28
Key fixes:
- Notepad added .txt to Dockerfile → renamed
- Duplicate app label auth → renamed core/auth → core/authentication
- Obsolete version: "3.9" → removed from docker-compose.yml

Verified:
- docker --version → 29.8.0 ✅
- docker compose version → v5.5.1 ✅
- 3 containers Up (db healthy, web, nginx) ✅
- /health/ works direct (8000) and via nginx (8080) ✅
- Security headers present ✅

### 5.2 C2 — Django Settings + Apps + Migrate + Superuser (COMPLETE)
Files created: 2 (.gitkeep in locale/en/LC_MESSAGES/ + locale/ur/LC_MESSAGES/)
Commands verified:
- manage.py check → "no issues (0 silenced)" ✅
- manage.py check --deploy → 6 expected dev warnings ✅
- migrate → 18 migrations applied (contenttypes, auth, admin, sessions) ✅
- psql \dt → 10 Django tables ✅
- collectstatic → 162 static files copied ✅
- createsuperuser → root superuser created ✅
- /django-admin/ → login successful ✅

Superuser credentials: username root, email anmol.bakth@gmail.com,
password known only to you.

### 5.3 C3 — PostgreSQL Connection Hardened (COMPLETE)
Files modified: 1 (config/settings/base.py)
Setting added:
```python
"CONN_MAX_AGE": 60,
"OPTIONS": {"connect_timeout": 10,},
```
Files created: config/settings/base.py.bak (backup, safe to delete)

Commands verified:
- manage.py check → "no issues" ✅
- ORM round-trip: users: 1 ✅
- CONN_MAX_AGE live check: conn_age_secs: 60 ✅

Lesson learned: PowerShell -replace does NOT expand backtick-r-backtick-n
escapes. Use line-array approach for all future multi-line file edits.

### 5.4 C4 — Core Apps Refined (COMPLETE)
Files created: 22
- 11 × apps.py (one per core sub-app: audit, authentication,
  forms_engine, i18n, licensing, module_registry, notifications,
  rbac, sites, theming, workflow)
- 11 × models.py (docstring stubs)

Files modified: 1 (config/settings/base.py — INSTALLED_APPS now uses
explicit AppConfig refs)

Commands verified:
- manage.py check → "no issues" ✅
- makemigrations → "No changes detected" ✅
- /django-admin/ → still loads, root login works ✅

Lesson learned: Safety-gate counts must match reality exactly. The
abort-without-write behavior is correct.

### 5.5 C5 — Site + Department + Designation (COMPLETE)
Files created: 5
- core/sites/migrations/__init__.py (0 lines)
- core/sites/models.py (110 lines — 3 models: Site, Department, Designation)
- core/sites/admin.py (31 lines — 3 × @admin.register)
- core/sites/migrations/0001_initial.py (~90 lines — auto-generated)
- core/sites/migrations/0002_seed_sites.py (~40 lines — data migration,
  idempotent via get_or_create)

Files modified: 1 (core/sites/models.py — C4 stub → real models)

Key fixes:
- Docker daemon was down (Linux engine pipe missing) →
  wsl --shutdown + manual Docker Desktop restart. No data loss.

Verified:
- manage.py check → no issues ✅
- makemigrations sites → 0001_initial (3 models + 2 constraints) ✅
- Migration file review → FKs PROTECT, unique=True on Site.code,
  deleted_at nullable, constraint names correct ✅
- migrate 0001 → "Applying sites.0001_initial... OK" ✅
- psql \dt → 13 tables (10 Django + 3 sites_*) ✅
- psql \d sites_department → uniq_department_site_code UNIQUE
  (site_id, code), FK → sites_site(id) ✅
- migrate 0002 → "Applying sites.0002_seed_sites... OK" ✅
- ORM Site.objects.count() → 4 (FAC, HO, LAB, WH) ✅
- Raw SQL SELECT → 4 rows, is_active=t, prefixes correct ✅
- Idempotency: before=4 after=4 same=True ✅
- Admin registry: Site, Department, Designation registered ✅
- /django-admin/ → 302 redirect to login ✅
- Browser: Sites=4, Departments=0, Designations=0, no errors ✅

Seed data (permanent, re-runnable):
| code | name | site_type | employee_prefix |
|---|---|---|---|
| HO | Head Office | HO | HO |
| FAC | Factory | FAC | FAC |
| WH | Warehouse | WH | WH |
| LAB | Laboratory | LAB | LAB |

**Note for C6:** The Django auth tables (`auth_user`, `auth_group`, etc.)
were created in C2. Swapping to a custom `AUTH_USER_MODEL` in C6 requires
careful handling. Options to present in the C6 plan:
- Option A (clean): Drop and recreate DB, then migrate fresh with custom User.
- Option B (surgical): Use a custom User that extends AbstractUser, set
  AUTH_USER_MODEL, and use a fake-initial migration — riskier with existing
  auth_user data.
- Option C (deferred): Keep default Django User for C6, add UserProfile 1:1
  — violates the frozen Step 5 data model (custom User table is required).

Recommendation: Option A (we're only at 1 superuser, easy to recreate).
Must be approved by user explicitly before any destructive action.

---

## PART 6 — THE BUILD PLAN (C1–C32)

### 6.1 Full Coding Steps

| Step | Deliverable | Status |
|---|---|---|
| C1 | Docker + project skeleton | ✅ COMPLETE |
| C2 | Django settings + apps verification + initial migrate + superuser | ✅ COMPLETE |
| C3 | PostgreSQL connection hardened + first migration | ✅ COMPLETE |
| C4 | Core apps refined — apps.py + models.py stubs | ✅ COMPLETE |
| C5 | Site + Department + Designation models + migrations + seed | ✅ COMPLETE |
| C6 | User + Role + Permission + RolePermission models + migrations | ⏳ NEXT |
| C7 | Authentication — login, logout, session, hybrid password hash | ⏳ Pending |
| C8 | Session timeout + lockout + concurrent sessions | ⏳ Pending |
| C9 | i18n setup — EN + UR .po/.mo, language switch | ⏳ Pending |
| C10 | Base templates + Bootstrap + sidebar layout + dashboard skeleton | ⏳ Pending |
| C11 | Licensing models + activation screens | ⏳ Pending |
| C12 | License burn list + locked state + middleware | ⏳ Pending |
| C13 | Secret Super Admin URL + init flow (/sys-init-x9, /sys-console-x9) | ⏳ Pending |
| C14 | Module Registry — scan, install, enable, disable | ⏳ Pending |
| C15 | Theme engine + editor | ⏳ Pending |
| C16 | Form Builder engine | ⏳ Pending |
| C17 | Workflow engine | ⏳ Pending |
| C18 | Audit log (normal users only) | ⏳ Pending |
| C19 | Notification system + templates | ⏳ Pending |
| C20 | Admin Dashboard | ⏳ Pending |
| C21 | Users list + Create + Edit + Detail | ⏳ Pending |
| C22 | Roles + Permissions Matrix UI | ⏳ Pending |
| C23 | Modules UI + Theme Editor UI + Form Builder UI + Workflow UI | ⏳ Pending |
| C24 | Sites + Departments + Designations UI | ⏳ Pending |
| C25 | Settings + Reports + Backup + Notification templates UI | ⏳ Pending |
| C26 | Profile module — Employee view/edit | ⏳ Pending |
| C27 | Profile module — Change requests + documents | ⏳ Pending |
| C28 | Profile module — Team/Admin view | ⏳ Pending |
| C29 | Profile module — Custom fields integration | ⏳ Pending |
| C30 | Super Admin console (License Console, Password Viewer, Impersonate, SU audit decrypt) | ⏳ Pending |
| C31 | Full testing pass (all 12 success criteria) | ⏳ Pending |
| C32 | Documentation finalization + PHASE 1 COMPLETE v0.1.0 | ⏳ Pending |

### 6.2 C6 Preview — What C6 Will Do (High Level)

**Deliverables:**
1. `core/authentication/models.py` — custom `User` model:
   - Extends `AbstractUser` (retains `password`, `last_login`, `is_superuser`, etc.)
   - Adds: `site` FK (nullable — SU/Admin have no site), `employee_id`
     (per-site prefix + serial), `phone`, `email`, `is_locked`,
     `locked_until`, `failed_attempts`, `must_change_password`,
     `deleted_at`, plus whatever Step 5 data model specifies precisely.
   - Sets `AUTH_USER_MODEL = "authentication.User"` in settings.

2. `core/rbac/models.py` — four models:
   - `Role`: name, code, description, is_system, is_active, timestamps, soft-delete
   - `Permission`: code (from 15 standard actions × modules), label, module, action, timestamps
   - `RolePermission`: role FK + permission FK + is_allowed + timestamps; unique (role, permission)
   - `UserRole`: user FK + role FK + site FK (nullable for global roles); unique (user, role, site); timestamps

3. Migrations for both apps.

4. Django admin registration.

5. Verification (check, makemigrations, migrate, psql \dt, admin).

**AUTH_USER_MODEL strategy — REQUIRED decision before any code:**
Three options (see Part 5.5 note). Recommendation: Option A (fresh DB,
recreate superuser). Must be explicitly approved.

**C6 will NOT do:**
- No login view (C7)
- No session timeout logic (C8)
- No i18n (C9)
- No licensing (C11)
- No SU URL (C13)
- No views/templates/URLs (C10+)

---

## PART 7 — CRITICAL RULES FOR CONTINUATION

### 7.1 Working Style (MUST FOLLOW)
1. **ONE command at a time** — user runs, pastes output, AI confirms, then next.
2. **ONE file at a time** — break into small chunks.
3. **No big dumps** — no large code blocks in a single message.
4. After each step completes — produce a full completion handout.
5. Progress tracker at top of EACH reply:
   `Current Step: CX / Next Step: CY / Done: C1–C(X-1)`
6. No code until user says "next" at each sub-step.

### 7.2 Terminal-Only Workflow (NEW in v3.0)
- Do NOT reference VSCode line counts — they mismatched `Measure-Object -Line`
  in C5 and caused confusion.
- Verify files with `Select-String` (pattern anchors) and `Get-Content`.
- For writing multi-line files: use literal here-strings `@'...'@` with
  `Set-Content -Encoding UTF8`, OR the line-array pattern
  (`Get-Content` → array ops → `Set-Content`).
- NEVER use `-replace` with backtick escapes (C3 corruption lesson).

### 7.3 Code Step Completion Criteria
A code step is complete when:
1. All files for that step created
2. All commands run successfully
3. All tests pass
4. User confirms "works"
5. Completion handout produced

### 7.4 Handout Format (For Each C-Step)
- Step name and status
- Files created (count + list)
- Files modified (if any)
- Fixes applied (if any)
- Verification results table (all checks)
- Architecture snapshot
- Metrics (steps complete, files, DB tables)
- Frozen decisions honored
- Next step preview
- Ready-to-continue confirmation

### 7.5 Do Not Change These Locked Decisions
- Tech stack (Django, PostgreSQL, Bootstrap, HTMX, Docker)
- Folder structure (as built in C1)
- Licensing logic (Trial 3 phones / Monthly 2 emails / Permanent pair)
- SU stealth + zero trace (except /var/log/ess-su.enc)
- RBAC matrix (7 system roles + custom)
- Phase 1 scope (Core + Admin Portal + Profile)
- Language (EN + UR)
- Offline-first
- 15-min session timeout, 3-attempt lockout
- AES-256 password storage
- Soft delete only
- 5MB max file, PDF/JPG/PNG
- Employee ID per-site prefix
- Module folder isolation (no cross-module imports)

If any change is needed — ask before assuming.

---

## PART 8 — QUICK REFERENCE COMMANDS

### 8.1 Docker Commands
```powershell
docker compose up                    # Start (cache)
docker compose up --build            # Rebuild after code changes
docker compose down                  # Stop all
docker compose down -v               # WARNING: stop + DELETE DATA VOLUMES
docker compose ps                    # Container status
docker compose logs web              # View web logs
docker compose logs -f web           # Follow web logs
docker compose exec web bash         # Shell into web
```

### 8.2 Django Commands (inside container)
```powershell
docker compose exec web python manage.py check
docker compose exec web python manage.py makemigrations
docker compose exec web python manage.py migrate
docker compose exec web python manage.py collectstatic
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py shell
docker compose exec web python manage.py shell -c "print(...)"
```

### 8.3 Postgres Shell
```powershell
docker compose exec db psql -U ess_user -d ess_db
docker compose exec db psql -U ess_user -d ess_db -c "\dt"
docker compose exec db psql -U ess_user -d ess_db -c "SELECT * FROM sites_site;"
```

### 8.4 File Operations (Terminal-Only)
```powershell
# Create empty file
New-Item -ItemType File -Path "filename.ext" -Force

# Show file
Get-Content "filename.ext"

# List files
ls
Get-ChildItem -Recurse -Filter "*.py"

# Check existence
Test-Path "filename.ext"

# Verify anchors
Select-String -Path "filename.ext" -Pattern "^class "

# Line count (approximate — always cross-check with Select-String)
Get-Content "filename.ext" | Measure-Object -Line
```

### 8.5 Safe File-Write Pattern (C3 + C5 lessons)

**Option 1 — Literal here-string (for whole-file writes):**
```powershell
$content = @'
...full file content...
'@
Set-Content -Path "path\to\file" -Value $content -Encoding UTF8
```

**Option 2 — Line-array (for in-place edits):**
```powershell
$f = "path\to\file"
$lines = Get-Content $f
$new = @()
$changed = 0
foreach ($line in $lines) {
    if ($line -match 'pattern') {
        $new += 'replacement line'
        $changed++
    } else {
        $new += $line
    }
}
if ($changed -eq 0) { Write-Host "SKIP" }
elseif ($changed -ne EXPECTED_COUNT) { Write-Host "ABORT" }
else { Copy-Item $f "$f.bak" -Force; Set-Content -Path $f -Value $new -Encoding UTF8; Write-Host "OK" }
```

**NEVER:**
- `-replace` with backtick-r-backtick-n escapes
- VSCode line-count comparisons (confusing, unreliable)

### 8.6 Test Endpoints
```powershell
curl.exe http://localhost:8000/health/
curl.exe http://localhost:8080/health/
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8000/django-admin/
```

---

## PART 9 — KNOWN ISSUES & FIXES

| Issue | Fix |
|---|---|
| Notepad adds .txt | Use `New-Item` / `Set-Content` directly |
| Application labels aren't unique | Rename folder (auth → authentication) |
| version obsolete in docker-compose | Remove `version:` line |
| ModuleNotFoundError | Check `__init__.py` exists; check INSTALLED_APPS |
| Docker daemon not running | Run `wsl --shutdown`, quit + restart Docker Desktop |
| Docker Linux engine pipe missing | Same as above; wait for steady whale icon |
| Port already in use | Change port in docker-compose.yml |
| psycopg2 build fails | Increase Docker RAM to 4GB+ |
| PowerShell curl warning | Use `curl.exe` instead of `curl` |
| PowerShell -replace writes literal escapes | Use line-array or here-string (8.5) |
| Measure-Object -Line mismatch | Use `Select-String` for verification; don't trust line counts |
| Safety-gate count wrong → abort | Count carefully; abort is safe, file unchanged |

---

## PART 10 — WHERE TO CONTINUE

### 10.1 Your Next Action
1. Save this file as `ESS_CONTINUATION.md` in `C:\projects\ess` (overwrite old)
2. Commit and push to GitHub
3. Open a new chat
4. Paste the PROMPT from PART 1 (with the GitHub URL)
5. AI reads it, confirms, shows progress tracker
   (`Current Step: C6 / Next: C7 / Completed: C1–C5`)
6. AI presents C6 plan (including AUTH_USER_MODEL strategy options)
7. After you approve — AI gives the FIRST single command for C6

### 10.2 What NOT to Do
- Don't paste the entire continuation file into the chat
- Don't skip steps — follow one command at a time
- Don't change locked decisions without explicit discussion
- Don't let the AI dump large code blocks — one file at a time
- Don't redo C1–C5 (they're done and verified)
- Don't use `-replace` for multi-line edits (see 8.5)
- Don't rely on VSCode line counts (see 7.2)

### 10.3 What to Do
- Follow the one-command-at-a-time rule strictly
- Paste exact error messages when something goes wrong
- Confirm each sub-step before moving on
- Ask for handouts after each C-step completes
- **Explicitly approve any destructive action** (e.g. C6 AUTH_USER_MODEL
  Option A = drop DB) before it is executed

---

## PART 11 — FINAL STATUS SUMMARY

| Item | Status |
|---|---|
| Documentation (Steps 1–8) | ✅ ALL FROZEN |
| Build Plan (Step 9) | ✅ APPROVED |
| C1 — Docker + skeleton | ✅ COMPLETE & VERIFIED |
| C2 — Settings + migrate + superuser | ✅ COMPLETE & VERIFIED |
| C3 — PostgreSQL hardened | ✅ COMPLETE & VERIFIED |
| C4 — Apps refined | ✅ COMPLETE & VERIFIED |
| C5 — Sites/Depts/Designations | ✅ COMPLETE & VERIFIED |
| C6 — User/Role/Permission/RolePermission | ⏳ READY TO BEGIN (needs AUTH_USER_MODEL decision) |
| Containers running | ✅ 3 (db healthy, web, nginx) |
| Health endpoints | ✅ Both working (8000, 8080) |
| Django admin | ✅ Loads, root login works, 5 models registered |
| DB tables | 13 (10 Django + 3 sites_*) |
| Files created (total) | 57 (28 C1 + 2 C2 + 22 C4 + 5 C5) |
| Folders created | 26+ |
| Errors fixed (total) | 7 (added Docker daemon fix) |
| Project progress | ~15.6% (5 of 32 code steps) |
| Estimated remaining steps | 27 (C6–C32) |
| Phase 1 target | v0.1.0 (Core + Admin Portal + Profile) |
| Final completion | After C32 |

---

## CONTINUATION READY

This file contains everything needed to continue from C6 in a new chat.

Steps:
1. Save this file as `ESS_CONTINUATION.md` (overwrite old)
2. Commit and push to GitHub
3. Open a new chat
4. Paste the prompt from PART 1 (with the GitHub URL)
5. Follow AI instructions — one command at a time
6. Continue C6 → C32
7. Phase 1 complete after C32

Document version: 3.0
Date: 2026-11-30
Last updated at: C5 completion
Next update: After C6 completes (v3.1)
After you've saved, committed, and pushed
Reply here with:

Output of Get-Content "ESS_CONTINUATION.md" | Measure-Object -Line (sanity, line count should be ~700)

Output of git push (confirmation it landed on GitHub)

Then open the new chat, paste the PART 1 prompt, and it'll pick up exactly at C6 — including the AUTH_USER_MODEL decision (the one critical architectural choice in this project that must be made before any C6 code is written).

Progress tracker for this chat:

Current Step: C6 (plan pending in new chat) / Next Step: C7 / Completed: C1, C2, C3, C4, C5

