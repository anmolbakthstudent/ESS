# ESS
Employee Self Service project
📘 ESS ENTERPRISE PORTAL — CONSOLIDATED HANDOUT (STEPS 1–8)
Version: 3.0 FINAL CONSOLIDATED
Date: 2026-11-28
Status: ✅ ALL STEPS 1–8 APPROVED & FROZEN
Purpose: Single consolidated reference of everything approved in Steps 1 through 8.

📑 TABLE OF CONTENTS
Step 1 — Vision & Initial Requirements

Step 2 — Tech Stack, Folder Structure, Licensing (Draft)

Step 3 — Project Charter + Topics A–Z (All Decisions)

Step 4 — Requirements Specification (Screens & Fields)

Step 5 — Data Model / ERD (All Tables)

Step 6 — RBAC Matrix + Super Admin Spec

Step 7 — Module Registry, Theme, Form Builder, Workflow Specs

Step 8 — Licensing Engine Spec

Master Decision Registry (quick reference)

STEP 1 — VISION & INITIAL REQUIREMENTS
1.1 Project Identity
Item	Value
Project	ESS Enterprise Portal
Codename	ess
Root	C:\projects\ess
Owner / Sole Developer	[Your Name]
License	In your name — no use without license
1.2 Organization
4 sites: HO (25–35), Factory (125–150), WH (10–15), Lab (50–60)

Total users: ~250–300

Mode: Offline-first

Deployment path: Win11 → Linux Mint → Cloud

1.3 Vision
Build the machine first. Then plug in modules one by one.

Machine = Core engine + Admin Portal

First module = Profile

Future modules added via Admin UI without code change

Changing one module never affects another

1.4 Core Features Requested
Admin Portal (users, modules, roles, themes, rights)

Module Standard Features (Profile & Onboarding)

Time & Attendance (Phase 2)

Leave Management (Phase 2)

Payroll & Benefits (Phase 2)

Company & Support (Phase 2)

1.5 Working Style
Step-by-step

One step at a time

Confirm before proceeding

No code until documentation complete

STEP 2 — TECH STACK, FOLDER STRUCTURE, LICENSING (DRAFT)
2.1 Tech Stack (Locked)
Layer	Choice
Backend	Django 5.x + Django REST Framework
DB	PostgreSQL 16 (Docker)
Frontend	Django Templates + Bootstrap 5 + HTMX + Alpine.js
i18n	Django i18n — English native + Urdu full toggle
Auth	Django auth + custom RBAC
Workflow	Custom reusable approval engine
Containers	Docker Compose (web, db, nginx)
Dev env	Win11 + Python 3.12 + VSCode + Terminal + Docker
Version control	Git + private GitHub ess-portal
2.2 Folder Structure (Locked)
text
C:\projects\ess\
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── docs/                       ← all design docs
│   ├── 00-FINAL-HANDOUT.md
│   ├── 01-project-charter.md
│   ├── 02-requirements.md
│   ├── 03-data-model.md
│   ├── 04-rbac-matrix.md
│   ├── 05-super-admin-spec.md
│   ├── 06-module-registry-spec.md
│   ├── 07-theming-formbuilder-workflow.md
│   ├── 08-licensing-engine-spec.md
│   ├── 09-build-plan.md
│   └── 99-phase2-backlog.md
├── config/
│   ├── settings/{base,dev,prod}.py
│   ├── urls.py
│   └── wsgi.py
├── core/
│   ├── auth/  rbac/  sites/  theming/
│   ├── forms_engine/  workflow/  licensing/
│   ├── module_registry/  audit/  i18n/  notifications/
├── modules/
│   ├── admin_portal/          (Phase 1)
│   ├── profile/               (Phase 1)
│   ├── leave/  attendance/  payroll/  company_support/  (Phase 2)
├── static/  templates/  media/  backups/  logs/
└── locale/{en,ur}/
2.3 Module Folder Rule (Strict)
Each modules/<name>/ contains ONLY:

models/ (prefixed tables)

views/

templates/

theme.json

permissions.py

module_config.py (self-registration)

urls.py

forms_engine_hooks.py

No cross-module imports.

2.4 Licensing (Draft — Finalized in Step 8)
Type	Duration	Identifier	Limit
Trial	7 days	Phone only	3 different phones, each used once
Monthly	30 days	Email only	2 different emails, each used once
Permanent	365 days	Phone + Email	Renewable with same pair
2.5 Multi-Site Design (Locked)
Every employee/record carries site field

Per-site role scoping

HO HOD can see all sites

Others see own site only

Super Admin sees all (stealth)

2.6 Build Order for Phase 1
Core (engine)

Admin Portal (first module)

Profile (proof of machine)

Rest of modules later via Admin UI

STEP 3 — PROJECT CHARTER + TOPICS A–Z
3.1 Project Charter (Locked)
All 12 success criteria defined

All constraints recorded

All risks identified with mitigation

Phase 1 scope: Core + Admin Portal + Profile only

3.2 Topics A–Z — All Locked
A — Authentication
#	Decision
A-1	Login field configurable by Admin (username / email / employee ID / custom)
A-2	Password policy set by Admin; user can change anytime
A-3	No one sees password text except Super Admin
A-4	Hybrid AES-256 encryption; key in root-SSH file; decrypt only via SU secret URL
A-5	Session timeout 15 minutes
A-6	"Stay signed in" checkbox (extends cookie, not inactivity)
A-7	Admin generates new password (shown once, hidden forever); user must change next login
A-8	Self-service email reset only in online mode
A-9	2FA not in Phase 1
A-10	3 failed attempts → account locked → Admin/SU unlocks
A-11	Max 2 concurrent sessions
A-12	Admin cannot see user-created data (privacy-first)
A-13	Super Admin sees everything silently
B — Employee Data Model
B-1: Core fields: Personal (name, father's name, CNIC, DOB, gender, marital, blood group, nationality, photo); Contact (phones, emails, addresses, emergency); Official (ID, site, dept, designation, reporting, joining date, type, shift, status); Bank (name, branch, title, account, IBAN, salary); Documents (CNIC, degrees, experience, contract, medical, police, photo, custom)

B-2: Site-specific extra fields via Form Builder

B-3: Edit rules — Contact/emergency/photo (direct); Personal/Bank (request → approval); Official (Admin only); Salary (Admin/HOD only, hidden from employee); Employee ID (Admin only, immutable)

B-4: Docs: 5 MB max, PDF/JPG/PNG, max 10/employee, employee deletes only before approval

B-5: Custom fields via Form Builder — yes

B-6: Employee ID auto with Admin override; per-site prefix (HO-, FAC-, WH-, LAB-)

B-7: Soft delete only — no hard delete ever

B-8: Photo optional, auto-resized

C — Role Assignment
Multi-role yes (per site)

Admin assigns (SU silently)

Time-limited roles: no in Phase 1

D — Permission Matrix
Standard actions: view_self, view_team, view_site, view_all, create, edit_own, edit_team, edit_all, accept, approve, reject, delete, export, import, configure

Format: module.action

Admin UI = checkbox grid

E — Workflow Engine
One reusable engine for all modules

Admin defines chain per module per site

Skip rules, delegation, escalation supported

In-app notifications only

F — Form Builder
18 field types (text, textarea, number, decimal, date, time, datetime, dropdown, multi_select, radio, checkbox, file, image, email, phone, cnic, iban, section_break)

Per field: label EN/UR, placeholder EN/UR, help EN/UR, required, validation, conditional

Per form: sections, drag-drop order, preview, version history, rollback

G — Theme Editor
Per-module theme.json

Colors, fonts, logo, sidebar style, layout, border radius, button style

Live preview, reset to default

H — Profile Module
Employee screens: View, Edit, Change Requests, Documents, Activity Log

Admin screens: All employees, edit, approve change requests, manage docs

I — Admin Portal Screens
Dashboard, Users, User Detail, Roles, Permissions Matrix, Modules, Module Config, Sites, Departments, Designations, Forms, Workflows, Notifications, Audit Log, License Console (SU only), Settings, Reports, Backup

J — Notifications
In-app only in Phase 1; email Phase 2; SMS Phase 3

K — Audit Log
Admin sees all normal user actions

Super Admin actions never appear

Retention: 2 years

Export: CSV

L — Backup & Restore
Manual + scheduled (daily)

Retention: 30 daily + 12 monthly

Restore with maintenance mode

SU can trigger silently

M — File Storage
Docker volume media/

Max 5 MB per file

PDF/JPG/PNG

Served via RBAC-checked view

Host LUKS on Mint for at-rest encryption

N — Security Standards
Hybrid AES-256 passwords

CSRF, XSS, SQL injection protection (Django)

HTTPS in Phase 2

Rate limiting, session security

Secrets in .env + Docker secrets

O — Urdu Translation
Django i18n .po/.mo

English = source; Urdu = translated

You provide Urdu text (no translation UI in Phase 1)

RTL for Urdu; Western numerals

Date/number locale-aware

P — Site Scoping
Role	Scope
SU/Admin	All sites
HO HOD	All sites
Site HOD	Own site
Sr. Mgr	Own site
Mgr	Own dept
Sup	Own team
Employee	Self
Q — Initial Setup
/sys-init-x9 (one-time) creates SU + first Admin + Permanent license

Then Admin creates sites, depts, designations, users

First employee → proves system

R — UI/UX Style
Sidebar + top bar layout

Bootstrap 5, blue primary (customizable)

Role-based dashboard widgets

No dark mode Phase 1

WCAG AA

Loading + empty states

S — Error Handling
Errors in UI language

Inline validation, specific messages

Logging: logs/ess.log (30-day rotation)

SU errors: /var/log/ess-su.enc

Custom 404/500

T — Testing Strategy
Unit tests (Django unittest)

Integration tests (DRF test client)

Manual testing every module

Coverage: 70% core, 50% modules

CI/CD Phase 2

U — Documentation
USER_GUIDE.md (EN + UR)

ADMIN_GUIDE.md (EN + UR)

SUPER_ADMIN_GUIDE.md (EN only)

DEPLOYMENT_GUIDE.md

LICENSING_GUIDE.md

Video walkthroughs Phase 2

V — Phase 2 Backlog
Leave, Attendance, Payroll, Company/Support, Biometric/GPS, Mobile, Cloud, Online sync, Email/SMS, 2FA, Dark mode, Virus scan, Offsite backup, Translation UI, Video docs, CI/CD, more languages, mobile self-service, advanced reports

W — Naming & Branding
System name: ESS Enterprise Portal

Tagline: "Employee Self-Service, Simplified"

Footer: "© 2026 [Organization]. Developed by [Your Name]." (locked — only SU changes)

Login branded + license screen

X — Timeline
32 coding steps across Phase 1; no timeline pressure

Y — Git & Versioning
Private GitHub ess-portal

Branches: main, dev, feature/*

Tags v0.1.0, etc.

.gitignore: .env, *.pyc, media/, backups/, logs/, *.sqlite3

Z — Support & Maintenance
You = sole developer

Complete docs for takeover

License non-transferable

No warranty (personal project)

3.3 Phase 1 Scope (Locked)
✅ In scope: Core + Admin Portal + Profile
❌ Out of scope: Leave, Attendance, Payroll, Company/Support, Mobile, Cloud, Online sync, Biometric/GPS

3.4 Success Criteria (12 items)
Docker runs on Win11

Licensing works (trial/monthly/permanent)

SU secret URL works, invisible

SU zero trace (except SSH log)

Admin manages users/roles/modules/themes

Module Registry enables/disables without redeploy

Profile works for all 4 sites

EN + UR UI toggle

RBAC enforced

New module folder → scan → appears

Docs complete

Docker portable to Mint

STEP 4 — REQUIREMENTS SPECIFICATION
4.1 Core Requirements (12 screens)
Screen	Purpose
Login (/login)	Configurable login field, 3-attempt lockout, language toggle
License Activation (/license)	Trial/Monthly/Permanent flow
Locked (/locked)	License expired state
Dashboard (/dashboard)	Role-based widgets
Language Switch	Top bar toggle EN ↔ UR
Session Timeout	15 min + 60s warning modal
Profile Menu	My Profile, Change Password, Language, Notifications, Logout
Change Password	Current + New + Confirm
Forgot Password	Email link (online only)
Notifications Center	List with filter, mark read
Secret SU URL (/sys-console-x9)	License Console, Password Viewer, Impersonate, SU Audit, System Health
Initial Setup (/sys-init-x9)	One-time SU + Admin creation
4.2 Admin Portal Screens (22 screens)
Dashboard, Users List, Create User, User Detail, Roles List, Create/Edit Role, Permissions Matrix, Modules List, Module Configuration, Theme Editor, Form Builder, Workflow Editor, Sites, Departments, Designations, Audit Log, License Status, Settings, Reports, Backup, Notification Templates, SU Console

4.3 Profile Module Screens (9 screens)
Profile View (Employee), Profile Edit (Employee), Change Requests (Employee), Documents (Employee), Team View (Supervisor), Admin All View (Admin), Change Requests Admin, Documents Admin, Custom Fields Admin

4.4 Non-Functional Requirements
Performance: <2s page load, 300 concurrent, dashboard <1s

Security: All per Topic N

Reliability: Daily backup + manual + restore

Usability: EN + UR, WCAG AA, responsive, clear errors

Maintainability: Modular, docs, tests

Portability: Docker parity

i18n: All strings translatable

4.5 Acceptance Checklist
All 40+ items across Core, Admin Portal, Profile, Non-Functional — must pass before Phase 1 release

STEP 5 — DATA MODEL / ERD
5.1 Core Tables (18)
1. site
id, code (U), name, address, phone, email, is_active, created_at, updated_at
Seed: HO, FAC, WH, LAB

2. department
id, site_id (FK), name, description, is_active
Unique: (site_id, name)

3. designation
id, name (U), grade, is_active

4. user
id, login_field (U), password_encrypted, password_changed_at, must_change_password, is_active, is_locked, failed_attempts, language, last_login_at, last_login_ip, created_by

5. role
id, name (U), description, is_system, scope
Seed: super_admin, admin, hod, sr_manager, manager, supervisor, employee

6. user_role
id, user_id (FK), role_id (FK), site_id (FK nullable)
Unique: (user_id, role_id, site_id)

7. permission
id, module, action, label
Unique: (module, action)

8. role_permission
id, role_id (FK), permission_id (FK)
Unique: (role_id, permission_id)

9. user_session
id, user_id, session_key (U), ip_address, user_agent, created_at, expires_at

10. audit_log
id, user_id, action, module, target_type, target_id, details (jsonb), ip_address, user_agent, created_at
Rule: SU never written here

11. notification
id, user_id, type, title_en, title_ur, body_en, body_ur, link, is_read, created_at

12. notification_template
id, code (U), title_en, title_ur, body_en, body_ur, enabled

13. setting
key (PK), value, group, updated_at

14. license
id, type, phone, email, activation_count, activated_at, expires_at, status, installation_fingerprint

15. license_burn_list
id, identifier_type, identifier_value, license_type, reason, burned_at
Unique: (identifier_type, identifier_value, license_type)

16. license_permanent_pair
id, phone (U), email (U), locked_at, last_renewed_at

17. module_registry
id, name (U), version, status, menu_position, description, installed_at, enabled_at, last_scanned_at

18. module_theme
id, module_name (U), theme_json (jsonb), updated_at

Also: form_definition, workflow_definition, backup_record

5.2 Profile Module Tables (7)
1. employee
id, user_id (FK U), employee_id (U), site_id, department_id, designation_id, reporting_to_id, full_name, father_name, cnic (U), dob, gender, marital_status, blood_group, nationality, photo_path, date_of_joining, employment_type, shift, status, created_by

2. employee_contact
id, employee_id (FK U), personal_phone, official_phone, personal_email, official_email, current_address, permanent_address, emergency_name, emergency_relation, emergency_phone, emergency_alt_phone

3. employee_bank
id, employee_id (FK U), bank_name, branch, account_title, account_number, iban, salary (Admin/HOD/SU only)

4. employee_document
id, employee_id, document_type, custom_label, file_path, file_size, file_type, status, rejection_reason, uploaded_at, approved_by, approved_at
Rules: 5 MB max, PDF/JPG/PNG, max 10/employee

5. employee_change_request
id, employee_id, field_name, old_value, new_value, reason, status, reviewed_by, reviewed_at, rejection_reason

6. employee_custom_field_value
id, employee_id, field_key, field_value
Unique: (employee_id, field_key)

7. employee_activity
id, employee_id, changed_by, field_name, old_value, new_value, change_type, created_at
Rule: SU changes not recorded here

5.3 Key Design Rules
SU zero trace in audit_log, employee_activity, created_by, updated_by

Module isolation: profile_* prefix on module tables

site_id on every business table

Soft delete only

File paths relative; files in Docker volume

Custom fields key-value with schema in Form Builder

5.4 Total
25 tables, ~25,000 rows, ~350 files

STEP 6 — RBAC MATRIX + SUPER ADMIN SPEC
6.1 RBAC Matrix (Key Permissions)
Permission	SU	Admin	HOD	Sr.Mgr	Mgr	Sup	Emp
profile.view_self	✅	✅	✅	✅	✅	✅	✅
profile.view_team	✅	✅	✅	✅	✅	✅	❌
profile.view_site	✅	✅	✅	✅	❌	❌	❌
profile.view_all	✅	✅	HO only	❌	❌	❌	❌
profile.edit_own	✅	✅	✅	✅	✅	✅	✅
profile.edit_team	✅	✅	✅	✅	✅	❌	❌
profile.edit_all	✅	✅	❌	❌	❌	❌	❌
profile.approve_changes	✅	✅	✅	❌	❌	❌	❌
profile.approve_documents	✅	✅	✅	❌	❌	❌	❌
admin.dashboard.view	✅	✅	❌	❌	❌	❌	❌
admin.users.*	✅	✅	❌	❌	❌	❌	❌
admin.roles.*	✅	✅	❌	❌	❌	❌	❌
admin.permissions.edit	✅	✅	❌	❌	❌	❌	❌
admin.modules.*	✅	✅	❌	❌	❌	❌	❌
admin.sites.*	✅	✅	❌	❌	❌	❌	❌
admin.audit.view	✅	✅	❌	❌	❌	❌	❌
admin.settings.edit	✅	✅	❌	❌	❌	❌	❌
admin.backup.*	✅	✅	❌	❌	❌	❌	❌
admin.license.view	✅	Limited	❌	❌	❌	❌	❌
admin.license.manage	✅	❌	❌	❌	❌	❌	❌
6.2 Super Admin Spec
Rule	Detail
Access	Secret URL only (/sys-console-x9)
Zero trace	No DB, no UI, no audit, no logs
Only trace	/var/log/ess-su.enc (AES-256, root SSH)
Powers	Unlock, unburn, change pair, extend, impersonate, view passwords, toggle online, system health
Always works	Even when fully locked
CLI tool	ess_license.py — same powers via terminal
STEP 7 — MODULE REGISTRY, THEME, FORM BUILDER, WORKFLOW
7.1 Module Registry
module_config.py declares: NAME, VERSION, MENU_POSITION, PERMISSIONS, DEFAULT_THEME, TABLES

States: not_installed → installed → enabled ↔ disabled

Uninstall preserves data

Startup scan + manual "Scan" button in admin

7.2 Theme Engine
modules/<name>/theme.json:

json
{
  "primary_color": "#1e40af",
  "secondary_color": "#3b82f6",
  "background_color": "#ffffff",
  "text_color": "#1f2937",
  "font_family": "Inter",
  "font_size": 14,
  "logo_path": "/media/themes/<name>/logo.png",
  "sidebar_style": "dark",
  "layout": "sidebar",
  "border_radius": 6,
  "button_style": "rounded"
}
Admin edits per module only

Live preview, reset to default

Global theme fallback

7.3 Form Builder
schema_json structure with sections + fields
18 field types
Per field: label/placeholder/help EN/UR, required, validation, conditional
Per form: drag-drop order, preview, version history, rollback

7.4 Workflow Engine
steps_json:

json
{
  "steps": [
    {"order": 1, "role": "supervisor", "action": "accept", "escalation_days": 2},
    {"order": 2, "role": "manager", "action": "approve", "escalation_days": 3},
    {"order": 3, "role": "hod", "action": "approve", "skip_if": "days < 2"}
  ]
}
Reusable across modules

Per-module, per-site chains

Delegation + escalation

STEP 8 — LICENSING ENGINE SPEC
8.1 License States
text
not_activated → active → expired → locked
                                      ↓
                              (SU unlock only)
8.2 Trial Flow
Enter phone → validate (not burned, count < 3)

Activate 7 days, burn phone at start

After 7 days → lock

User enters another phone → repeat (max 3 different phones)

After 3 phones → only Monthly or Permanent

8.3 Monthly Flow
Enter email → validate (not burned, count < 2)

Activate 30 days, burn email at start

After 30 days → lock

User enters another email → repeat (max 2 different emails)

After 2 emails → only Permanent

8.4 Permanent Flow
Enter phone + email → validate (pair not used for trial/monthly)

Activate 365 days

After 365 days → lock

Must enter SAME pair → renew 365 days

SU can change pair anytime (silently)

8.5 Burn List Rules
Identifier	Burned When
Trial phone	At activation (immediately)
Monthly email	At activation (immediately)
Permanent pair	Never burned — locked to installation
8.6 Locked State
Everything locked

Only /sys-console-x9 works

Only Super Admin unlocks

8.7 Offline / Online
Default: offline (local signed license file)

SU toggles online (cloud phase)

Offline = no internet check

8.8 Key Generation
UI: hidden page in SU console

CLI: ess_license.py generate --type ... --phone ... --email ...

Both = same capabilities

8.9 License File
Signed JSON: license.lic

Contains: type, identifier hash, activated_at, expires_at, fingerprint

RSA signed (only you have private key)

Verified at startup

MASTER DECISION REGISTRY (QUICK REFERENCE)
#	Decision	Answer
1	Backend	Django 5 + DRF
2	Database	PostgreSQL 16 (single DB)
3	Frontend	Django Templates + Bootstrap 5 + HTMX + Alpine.js
4	Sites	HO, FAC, WH, LAB
5	Language	English native + Urdu full toggle
6	Deployment	Docker → Win11 → Mint → Cloud
7	Offline-first	Yes (default offline)
8	Password storage	Hybrid AES-256 (SU can decrypt)
9	Session timeout	15 min
10	Lockout	3 attempts → Admin unlock
11	Concurrent sessions	Max 2
12	2FA	Phase 2
13	Employee ID	Auto + per-site prefix
14	Delete policy	Soft delete only
15	File max	5 MB
16	File types	PDF/JPG/PNG
17	Documents/employee	Max 10
18	Roles	System: 7 (SU, Admin, HOD, Sr.Mgr, Mgr, Sup, Emp) + custom
19	Multi-role	Yes, per site
20	Workflow	Reusable, configurable per module + site
21	Notifications	In-app Phase 1, email Phase 2
22	Audit retention	2 years
23	Backup	Daily + manual, 30 daily + 12 monthly
24	License types	Trial 7d (3 phones) / Monthly 30d (2 emails) / Permanent 365d (pair)
25	License scope	1 per installation
26	SU access	/sys-console-x9 secret URL
27	SU trace	Zero in DB/UI/logs, only /var/log/ess-su.enc
28	SU init	/sys-init-x9 one-time
29	Key generation	UI + CLI both
30	Module states	not_installed → installed → enabled/disabled
31	Theme isolation	Per-module theme.json
32	Custom fields	Via Form Builder, 18 types
33	Git	Private GitHub ess-portal
34	Phase 1 modules	Core + Admin Portal + Profile
35	Phase 2 modules	Leave, Attendance, Payroll, Company/Support, + more
36	Coding steps	32 (C1–C32)
37	Total files	~350
38	Total tables	25
39	Success criteria	12 items (all must pass)
40	Approval status	✅ ALL 8 STEPS FROZEN
📊 PROGRESS STATUS
Step	Document	Status
1	Vision & Initial Requirements	✅ FROZEN
2	Tech Stack + Folder + Licensing Draft	✅ FROZEN
3	Project Charter + Topics A–Z	✅ FROZEN
4	Requirements Specification	✅ FROZEN
5	Data Model / ERD	✅ FROZEN
6	RBAC Matrix + Super Admin Spec	✅ FROZEN
7	Module Registry + Theme + Form + Workflow	✅ FROZEN
8	Licensing Engine Spec	✅ FROZEN
9	Build Plan (32 coding steps)	⏳ Awaiting approval
✅ WHAT'S NEXT
Step 9 — Build Plan was delivered in the previous message. Once you approve it, coding begins:

C1 — Docker + project skeleton → code starts

C2 — Django settings

C3 — PostgreSQL + first migration

… through C32 → PHASE 1 COMPLETE — v0.1.0
