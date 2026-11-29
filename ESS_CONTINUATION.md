PART 1 — THE PROMPT FOR NEW CHAT
Copy and paste this exact prompt to the new chat:

PROMPT START

Hi, I am continuing the ESS Enterprise Portal project from a previous chat that reached its limit. I have attached the complete continuation file (ESS_CONTINUATION.md) with all locked decisions, current state, and next steps.

Please read the file completely first.

Current state: We completed Step C1 (Docker + project skeleton) and verified it works. The next step is Step C2.

Critical project rules:

No code without my explicit confirmation at each step.

One small step at a time — give me one command or one file at a time, I run it, I paste output, you confirm, then next.

Do NOT dump large files — break them into one file per message with notepad "path" approach.

Do NOT use Notepad default — always guide me to use notepad "exact-filename" with quotes, or VSCode, to avoid .txt extension bug.

After each step (C1, C2, C3...) is complete — produce a completion handout summarizing what was built and verified.

Track progress in a running list at the top of each reply showing: Current Step: C2 / Next Step: C3 / Completed: C1.

All 8 documentation steps (Steps 1–8) are FROZEN — do NOT change any decisions without my explicit approval.

Current folder: C:\projects\ess

Terminal: Windows Terminal (PowerShell default). I run PowerShell commands. On Win11.

Please confirm you have read the continuation file and are ready to begin C2. Then give me the FIRST single command for C2.

PROMPT END

PART 2 — PROJECT SUMMARY (FOR YOUR REFERENCE)
2.1 What This Project Is
ESS Enterprise Portal — a modular, role-based Employee Self-Service portal for a company with 4 sites (HO, Factory, Warehouse, Lab) and ~300 employees. Built for offline-first deployment, with a stealth Super Admin layer, licensed in your name.

Item	Value
Owner / Sole Developer	[Your Name]
Organization	Your company (4 sites)
Sites	HO (25–35), FAC (125–150), WH (10–15), LAB (50–60)
Total users	~250–300
Deployment path	Win11 (dev) → Linux Mint (staging) → Cloud (prod)
Mode	Offline-first
Language	English native + Urdu full UI toggle
License	Sole developer, non-transferable
2.2 Tech Stack (LOCKED)
Layer	Choice
Backend	Django 5.x + Django REST Framework
DB	PostgreSQL 16 (Docker) — single DB, module-prefixed tables
Frontend	Django Templates + Bootstrap 5 + HTMX + Alpine.js
i18n	Django i18n — English + Urdu (RTL)
Auth	Django auth + custom RBAC
Workflow	Custom reusable approval engine
Containers	Docker Compose (web, db, nginx)
Dev env	Win11 + Python 3.12 + VSCode + Windows Terminal + Docker
2.3 Current Progress
Category	Status
Steps 1–8 (Documentation)	✅ ALL FROZEN
Step 9 (Build Plan, C1–C32)	✅ APPROVED
C1 — Docker + project skeleton	✅ COMPLETE & VERIFIED
C2 — Next	⏳ Pending
PART 3 — THE 9 FROZEN DOCUMENTS (SUMMARY REFERENCE)
3.1 Step 1 — Vision & Initial Requirements
Modular ESS portal

Build the machine first (Core + Admin Portal), then plug in modules

Profile = first module

Step-by-step, no code until documentation complete

3.2 Step 2 — Tech Stack + Folder Structure + Licensing Draft
Tech stack as above

Folder structure per C:\projects\ess\ (see Part 4)

Module folder rule: strict isolation, no cross-module imports

Licensing draft: Trial (7d, 3 phones) / Monthly (30d, 2 emails) / Permanent (365d, phone+email pair)

3.3 Step 3 — Project Charter + Topics A–Z
Topics A–Z — All Locked
Topic	Key Decisions
A — Authentication	Configurable login field, 15-min timeout, 3-attempt lockout, max 2 sessions, hybrid AES-256 password storage, no one sees passwords except SU
B — Employee Data Model	Full field set (personal/contact/official/bank/documents), per-site extras via Form Builder, soft delete only, auto employee ID with prefix
C — Role Assignment	Multi-role per site, Admin assigns, no time-limited roles in Phase 1
D — Permission Matrix	15 standard actions (view_self/team/site/all, create, edit_own/team/all, accept, approve, reject, delete, export, import, configure)
E — Workflow Engine	Reusable, per-module per-site chains, skip rules, delegation, escalation
F — Form Builder	18 field types, EN/UR labels, conditional visibility, version history
G — Theme Editor	Per-module theme.json, live preview, reset to default
H — Profile Module	Employee screens (view/edit/change requests/documents), Admin screens (all/approve/export)
I — Admin Portal	22 screens (Dashboard, Users, Roles, Permissions, Modules, Themes, Sites, Depts, Designations, Forms, Workflows, Audit, License, Settings, Reports, Backup, Notifications)
J — Notifications	In-app only Phase 1, email Phase 2, SMS Phase 3
K — Audit Log	Admin sees normal user actions, SU actions NEVER appear, 2-year retention
L — Backup & Restore	Manual + daily auto, 30 daily + 12 monthly, restore with maintenance mode
M — File Storage	Docker volume media/, max 5MB, PDF/JPG/PNG, RBAC-checked access
N — Security	Hybrid AES-256 passwords, CSRF/XSS/SQL injection protection, HTTPS Phase 2, secrets in .env
O — Urdu Translation	Django i18n, EN source + UR translation, RTL support
P — Site Scoping	SU/Admin all sites, HO HOD all sites, others own scope only
Q — Initial Setup	/sys-init-x9 one-time creates SU + Admin + Permanent license
R — UI/UX	Sidebar + top bar, Bootstrap 5, WCAG AA, no dark mode Phase 1
S — Error Handling	UI language errors, inline validation, 30-day log rotation
T — Testing	Unit + integration + manual, 70%/50% coverage targets
U — Documentation	USER_GUIDE, ADMIN_GUIDE, SUPER_ADMIN_GUIDE, DEPLOYMENT_GUIDE, LICENSING_GUIDE
V — Phase 2 Backlog	Leave, Attendance, Payroll, Company/Support, Mobile, Cloud, Online sync, Email/SMS, 2FA, Dark mode, Virus scan, etc.
W — Naming	ESS Enterprise Portal, footer "Developed by [Your Name]", only SU can change
X — Timeline	32 coding steps (C1–C32), no date pressure
Y — Git	Private GitHub ess-portal, branches main/dev/feature/*
Z — Support	Sole developer, complete docs, license non-transferable
Phase 1 Scope
✅ In Scope:

Core — Auth, Stealth SU, RBAC, Sites, Theming, Module Registry, Licensing, i18n, Form Builder skeleton, Workflow skeleton

Admin Portal — Users, Roles, Permissions, Modules, Themes, Sites, Forms, Workflows, Audit, License Console, Settings, Reports, Backup, Notifications

Profile Module — View/Edit profile, Change requests, Documents, Team view, Admin view

❌ Out of Scope (Phase 2+):
Leave, Attendance, Payroll, Company/Support, Mobile, Cloud, Online sync, Biometric/GPS, Email/SMS notifications

Success Criteria (12 items — all must pass)
Docker runs on Win11 offline

Licensing works (trial/monthly/permanent)

SU secret URL works, invisible

SU zero trace (except encrypted SSH log)

Admin manages users/roles/modules/themes

Module Registry enables/disables without redeploy

Profile works for all 4 sites

EN + UR UI toggle

RBAC enforced per matrix

New module folder → scan → appears

Docs complete

Docker portable to Mint

3.4 Step 4 — Requirements Specification (22 screens)
Core: Login, License Activation, Locked, Dashboard, Language Switch, Session Timeout, Profile Menu, Change Password, Forgot Password, Notifications Center, Secret SU URL, Initial Setup — 12 screens

Admin Portal: Dashboard, Users List, Create User, User Detail, Roles List, Create/Edit Role, Permissions Matrix, Modules List, Module Config, Theme Editor, Form Builder, Workflow Editor, Sites, Departments, Designations, Audit Log, License Status, Settings, Reports, Backup, Notification Templates, SU Console — 22 screens

Profile Module: Profile View, Profile Edit, Change Requests (Employee), Documents (Employee), Team View, Admin All View, Change Requests Admin, Documents Admin, Custom Fields Admin — 9 screens

3.5 Step 5 — Data Model (25 tables)
Core (18): site, department, designation, user, role, user_role, permission, role_permission, user_session, audit_log, notification, notification_template, setting, license, license_burn_list, license_permanent_pair, module_registry, module_theme
Additional: form_definition, workflow_definition, backup_record

Profile (7): employee, employee_contact, employee_bank, employee_document, employee_change_request, employee_custom_field_value, employee_activity

Key rules: SU zero trace, module isolation via profile_* prefix, soft delete only, file paths relative.

3.6 Step 6 — RBAC Matrix + Super Admin Spec
Full matrix per role × module × action (see previous messages for full table). SU has all permissions; Admin has all except license.manage; HOD site-level; others scoped.

SU Spec:

Access: /sys-console-x9 secret URL only

Zero trace in DB/UI/audit/logs

Only trace: /var/log/ess-su.enc (AES-256, root SSH)

Powers: unlock, unburn, change pair, extend, impersonate, view passwords, toggle online, system health

Always works when locked

CLI tool: ess_license.py

3.7 Step 7 — Module Registry, Theme, Form Builder, Workflow
module_config.py declares: NAME, VERSION, MENU_POSITION, PERMISSIONS, DEFAULT_THEME, TABLES

States: not_installed → installed → enabled ↔ disabled

Theme JSON structure: colors, fonts, logo, sidebar_style, layout, border_radius, button_style

Form Builder: 18 field types, schema_json with sections/fields/validation/conditional

Workflow: steps_json with order, role, action, escalation_days, skip_if

3.8 Step 8 — Licensing Engine Spec
Trial: 7d, phone only, 3 different phones (each used once → burned)
Monthly: 30d, email only, 2 different emails (each used once → burned)
Permanent: 365d, phone+email pair, renewable with same pair (SU can change pair anytime)

Auto-lock on expiry (no grace)

Locked = everything locked except SU secret URL

Offline-first — local signed license file

Key generation: UI + CLI

Burn list: identifiers burned at activation

Permanent pair: never burned, locked to installation

PART 4 — CURRENT FOLDER STRUCTURE (After C1)
text
C:\projects\ess\
│
├── .env                        ✅ (copied from .env.example)
├── .env.example                ✅
├── .gitignore                  ✅
├── Dockerfile                  ✅
├── docker-compose.yml          ✅ (version line removed)
├── nginx.conf                  ✅
├── manage.py                   ✅
├── README.md                   ✅
│
├── requirements/
│   ├── base.txt                ✅
│   └── dev.txt                 ✅
│
├── config/
│   ├── __init__.py             ✅
│   ├── urls.py                 ✅
│   ├── wsgi.py                 ✅
│   ├── asgi.py                 ✅
│   └── settings/
│       ├── __init__.py         ✅
│       ├── base.py             ✅ (updated: core.auth → core.authentication)
│       ├── dev.py              ✅
│       └── prod.py             ✅
│
├── core/
│   ├── __init__.py             ✅
│   ├── apps.py                 ✅ (CoreConfig)
│   ├── authentication/         ✅ (renamed from auth)
│   │   └── __init__.py         ✅
│   ├── rbac/__init__.py        ✅
│   ├── sites/__init__.py       ✅
│   ├── theming/__init__.py     ✅
│   ├── forms_engine/__init__.py ✅
│   ├── workflow/__init__.py    ✅
│   ├── licensing/__init__.py   ✅
│   ├── module_registry/__init__.py ✅
│   ├── audit/__init__.py       ✅
│   ├── notifications/__init__.py ✅
│   └── i18n/__init__.py        ✅
│
├── modules/
│   ├── __init__.py             ✅
│   ├── admin_portal/
│   │   ├── __init__.py         ✅
│   │   └── apps.py             ✅ (AdminPortalConfig)
│   └── profile/
│       ├── __init__.py         ✅
│       └── apps.py             ✅ (ProfileConfig)
│
├── templates/                  ✅ (empty)
├── static/                     ✅ (css/, js/, img/)
├── media/                      ✅ (with .gitkeep)
├── backups/                    ✅ (with .gitkeep)
├── logs/                       ✅ (with .gitkeep)
├── locale/                     ✅ (en/LC_MESSAGES/, ur/LC_MESSAGES/)
│
└── docs/                       ⏳ (not created yet — folder creation for docs is optional in C1)
PART 5 — WHAT WAS BUILT IN C1 (COMPLETE)
5.1 Files Created (28 files)
Category	Files	Details
Root	8	.env, .env.example, .gitignore, Dockerfile, docker-compose.yml, nginx.conf, manage.py, README.md
Requirements	2	base.txt, dev.txt
Config	8	__init__.py, urls.py, wsgi.py, asgi.py, settings/__init__.py, settings/base.py, settings/dev.py, settings/prod.py
Core	14	__init__.py, apps.py, 12 sub-app __init__.py files
Modules	5	__init__.py, admin_portal/ + apps.py + __init__.py, profile/ + apps.py + __init__.py
.gitkeep	3	media/, backups/, logs/
5.2 Fixes Applied During C1
Issue	Fix
Notepad added .txt to Dockerfile	Renamed to Dockerfile
Application labels aren't unique, duplicates: auth	Renamed core/auth → core/authentication; updated base.py
version: "3.9" obsolete warning	Removed from docker-compose.yml
5.3 Verification (All Passed)
Test	Command	Result
Docker version	docker --version	29.8.0 ✅
Docker Compose	docker compose version	v5.5.1 ✅
DB container	docker compose ps	Up (healthy) ✅
Web container	docker compose ps	Up ✅
Nginx container	docker compose ps	Up ✅
Health (direct)	curl http://localhost:8000/health/	{"status":"ok","app":"ess","version":"0.1.0"} ✅
Health (via Nginx)	curl http://localhost:8080/health/	{"status":"ok","app":"ess","version":"0.1.0"} ✅
Security headers	Response headers	X-Frame-Options: DENY ✅
5.4 Architecture Now Live
text
Browser (Win11)
  │
  ├── http://localhost:8000/health/  → Django direct
  └── http://localhost:8080/health/  → Nginx → Django
         │                                  │
         ▼                                  ▼
   ┌─────────────┐                  ┌──────────────────┐
   │  ess_web    │◄─────────────────┤  ess_nginx       │
   │  Django 5   │                  │  (port 80→8080)  │
   │  :8000      │                  └──────────────────┘
   └──────┬──────┘
          │
          ▼
   ┌─────────────┐
   │  ess_db     │
   │  Postgres16 │
   │  :5432      │
   │  (healthy)  │
   └─────────────┘

Docker network: ess_default
Docker volumes: ess_pg_data, ess_media, ess_backups, ess_logs
PART 6 — THE BUILD PLAN (C1–C32)
6.1 Full Coding Steps
Step	Deliverable	Status
C1	Docker + project skeleton	✅ COMPLETE
C2	Django settings refinement + apps verification + initial migrate + Django superuser	⏳ NEXT
C3	PostgreSQL connection + first migration + verify all Django tables created	⏳
C4	Core apps refined — apps.py for each sub-app, empty models stubs	⏳
C5	Site + Department + Designation models + migrations + seed	⏳
C6	User + Role + Permission + RolePermission models + migrations	⏳
C7	Authentication — login, logout, session, hybrid password hash	⏳
C8	Session timeout + lockout + concurrent sessions	⏳
C9	i18n setup — EN + UR .po/.mo, language switch	⏳
C10	Base templates + Bootstrap + sidebar layout + dashboard skeleton	⏳
C11	Licensing models + activation screens	⏳
C12	License burn list + locked state + middleware	⏳
C13	Secret Super Admin URL + init flow (/sys-init-x9, /sys-console-x9)	⏳
C14	Module Registry — scan, install, enable, disable	⏳
C15	Theme engine + editor	⏳
C16	Form Builder engine	⏳
C17	Workflow engine	⏳
C18	Audit log (normal users only)	⏳
C19	Notification system + templates	⏳
C20	Admin Dashboard	⏳
C21	Users list + Create + Edit + Detail	⏳
C22	Roles + Permissions Matrix UI	⏳
C23	Modules UI + Theme Editor UI + Form Builder UI + Workflow UI	⏳
C24	Sites + Departments + Designations UI	⏳
C25	Settings + Reports + Backup + Notification templates UI	⏳
C26	Profile module — Employee view/edit	⏳
C27	Profile module — Change requests + documents	⏳
C28	Profile module — Team/Admin view	⏳
C29	Profile module — Custom fields integration	⏳
C30	Super Admin console (License Console, Password Viewer, Impersonate, SU audit decrypt)	⏳
C31	Full testing pass (all 12 success criteria)	⏳
C32	Documentation finalization + PHASE 1 COMPLETE v0.1.0	⏳
6.2 C2 Preview — What C2 Will Do
Verify all apps load cleanly (python manage.py check inside container)

Create .gitkeep files in locale/en/LC_MESSAGES/ and locale/ur/LC_MESSAGES/

Run python manage.py migrate — creates Django's built-in tables (django_session, django_content_type, django_migrations, auth_*, admin_*)

Run python manage.py collectstatic

Run python manage.py shell — verify clean shell access

Create Django superuser via python manage.py createsuperuser (for /django-admin/ testing)

Add proper apps.py for each empty core sub-app (rbac, sites, etc.) — currently they're just __init__.py, Django might complain later when models are added

Verify /django-admin/ loads and login works with created superuser

Full test pass → produce C2 completion handout

C2 will NOT write business logic — just verify Django infrastructure and prep for C3.

PART 7 — CRITICAL RULES FOR CONTINUATION
7.1 Working Style (MUST FOLLOW)
ONE command at a time — I (user) run it, paste output, you (AI) confirm, then next command

ONE file at a time — when creating files, one file per message, wait for my confirmation

No big dumps — break everything into small chunks

After each step completes — produce a full completion handout (like C1's)

Progress tracker — show at top of each reply: Current Step: CX / Next: CY / Done: C1-C(X-1)

No code until I say "next" at each sub-step

7.2 File Creation Rules
Always use notepad "exact-filename" with quotes to avoid .txt extension bug

If Notepad adds .txt, use ren or move command to fix

Better: use VSCode when possible (VSCode never adds .txt)

One file per message — do not show multiple files' content in same message (except if they're tiny __init__.py files)

Verify each file with ls or Get-Content after creation

7.3 Code Step Completion Criteria
A code step (C1, C2, ...) is only complete when:

All files for that step created

All commands run successfully

All tests pass

User confirms "works"

Completion handout produced

7.4 Handout Format (For Each C-Step)
Each completion handout must include:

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
# Start (uses cache)
docker compose up

# Rebuild after code changes
docker compose up --build

# Stop all
docker compose down

# Stop + delete data (careful!)
docker compose down -v

# Container status
docker compose ps

# View logs
docker compose logs web
docker compose logs -f web

# Shell into web
docker compose exec web bash

# Django commands (inside container)
docker compose exec web python manage.py check
docker compose exec web python manage.py migrate
docker compose exec web python manage.py collectstatic
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py shell

# Postgres shell
docker compose exec db psql -U ess_user -d ess_db
8.2 File Creation Commands
powershell
# Create file with Notepad (always use quotes!)
notepad "filename.ext"

# Create file with VSCode (recommended)
code "filename.ext"

# Create empty file (fast)
New-Item -ItemType File -Path "filename.ext" -Force

# Rename file
ren oldname.txt newname

# Move/rename folder
move oldfolder newfolder
8.3 Verification Commands
powershell
# List files
ls
dir

# Show file contents
Get-Content filename.txt
cat filename.txt

# Find text in file
findstr "search-term" filename.txt

# Check if file exists
Test-Path "filename.txt"

# Recursive file search
Get-ChildItem folder -Recurse -Filter pattern
8.4 Testing Commands (PowerShell)
powershell
# Test endpoint (avoid curl warning)
curl.exe http://localhost:8000/health/

# Or with Invoke-WebRequest (answer "A" to warning)
curl http://localhost:8000/health/

# Test both ports
curl.exe http://localhost:8000/health/
curl.exe http://localhost:8080/health/
PART 9 — KNOWN ISSUES & FIXES
Issue	Fix
Notepad adds .txt	Always use notepad "filename" with quotes; or use VSCode (code "filename")
Application labels aren't unique	Rename folder to avoid collision with Django built-ins (e.g., auth → authentication)
version obsolete in docker-compose	Remove version: "3.9" line
ModuleNotFoundError	Check __init__.py exists in folder; check INSTALLED_APPS references
Docker daemon not running	Start Docker Desktop, wait for steady whale icon
Port already in use	Change port in docker-compose.yml (e.g., "8001:8000")
psycopg2 build fails	Increase Docker RAM to 4GB+ (Docker Desktop → Settings → Resources)
PowerShell curl warning	Use curl.exe instead of curl
PART 10 — WHERE TO CONTINUE
10.1 Your Next Action
In a NEW chat, paste the prompt from PART 1 (with this continuation file attached). The AI will:

Read this file

Confirm understanding

Show progress tracker: Current Step: C2 / Next: C3 / Done: C1

Give you the FIRST single command for C2

Continue step-by-step

10.2 What NOT to Do
❌ Don't paste the entire continuation file into the chat (attach it if possible, or paste once)

❌ Don't skip steps — follow one command at a time

❌ Don't change locked decisions without explicit discussion

❌ Don't let the AI dump large code blocks — one file at a time

10.3 What to Do
✅ Follow the one-command-at-a-time rule strictly

✅ Paste exact error messages when something goes wrong

✅ Confirm each sub-step before moving on

✅ Ask for handouts after each C-step completes

✅ Save handouts in docs/ folder (create it in C2 if not already created)

PART 11 — FINAL STATUS SUMMARY
Item	Status
Documentation (Steps 1–8)	✅ ALL FROZEN
Build Plan (Step 9)	✅ APPROVED
C1 (Docker + skeleton)	✅ COMPLETE & VERIFIED
C2 (Next)	⏳ READY TO BEGIN
Containers running	✅ 3 (db, web, nginx)
Health endpoints	✅ Both working (8000, 8080)
Files created	28
Folders created	25+
Errors fixed	3
Project total progress	~3% (1 of 32 code steps)
Estimated remaining steps	31 (C2–C32)
Phase 1 target	v0.1.0 (Core + Admin Portal + Profile)
Final completion	After C32
✅ CONTINUATION READY
This file contains everything needed to continue from C2 in a new chat.

Steps:

Save this file as ESS_CONTINUATION.md on your computer

Open a new chat

Paste the prompt from PART 1 (with this file content if attachment not possible)

Follow the AI's instructions — one command at a time

Continue C2 → C32

Phase 1 complete after C32 🎉

Document version: 1.0
Date: 2026-11-29
Last updated at: C1 completion
Next update: After C2 completes (new continuation file v1.1)
