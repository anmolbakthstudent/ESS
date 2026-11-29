ESS_CONTINUATION.md (v2.0 — Post-C4)
Below is the complete replacement file. Save it as ESS_CONTINUATION.md (overwrite the old one). It updates every section to reflect C1–C4 completed, and readies the next chat to begin C5 immediately.

📄 How to save it
Use VSCode (recommended — no .txt bug):

powershell
code "ESS_CONTINUATION.md"
Then Ctrl+A → Delete → paste the content below → Ctrl+S.

Or with Notepad (with quotes):

powershell
notepad "ESS_CONTINUATION.md"
📋 File Content — Copy everything between the two ═══ markers
═══════════════════════════════════════════════════════════════
BEGIN FILE CONTENT
═══════════════════════════════════════════════════════════════

markdown
# ESS_CONTINUATION.md
## Version 2.0 — Post-C4 — Ready for C5

**Document version:** 2.0
**Date:** 2026-11-29
**Last updated at:** C4 completion
**Next update:** After C5 completes (v2.1)
**Project progress:** 4 of 32 code steps (~12.5%)

---

## PART 1 — THE PROMPT FOR NEW CHAT

Copy and paste this exact prompt to the new chat (attach this file if possible):
PROMPT START

Hi, I am continuing the ESS Enterprise Portal project from a previous chat
that reached its limit. I have attached the complete continuation file
(ESS_CONTINUATION.md v2.0) with all locked decisions, current state, and
next steps.

Please read the file completely first.

Current state: We completed Steps C1, C2, C3, C4 and all were verified.
The next step is C5 — Site + Department + Designation models + migrations

seed data.

Critical project rules:

No code without my explicit confirmation at each step.

One small step at a time — give me ONE command or ONE file at a time.
I run it, I paste output, you confirm, then next.

Do NOT dump large files — break into one file per message.

Do NOT use Notepad default — always guide me to notepad "exact-filename"
with quotes, or VSCode, to avoid .txt extension bug.

After each step (C1, C2, C3...) is complete — produce a completion
handout summarizing what was built and verified.

Track progress at top of EACH reply:
Current Step: CX / Next Step: CY / Completed: C1..C(X-1)

All 8 documentation steps (Steps 1–8) are FROZEN. Do NOT change any
decisions without my explicit approval.

Current folder: C:\projects\ess

Terminal: Windows Terminal (PowerShell default). Win11.

All file edits in PowerShell should use the SAFE LINE-ARRAY approach
(Get-Content → array ops → Set-Content), NOT -replace regex, to avoid
the C3 backtick-r-n corruption bug.

I need you to START EXACTLY FROM C5. Do NOT redo C1–C4 (they are done).
Do NOT re-verify C1–C4 unless I specifically ask.

Confirm you have read the file completely, show the progress tracker,
and present the C5 plan for my approval. After I approve, give me the
FIRST single command for C5.

PROMPT END

text

---

## PART 2 — PROJECT SUMMARY

### 2.1 What This Project Is

**ESS Enterprise Portal** — a modular, role-based Employee Self-Service portal for a company with 4 sites (HO, Factory, Warehouse, Lab) and ~300 employees. Built for offline-first deployment, with a stealth Super Admin layer, licensed in your name.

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
| Backend | Django 5.x + Django REST Framework |
| DB | PostgreSQL 16 (Docker) — single DB, module-prefixed tables |
| Frontend | Django Templates + Bootstrap 5 + HTMX + Alpine.js |
| i18n | Django i18n — English + Urdu (RTL) |
| Auth | Django auth + custom RBAC |
| Workflow | Custom reusable approval engine |
| Containers | Docker Compose (web, db, nginx) |
| Dev env | Win11 + Python 3.12 + VSCode + Windows Terminal + Docker |

### 2.3 Current Progress

| Category | Status |
|---|---|
| Steps 1–8 (Documentation) | ✅ ALL FROZEN |
| Step 9 (Build Plan, C1–C32) | ✅ APPROVED |
| C1 — Docker + project skeleton | ✅ COMPLETE & VERIFIED |
| C2 — Django settings + apps verification + migrate + superuser | ✅ COMPLETE & VERIFIED |
| C3 — PostgreSQL connection hardened + first migration | ✅ COMPLETE & VERIFIED |
| C4 — Core apps refined (apps.py + models.py stubs) | ✅ COMPLETE & VERIFIED |
| **C5 — Site + Department + Designation models + migrations + seed** | ⏳ **NEXT** |
| C6 — User + Role + Permission + RolePermission models | ⏳ Pending |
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
- Licensing: Trial (7d, 3 phones) / Monthly (30d, 2 emails) / Permanent (365d, phone+email pair)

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

**Core (18):**
- site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme

**Additional:**
- form_definition, workflow_definition, backup_record

**Profile (7):**
- employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

**Key rules:**
- SU zero trace
- Module isolation via profile_* prefix
- Soft delete only
- File paths relative

### 3.6 Step 6 — RBAC Matrix + Super Admin Spec

Full matrix per role × module × action (see previous messages for full table). SU has all permissions; Admin has all except `license.manage`; HOD site-level; others scoped.

**SU Spec:**
- Access: `/sys-console-x9` secret URL only
- Zero trace in DB/UI/audit/logs
- Only trace: `/var/log/ess-su.enc` (AES-256, root SSH)
- Powers: unlock, unburn, change pair, extend, impersonate, view passwords, toggle online, system health
- Always works when locked
- CLI tool: `ess_license.py`

### 3.7 Step 7 — Module Registry, Theme, Form Builder, Workflow

- `module_config.py` declares: NAME, VERSION, MENU_POSITION, PERMISSIONS, DEFAULT_THEME, TABLES
- States: `not_installed → installed → enabled ↔ disabled`
- Theme JSON structure: colors, fonts, logo, sidebar_style, layout, border_radius, button_style
- Form Builder: 18 field types, `schema_json` with sections/fields/validation/conditional
- Workflow: `steps_json` with order, role, action, escalation_days, skip_if

### 3.8 Step 8 — Licensing Engine Spec

- **Trial:** 7d, phone only, 3 different phones (each used once → burned)
- **Monthly:** 30d, email only, 2 different emails (each used once → burned)
- **Permanent:** 365d, phone+email pair, renewable with same pair (SU can change pair anytime)
- Auto-lock on expiry (no grace)
- Locked = everything locked except SU secret URL
- Offline-first — local signed license file
- Key generation: UI + CLI
- Burn list: identifiers burned at activation
- Permanent pair: never burned, locked to installation

---

## PART 4 — CURRENT FOLDER STRUCTURE (After C4)
C:\projects\ess
│
├── .env ✅ (DJANGO_SECRET_KEY is still placeholder — flagged for C32)
├── .env.example ✅
├── .gitignore ✅
├── Dockerfile ✅
├── docker-compose.yml ✅ (no version line)
├── nginx.conf ✅
├── manage.py ✅
├── README.md ✅
├── ESS_CONTINUATION.md ✅ (this file — v2.0)
│
├── requirements/
│ ├── base.txt ✅
│ └── dev.txt ✅
│
├── config/
│ ├── init.py ✅
│ ├── urls.py ✅
│ ├── wsgi.py ✅
│ ├── asgi.py ✅
│ └── settings/
│ ├── init.py ✅
│ ├── base.py ✅ (C3+C4 edits — CONN_MAX_AGE, explicit AppConfigs)
│ ├── base.py.bak ✅ (from C3, safe to delete)
│ ├── base.py.bak2 ✅ (from C4, safe to delete)
│ ├── dev.py ✅
│ └── prod.py ✅
│
├── core/
│ ├── init.py ✅
│ ├── apps.py ✅ (CoreConfig)
│ ├── authentication/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4 — docstring stub)
│ ├── rbac/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4 — docstring stub)
│ ├── sites/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4 — docstring stub, will hold Site/Department/Designation in C5)
│ ├── theming/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4)
│ ├── forms_engine/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4)
│ ├── workflow/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4)
│ ├── licensing/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4)
│ ├── module_registry/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4)
│ ├── audit/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4)
│ ├── notifications/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅ (C4)
│ │ └── models.py ✅ (C4)
│ └── i18n/
│ ├── init.py ✅
│ ├── apps.py ✅ (C4)
│ └── models.py ✅ (C4)
│
├── modules/
│ ├── init.py ✅
│ ├── admin_portal/
│ │ ├── init.py ✅
│ │ └── apps.py ✅ (AdminPortalConfig)
│ └── profile/
│ ├── init.py ✅
│ └── apps.py ✅ (ProfileConfig)
│
├── templates/ ✅ (empty)
├── static/ ✅ (css/, js/, img/)
├── media/ ✅ (.gitkeep)
├── backups/ ✅ (.gitkeep)
├── logs/ ✅ (.gitkeep)
├── locale/
│ ├── en/LC_MESSAGES/.gitkeep ✅ (C2)
│ └── ur/LC_MESSAGES/.gitkeep ✅ (C2)
└── docs/ ⏳ (not created yet — create in C5 if desired for handouts)

text

---

## PART 5 — WHAT WAS BUILT IN C1–C4 (COMPLETE)

### 5.1 C1 — Docker + Project Skeleton (COMPLETE)

**Files created:** 28
**Key fixes:**
- Notepad added `.txt` to Dockerfile → renamed
- Duplicate app label `auth` → renamed `core/auth` → `core/authentication`
- Obsolete `version: "3.9"` → removed from docker-compose.yml

**Verified:**
- `docker --version` → 29.8.0 ✅
- `docker compose version` → v5.5.1 ✅
- 3 containers Up (db healthy, web, nginx) ✅
- `/health/` works direct (8000) and via nginx (8080) ✅
- Security headers present ✅

### 5.2 C2 — Django Settings + Apps Verification + Migrate + Superuser (COMPLETE)

**Files created:** 2 (`.gitkeep` in `locale/en/LC_MESSAGES/` + `locale/ur/LC_MESSAGES/`)
**Commands verified:**
- `manage.py check` → "no issues (0 silenced)" ✅
- `manage.py check --deploy` → 6 expected dev warnings (deferred to Phase 2) ✅
- `migrate` → 18 migrations applied (contenttypes, auth, admin, sessions) ✅
- `psql \dt` → 10 Django tables created ✅
- `collectstatic` → 162 static files copied ✅
- `manage.py shell` → User count: 0 ✅
- `createsuperuser` → `root` superuser created ✅
- `/django-admin/` → login successful ✅

**Superuser credentials:** username `root`, email `anmol.bakth@gmail.com`, password known only to you (save it!)

### 5.3 C3 — PostgreSQL Connection Hardened (COMPLETE)

**Files modified:** 1 (`config/settings/base.py`)
**Setting added:**
```python
"CONN_MAX_AGE": 60,
"OPTIONS": {"connect_timeout": 10,},
Files created: config/settings/base.py.bak (backup, safe to delete)

Commands verified:

manage.py check → "no issues" ✅

ORM round-trip: users: 1 (the root superuser) ✅

CONN_MAX_AGE live check: conn_age_secs: 60 ✅

Lesson learned: PowerShell -replace does NOT expand `r`n escapes. Use line-array approach (Get-Content → array ops → Set-Content) for all future multi-line file edits.

5.4 C4 — Core Apps Refined (COMPLETE)
Files created: 22

11 × apps.py (one per core sub-app: audit, authentication, forms_engine, i18n, licensing, module_registry, notifications, rbac, sites, theming, workflow)

11 × models.py (docstring stubs, no models yet)

Files modified: 1 (config/settings/base.py — INSTALLED_APPS now uses explicit AppConfig refs)

Files created: config/settings/base.py.bak2 (backup, safe to delete)

Commands verified:

manage.py check → "no issues" ✅

makemigrations → "No changes detected" ✅

/django-admin/ → still loads, root login works ✅

Lesson learned: Safety-gate counts in commands must match reality exactly (-ne 10 should have been -ne 11). The abort-without-write behavior is correct and protected the file.

PART 6 — THE BUILD PLAN (C1–C32)
6.1 Full Coding Steps
Step	Deliverable	Status
C1	Docker + project skeleton	✅ COMPLETE
C2	Django settings refinement + apps verification + initial migrate + Django superuser	✅ COMPLETE
C3	PostgreSQL connection hardened + first migration	✅ COMPLETE
C4	Core apps refined — apps.py + models.py stubs	✅ COMPLETE
C5	Site + Department + Designation models + migrations + seed	⏳ NEXT
C6	User + Role + Permission + RolePermission models + migrations	⏳ Pending
C7	Authentication — login, logout, session, hybrid password hash	⏳ Pending
C8	Session timeout + lockout + concurrent sessions	⏳ Pending
C9	i18n setup — EN + UR .po/.mo, language switch	⏳ Pending
C10	Base templates + Bootstrap + sidebar layout + dashboard skeleton	⏳ Pending
C11	Licensing models + activation screens	⏳ Pending
C12	License burn list + locked state + middleware	⏳ Pending
C13	Secret Super Admin URL + init flow (/sys-init-x9, /sys-console-x9)	⏳ Pending
C14	Module Registry — scan, install, enable, disable	⏳ Pending
C15	Theme engine + editor	⏳ Pending
C16	Form Builder engine	⏳ Pending
C17	Workflow engine	⏳ Pending
C18	Audit log (normal users only)	⏳ Pending
C19	Notification system + templates	⏳ Pending
C20	Admin Dashboard	⏳ Pending
C21	Users list + Create + Edit + Detail	⏳ Pending
C22	Roles + Permissions Matrix UI	⏳ Pending
C23	Modules UI + Theme Editor UI + Form Builder UI + Workflow UI	⏳ Pending
C24	Sites + Departments + Designations UI	⏳ Pending
C25	Settings + Reports + Backup + Notification templates UI	⏳ Pending
C26	Profile module — Employee view/edit	⏳ Pending
C27	Profile module — Change requests + documents	⏳ Pending
C28	Profile module — Team/Admin view	⏳ Pending
C29	Profile module — Custom fields integration	⏳ Pending
C30	Super Admin console (License Console, Password Viewer, Impersonate, SU audit decrypt)	⏳ Pending
C31	Full testing pass (all 12 success criteria)	⏳ Pending
C32	Documentation finalization + PHASE 1 COMPLETE v0.1.0	⏳ Pending
6.2 C5 Preview — What C5 Will Do
Per Step 5 data model (frozen):

Define Site model in core/sites/models.py:

Fields: code (unique), name, site_type (HO/FAC/WH/LAB), employee_prefix, is_active, created_at, updated_at, deleted_at (soft delete)

Define Department model in core/sites/models.py:

Fields: site (FK), code, name, is_active, created_at, updated_at, deleted_at

Unique constraint on (site, code)

Define Designation model in core/sites/models.py:

Fields: site (FK), code, title, level, is_active, created_at, updated_at, deleted_at

Unique constraint on (site, code)

Create core/sites/admin.py — register all 3 models in Django admin

Generate migration — makemigrations sites → creates 0001_initial.py

Apply migration — migrate → creates 3 new tables in PostgreSQL

Seed the 4 sites via data migration or management command:

HO (Head Office, prefix HO)

FAC (Factory, prefix FAC)

WH (Warehouse, prefix WH)

LAB (Laboratory, prefix LAB)

Verify:

psql \dt shows 3 new tables

/django-admin/ shows Sites/Departments/Designations sections

4 sites visible in admin

Site.objects.count() == 4

C5 will NOT do:

No User / Employee / Role models (C6–C7)

No auth flow (C7–C8)

No licensing (C11)

No SU URL (C13)

No views/templates/URLs (C10+)

PART 7 — CRITICAL RULES FOR CONTINUATION
7.1 Working Style (MUST FOLLOW)
ONE command at a time — user runs, pastes output, AI confirms, then next.

ONE file at a time — break into small chunks.

No big dumps — no large code blocks in a single message.

After each step completes — produce a full completion handout.

Progress tracker at top of EACH reply:
Current Step: CX / Next Step: CY / Done: C1–C(X-1)

No code until user says "next" at each sub-step.

7.2 File Creation Rules
Always use notepad "exact-filename" with quotes (to avoid .txt extension bug)

Or VSCode (code "exact-filename") — recommended

For programmatic edits, use PowerShell line-array approach:

Get-Content (returns array) → array operations → Set-Content

Do NOT use -replace with `r`n escapes — they will be written literally

Include a safety gate count so partial matches abort the write

Always create a .bak before writing

Verify each file with ls or Get-Content after creation

One file per message (except tiny __init__.py)

7.3 Code Step Completion Criteria
A code step is complete when:

All files for that step created

All commands run successfully

All tests pass

User confirms "works"

Completion handout produced

7.4 Handout Format (For Each C-Step)
Step name and status

Files created (count + list)

Fixes applied (if any)

Verification results (all tests passed)

Architecture diagram (if applicable)

Metrics (files, containers, tests)

Next step preview

Ready-to-continue confirmation

7.5 Do Not Change These Locked Decisions
Tech stack (Django, PostgreSQL, Bootstrap, HTMX, Docker)

Folder structure (as built in C1)

Licensing logic (Trial 3 phones / Monthly 2 emails / Permanent pair)

SU stealth + zero trace (except /var/log/ess-su.enc)

RBAC matrix (7 system roles + custom)

Phase 1 scope (Core + Admin Portal + Profile)

Language (EN + UR)

Offline-first

15-min session timeout, 3-attempt lockout

AES-256 password storage

Soft delete only

5MB max file, PDF/JPG/PNG

Employee ID per-site prefix

Module folder isolation (no cross-module imports)

If any change is needed — ask before assuming.

PART 8 — QUICK REFERENCE COMMANDS
8.1 Docker Commands
powershell
docker compose up                    # Start (cache)
docker compose up --build            # Rebuild after code changes
docker compose down                  # Stop all
docker compose down -v               # ⚠️ Stop + DELETE DATA VOLUMES
docker compose ps                    # Container status
docker compose logs web              # View web logs
docker compose logs -f web           # Follow web logs
docker compose exec web bash         # Shell into web
8.2 Django Commands (inside container)
powershell
docker compose exec web python manage.py check
docker compose exec web python manage.py makemigrations
docker compose exec web python manage.py migrate
docker compose exec web python manage.py collectstatic
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py shell
docker compose exec web python manage.py shell -c "print(...)"  # one-liner
8.3 Postgres Shell
powershell
docker compose exec db psql -U ess_user -d ess_db
docker compose exec db psql -U ess_user -d ess_db -c "\dt"
8.4 File Operations
powershell
# Create empty file (fast)
New-Item -ItemType File -Path "filename.ext" -Force

# Create with Notepad (ALWAYS quotes)
notepad "filename.ext"

# Create with VSCode (recommended — no .txt bug)
code "filename.ext"

# Show file
Get-Content "filename.ext"

# List files
ls
Get-ChildItem -Recurse -Filter "*.py"

# Check existence
Test-Path "filename.ext"
8.5 Safe File-Edit Pattern (Lesson from C3)
DO NOT use -replace with `r`n escapes — writes literal backtick-r-n text.

DO use line-array approach:

powershell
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
8.6 Test Endpoints
powershell
curl.exe http://localhost:8000/health/
curl.exe http://localhost:8080/health/
Then browser: http://localhost:8000/django-admin/

PART 9 — KNOWN ISSUES & FIXES
Issue	Fix
Notepad adds .txt	Always use notepad "filename" with quotes; or VSCode
Application labels aren't unique	Rename folder to avoid collision (e.g., auth → authentication)
version obsolete in docker-compose	Remove version: "3.9" line
ModuleNotFoundError	Check __init__.py exists; check INSTALLED_APPS reference
Docker daemon not running	Start Docker Desktop, wait for steady whale icon
Port already in use	Change port in docker-compose.yml (e.g., "8001:8000")
psycopg2 build fails	Increase Docker RAM to 4GB+
PowerShell curl warning	Use curl.exe instead of curl
PowerShell -replace writes literal `r`n	Use line-array approach (see 8.5)
Safety-gate count wrong → abort	Count carefully; abort is safe, file unchanged
PART 10 — WHERE TO CONTINUE
10.1 Your Next Action
Save this file as ESS_CONTINUATION.md in C:\projects\ess (overwrite old)

Open a new chat

Paste the PROMPT from PART 1 (with this file attached if possible)

AI reads it, confirms, shows progress tracker (Current Step: C5 / Next: C6 / Done: C1–C4)

AI presents the C5 plan for your approval

After you approve, AI gives you the first single command for C5

10.2 What NOT to Do
❌ Don't paste the entire continuation file into the chat (attach it)

❌ Don't skip steps — follow one command at a time

❌ Don't change locked decisions without explicit discussion

❌ Don't let the AI dump large code blocks — one file at a time

❌ Don't redo C1–C4 (they're done and verified)

❌ Don't use -replace for multi-line edits (see 8.5)

10.3 What to Do
✅ Follow the one-command-at-a-time rule strictly

✅ Paste exact error messages when something goes wrong

✅ Confirm each sub-step before moving on

✅ Ask for handouts after each C-step completes

✅ Save handouts in docs/ folder (create in C5 if not already created)

PART 11 — FINAL STATUS SUMMARY
Item	Status
Documentation (Steps 1–8)	✅ ALL FROZEN
Build Plan (Step 9)	✅ APPROVED
C1 — Docker + skeleton	✅ COMPLETE & VERIFIED
C2 — Settings + migrate + superuser	✅ COMPLETE & VERIFIED
C3 — PostgreSQL hardened	✅ COMPLETE & VERIFIED
C4 — Apps refined	✅ COMPLETE & VERIFIED
C5 — Sites/Depts/Designations	⏳ READY TO BEGIN
Containers running	✅ 3 (db healthy, web, nginx)
Health endpoints	✅ Both working (8000, 8080)
Django admin	✅ Loads, root login works
DB tables	10 (Django built-ins only — no custom yet)
Files created (total)	52 (28 C1 + 2 C2 + 22 C4)
Folders created	25+
Errors fixed (total)	6
Project progress	~12.5% (4 of 32 code steps)
Estimated remaining steps	28 (C5–C32)
Phase 1 target	v0.1.0 (Core + Admin Portal + Profile)
Final completion	After C32
CONTINUATION READY
This file contains everything needed to continue from C5 in a new chat.

Steps:

Save this file as ESS_CONTINUATION.md (overwrite old)

Open a new chat

Paste the prompt from PART 1 (with attachment if possible)

Follow AI instructions — one command at a time

Continue C5 → C32

Phase 1 complete after C32 🎉

Document version: 2.0
Date: 2026-11-29
Last updated at: C4 completion
Next update: After C5 completes (new continuation file v2.1)

text

═══════════════════════════════════════════════════════════════
END FILE CONTENT
═══════════════════════════════════════════════════════════════

---

## ✅ What's in v2.0 that wasn't in v1.0

| Section | What changed |
|---|---|
| **Version header** | Bumped 1.0 → 2.0; date; progress ~12.5% |
| **PART 1 Prompt** | Now says "start exactly from C5, do NOT redo C1–C4"; adds rule #10 about line-array PowerShell edits |
| **PART 2.3 Progress** | C1–C4 marked ✅; C5 marked ⏳ NEXT |
| **PART 4 Folder structure** | All 22 new `apps.py` + `models.py` files shown; `.bak`/`.bak2` noted |
| **PART 5 (NEW)** | Full C1–C4 breakdown (was empty "C1 only" before) |
| **PART 6.2 C5 Preview** | Full C5 scope with exact fields per model, seed plan |
| **PART 7.2 File Rules** | Now includes the **line-array safe-edit pattern** |
| **PART 8.5 (NEW)** | Full safe-edit code pattern |
| **PART 9 Known Issues** | Added 2 new rows: `` `-replace `` bug, safety-gate abort |
| **PART 10.2** | Added "Don't redo C1–C4", "Don't use -replace" |
| **PART 11 Status** | Reflects C1–C4 complete, C5 ready, 52 files, 6 errors fixed |

---

## 🚀 Next steps for you

1. **Save the file** (commands above)
2. **Open a new chat** (this one is getting near its limit)
3. **Paste the prompt from PART 1** — the new chat will read v2.0 and start C5 immediately
4. **C5 begins**: Site + Department + Designation models + migrations + seed data

**Progress Tracker:**
- Current Step: **C4 → ✅ COMPLETE**
- Next Step: **C5** (to begin in NEW chat with v2.0 continuation file)
- Completed: **C1, C2, C3, C4**

**Save the file, open a new chat, paste the prompt, and you'll be back in C5 within one message.** 🎯
