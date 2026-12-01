Save Instructions (Terminal-Only — Safe Here-String, No -replace)
Run this from C:\projects\ess. The content is long (~700 lines), so we use the literal here-string pattern (per Part 8.5 — no backticks, no -replace).

Step 1 — Create the file with an empty here-string first:

powershell
New-Item -ItemType File -Path "ESS_CONTINUATION3.md" -Force
Step 2 — Open in Notepad or VSCode to paste the content:

powershell
code "ESS_CONTINUATION3.md"
(If VSCode isn't available: notepad "ESS_CONTINUATION3.md" — the quotes prevent .txt extension.)

Step 3 — Copy the full content below (between the ═══ markers), paste into the file, save.

Step 4 — Verify line count:

powershell
Get-Content "ESS_CONTINUATION3.md" | Measure-Object -Line
Step 5 — Commit and push:

powershell
git add ESS_CONTINUATION3.md
git commit -m "C6 complete: continuation file v4.0 (post-C6, ready for C7)"
git push origin main
Step 6 — Verify it landed:

powershell
git log --oneline -1
File Content — Copy Everything Between the ═══ Markers
text
═══════════════════════════════════════════════════════════════
BEGIN FILE CONTENT
═══════════════════════════════════════════════════════════════

# ESS_CONTINUATION3.md

## Version 4.0 — Post-C6 — Ready for C7

Document version: 4.0
Date: 2026-12-01
Last updated at: C6 completion
Next update: After C7 completes (v4.1)
Project progress: 6 of 32 code steps (~18.8%)

---

## PART 1 — THE PROMPT FOR NEW CHAT

Copy and paste this exact prompt to the new chat:

PROMPT START

Hi, I am continuing the ESS Enterprise Portal project from a previous chat that reached its limit. The complete continuation file is on my GitHub repo.

Please READ THE FILE COMPLETELY FIRST before doing anything else:

https://github.com/anmolbakthstudent/ESS/blob/main/ESS_CONTINUATION3.md

If that URL fails to fetch, tell me immediately — I will paste the raw content or give you a raw.githubusercontent.com URL instead. Do not guess or proceed without reading the file.

After reading, confirm:
- You have read ESS_CONTINUATION3.md (v4.0 — Post-C6) completely
- You understand C1–C6 are COMPLETE & VERIFIED
- You will START EXACTLY FROM C7 and will NOT redo C1–C6

Then show the progress tracker at the top of your reply:
Current Step: C7 / Next Step: C8 / Completed: C1, C2, C3, C4, C5, C6

Then present the C7 plan (Authentication — login, logout, session, hybrid password hash) for my approval, INCLUDING the hybrid AES-256 decision point (defer vs. implement in C7 vs. sub-step). After I approve, give me the FIRST single command for C7.

CRITICAL PROJECT RULES (summary — full detail in the continuation file):
- No code without my explicit confirmation at each step.
- One small step at a time — ONE command or ONE file at a time. I run it, paste output, you confirm, then next.
- Do NOT dump large files — break into one file per message.
- TERMINAL-ONLY workflow (no VSCode line-count checks — they caused confusion in C5). Use Get-Content / Select-String for verification.
- For programmatic file edits, use the SAFE LINE-ARRAY approach (Get-Content -> array ops -> Set-Content) or literal here-strings (@'...'@). NEVER use -replace with backtick-r-backtick-n escapes (that bug corrupted a file in C3).
- After each step (C7, C8, ...) completes — produce a full completion handout (Part 7.4 format).
- Track progress at top of EACH reply: Current Step: CX / Next Step: CY / Completed: C1..C(X-1)
- All 8 documentation steps (Steps 1–8) are FROZEN. Do NOT change any decisions without my explicit approval.
- Current folder: C:\projects\ess. Terminal: Windows Terminal (PowerShell default). Win11. Docker containers: ess_db (healthy), ess_web, ess_nginx.
- Do NOT redo C1–C6. Do NOT re-verify C1–C6 unless I specifically ask.

I need you to START EXACTLY FROM C7. Confirm you've read the file, then present the C7 plan for my approval.

PROMPT END

---

## PART 2 — PROJECT SUMMARY

### 2.1 What This Project Is

ESS Enterprise Portal — a modular, role-based Employee Self-Service portal for a company with 4 sites (HO, Factory, Warehouse, Lab) and ~300 employees. Built for offline-first deployment, with a stealth Super Admin layer, licensed in your name.

| Item | Value |
| :--- | :--- |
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
| :--- | :--- |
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
| :--- | :--- |
| Steps 1–8 (Documentation) | ✅ ALL FROZEN |
| Step 9 (Build Plan, C1–C32) | ✅ APPROVED |
| C1 — Docker + project skeleton | ✅ COMPLETE & VERIFIED |
| C2 — Django settings + apps verification + migrate + superuser | ✅ COMPLETE & VERIFIED |
| C3 — PostgreSQL connection hardened + first migration | ✅ COMPLETE & VERIFIED |
| C4 — Core apps refined (apps.py + models.py stubs) | ✅ COMPLETE & VERIFIED |
| C5 — Site + Department + Designation models + migrations + seed | ✅ COMPLETE & VERIFIED |
| C6 — User + Role + Permission + RolePermission models + migrations | ✅ COMPLETE & VERIFIED |
| C7 — Authentication: login, logout, session, hybrid password hash | ⏳ NEXT |
| C8–C32 | ⏳ Pending |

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
| :--- | :--- |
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

Full matrix per role × module × action. SU has all permissions; Admin has all except license.manage; HOD site-level; others scoped.

**SU Spec:**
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

## PART 4 — CURRENT FOLDER STRUCTURE (After C6)
C:\projects\ess
│
├── .env ✅ (DJANGO_SECRET_KEY placeholder — C32)
├── .env.example ✅
├── .gitignore ✅
├── Dockerfile ✅
├── docker-compose.yml ✅
├── nginx.conf ✅
├── manage.py ✅
├── README.md ✅
├── ESS_CONTINUATION.md ✅ (v2.0 — historical)
├── ESS_CONTINUATION1.md ✅ (v3.0 — historical)
├── ESS_CONTINUATION2.md ✅ (v3.0 — historical)
├── ESS_CONTINUATION3.md ✅ (this file — v4.0)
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
│ ├── base.py ✅ (C3+C4+C6 edits — CONN_MAX_AGE, AppConfigs, AUTH_USER_MODEL)
│ ├── base.py.bak ✅ (safe to delete)
│ ├── base.py.bak2 ✅ (safe to delete)
│ ├── base.py.bak3 ✅ (C6 backup — safe to delete)
│ ├── dev.py ✅
│ └── prod.py ✅
│
├── core/
│ ├── init.py ✅
│ ├── apps.py ✅ (CoreConfig)
│ ├── authentication/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅
│ │ ├── models.py ✅ (C6 — custom User, 12 ESS fields)
│ │ ├── admin.py ✅ (C6 — UserAdmin with ESS fieldsets)
│ │ ├── migrations/
│ │ │ ├── init.py ✅ (C6)
│ │ │ └── 0001_initial.py ✅ (C6)
│ │ ├── views.py ⏳ (C7 — login, logout)
│ │ ├── forms.py ⏳ (C7 — LoginForm)
│ │ └── urls.py ⏳ (C7)
│ ├── rbac/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅
│ │ ├── models.py ✅ (C6 — Role, Permission, RolePermission, UserRole)
│ │ ├── admin.py ✅ (C6 — 4 registrations)
│ │ └── migrations/
│ │ ├── init.py ✅ (C6)
│ │ └── 0001_initial.py ✅ (C6)
│ ├── sites/
│ │ ├── init.py ✅
│ │ ├── apps.py ✅
│ │ ├── models.py ✅ (C5 — Site, Department, Designation)
│ │ ├── admin.py ✅ (C5 — 3 registrations)
│ │ └── migrations/
│ │ ├── init.py ✅ (C5)
│ │ ├── 0001_initial.py ✅ (C5)
│ │ └── 0002_seed_sites.py ✅ (C5 — idempotent, re-ran in C6)
│ ├── theming/ ✅ (init, apps, models stub)
│ ├── forms_engine/ ✅ (init, apps, models stub)
│ ├── workflow/ ✅ (init, apps, models stub)
│ ├── licensing/ ✅ (init, apps, models stub)
│ ├── module_registry/ ✅ (init, apps, models stub)
│ ├── audit/ ✅ (init, apps, models stub)
│ ├── notifications/ ✅ (init, apps, models stub)
│ └── i18n/ ✅ (init, apps, models stub)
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
├── templates/ ✅ (empty — C7 adds authentication/login.html)
├── static/ ✅ (css/, js/, img/)
├── media/ ✅ (.gitkeep)
├── backups/ ✅ (.gitkeep)
├── logs/ ✅ (.gitkeep)
├── locale/
│ ├── en/LC_MESSAGES/.gitkeep ✅ (C2)
│ └── ur/LC_MESSAGES/.gitkeep ✅ (C2)
└── docs/ ⏳ (not created yet — C32)

text

---

## PART 5 — WHAT WAS BUILT IN C1–C6 (COMPLETE)

### 5.1 C1 — Docker + Project Skeleton (COMPLETE)

**Files created:** 28
**Key fixes:**
- Notepad added .txt to Dockerfile → renamed
- Duplicate app label auth → renamed core/auth → core/authentication
- Obsolete version: "3.9" → removed from docker-compose.yml

**Verified:**
- docker --version → 29.8.0 ✅
- docker compose version → v5.5.1 ✅
- 3 containers Up (db healthy, web, nginx) ✅
- /health/ works direct (8000) and via nginx (8080) ✅
- Security headers present ✅

### 5.2 C2 — Django Settings + Apps + Migrate + Superuser (COMPLETE)

**Files created:** 2 (.gitkeep in locale/en/LC_MESSAGES/ + locale/ur/LC_MESSAGES/)
**Commands verified:**
- manage.py check → "no issues (0 silenced)" ✅
- manage.py check --deploy → 6 expected dev warnings ✅
- migrate → 18 migrations applied (contenttypes, auth, admin, sessions) ✅
- psql \dt → 10 Django tables ✅
- collectstatic → 162 static files copied ✅
- createsuperuser → root superuser created ✅
- /django-admin/ → login successful ✅

**Superuser credentials (C2):** username root, email anmol.bakth@gmail.com (replaced in C6 with custom User).

### 5.3 C3 — PostgreSQL Connection Hardened (COMPLETE)

**Files modified:** 1 (config/settings/base.py)
**Setting added:**
"CONN_MAX_AGE": 60,
"OPTIONS": {"connect_timeout": 10,},

text
**Files created:** config/settings/base.py.bak (backup, safe to delete)

**Commands verified:**
- manage.py check → "no issues" ✅
- ORM round-trip: users: 1 ✅
- CONN_MAX_AGE live check: conn_age_secs: 60 ✅

**Lesson learned:** PowerShell -replace does NOT expand backtick-r-backtick-n escapes. Use line-array approach for all future multi-line file edits.

### 5.4 C4 — Core Apps Refined (COMPLETE)

**Files created:** 22
- 11 × apps.py (one per core sub-app: audit, authentication, forms_engine, i18n, licensing, module_registry, notifications, rbac, sites, theming, workflow)
- 11 × models.py (docstring stubs)

**Files modified:** 1 (config/settings/base.py — INSTALLED_APPS now uses explicit AppConfig refs)

**Commands verified:**
- manage.py check → "no issues" ✅
- makemigrations → "No changes detected" ✅
- /django-admin/ → still loads, root login works ✅

**Lesson learned:** Safety-gate counts must match reality exactly. The abort-without-write behavior is correct.

### 5.5 C5 — Site + Department + Designation (COMPLETE)

**Files created:** 5
- core/sites/migrations/__init__.py (0 lines)
- core/sites/models.py (110 lines — 3 models: Site, Department, Designation)
- core/sites/admin.py (31 lines — 3 × @admin.register)
- core/sites/migrations/0001_initial.py (~90 lines — auto-generated)
- core/sites/migrations/0002_seed_sites.py (~40 lines — data migration, idempotent via get_or_create)

**Files modified:** 1 (core/sites/models.py — C4 stub → real models)

**Key fixes:**
- Docker daemon was down (Linux engine pipe missing) → wsl --shutdown + manual Docker Desktop restart. No data loss.

**Verified:**
- manage.py check → no issues ✅
- makemigrations sites → 0001_initial (3 models + 2 constraints) ✅
- migrate 0001 → "Applying sites.0001_initial... OK" ✅
- psql \dt → 13 tables (10 Django + 3 sites_*) ✅
- migrate 0002 → "Applying sites.0002_seed_sites... OK" ✅
- ORM Site.objects.count() → 4 (FAC, HO, LAB, WH) ✅
- Idempotency: before=4 after=4 same=True ✅
- Admin registry: Site, Department, Designation registered ✅
- Browser: Sites=4, Departments=0, Designations=0, no errors ✅

**Seed data (permanent, re-runnable):**

| code | name | site_type | employee_prefix |
| :--- | :--- | :--- | :--- |
| HO | Head Office | HO | HO |
| FAC | Factory | FAC | FAC |
| WH | Warehouse | WH | WH |
| LAB | Laboratory | LAB | LAB |

### 5.6 C6 — User + Role + Permission + RolePermission (COMPLETE)

**AUTH_USER_MODEL Strategy:** Option A (drop DB, fresh migrate with custom User) — APPROVED & EXECUTED.

**Files created:** 6
- core/authentication/models.py (custom User, 12 ESS fields, extends AbstractUser)
- core/authentication/admin.py (UserAdmin with ESS Profile + Security fieldsets)
- core/rbac/models.py (Role, Permission, RolePermission, UserRole)
- core/rbac/admin.py (4 registrations)
- core/authentication/migrations/0001_initial.py (auto)
- core/rbac/migrations/0001_initial.py (auto)

**Files modified:** 1 (config/settings/base.py — added AUTH_USER_MODEL = "authentication.User" at line 57, backup base.py.bak3)

**Key fixes:** None required — Option A path was clean.

**Verified:**
- Pre-flight containers: 3 Up, db healthy ✅
- DB drop: docker compose down -v → 4 volumes removed ✅
- User model anchors: 8/8 ✅
- RBAC model anchors: 12/12 ✅
- Settings insert: AUTH_USER_MODEL at line 57 ✅
- Admin registrations: 5 @admin.register ✅
- Makemigrations (dry): 2 migrations, correct models ✅
- Makemigrations (real): files written ✅
- Migrate: all OK, no errors ✅
- DB tables: 17 total ✅
- auth_user absent: confirmed gone ✅
- Sites re-seeded: 4 rows (HO, FAC, WH, LAB) ✅
- Superuser (custom): root / login_field=root / is_superuser=True ✅
- Containers up: 3 Up, db healthy ✅
- Admin endpoint: 302 ✅
- Browser admin: login successful, 5 sections visible, root correct ✅

**DB tables after C6 (17 total):**
- Django built-ins (7): auth_group, auth_group_permissions, auth_permission, django_admin_log, django_content_type, django_migrations, django_session
- authentication (3): authentication_user, authentication_user_groups, authentication_user_user_permissions
- rbac (4): rbac_role, rbac_permission, rbac_role_permission, rbac_user_role
- sites (3): sites_site (4 rows), sites_department (0), sites_designation (0)

**Custom User fields (12):**
login_field, site, employee_id, phone, failed_attempts, is_locked, locked_until, must_change_password, language, deleted_at (plus inherited AbstractUser fields: username, password, email, first_name, last_name, is_active, is_staff, is_superuser, date_joined, last_login)

**RBAC model highlights:**
- Role: name (U), scope (global/site/department/team/self), is_system, is_active, deleted_at
- Permission: module, action, label; unique (module, action)
- RolePermission: role FK, permission FK, is_allowed; unique (role, permission)
- UserRole: user FK (settings.AUTH_USER_MODEL), role FK, site FK (nullable for global roles); unique (user, role, site)

---

## PART 6 — THE BUILD PLAN (C1–C32)

### 6.1 Full Coding Steps

| Step | Deliverable | Status |
| :--- | :--- | :--- |
| C1 | Docker + project skeleton | ✅ COMPLETE |
| C2 | Django settings + apps verification + initial migrate + superuser | ✅ COMPLETE |
| C3 | PostgreSQL connection hardened + first migration | ✅ COMPLETE |
| C4 | Core apps refined — apps.py + models.py stubs | ✅ COMPLETE |
| C5 | Site + Department + Designation models + migrations + seed | ✅ COMPLETE |
| C6 | User + Role + Permission + RolePermission models + migrations | ✅ COMPLETE |
| C7 | Authentication — login, logout, session, hybrid password hash | ⏳ NEXT |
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

### 6.2 C7 Preview — What C7 Will Do (High Level)

**Deliverables:**

1. **core/authentication/forms.py** — `LoginForm`
   - Field: `login_field` (CharField) — accepts username / email / employee ID (configurable per Step 3 Topic A-1)
   - Field: `password` (CharField, widget=PasswordInput)
   - Field: `remember_me` (BooleanField, optional — "Stay signed in" per A-6)
   - Clean method: look up User by `login_field`, verify password via `check_password`, handle lockout (increment `failed_attempts` on fail; if >= 3, set `is_locked=True` — full C8 logic, but the hooks land here)

2. **core/authentication/views.py** — `LoginView`, `LogoutView`
   - `LoginView` (GET/POST): render form, authenticate, create session, redirect to dashboard
   - `LogoutView`: flush session, redirect to login
   - On successful login: reset `failed_attempts=0`, update `last_login_at`, `last_login_ip`

3. **core/authentication/urls.py** — 2 routes
   - `/login/` → `LoginView`
   - `/logout/` → `LogoutView`

4. **config/urls.py** — wire in authentication URLs + set LOGIN_URL / LOGIN_REDIRECT_URL / LOGOUT_REDIRECT_URL

5. **templates/authentication/login.html** — minimal Bootstrap login page (full UI in C10)
   - Login field, password field, remember-me checkbox, submit button
   - Error display area

6. **settings additions** (in base.py):
   - `LOGIN_URL = "/login/"`
   - `LOGIN_REDIRECT_URL = "/dashboard/"`
   - `LOGOUT_REDIRECT_URL = "/login/"`
   - `SESSION_COOKIE_AGE = 900` (15 min — per Step 3 Topic A-5)
   - `SESSION_SAVE_EVERY_REQUEST = True` (extends cookie on activity)
   - `SESSION_EXPIRE_AT_BROWSER_CLOSE = True` (default; remember-me extends it)

7. **Hybrid AES-256 password hash — DECISION POINT:**
   - **Option A (recommended for C7):** Use Django's default PBKDF2 (secure, standard, already working). Implement AES-256 layer in a **separate C-step** (or defer to C30 SU console, which is where "SU can decrypt" actually matters).
   - **Option B:** Implement hybrid AES-256 in C7 — store both a PBKDF2 hash (for auth) and an AES-256-encrypted copy (for SU decrypt). More complex; adds a custom password hasher class + AES key management. Risk: if the AES key is in `.env`, offline deployment needs key provisioning.
   - **Option C:** Defer entirely to Phase 2 (flag as known deviation — violates frozen Step 3 A-4).
   - **This decision MUST be approved before any C7 code is written.**

8. **Verification:**
   - `manage.py check` → no issues
   - `makemigrations authentication` → no changes (no new models in C7)
   - Browser: `/login/` loads, `root` login works, redirects to `/dashboard/` (which will 404 until C10 — that's expected; we can stub a placeholder)
   - Failed login increments `failed_attempts` in DB (verify via shell)
   - Logout flushes session, redirects to `/login/`

**C7 will NOT do:**
- No session timeout enforcement middleware (C8)
- No concurrent-session limit (C8)
- No i18n (C9)
- No full UI (C10)
- No dashboard view (C10 — C7 just redirects to a placeholder or 404)
- No SU console (C30)

---

## PART 7 — CRITICAL RULES FOR CONTINUATION

### 7.1 Working Style (MUST FOLLOW)

- ONE command at a time — user runs, pastes output, AI confirms, then next.
- ONE file at a time — break into small chunks.
- No big dumps — no large code blocks in a single message.
- After each step completes — produce a full completion handout.
- Progress tracker at top of EACH reply: `Current Step: CX / Next Step: CY / Done: C1–C(X-1)`
- No code until user says "next" at each sub-step.

### 7.2 Terminal-Only Workflow

- Do NOT reference VSCode line counts — they mismatched `Measure-Object -Line` in C5 and caused confusion.
- Verify files with `Select-String` (pattern anchors) and `Get-Content`.

- For writing multi-line files: use literal here-strings `@'...'@` with `Set-Content -Encoding UTF8`, OR the line-array pattern (`Get-Content → array ops → Set-Content`).
- NEVER use `-replace` with backtick escapes (C3 corruption lesson).

### 7.3 Code Step Completion Criteria

A code step is complete when:
- All files for that step created
- All commands run successfully
- All tests pass
- User confirms "works"
- Completion handout produced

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
- AUTH_USER_MODEL = "authentication.User" (set in C6)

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
8.2 Django Commands (inside container)
powershell
docker compose exec web python manage.py check
docker compose exec web python manage.py makemigrations
docker compose exec web python manage.py migrate
docker compose exec web python manage.py collectstatic
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py shell
docker compose exec web python manage.py shell -c "print(...)"
8.3 Postgres Shell
powershell
docker compose exec db psql -U ess_user -d ess_db
docker compose exec db psql -U ess_user -d ess_db -c "\dt"
docker compose exec db psql -U ess_user -d ess_db -c "SELECT * FROM sites_site;"
docker compose exec db psql -U ess_user -d ess_db -c "SELECT login_field, is_superuser FROM authentication_user;"
8.4 File Operations (Terminal-Only)
powershell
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
8.5 Safe File-Write Pattern (C3 + C5 + C6 lessons)
Option 1 — Literal here-string (for whole-file writes):

powershell
$content = @'
...full file content...
'@
Set-Content -Path "path\to\file" -Value $content -Encoding UTF8
Option 2 — Line-array (for in-place edits):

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
NEVER:

-replace with backtick-r-backtick-n escapes

VSCode line-count comparisons (confusing, unreliable)

8.6 Test Endpoints
powershell
curl.exe http://localhost:8000/health/
curl.exe http://localhost:8080/health/
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8000/django-admin/
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8000/login/
PART 9 — KNOWN ISSUES & FIXES
Issue	Fix
Notepad adds .txt	Use New-Item / Set-Content directly
Application labels aren't unique	Rename folder (auth → authentication)
version obsolete in docker-compose	Remove version: line
ModuleNotFoundError	Check init.py exists; check INSTALLED_APPS
Docker daemon not running	Run wsl --shutdown, quit + restart Docker Desktop
Docker Linux engine pipe missing	Same as above; wait for steady whale icon
Port already in use	Change port in docker-compose.yml
psycopg2 build fails	Increase Docker RAM to 4GB+
PowerShell curl warning	Use curl.exe instead of curl
PowerShell -replace writes literal escapes	Use line-array or here-string (8.5)
Measure-Object -Line mismatch	Use Select-String for verification; don't trust line counts
Safety-gate count wrong → abort	Count carefully; abort is safe, file unchanged
createsuperuser won't prompt for login_field	Use shell -c with create_superuser(login_field=...) (C6 lesson)
AUTH_USER_MODEL swap with existing auth_user	Drop DB (down -v), migrate fresh (C6 Option A)
PART 10 — WHERE TO CONTINUE
10.1 Your Next Action
Save this file as ESS_CONTINUATION3.md in C:\projects\ess

Commit and push to GitHub

Open a new chat

Paste the PROMPT from PART 1 (with the GitHub URL to ESS_CONTINUATION3.md)

AI reads it, confirms, shows progress tracker (Current Step: C7 / Next: C8 / Completed: C1–C6)

AI presents C7 plan (including the hybrid AES-256 decision point)

After you approve — AI gives the FIRST single command for C7

10.2 What NOT to Do
Don't paste the entire continuation file into the chat

Don't skip steps — follow one command at a time

Don't change locked decisions without explicit discussion

Don't let the AI dump large code blocks — one file at a time

Don't redo C1–C6 (they're done and verified)

Don't use -replace for multi-line edits (see 8.5)

Don't rely on VSCode line counts (see 7.2)

Don't re-create auth_user — custom User is live (C6)

10.3 What to Do
Follow the one-command-at-a-time rule strictly

Paste exact error messages when something goes wrong

Confirm each sub-step before moving on

Ask for handouts after each C-step completes

Explicitly approve any destructive action (e.g. C6 AUTH_USER_MODEL Option A = drop DB) before it is executed

Explicitly approve the hybrid AES-256 decision in C7 before any password-related code is written

PART 11 — FINAL STATUS SUMMARY
Item	Status
Documentation (Steps 1–8)	✅ ALL FROZEN
Build Plan (Step 9)	✅ APPROVED
C1 — Docker + skeleton	✅ COMPLETE & VERIFIED
C2 — Settings + migrate + superuser	✅ COMPLETE & VERIFIED
C3 — PostgreSQL hardened	✅ COMPLETE & VERIFIED
C4 — Apps refined	✅ COMPLETE & VERIFIED
C5 — Sites/Depts/Designations	✅ COMPLETE & VERIFIED
C6 — User/Role/Permission/RolePermission	✅ COMPLETE & VERIFIED
C7 — Authentication (login/logout/session)	⏳ READY TO BEGIN (needs hybrid AES-256 decision)
Containers running	✅ 3 (db healthy, web, nginx)
Health endpoints	✅ Both working (8000, 8080)
Django admin	✅ Loads, root login works, 5 new sections
DB tables	17 (7 Django + 3 authentication + 4 rbac + 3 sites)
Files created (total)	63 (28 C1 + 2 C2 + 22 C4 + 5 C5 + 6 C6)
Folders created	26+
Errors fixed (total)	7 (added Docker daemon fix)
Project progress	~18.8% (6 of 32 code steps)
Estimated remaining steps	26 (C7–C32)
Phase 1 target	v0.1.0 (Core + Admin Portal + Profile)
Final completion	After C32
CONTINUATION READY
This file contains everything needed to continue from C7 in a new chat.

Steps:

Save this file as ESS_CONTINUATION3.md (overwrite if exists)

Commit and push to GitHub

Open a new chat

Paste the prompt from PART 1 (with the GitHub URL)

Follow AI instructions — one command at a time

Continue C7 → C32

Phase 1 complete after C32

Document version: 4.0
Date: 2026-12-01
Last updated at: C6 completion
Next update: After C7 completes (v4.1)

═══════════════════════════════════════════════════════════════
END FILE CONTENT
═══════════════════════════════════════════════════════════════

text

---

## After Saving — Verify and Push

**Step 1 — Verify line count:**

```powershell
Get-Content "ESS_CONTINUATION3.md" | Measure-Object -Line
Expected: ~950–1000 lines (cross-check with Select-String on a few anchors like ^## PART 1, ^## PART 6, ^## PART 11).

Step 2 — Verify key anchors:

powershell
Select-String -Path "ESS_CONTINUATION3.md" -Pattern "^## PART|^Version 4.0|^Current Step:|C6 — User"
Step 3 — Commit and push:

powershell
git add ESS_CONTINUATION3.md
git commit -m "C6 complete: continuation file v4.0 (post-C6, ready for C7)"
git push origin main
Step 4 — Confirm it landed:

powershell
git log --oneline -1
Progress Tracker (This Chat)
Current Step: C6 ✅ COMPLETE

Next Step: C7 (to begin in NEW chat with v4.0 continuation file)

Completed: C1, C2, C3, C4, C5, C6

Save the file, commit, push, open a new chat, paste the PART 1 prompt, and you'll be back in C7 within one message. 🎯
