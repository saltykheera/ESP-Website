# ESP Website Email Features Plan (Simple Version)

This file explains how to build these features in this Django project:

1. Email templates for the communication panel
2. Scheduled email sending
3. Teacher communication panel (teachers can email their students)

---

## 1) What already exists (quick summary)

The project already has a working email pipeline:

- Admin uses **Communication Panel** to compose email.
- System creates a **MessageRequest** record.
- Cron script processes requests and creates per-recipient emails.
- Cron script sends those emails using Django email backend.

So we are **extending existing flow**, not building from scratch.

### Important note: creating Program records correctly

In this codebase, the Program admin form uses a single `URL` field (not separate `program_type` and `program_instance` fields).

- In **Admin > Program > Add**, set `URL` as: `ProgramType/ProgramInstance`
  - Good examples: `Splash/2026`, `HSSP/Summer2026`
  - Bad examples: `claude` (single segment), `https://...` (full website URL)
- Set `Name` to a human-friendly value, for example: `Splash 2026`
- Set grade range (`grade_min`, `grade_max`)
- Make sure the Program has the communications module enabled (`CommModule` / “Communications Panel for Admin”)

Then the comm panel route will be:

- `/manage/<ProgramType>/<ProgramInstance>/commpanel`
- Example: `/manage/Splash/2026/commpanel`

---

## 2) Main goals

### Goal A: Reusable Email Templates
- Save named templates in DB
- Let sender pick template in comm panel
- Auto-fill subject/body from template

### Goal B: Schedule Email
- Sender chooses “send now” or “send later” date/time
- Email sends automatically at that time via existing cron flow

### Goal C: Teacher Comm Panel
- Teachers can send emails to students in classes they teach
- Simpler UI than admin comm panel
- Restricted permissions (teacher can’t message everyone)

---

## 3) Implementation approach (phases)

## Phase 1 — Email Templates (recommended first)

### What to add
Create a model for templates.

### New/updated files

- **Create/Update:** `esp/esp/dbmail/models.py`
  - Add model `EmailTemplate` with fields like:
    - `name` (display name)
    - `slug` (unique id)
    - `subject_template`
    - `body_template`
    - `is_active`
    - `created_by`
    - timestamps

- **Update:** `esp/esp/dbmail/admin.py`
  - Register `EmailTemplate` in Django admin

- **Update:** `esp/esp/program/modules/handlers/commmodule.py`
  - Load available templates in comm panel context
  - In compose step, accept selected template ID
  - Apply template values to subject/body before preview/send

- **Update:** `esp/esp/program/modules/templates/commmodule/step2.html`
  - Add template dropdown
  - Add optional “Load template” action (simple version: apply on form submit)

- **Update:** `esp/esp/program/modules/templates/commmodule/preview.html`
  - Keep selected template ID in hidden field

### Expected result
Admins can quickly select a saved template and send consistent emails.

---

## Phase 2 — Scheduled Email Sending

### What to add
Allow choosing send date/time in comm panel.

### Good news
This project already has scheduling fields:

- `MessageRequest.processed_by`
- `TextOfEmail.sent_by`

We can reuse these.

### New/updated files

- **Update:** `esp/esp/program/modules/templates/commmodule/step2.html`
  - Add fields:
    - `send_mode` (now/later)
    - `send_at` datetime

- **Update:** `esp/esp/program/modules/handlers/commmodule.py`
  - In `commfinal`, parse send options
  - If “later”, set `processed_by = send_at`
  - If “now”, leave as default

- **Update:** `esp/esp/dbmail/models.py`
  - In `MessageRequest.process()`, when creating `TextOfEmail`, set `sent_by` if needed

- **Verify existing:** `esp/esp/dbmail/cronmail.py`
  - Already checks `processed_by` and `sent_by`
  - Confirm behavior with scheduled records

### Expected result
Emails wait in queue and send automatically at selected time.

---

## Phase 3 — Teacher Communication Panel

### What to add
A separate teacher-facing panel with limited recipient scope.

### Recipient rules (safe default)
Teacher can only email:
- students enrolled in classes they teach
- optionally guardians (future extension)

### New/updated files

- **Create:** `esp/esp/program/modules/handlers/teachercommmodule.py`
  - New module handler (similar structure to commmodule)
  - Permission check: teacher role + program-specific permission
  - Build recipient queryset from teacher’s classes

- **Create:** `esp/esp/program/modules/templates/teachercommmodule/`
  - `compose.html`
  - `preview.html`
  - `finished.html`
  - Keep UI simple (subject/body/template/schedule/recipient summary)

- **Update:** `esp/esp/program/models/class_.py` (or helper util file)
  - Add helper method(s) if needed to fetch teacher-owned enrolled students cleanly

- **Update:** program module registration/config
  - Wherever modules are configured/installed, add Teacher Comm module

### Expected result
Teachers can message only their own students from a simple panel.

---

## 4) Data model additions (recommended)

## New model: `EmailTemplate`
Suggested fields:
- `name`
- `slug`
- `subject_template`
- `body_template`
- `description` (optional)
- `is_active`
- `created_by` (FK to user)
- `program` (optional FK if templates should be program-specific)
- `created_at`, `updated_at`

## Optional new model (only if needed later): `TeacherMessagePolicy`
Use only if per-program teacher sending rules become complex.

---

## 5) UI change locations

### Admin comm panel UI
- `esp/esp/program/modules/templates/commmodule/step2.html`
  - Add template picker and scheduling fields
- `esp/esp/program/modules/templates/commmodule/preview.html`
  - Show template name and scheduled time

### Teacher comm panel UI (new)
- `esp/esp/program/modules/templates/teachercommmodule/compose.html`
- `esp/esp/program/modules/templates/teachercommmodule/preview.html`
- `esp/esp/program/modules/templates/teachercommmodule/finished.html`

---

## 6) Suggested order to implement

1. Add `EmailTemplate` model + admin registration
2. Plug templates into existing admin comm panel
3. Add schedule fields to existing comm panel
4. Wire schedule to `processed_by`/`sent_by`
5. Build teacher comm module (reuse existing message creation code)
6. Add tests for templates, scheduling, and teacher recipient restrictions

---

## 7) Testing checklist

### Templates
- Can create template in admin
- Template appears in comm panel dropdown
- Subject/body are correctly applied

### Scheduling
- “Send now” sends normally
- “Send later” does not send before time
- Sends after scheduled time when cron runs

### Teacher panel
- Teacher sees panel
- Teacher can send to own students
- Teacher cannot send to unrelated users

### Regression
- Existing admin comm panel still works
- Existing `/manage/emails` monitoring still works

---

## 8) Risk notes (simple)

- Avoid giving teachers broad recipient filters at first.
- Keep scheduling in server timezone unless you explicitly add timezone support.
- Keep template rendering safe (current system already uses controlled variables).

---

## 9) “MVP first” scope (recommended)

If you want fastest delivery:

- Template support: basic DB templates only
- Scheduling: one datetime field, no advanced recurrence
- Teacher panel: only “my enrolled students”

This gives useful features quickly and safely.
