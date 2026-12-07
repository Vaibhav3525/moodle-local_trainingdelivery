# Training Delivery Planner

Private alpha, adapted from the existing Training Planner. This is a separate Moodle local
plugin with a new component and table. **No automatic migration from the original plugin.**
Nothing changes Moodle activity deadlines, grades, or learner completion.

## Install on a test site

1. Use a clean Moodle 5.3 test site with demo courses; this alpha is not approved for production.
2. Install the plugin ZIP as a Local plugin in Site administration → Plugins → Install plugins.
   For manual installation, use the Moodle web root's local/trainingdelivery directory.
3. Open the course's administration navigation and select Training Delivery Planner. If a
   theme hides this link, use local/trainingdelivery/index.php?courseid=<course ID>.
4. Standard Moodle Teacher and Non-editing teacher roles can both view and edit their
   own course plans by default. Managers keep their existing access; students do not have
   access by default. No Training Coordinator role is required. Permissions are checked at
   course level and custom restrictions remain in effect. If updating an existing alpha
   install, verify the Non-editing teacher role has local/trainingdelivery:edit in Define
   roles or in the applicable course role override. Existing overrides aren't reset.
5. Enter the planned date, actual delivery date, status and optional remarks on the current
   page. Mark an activity Delivered when entering its actual date. The “Overdue” label
   compares date-only values to today in the viewer's Moodle timezone. Cancelled rows are
   excluded, and a late delivery is kept distinct from an overdue plan.

Remarks are plain text intended for staff only. Do not put learner names or sensitive
details in this field. The Privacy API can export or remove the recorded author's current
remark without deleting the shared plan. Deleting a course or activity cleans up its rows.
No site backups, client data, credentials or branding are included in the ZIP. Do not distribute this alpha as a production-ready release.

## Acceptance before Marketplace submission

On an isolated Moodle 5.3 site with made-up data: install on a fresh database; check course
navigation on Boost; confirm student/teacher/manager role access and unrelated-course access;
create, edit and clear a plan; check blank, on-time, late, overdue and cancelled cases;
confirm pagination and that concurrent editing does not overwrite another editor's plan;
verify author privacy export/deletion and course/activity cleanup. Run Moodle Plugin CI and
review accessibility and English language coverage. Do not configure or test against a
client or production environment.

## Copyright and license

Copyright (C) 2026 Vaibhav. Licensed under the GNU General Public License, version 3 or later. See COPYING.txt.
