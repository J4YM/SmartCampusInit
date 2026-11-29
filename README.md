# STI Baliuag — Integrated Attendance & Discipline Monitoring System

An attendance and student-affairs platform built for STI College Baliuag. It
combines RFID campus attendance, discipline and violation case management,
guidance counseling with dropout-risk analytics, registrar records, and
role-specific portals for staff, students, and parents.

Built with **Flutter** (web, Windows desktop, Android) on **Supabase**
(Postgres, Auth, Row Level Security, Realtime, Edge Functions).

---

## Features

| Role | What they can do |
| --- | --- |
| **Administrator** | System overview, student directory, staff account approval and access control, RFID mapping, ML thresholds and model retraining, notifications, reports and exports, audit logs. |
| **Registrar** | Student records, enrollment and grade imports, class schedules, curriculum management, RFID card issuance. |
| **Scheduling Officer** | Uploads Confirmation of Faculty Loading and room schedule files. |
| **Discipline Officer** | Violation approval queue, investigations, sanctions (with handbook-based suggestions and offense tiers), suspensions, parent meetings and notices, Good Moral certificate requests. |
| **Guidance Counselor** | Dropout-risk analytics, referrals, investigations, counseling meetings and archives. |
| **Teacher / Professor** | Class attendance, conduct reports, admission slips, suspended-student notices. |
| **Security Personnel** | Security patrol, RFID management, attendance and violation logging. |
| **IT Technician** | RFID management and reader-device configuration on a dedicated, locked-down workstation. |
| **Student / Parent** | Attendance calendar, violation history and sanction status, notifications, meeting requests. |

Role permissions are defined in [lib/modules/module_access.dart](lib/modules/module_access.dart)
and enforced server-side by Postgres RLS policies.

## Applications

One codebase produces several deployable apps:

| Entry point | App | Platform |
| --- | --- | --- |
| [lib/main.dart](lib/main.dart) | Main dashboard (all staff roles, students, parents) | Web, Windows, Android |
| [lib/main_kiosk.dart](lib/main_kiosk.dart) | RFID gate kiosk + admission slips (no login) | Windows |
| [lib/main_it_technician.dart](lib/main_it_technician.dart) | IT Technician workstation (IT role only) | Windows |
| [lib/main_slip.dart](lib/main_slip.dart) | Public admission-slip lookup page (QR code target) | Web |
| [attendance_display/](attendance_display/) | Entrance display showing the student who just tapped in | Windows |

## Authentication

- **Microsoft (Azure AD) sign-in**, restricted to `@baliuag.sti.edu.ph`
  accounts. New users are classified by email pattern:
  - `lastname.123456@…` → **Student**, approved immediately. On first
    sign-in the student completes a short registration form, or claims a
    record the RFID Office already pre-registered.
  - `firstname.lastname@…` → **Staff**, created as pending. An
    administrator assigns a role and approves the account.
  - Any other address is rejected.
- **Username/password** sign-in for staff and parent accounts, with login
  lockout after repeated failures.

Session and role routing live in
[lib/app/session_controller.dart](lib/app/session_controller.dart).

## Getting started

### Prerequisites

- Flutter **3.24.5** (pinned in [.fvmrc](.fvmrc); the production web build
  uses this version)
- A Supabase project

### 1. Install dependencies

```bash
flutter pub get
```

### 2. Configure environment

Copy `.env.example` to `.env` and fill in your values:

| Variable | Required | Purpose |
| --- | --- | --- |
| `SUPABASE_URL` | Yes | Supabase project URL |
| `SUPABASE_ANON_KEY` | Yes | Supabase anon/public key (never the service-role key) |
| `PROFILE_ROLE_STUDENT` | No | Student label in the `app_role` enum (default `Student`) |
| `ML_API_BASE_URL` | No | Dropout-risk prediction service; without it the Guidance dashboard shows demo data |
| `ML_RETRAIN_API_KEY` | No | Enables the Admin "Retrain Model" button |
| `SLIP_BASE_URL` | No | Base URL for admission-slip QR codes; without it the QR is hidden |

`.env` is bundled as an asset, so it must exist before running. For CI or
release builds, the same keys can be passed with `--dart-define` or
`--dart-define-from-file` (see `supabase_dart_defines.json.example`).

### 3. Set up the database

In the Supabase SQL Editor, apply:

1. The base schema (`profiles`, `students`, `sections`, `student_violations`,
   the `app_role` enum, `current_user_role()`).
2. The schema migrations in `supabase/` (`add_*`, `change_*`, `fix_*`,
   `keep_*`, `replace_*`, `reformat_*`, `reword_*`, `enable_*`), in the
   order they were added. This prints that order:

   ```bash
   git log --diff-filter=A --format= --name-only --reverse -- supabase/ \
     | grep -E '^supabase/(add|change|fix|keep|replace|reformat|reword|enable)_[^/]*\.sql$' \
     | awk '!seen[$0]++' | while read f; do [ -f "$f" ] && echo "$f"; done
   ```

3. `supabase/seed_*.sql` and `supabase/rls_*.sql`.

Deploy the Edge Functions in [supabase/functions/](supabase/functions/)
(`send-email`, `send-sms`) for email and SMS notifications, or use
`supabase/setup_email_resend_direct.sql` to send email straight from
Postgres instead.

Staff accounts with a real Supabase login can be created from
`supabase/create_real_accounts.template.sql` (copy it into the git-ignored
`supabase/local/` folder and set the passwords first).

Other SQL folders:

| Folder | Contents |
| --- | --- |
| `supabase/populating/` | Idempotent mock data (students, attendance, violations, staff) for a development database |
| `supabase/demo/` | Demo-day preparation: reset to a baseline, seed activity, ML retrain labels |
| `supabase/maintenance/` | Destructive reset and cleanup scripts (clear today's attendance, remove a batch upload, reset schedule imports). Read each file's header before running. |

### 4. Run

```bash
flutter run -d chrome                             # main app (web)
flutter run -d windows                            # main app (desktop)
flutter run -d windows -t lib/main_kiosk.dart     # kiosk
```

## Building and deployment

| Target | How |
| --- | --- |
| **Web** (Netlify) | [netlify.toml](netlify.toml) runs [scripts/netlify_build.sh](scripts/netlify_build.sh), which builds the main app and the slip-lookup app. Set the environment variables above in Netlify's build settings. |
| **Windows** | `flutter build windows --release`, then package with the Inno Setup scripts in [windows/installer/](windows/installer/) (dashboard, kiosk, IT Technician). The attendance display has its own installer in `attendance_display/windows/installer/`. |
| **Android** | [scripts/build_android_release.sh](scripts/build_android_release.sh) builds a signed, view-only APK for students, parents, and professors (requires `android/key.properties`). |

## Testing

```bash
flutter test                                  # Dart unit and widget tests
```

SQL assertions for the migrations live in `supabase/test_*.sql` and run in
the Supabase SQL Editor against a development database.

## Project structure

```
lib/                 Root app: entry points, auth, session, routing, repositories
  app/               Session state, persistence, notifications
  auth/              Roles, sign-in, login lockout
  data/              Supabase repositories and import pipelines
  ui/                Connected pages that wire packages to Supabase
packages/            Feature modules (UI only, no Supabase dependency)
attendance_display/  Standalone entrance-display app
supabase/            SQL migrations, RLS policies, seeds, tests, Edge Functions
scripts/             Build scripts and sample-file generators
sample_data/         Sample upload files (enrollment, faculty loading, curriculum)
windows/installer/   Windows installer scripts
```

### Packages

| Package | Purpose |
| --- | --- |
| `login_module` | Sign-in screen |
| `dashboard_layout` | Shared page framing for all dashboards |
| `admin_dashboard` | Administrator dashboard |
| `registrar_module` | Registrar dashboard |
| `scheduling_officer_module` | Scheduling Officer dashboard |
| `discipline_officer_module` | Discipline Officer dashboard |
| `guidance_counselor_module` | Guidance Counselor dashboard |
| `professor_module` | Teacher/Professor dashboard |
| `student_portal_module` | Student portal |
| `parent_portal_module` | Parent portal |
| `rfid_management_module` | RFID card issuance and student pre-registration |
| `virtual_admission_slip` | Admission slip view |
| `kiosk_home`, `student_kiosk_module` | Kiosk screens |
| `kiosk_offline` | Offline cache, tap rules, and sync outbox for the kiosk |
| `rfid_raw_input_windows` | Windows Raw Input plugin for RFID readers |
