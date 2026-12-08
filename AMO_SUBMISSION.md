# AMO submission text

Copy the relevant block into the addons.mozilla.org submission form.
Replace every `<...>` placeholder before submitting.

## Version notes

Paste into **"Version notes"** on the upload/version step.

```text
Web Attendance 1.3.3 (Manifest V2) — sync fix + preset server URL

NEW
- Preset the default Server URL to https://dicemeet-attendance.vercel.app in the extension popup and in-meeting sync settings (users can still change it).
- Renamed product branding to "Web Attendance" across the extension UI and panel.

FIXED / IMPROVED
- Dashboard sync stays on the same session (create-or-update by clientKey/sessionId) so repeated/5-minute auto-syncs do not create duplicate session rows.
- Homepage points to the install page: https://dicemeet-attendance.vercel.app/install
- Added host permission for https://dicemeet-attendance.vercel.app/* so dashboard sync works from meeting pages (fixes Firefox NetworkError on sync).

FEATURES
- Live attendance inside Google Meet, Zoom (web), Microsoft Teams, Cisco Webex and Whereby, plus a generic fallback for other in-browser meeting tools.
- Ctrl+M floating panel, editable roster, fuzzy name matching, join/leave timestamps, 5-minute attendance log, CSV export, debug report and dark/light theme.
- Optional, opt-in sync to the user's own dashboard via Server URL + API token. Auto-sync runs every 5 minutes and updates the same session; a final sync runs on leave.

PRIVACY
- All data stays in browser storage by default. No network requests are made unless the user explicitly configures a server URL and API token. No analytics, tracking or third-party services.

TESTING
- node tests/run.js: 42 checks, 0 failures.
```

## Notes to Reviewer

Paste into **"Notes to Reviewer"** and fill in the test account details.

```text
Thanks for reviewing Web Attendance.

WHAT IT DOES
Web Attendance adds an in-page panel (Ctrl+M) that reads the participant list of an online class and marks students Present/Absent against a roster. It supports Google Meet, Zoom (web), Microsoft Teams, Cisco Webex, Whereby and a generic fallback.

ACCOUNT / TEST CREDENTIALS
Core features (roster, live marking, CSV export) work without an account.
The optional "Sync to server" feature requires a free account on the companion dashboard:

  Site:     https://dicemeet-attendance.vercel.app/login
  Email:    <TEST_EMAIL>
  Password: <TEST_PASSWORD>

The account is a dedicated reviewer account and will stay active for the duration of the review.

HOW TO TEST
1. Open the extension popup (toolbar icon), paste a student roster and click Save. The Server URL is prefilled to https://dicemeet-attendance.vercel.app (can be changed).
2. Open a supported meeting URL (for example https://meet.google.com) and press Ctrl+M. The attendance panel appears.
3. Participant detection requires the meeting app's People/Participants panel to be open. Without a live class, you can still verify the panel UI, roster editing, theme switch, CSV export, session reset and debug report.
4. Optional sync: log in with the test account, open Dashboard -> Sync, create an API token, paste the site URL (prefilled) and token into the extension popup, then use "Sync to server" while monitoring. Sync only runs during a meeting.

PERMISSIONS / DATA
- storage: saves the roster, settings and attendance locally in the browser.
- Host permissions: used only to inject the attendance panel on the supported meeting domains.
- No analytics, tracking or third-party requests. Data is sent only to the server URL the user configures. personallyIdentifyingInfo is declared for that optional sync.

CONTACT
<YOUR_EMAIL> — happy to answer any questions during review.
```

## Before you submit

1. Create the reviewer account at <https://dicemeet-attendance.vercel.app/signup> and keep it active.
2. Sign in at <https://dicemeet-attendance.vercel.app/dashboard/sync> and create an API token for the reviewer account (not required for the reviewer to log in, but useful if they test sync end-to-end).
3. Replace `<TEST_EMAIL>`, `<TEST_PASSWORD>` and `<YOUR_EMAIL>` in the block above.
4. Paste the Version notes and Notes to Reviewer into the matching AMO fields, then continue the submission.

> The account warning is conditional: if you do not want to provide an account, state in Notes to Reviewer that the add-on is fully usable without one and that sync is optional. Providing the credentials is the safer option and avoids a back-and-forth with reviewers.