# VOLP Deadline Sync

A Manifest V3 Chrome extension that automatically syncs assignment deadlines
from VIT Pune's VOLP LMS (`learner.volp.in`) into Google Calendar, and
reminds you before they're due.

---

## ✨ Features

- Reads assignments using your **existing VOLP browser session** — no
  username/password is ever requested or stored.
- Creates a Google Calendar event per assignment (title, course, description,
  due date, assignment ID) with reminders **1 day / 3 hours / 30 minutes**
  before due (configurable).
- Detects due-date changes and **updates** the existing event instead of
  duplicating it.
- Prevents duplicates using both a local cache and a Google Calendar
  `extendedProperties` lookup (safe even after a full resync).
- Background auto-sync every 30 minutes via `chrome.alarms` (configurable),
  plus a manual **Sync Now** button.
- Popup dashboard: total / due today / due this week / overdue / last sync.
- Toolbar badge showing the number of pending assignments.
- Desktop notifications: new assignment detected, due tomorrow, due in 3
  hours — clicking one opens the assignment on VOLP.
- Options page: choose target calendar, toggle notifications, configure
  reminder timing & sync interval, and force a full resync.
- Graceful handling of network failures, expired VOLP sessions, expired
  Google OAuth tokens, and Calendar API rate limits (exponential backoff).

---

## 📁 Project structure

```
volp-deadline-sync/
├── manifest.json                 # Manifest V3 config (permissions, OAuth, etc.)
├── background/
│   ├── service-worker.js         # Event hub: alarms, messages, notification clicks
│   └── modules/
│       ├── api-manager.js        # VOLP API calls (course list, assignments)
│       ├── auth-manager.js       # Google OAuth via chrome.identity
│       ├── calendar-manager.js   # Google Calendar REST API + dedup logic
│       ├── storage-manager.js    # chrome.storage.local schema/access
│       ├── notification-manager.js
│       └── sync-manager.js       # Orchestrates one full sync cycle
├── popup/
│   ├── popup.html / .css / .js   # Dashboard UI (Sync Now, stats)
├── options/
│   ├── options.html / .css / .js # Settings page
├── utils/
│   ├── constants.js               # Endpoints, storage keys, defaults
│   ├── date-utils.js              # VOLP date parsing + calendar date math
│   └── html-utils.js              # Strips HTML from assignment text
└── icons/
    ├── icon16.png / icon48.png / icon128.png
```

---

## 🔧 Setup

### 1. Create a Google Cloud project & enable the Calendar API

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (or select an existing one).
3. Navigate to **APIs & Services → Library**, search for **Google Calendar
   API**, and click **Enable**.

### 2. Configure the OAuth consent screen

1. Go to **APIs & Services → OAuth consent screen**.
2. Choose **External** (or **Internal** if you're on a Google Workspace
   org) and fill in the required app name / support email.
3. Under **Scopes**, add:
   `https://www.googleapis.com/auth/calendar`
4. Add yourself as a **test user** if the app stays in "Testing" mode.

### 3. Load the unpacked extension once (to get its ID)

1. Open `chrome://extensions`.
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select the `volp-deadline-sync/` folder.
4. Copy the **Extension ID** shown on the card (a long lowercase string).

> You'll load it again after editing the manifest below — that's fine, the
> ID stays the same as long as you don't move/rename the folder.

### 4. Create an OAuth 2.0 Client ID for the extension

1. Back in **APIs & Services → Credentials**, click **Create Credentials →
   OAuth client ID**.
2. Application type: **Chrome Extension**.
3. Paste the **Extension ID** you copied in step 3.
4. Click **Create**, then copy the generated **Client ID**
   (`...apps.googleusercontent.com`).

### 5. Add the Client ID to the manifest

Open `manifest.json` and replace the placeholder:

```json
"oauth2": {
  "client_id": "YOUR_GOOGLE_OAUTH_CLIENT_ID.apps.googleusercontent.com",
  "scopes": ["https://www.googleapis.com/auth/calendar"]
}
```

with your real client ID. **No client secret is needed or used** — Chrome's
`identity` API handles the OAuth flow entirely on-device.

### 6. Reload the extension

Go to `chrome://extensions`, click the reload icon on the VOLP Deadline
Sync card (or remove and re-**Load unpacked** it again).

### 7. Use it

1. Log into `https://learner.volp.in` in a normal tab, as usual.
2. Click the VOLP Deadline Sync toolbar icon → **Sync Now**.
3. The first sync will prompt you to sign in to Google and grant Calendar
   access — approve it. Subsequent syncs run silently in the background.
4. Open the **options page** (gear icon) to pick a specific calendar,
   adjust reminder timing, or change the auto-sync interval.

---

## 🔐 Security & privacy notes

- The extension never asks for or stores your VOLP username/password. It
  relies solely on the session cookie your browser already has after you
  log in normally, sent via `fetch(..., { credentials: "include" })`.
- No Google client secret is embedded — only a public OAuth **client ID**,
  which is safe to ship in a Chrome extension by design (Chrome's
  `chrome.identity` flow does not require a secret for this app type).
- All state (settings, synced-assignment map, last sync time) is stored
  locally via `chrome.storage.local` and never transmitted anywhere except
  to VOLP (your own assignments) and Google Calendar (your own calendar).
- `host_permissions` are scoped to exactly the three origins the extension
  needs: `learner.volp.in`, `classroom.volp.in`, and `googleapis.com`.

---

## ⚠️ A note on the `learnerCourseList` endpoint

The project brief named the `learnerCourseList` API and its purpose (return
`courseId` + `course_offering_learner_id` pairs) but did not include its
exact path or response JSON shape. `utils/constants.js` uses a best-guess
path (`/Course/learnerCourseList`) following VOLP's existing
`HandOnAssignment` controller convention, and `api-manager.js`'s
`getCourseList()` defensively checks several likely field/array names in
the response.

**If your VOLP instance uses a different path or field names:** open your
browser's DevTools → Network tab while browsing your VOLP course list,
find the real request, and update:

- `VOLP.COURSE_LIST_ENDPOINT` in `utils/constants.js`
- the field-name fallbacks in `getCourseList()` in
  `background/modules/api-manager.js`

No other file needs to change.

---

## 🛠 Error handling summary

| Situation | Behavior |
|---|---|
| VOLP session expired | Sync stops early, notification prompts re-login, popup shows a warning banner |
| VOLP network/API failure | Sync reports the error; other courses already fetched are unaffected |
| Google OAuth token expired | Automatically invalidated & refreshed once via `withAuthRetry`; if still failing, popup/options surface a clear message |
| Calendar API rate limited (429) / 5xx | Exponential backoff retry (up to 5 attempts) before failing that one event |
| One course's assignment fetch fails | Logged and skipped; the rest of the sync continues |

---

## 🧪 Development notes

- Pure vanilla JS (ES modules), no build step required — load the folder
  directly as an unpacked extension.
- All async code uses `async`/`await`; no callback-style chrome APIs are
  used except where required internally.
- To change the default reminder timings or sync interval shipped on first
  install, edit `DEFAULT_SETTINGS` in `utils/constants.js`.
