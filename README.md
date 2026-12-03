# Dayloom User Guide

> The user guide for **Dayloom** (version 4.4.15), a time-blocking planner for Obsidian.
> It walks through everything step by step, so you can follow along even if you are new to Obsidian.
> Available languages: [English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh.md)

---

## Contents

1. [What is Dayloom? Key concepts](#1-what-is-dayloom-key-concepts)
2. [Google Calendar & subscribed calendars](#2-google-calendar--subscribed-calendars)
3. [Settings, tab by tab](#3-settings-tab-by-tab)
4. [The side drawer & timeboxing workflow](#4-the-side-drawer--timeboxing-workflow)
5. [Morning plan & evening review](#5-morning-plan--evening-review)
6. [Views, search, selection & shortcuts](#6-views-search-selection--shortcuts)
7. [Touch: phones, tablets & touchscreen laptops](#7-touch-phones-tablets--touchscreen-laptops)
8. [Task syntax & inline code blocks](#8-task-syntax--inline-code-blocks)
9. [FAQ & troubleshooting](#9-faq--troubleshooting)

---

## 1. What is Dayloom? Key concepts

### What it does

Dayloom gathers the **checkbox tasks (`- [ ]`)** in your Obsidian notes and lays them out like a schedule.
Give a task a date and a time and it appears as a block on the timeline; drag the block and **the text in your note changes with it.**
There is no separate database: everything lives in your own Markdown files.

### Features at a glance

| Feature | Description |
| --- | --- |
| Views | Daily, N-day (2–14 days), Week, Monthly, Board (Scheduled / Priority / Deadline) and List, plus a month / year page |
| Timeboxing | Drag tasks onto time slots; resize blocks from their top / bottom edge |
| Drag anywhere | Carry a task across days, weeks and even views (Daily → Monthly or Board) without letting go |
| Side drawer | Mini calendar, Overdue, Today's Tasks with 🎯 Focus, Deadlines, Unscheduled, and Stats for the range on screen |
| Smart quick-add | Type "Report fri 3pm 1h !high" and the date, time, length and priority are filled in for you |
| Deadlines | A 📅 due date, optionally with a time, drawn as a flag on the timeline, counted down in the drawer, with reminders |
| Morning plan & evening review | A daily popup to sort leftover tasks in the morning and wrap up the day in the evening |
| Google Calendar | Read, edit, create and delete events; sync timed tasks to a calendar; desktop **Sign in with Google** and a **Calendars** switcher to show/hide calendars and tasks per device |
| Subscribed calendars | Show any .ics / webcal calendar (Outlook, school, holidays) read-only, without Google |
| Reminders | In-app or system notifications with soft chimes, for tasks, events, all-day tasks and deadlines |
| Touch | Long-press drag, pinch to zoom, two-finger paging while holding a card, swipes to change dates |
| Inline views | Embed the planner in any note with a ```` ```dayloom ```` code block, with filters |
| Tasks compatible | Uses the Obsidian Tasks emoji syntax (📅 ⏳ 🛫 ✅ ❌ 🔁 🔺⏫🔼🔽⏬) |
| Themes & languages | Follows your Obsidian theme (its background, images and glass included); English, 한국어, 日本語, 简体中文 |

### Three windows: Dayloom, Dayloom Compact and Dayloom Calendar

| Name | How to open | What it is |
| --- | --- | --- |
| **Dayloom** | Ribbon calendar icon *Open Dayloom*, or the command `Open Dayloom` | The main tab, with every view and (on desktop and tablets) the side drawer |
| **Dayloom Compact** | Ribbon clock-calendar icon *Open Dayloom Compact*, or the command `Open Dayloom Compact` | A small planner docked in the right sidebar. It uses the phone layout: a top row with **Daily · Monthly · Board · More** |
| **Dayloom Calendar** | The command `Open Dayloom Calendar (sidebar)` | A month calendar for Obsidian's sidebar that opens daily and weekly notes; in a tall sidebar, the drawer's Tasks and Stats panels show below it |

> 💡 Open the **command palette** with `Ctrl+P` (`Cmd+P` on Mac) and type "Dayloom" to see every command:
> `Open Dayloom`, `Open Dayloom Compact`, `Open Dayloom Calendar (sidebar)`, `Go to Today`, `Toggle Side Drawer`, `Plan Today`, `Review Today`, `Insert Inline View (dayloom block)`, `Show Keyboard Shortcuts` and `What's New (Release Notes)`.

### Basic concepts

- **A task is one checkbox line.** Write `- [ ] Write the report` and Dayloom picks it up.
- **The date** comes from `⏳ 2026-10-07` (scheduled), then `📅 2026-10-07` (due), then the **daily note's file name**.
  A task written in a daily note such as `2026-10-07.md` belongs to that day without any date of its own.
- **The time** is written as `⏰09:00-10:30`. Timed tasks become blocks on the timeline; untimed ones sit in the "All day" row.
- **The deadline** is `📅 2026-10-10`, with an optional time as `[dueTime:: 17:00]`. A task with only a 📅 is not scheduled: it waits in the drawer's Unscheduled and Deadlines sections until you give it a slot.
- **The estimate** `⏱ 30m` says how long a task should take. It sets the block's length when you drop it on the timeline.
- **The status** is the character in the checkbox: `[ ]` to do, `[/]` in progress, `[x]` done, `[-]` cancelled.

### What's New

After an update, **What's New** opens once in a tab of its own, in the planner's language. Open it again any time with the command `What's New (Release Notes)` or with **View Release Notes** in Settings → General.

---

## 2. Google Calendar & subscribed calendars

Both are **optional**. Every task feature in Dayloom works without them.

- **Subscribed calendars** (.ics / webcal links) take a minute to set up and are read-only. See [Subscribed calendars](#subscribed-calendars-ics--webcal) below.
- **Google Calendar** lets you edit events and sync your tasks to a calendar, but needs a one-time OAuth setup (20–30 minutes).

### How Dayloom signs in to Google

You enter two app credentials in Settings (`Google Client ID` and `Google Client Secret`), and then get a long-lived `Google Refresh Token`:

| Setting | What it is | Looks like |
| --- | --- | --- |
| `Google Client ID` | The ID of the OAuth app you create | `xxxx.apps.googleusercontent.com` |
| `Google Client Secret` | That app's secret key | `GOCSPX-xxxx` |
| `Google Refresh Token` | A long-lived token used to get new access tokens | `1//0xxxx` |

- **On a computer**, click **Sign in with Google** in Settings → Google Calendar: Dayloom opens Google in your browser and fills in `Google Refresh Token` for you (no OAuth Playground needed).
- **On a phone or tablet** (or if you prefer), sign in on a computer and let vault sync carry the token, or obtain a refresh token manually via the OAuth 2.0 Playground and paste it in.

With these, Dayloom fetches short-lived access tokens from Google (`https://oauth2.googleapis.com/token`) by itself and keeps them in memory only.
So your job is to **① create an OAuth app in Google Cloud and ② sign in once (or paste a refresh token).**

> ⚠️ The Google Cloud console changes its layout often. If a menu is named a little differently, look for the item with the same meaning.

### Step 1: Create a Google Cloud project

1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and sign in with your Google account.
2. Click the **project picker** at the top → **New project**.
3. Name it something recognisable, such as `Dayloom`, and click **Create**.
4. Make sure the new project is selected in the picker at the top.

### Step 2: Enable the Google Calendar API

1. In the left menu, open **APIs & Services → Library**.
2. Search for `Google Calendar API` and open it.
3. Click **Enable**.

### Step 3: Configure the OAuth consent screen

(Newer consoles call this the **Google Auth Platform**.)

1. Open **APIs & Services → OAuth consent screen** (or *Google Auth Platform → Branding*) and click **Get started**.
2. App information:
   - **App name**: `Dayloom` (any name works)
   - **User support email**: your email
3. **Audience / user type**: for a personal Google account, choose **External**.
4. Enter a contact email, agree, and **Create / Save**.
5. Under **Test users**, add **your own Google account's email**.

> ⚠️ **Important: the 7-day expiry**
> While the app is in **Testing**, Google expires calendar refresh tokens **after 7 days**.
> To avoid re-issuing a token every week, switch the app to **Publish app → In production** (on the consent screen / Audience page) *before* you get the token.
> For an app only you use, publishing works without Google's review. Signing in will show a "Google hasn't verified this app" warning: click **Advanced → Go to (app name)** to continue.

### Step 4: Create the OAuth client ID / secret

Dayloom's settings describe these as an *OAuth Web Client*, so create a **Web application** client (a **Desktop app** client also works with **Sign in with Google** and needs no redirect URI).

1. Open **APIs & Services → Credentials → Create credentials → OAuth client ID**
   (or *Google Auth Platform → Clients → Create client*).
2. **Application type**: `Web application`
3. **Name**: anything, e.g. `Dayloom Web Client`
4. Under **Authorized redirect URIs**, add this address for **Sign in with Google** on desktop:
   ```
   http://127.0.0.1:42813
   ```
   *(Optional manual fallback: if you plan to use Google's OAuth 2.0 Playground instead, also add `https://developers.google.com/oauthplayground`.)*
5. Click **Create**. The **Client ID** and **Client secret** appear: copy both somewhere safe.

### Step 5: Sign in (or get a refresh token manually)

#### Option A: Sign in with Google on desktop (recommended)

Once you enter your Client ID and Client Secret in Step 6, click **Sign in with Google** right in Settings → Google Calendar. Your browser opens Google's consent screen; allow access and Dayloom fills in `Google Refresh Token` automatically.

#### Option B: Manual fallback (OAuth 2.0 Playground)

If you prefer pasting the token yourself or only have a mobile device:

1. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground).
2. Click the **gear (⚙️, OAuth 2.0 configuration)** at the top right.
   - Tick **Use your own OAuth credentials**.
   - Paste the **OAuth Client ID** and **OAuth Client secret** from Step 4.
   - Check that **Access type** is `Offline` (required to receive a refresh token).
3. In the box under **Step 1** on the left (*Input your own scopes*), enter this scope:
   ```
   https://www.googleapis.com/auth/calendar.events
   ```
   > Dayloom only **reads, creates, edits and deletes events**, so this scope is enough.
4. Click **Authorize APIs**, sign in with the account you added as a test user, and allow access.
   (If you see the unverified-app warning, click *Advanced → Go to …*.)
5. On the **Step 2** screen, click **Exchange authorization code for tokens**.
6. Copy the **Refresh token** (it starts with `1//0`). That is the last key. 🎉

> 🔒 Treat the client secret and refresh token **like passwords.** Never share them.

### Step 6: Enter the values in Dayloom

1. Open Obsidian **Settings (⚙️) → Community plugins → Dayloom**.
2. Click the **Google Calendar** tab at the top.
3. Turn on **Enable Google Calendar Integration**.
4. Under **Google Calendar OAuth 2.0 (sync & editing)** (below the calendar list), paste:
   - `Google Client ID`
   - `Google Client Secret`
5. Click **Sign in with Google** on a computer (or paste `Google Refresh Token` manually). On mobile, sign in on a computer and let vault sync carry the token, or paste it below.

   Stray spaces or line breaks from copying are removed automatically.

### Step 7: Add the calendars you want to see

1. At the top of the **Google Calendar** tab, click **+ Add Calendar** next to **Google Calendars 📅**.
2. Fill in the new row:
   - **Checkbox**: on = connected (fetched and synced), off = disconnected. *(To temporarily hide a connected calendar from views on this device, use the header's **Calendars** button instead.)*
   - **Name**: the name shown in Dayloom (e.g. Work, Personal)
   - **ID**: `primary` (your main calendar) or the calendar's ID
   - **Task sync**: click to mark this calendar as the target for timed task sync (see Step 8)
   - **Color**: the color of this calendar's events (or, on the Task sync row, your unified task color)
3. To find the ID of another calendar:
   Google Calendar on the web → the calendar's **⋮ → Settings and sharing → Integrate calendar → Calendar ID**
   (usually `xxxx@group.calendar.google.com`; the main calendar's ID is your Gmail address).
4. Remove calendars you don't need with **Delete**.

### Step 8: Choose a calendar for task sync (optional)

Click **Task sync** on a calendar row and every task with a date and a time gets an event in that calendar.
Because that calendar holds your tasks, **its colour picker becomes your task colour** (if the calendar colour and your existing task colour differ, Dayloom asks once which to keep). **Local Task Color** only appears when no calendar is marked **Task sync**.

> 💡 **Recommended**: create a **dedicated calendar** in Google Calendar (e.g. `Obsidian Tasks`), add it in Step 7, and mark it **Task sync**.
> To avoid duplicates, Dayloom **does not show the sync calendar's events as events** on the timeline (the tasks are already there).
> If you pick your main calendar, its meetings will disappear from the timeline too.

### Step 9: Test the connection

1. Open Dayloom.
2. Click the **Sync** button (↻) in the header, or press `F5`. (On phones and in Compact: **More → Sync**.)
3. A "✅ …" notice and your events on the timeline mean it works.
4. If it fails, an OAuth error notice appears → see the [FAQ](#9-faq--troubleshooting).

### How sync works

| Action | Result |
| --- | --- |
| **Sync button / `F5` / `Ctrl+R` (`Cmd+R`)** | Re-reads your vault's tasks, refetches the events in view, and pushes timed tasks to the sync calendar (from 60 days ago to 365 days ahead) |
| **Sync once after startup** (on by default) | One minute after Obsidian starts, once file sync has settled, Dayloom syncs once by itself. It waits while you type |
| **Right-click (or long-press) the Sync button** | Opens *Synchronize Tasks with Google Calendar 📤*: pick a target calendar and click **Sync Tasks Now** |
| **Editing a task inside Dayloom** (drag, edit dialog, checkbox…) | That one task is updated in Google Calendar right away |
| **Editing the text in a note** | **Not** sent automatically; the next Sync sends it |
| Removing a task's date or time | Its Google event is deleted. Sync also removes events left behind earlier |
| Deleting a synced task in Dayloom | Its calendar copy is deleted too |

- Synced task lines end with `[gcalId:: …]`. That links the task to its event, so don't delete it.
- Sync only deletes **events Dayloom created.** Your meetings, invitations and other events are never removed by sync.
- Dragging, resizing or editing a Google event on the timeline saves the change to Google Calendar immediately, with an **Undo** button.
- In Daily, N-day and Week, drop a timed Google event on the **All day** row to make it an all-day event, or an all-day event on a time slot to give it a time. All-day events can also be dropped on another day.
- Events you have seen are cached in each device's local storage (not in the vault), so the planner shows them instantly on the next start and refreshes them in the background.

### Subscribed calendars (.ics / webcal)

Show any calendar that has a public or secret link, such as Outlook, a school timetable or public holidays, **without Google**.

1. Settings → **Google Calendar** tab → **Subscribed calendars (.ics)** → **Add calendar link**.
2. Give it a name and a colour, and paste its `.ics` or `webcal://` link.
3. Its events appear read-only beside your tasks in every view. Repeats, exceptions and time zones are handled.

Each device downloads the calendars itself (every 30 minutes, and on Sync) and keeps them outside the vault. **Refresh now** downloads them at once. Fit It In counts their events as busy time.

---

## 3. Settings, tab by tab

Settings are split into five tabs:

`General` · `Timeline` · `Google Calendar` · `Notifications` · `View/Display`

> Setting names are shown in your chosen language; this guide uses the English names.

### General

| Setting | What it does | Suggested value |
| --- | --- | --- |
| **Language / 언어** | Dayloom's display language: `Auto (Obsidian Default)`, `English`, `한국어`, `日本語`, `简体中文`. Applies immediately | `Auto` |
| **Release notes** | **View Release Notes** opens What's New | — |
| **Default Task File Path** | The note new tasks are saved to (quick capture, double-click on the timeline). Created if missing | `Day Planner.md` (default) or `Inbox/Tasks.md` |
| **Excluded Files & Folders** | Folders / notes not scanned for tasks (see below) | Templates, Archive |
| **Daily Notes Folder Path** | Where your daily notes live | e.g. `Daily` |
| **Daily Notes File Format** | Daily note file-name format | `YYYY-MM-DD` |
| **Daily Note Template** | Template for new daily notes | e.g. `Templates/Daily.md` |
| **Weekly Notes Folder Path** | Where your weekly notes live | e.g. `Weekly` |
| **Weekly Notes File Format** | Weekly note file-name format | `gggg-[W]ww` (e.g. `2026-W41`) |
| **Weekly Note Template** | Template for new weekly notes | e.g. `Templates/Weekly.md` |

Templates can use `{{date}}`, `{{title}}` and `{{time}}`.

#### 🔎 Path suggestions

Path fields suggest files and folders from your vault as you type (fuzzy search): typing `dly` already finds the `Daily` folder.
File fields list Markdown notes only; folder fields list folders only.

#### 🚫 Excluded Files & Folders

Rules are managed as **chips**, like Obsidian's search filters.

1. Choose **Exclude** or **Keep** to the left of the input.
2. Type a folder or note name and pick a suggestion, or press `Enter`.
3. The rule is added as a chip:
   - **Click** a chip to switch it between Exclude and Keep.
   - Remove it with its **×**.
   - Paths that don't exist in the vault are shown greyed out and struck through.
4. "Leaving out N of M notes." below shows how many notes the rules exclude.

| Example | Meaning |
| --- | --- |
| `Archive` | The Archive folder and every note in it |
| `Templates/Daily.md` (or `Templates/Daily`) | That one note |
| `**/Templates` | Every folder named `Templates`, at any depth |
| `Daily/*.md` | Notes directly in `Daily` (not its subfolders) |
| `Archive` + **Keep** `Archive/2026` | Exclude the archive except its 2026 folder |

> `*` matches within one folder level, `**` across levels. Matching ignores case.

### Timeline

| Setting | What it does | Suggested value |
| --- | --- | --- |
| **N-day view length** | Days shown in the N-day view (2–14). You can also change it right in the view's tab | `4` |
| **Separate Dayloom and Dayloom Compact Heights** | Zoom the main and Compact views independently | Off |
| **Timeline Hour Height (…)** | Height of one hour in pixels (30–180) | `60` (default); `90`+ for busy days |
| **Timeline Start Hour / End Hour** | The hours shown on the timeline. Also the **working hours used by Fit It In** | e.g. `7` – `23` |
| **Default Task Duration (minutes)** | Length an untimed task without an estimate gets when dropped on the timeline (1–1440). Also used when several tasks are dropped back to back | `60` (default); `25` for Pomodoro |
| **Deadline Look-ahead (days)** | How many days ahead the drawer's Deadlines section lists tasks (1–60). Missed deadlines are always listed | `7` |
| **Overdue "Move" menu** | Which dates the **Move** button on overdue drawer cards offers (tomorrow, in 2 days, next Monday, next week, next month, pick a date). Turn them all off to hide the button | Your choice |

> 💡 You can also change the hour height with the **zoom** control in the header, or by pinching on a touch screen (on phones: **More → Timeline zoom**).

### Google Calendar

| Setting | What it does |
| --- | --- |
| **Enable Google Calendar Integration** | Turns the integration on or off |
| **Google Calendars 📅** | Connected calendars: checkbox (fetch & sync), name, ID, **Task sync** button ([Step 8](#step-8-choose-a-calendar-for-task-sync-optional)), color (sets task color on the Task sync row), Delete |
| **Local Task Color** | Accent color of your vault tasks (shown only when no calendar is marked **Task sync**) |
| **Sync once after startup** | Syncs once, one minute after Obsidian starts |
| **Google Client ID / Client Secret / Sign in with Google / Refresh Token** | OAuth credentials and desktop browser sign-in ([section 2](#2-google-calendar--subscribed-calendars)) |
| **Subscribed calendars (.ics)** | Read-only calendars from a link ([see above](#subscribed-calendars-ics--webcal)) |

### Notifications

| Setting | Options | Notes |
| --- | --- | --- |
| **Reminder Type** | `Off` / `Auto` / `In-app notice` / `System notification` | **Auto (recommended)**: an in-app notice with a chime while Obsidian is in front, a system notification otherwise |
| **Reminder Timing** | `At event start time` (default) / `5`, `10`, `15`, `30 minutes before` | When to remind you of a start |
| **Reminder Sound** | A chime per occasion: *Task / event starts*, *Deadline*, *All-day task*, *Morning plan*, *Evening review* | Pick **Bright**, **Gentle**, **Hopeful**, **Dreamy**, **Calm** or **No sound**; 🔊 plays it |
| **Remind for Tasks** | On / off | Tasks dated today that have a start time (`⏰HH:mm`) |
| **Remind for Google Calendar Events** | On / off | Today's timed Google events (all-day events are skipped) |
| ⏳ **All-day tasks: On the day / The day before** | An hour, or Off | Tasks with a date but no time are reminded on their day (and optionally the day before) at this hour |
| 📅 **Deadlines with a time** | At the due time / hours before / 1 day before, or Off | For deadlines with a `[dueTime:: …]` |
| 📅 **Date-only deadlines** | An hour, or Off; plus an early reminder some days before | For deadlines without a time |
| ☀️ **Morning plan** | A time, or Off | When *Plan today* opens ([section 5](#5-morning-plan--evening-review)) |
| 🌙 **Evening review** | A time, or Off | When *Review today* opens |
| **Remind again** | Every N minutes / every hour, or Off | After the plan or review is closed with something left, how often to remind you again |

Reminder times use the clock picker: drag the hand to the hour, then to the minute, or type the time (`21:07`, `930`).

> The first time you choose system notifications, your OS asks for permission. **Allow** it, or no notifications arrive.
> Done (`[x]`) and cancelled (`[-]`) tasks are never reminded, except that a done task's deadline still checks in with ✅.

### View/Display

| Setting | What it does | Suggested value |
| --- | --- | --- |
| **Hide Inline Metadata Fields** | Hides bracketed fields such as `[gcalId:: …]` in the planner, Reading view and Live Preview (your files keep them) | On |
| **Show shortcut button in header** | Shows the shortcuts (?) button in the header. `?` and `h` work either way | Your choice |
| **Sideways swipe** | **Change dates**: a one-finger sideways swipe in the planner goes to the next or previous day, week or month. **Obsidian default**: the swipe opens Obsidian's sidebars, as everywhere else in Obsidian | Change dates |
| **Touch layout** | **Automatic** (bigger buttons when you touch the screen, regular when you use the mouse), **Always touch** or **Always mouse**. Phones keep their own layout | Automatic |
| **Haptic Feedback** | Short vibrations on mobile when completing, switching tabs or dragging | On |

---

## 4. The side drawer & timeboxing workflow

**Timeboxing** means giving each task a block of time: deciding *when* you will do it.
Dayloom's side drawer collects the tasks you haven't scheduled yet, shows today's focus and progress, and lets you drag tasks onto your schedule.

### Opening and closing the drawer

- Available in the **Dayloom** view on **desktop and tablets**, in every view (Daily, N-day, Week, Monthly, Board, List).
- Open / close: press `s`, click the **panel icon** at the end of the header, or run `Toggle Side Drawer`.
- **Resize** it by dragging its left edge; double-click the edge to reset the width.
- **Narrow panes** (900px or less, e.g. a split screen or a portrait tablet): the drawer floats over the planner as a card instead of squeezing the views. A click outside closes it; you can still drop tasks into it.
- **Phones and Dayloom Compact** have no side drawer: the same Tasks and Stats panels are in the **More** sheet (see [section 7](#7-touch-phones-tablets--touchscreen-laptops)). **Dayloom Calendar** shows them too, below its month grid, when the sidebar is tall enough.

### Layout

```
┌ October 2026          ‹ Today ›       ┐  ← mini calendar (on the Board: today's date)
│ Wk Su  Mo  Tu  We  Th  Fr  Sa          │
│ ...  dots under busy days  ...         │
│ [ ☑ Tasks 8 │ ◔ Stats ]                │  ← panel switcher
├────────────────────────────────────────┤
│ [+ Add a task: "Report fri 3pm 1h"]    │  ← quick capture
│ 🚨 Overdue Tasks (3) [Fit all][Roll…]  │
│ 📅 Today's Tasks (4)  2h 30m free [Review] │  ← 🎯 Focus cards on top
│ ⌛ Deadlines (2)                        │
│ 📂 Unscheduled Tasks (5)               │
└────────────────────────────────────────┘
```

### Mini calendar

- **Click a day** to show it in the planner. The days on screen are highlighted as a band; today is a filled circle.
- **Ctrl/Cmd+click** a day to open its daily note. Days and weeks that have a daily or weekly note are underlined.
- **Dots** under a day show open tasks, a 🔺 Highest task, everything done, and one dot per calendar in its colour.
- **‹ ›**, the **mouse wheel** or a **two-finger trackpad scroll** page through months; **Today** jumps back.
- **Click the month name** to fold the calendar to a single week (‹ › then step by week). Dayloom remembers this.
- **Drop a task on a day** to move it to that date (its time is kept).
- In **Board** view the mini calendar is replaced by today's date, so the panels get the full height.

### Tasks panel

- **🚨 Overdue Tasks** (at the top): unfinished tasks dated before today, sorted by priority → oldest date → title, with a red bar on the left of each card. See [⑥ Triage overdue tasks](#-triage-overdue-tasks).
- **📅 Today's Tasks**: everything on the day shown, timed or not, open tasks first, then by time. Done tasks stay (greyed) so a checkbox can be undone in place; ↗ opens a task in its note. The header shows **how much free time is left today** and a **Review** button ([section 5](#5-morning-plan--evening-review)). **Drop a task here** to move it to that day.
- **🎯 Focus** (at the top of Today's Tasks): today's open **🔺 Highest** tasks as highlighted cards. **Drop any task on the Focus slot** to make it a focus task: it moves to today and becomes 🔺 Highest. With no focus task, the slot appears while you drag.
- **⌛ Deadlines**: open tasks with a 📅 due date within the **Deadline Look-ahead**, with a countdown (`D-3 · 09:00`, `in 2h 15m`, `missed`). A task scheduled to end after its deadline gets a ⚠ and is always listed.
- **📂 Unscheduled Tasks**: tasks without a scheduled date (deadline-only tasks included), sorted by priority → title.
- Sections show the total of their tasks' ⏱ estimates. Empty sections hide; click a header to fold one yourself.

### Stats panel

Stats cover **the range on screen**: the day in Daily, the shown days in N-day, the week in Week, the month in Monthly.

- A **progress ring**: time completed vs. time planned (timed tasks, cancelled ones excluded). With no timed tasks, it shows tasks done vs. total.
- **Planned / Completed / Remaining** time, **tasks done**, **focus tasks done**, **calendar event time**, and a **per-priority** breakdown.
- For several days: a **bar per day** against your working hours, with a warning on overloaded days.

On the **Board**, the Stats panel becomes the **Board overview**:

- The Board mode on screen (Scheduled, Priority or Deadline) as a **donut** of its columns' shares, coloured by meaning: overdue / missed red, today orange, tomorrow / next 7 days yellow, later blue, completed green, no date grey; priorities in their badge colours. The total is in the middle.
- **Hover a slice** (or a column below it) to see its percentage, name and count (`964 / 1734`).
- Below the donut, **every Board mode** lists its columns with their count and percentage. Click one to scroll the Board to that column (switching mode if needed).
- Columns you have **folded on the Board** are left out of the donut and the percentages. The donut animates when the numbers change.

Search doesn't change Stats: they always cover the whole range.

### ① Quick capture (smart quick-add)

1. Type a task in the box at the top of the drawer and press `Enter`.
2. Dayloom reads plain English or Korean words for the **date, time, length, deadline and priority**, and shows a preview of what it recognised:

   | Type | Examples |
   | --- | --- |
   | Date | `today`, `tomorrow`, `fri`, `next fri`, `in 3 days`, `10/23`, `oct 23`, `2026-10-23`, `내일`, `금요일` |
   | Time | `3pm`, `15:00`, `at 9am`, `noon`, `3-4pm`, `오후 3시` |
   | Length | `1h`, `30m`, `1h30m`, `for 2 hours`, `1시간 반` |
   | Priority | 🔺 ⏫ 🔼 🔽 ⏬, `!highest`, `!high`, `!medium`, `!low`, `!lowest`, `!urgent` |
   | Deadline | `due fri`, `by friday 5pm`, `due 17:00`, `금요일까지` |

   For example, `Report fri 3pm 1h !high` becomes a ⏫ task on Friday from 15:00 to 16:00.
3. Text in `"double quotes"` is kept as typed. A length without a time becomes a ⏱ estimate.
4. A task with no date is saved to the **Default Task File Path** note as an unscheduled task.
5. Works with IME input (Korean, Japanese, Chinese): one `Enter` saves it.

The same smart reading works when you double-click the timeline to create a task, and in a new task's description.

### ② Set a priority

Click a card's priority badge (a faint flag appears on hover when it has none), or focus a card and press `p`.
Pick from 🔺 Highest, ⏫ High, 🔼 Medium, ○ Normal, 🔽 Low and ⏬ Lowest (arrow keys and `Esc` work too). The emoji is written to your note.

### ③ Drag tasks onto your schedule

| Drop on | Result |
| --- | --- |
| **A time slot** (Daily / N-day / Week) | That date and time (15-minute steps). Length: its ⏱ estimate, else the **Default Task Duration** |
| **An All day row** | That day, without a time |
| **A day in Monthly or the mini calendar** | Date only (time kept; untimed tasks stay all-day) |
| **A day header in Week / N-day** | **Fit It In**: the first free slot of that day |
| **A Board column** | Scheduled: that column's date (or done); Priority: that priority; Deadline: no deadline, today, or done |
| **📅 Today's Tasks** | That day (time kept) |
| **🎯 Focus** | Today + 🔺 Highest |
| **The rest of the drawer** | Unscheduled (see ⑤) |

- While dragging, a preview shows the whole time range a timed drop will land on; anywhere else a small chip with the task's title follows your pointer, and the day, column or drawer section under it lights up.
- Press `j` / `k` while dragging to move to the next / previous day (or week) without dropping.
- Press a view key (`d`, `x`, `w`, `m`, `b`, `l`) while dragging to carry the task into another view: for example, pick a block up in Daily, press `m`, and drop it on a day in Monthly.
- Press `Esc` while dragging to cancel.
- Moves show at once and save in the background (a failed save puts the task back). Every change shows a notice with an **Undo** button.

### ④ Schedule several tasks back to back

1. **Ctrl/Cmd+click** drawer cards, or **drag a box** over empty space in the task list, to select several.
2. Drag any selected card onto a timeline.
3. They are placed **back to back** from the drop time, in drawer order. Each keeps its own length or estimate, or gets the Default Task Duration.
4. Tasks that would start after midnight stay where they were. One Undo reverts the whole drop.

`Esc` clears the drawer selection.

### ⑤ Unschedule

Drag a timeline block, an all-day task, a Monthly item or a Board card **into the drawer** and its scheduled date and time are removed: it goes back to Unscheduled.

- The time and the `⏳` scheduled date are removed; a `📅` deadline stays.
- **Tasks inside a daily note** keep their date, because it comes from the file name (a notice explains this).
- Google events dragged into the drawer stay in the calendar.
- To prevent accidents, Overdue and Focus cards are only unscheduled when dropped **on the Unscheduled section.**

### ⑥ Triage overdue tasks

Each overdue card has three buttons (on touch screens they are always shown):

- **Fit**: the first free slot in the next 14 days, before its deadline if it has one.
- **Move**: a menu of dates (set which ones in Settings → Timeline → **Overdue "Move" menu**), or **Pick a date…**
- **Unschedule**: remove the date.

The section header has **Fit all** (every overdue task into free time, one after another) and **Roll to today** (every overdue task to today).

Moving an overdue task **keeps its history**: the old line is marked cancelled and a new copy with the new date is added right below it (its Google event moves along). Every action has one Undo.

### ⑦ Keyboard on drawer cards

Press `Tab` to focus a card, then:

| Key | Action |
| --- | --- |
| `Enter` | Edit the task |
| `f` | **Fit It In**: the first free slot within the next 14 days |
| `p` | Set the priority |

Fit It In treats **Timeline Start / End Hour** as working hours, only looks after the current time for today, stays before a task's deadline, and avoids existing tasks, Google events and subscribed calendar events. If nothing fits, you get a "No free … slot" notice.

### A suggested daily routine ☀️

1. In the morning, **Plan today** opens: send yesterday's leftovers to today, tomorrow or back to Unscheduled.
2. Pick today's most important task or two and drop them on **🎯 Focus**.
3. Throw anything that comes to mind into **quick capture**: `Call the bank tomorrow 10am`.
4. Select today's tasks in **Unscheduled** and drop them on the timeline: they line up back to back. Or press **Fit all**.
5. Drag a block's bottom edge to fit the time you expect it to take.
6. In the evening, **Review today** shows your stats and what is still open, and reminds you to write your daily note.

---

## 5. Morning plan & evening review

Two popups that bookend your day. Each opens by itself once a day at the time you set (Settings → Notifications), or any time from its command.

### ☀️ Plan today (`Plan Today`)

Opens at the **Morning plan** time, or when Obsidian is first opened after it.

1. **Left over**: the tasks still open from earlier days. Choose **Today**, **Unschedule**, **Done** or **Cancelled** for each, or for all at once with **All:**.
2. **Today**: today's tasks and calendar events in time order, with the free time left.
3. If today's daily note doesn't exist yet, a **Create it** button makes it.
4. Click **Apply**: nothing changes before that, and one Undo reverts everything.

### 🌙 Review today (`Review Today`, or the **Review** button on Today's Tasks)

Opens at the **Evening review** time, every evening, also when nothing is left.

1. **Still open**: choose **Keep**, **Tomorrow**, **Unschedule**, **Done** or **Cancelled** for each unfinished task (or all at once).
2. **Today's stats**, as in the Stats panel: ring, planned and completed time, tasks, focus, priorities.
3. A reminder when today's daily note isn't written yet (or exists but is empty), with a **Write it** button.
4. **Apply** to make the changes, with one Undo.

### Later and Done for today

When it is the prompt's time, the popup also has **Later** (in 10 minutes, 30 minutes or 1 hour) and **Done for today**.
If you close it with something left (morning: leftover tasks; evening: open tasks or an unwritten daily note), a reminder comes back at the **Remind again** interval, with buttons to open the popup or stop for today.

The popups arrive with their chime (Settings → Notifications → **Reminder Sound**), or as a system notification when Obsidian is not in front. Each device keeps its own state.

---

## 6. Views, search, selection & shortcuts

### Views

| View (tab) | Key | Highlights |
| --- | --- | --- |
| **Daily** | `d` | One day. Current-time line, a live "in progress" bar for the running task, pinned "All day" row |
| **N-day** | `x` | Several days side by side (2–14; pick the number right in the tab) |
| **Week** | `w` | One week. **Click a day header** to open that day in Daily |
| **Monthly** | `m` | A month grid (neighbouring months' days in the first and last rows also show faded calendar events). Each day shows the items that fit and **"+N more"** for the rest: hover or click it to see every item of that day (click one to edit, drag it to another day). **Click a date** to open that day in Daily; **click a week number** to open that week in Week |
| **Board** | `b` | Three layouts, switched with `j` / `k` or the switch in the header (see below) |
| **List** | `l` | The month as an agenda, with each event's location, calendar and description shown clearly alongside its time. While searching, every match from every date |
| **Month / year page** | `y` | The twelve months of the year over the whole pane (‹ › or `j` / `k` for the year). Click the year for its decade, and click the decade title for its **century page** (ten decade cards with theme-coloured vector illustrations and short era notes in all four languages, showing more lines on larger cards). Turn pages with a sideways swipe (finger/pen on touch, two-finger trackpad swipe or `Shift + wheel` on desktop); `t` turns to today's year, decade or century without closing the page. In a big pane each card sums up the month or year: tasks done of planned, scheduled time, overdue, deadlines, and your diary as a small calendar with days written, words and longest streak. Also opens from the month title in Dayloom Calendar or the date in Monthly |

#### Board layouts

| Layout | Columns | Dropping a card on a column |
| --- | --- | --- |
| **Scheduled** ⏳ | Undated · Overdue · Today · Tomorrow · Future · Completed | Changes its date (Today → today, Tomorrow → tomorrow, Future → 3 days ahead, Overdue → yesterday, Undated → no date, Completed → done; out of Completed reopens it) |
| **Priority** ⏫ | Highest 🔺 … Lowest ⏬ (open tasks) | Changes its priority |
| **Deadline** 📅 | No Deadline · Missed · Today · Next 7 Days · Later · Completed | No Deadline, Today and Completed take drops; set an exact later deadline in the task editor |

Select several cards to move them together. Fold a column with the chevron at its left. Columns draw their first cards and the rest as you scroll, so the Board stays fast with thousands of tasks.

- Switching views zooms through the date (a day shrinks into its column or cell, a week into its row); Board and List slide in. Paging dates pushes the old page out as the new one comes in.
- Each view is kept in memory and only redrawn when its data changes.

### Overlapping items and deadlines

- Items that start together sit side by side; a later item over a running one nests on top of it, indented. A long item keeps its full width.
- **Deadlines with a time** are a dashed line with a flag in your task colour in Daily, N-day and Week; Monthly and List show them on their day. Missed ones turn red, done ones fade. **Drag a deadline** to another time or day: only its 📅 and time change.
- A task scheduled to end after its deadline gets a ⚠ in every view, and edits that make it late warn you.

### Header (desktop and tablets)

```
[📅 date]     [ Daily | 4-day | Week | Monthly | Board | List ]     [‹ Today ›] [👁️ 🔍 🔎 ↻ ? ▣] [+]
```

| Control | What it does |
| --- | --- |
| 📅 Date pill | Open the daily / weekly note (in Daily, the week number opens the weekly note). In Monthly, it opens the month / year page |
| View tabs | Switch views. They keep their place as you switch, and move to their own row in narrow panes |
| ‹ Today › | Previous / today / next (not on the Board, which always shows today) |
| 👁️ Calendars | Show or hide individual calendars and your vault **Tasks** per device (on phones / Compact: **More → Calendars**). Click a row to toggle it, **Only** to show just that one, or **Show all** to restore. Hiding Tasks hides them on timelines, Monthly, List and calendar dots while Board and the side drawer keep them; reminders are unaffected |
| 🔍 Zoom | Timeline zoom (hour height), in Daily / N-day / Week: hover or click to show the slider |
| 🔎 Search | Search tasks and events (`/`) |
| ↻ Sync | Sync with Google Calendar and subscribed calendars (right-click: task sync dialog) |
| ? | Keyboard shortcuts (can be hidden in Settings) |
| ▣ Panel | Open / close the side drawer |
| **+** | New task, or a new Google event (*Add Local Task* / *Add Appointment*) |

On the Board, the **Scheduled / Priority / Deadline** switch joins the header.
The header, menus and dialogs take their colours and glass from your Obsidian theme.

### 🔍 Search

1. Press `/` or `Ctrl/Cmd+F`, or click the search icon. A search field spans the header row.
2. Type: the current view filters as you type. Search looks at task text (including `#tags`), note paths, and event titles, locations, descriptions and calendar names. Every word must match. A counter shows the matches.
3. Press **Enter** to switch to **List**, which then shows **every match on every date.**
4. Press **Esc** or click **×** to close search and show everything again.

Unscheduled tasks have no place in List; while searching, matching unscheduled tasks appear in the drawer's Unscheduled section.

### ✅ Selection and deleting

| To | Do this |
| --- | --- |
| Select one item more (or less) | **Ctrl/Cmd+click** it, in any view (the editor doesn't open) |
| Select several at once | **Drag a box** over empty space: on the timeline, the all-day row, the Board, or the drawer's task list |
| Add a box to the selection | Hold `Ctrl`/`Cmd`/`Shift` while dragging the box |
| Clear the selection | Click empty space, press `Esc`, or click × on the selection bar |
| Move several together | Drag any selected item: the others follow (timeline blocks keep their spacing; drawer cards line up back to back) |
| Delete | Press `Delete` or `Backspace`, or click **Delete** on the "N selected" bar |

- A selection belongs to **one area**: the timeline / Board / Monthly grid, the all-day row, or the drawer. Selecting in another area starts a new selection.
- **Deleting** asks for confirmation first (`Enter` deletes, `Esc` cancels). Task lines are removed from their notes and selected Google events from their calendars, as are the calendar copies of deleted synced tasks. **One Undo** brings back the whole batch, events included.
- The task and event edit dialogs also have a **Delete** button.

### ⌨️ Keyboard shortcuts

> Shortcuts work once the Dayloom view is active (click it once). They never fire while you type in a text field, quick capture, search or the editor. `Ctrl`/`Cmd`/`Alt` combinations are left to Obsidian, except `Ctrl/Cmd+R` and `Ctrl/Cmd+F`.

| Key | Action |
| --- | --- |
| `j` / `k` | Next / previous day or period (Board: next / previous layout; compact Board: next / previous column) |
| `t` | Go to today |
| `d` / `x` / `w` / `m` / `b` / `l` | Daily / N-day / Week / Monthly / Board / List |
| `y` | Month / year page |
| `s` | Open / close the side drawer |
| `/` or `Ctrl/Cmd+F` | Search tasks and events |
| `?` or `h` | Show / hide the shortcut list |
| `F5` or `Ctrl/Cmd+R` | Sync (re-read tasks + refresh calendars) |
| `Delete` / `Backspace` | Delete the selected items |
| `Esc` | Cancel a drag, resize or box selection → clear the selection → close the search |
| `Ctrl/Cmd + Click` | Add / remove an item from the selection |
| `Ctrl/Cmd + Drag` | Box-select, adding to the selection |
| `Enter` / `f` / `p` (drawer card focused) | Edit / Fit It In / set priority |
| `j` / `k` / view keys (while dragging) | Page dates or switch views without dropping |

### 🖱️ Mouse

| To | Do this |
| --- | --- |
| Edit a task | Click its block → the editor grows out of the card |
| Complete it | Click the checkbox (done ↔ to do; any other status becomes done). Other statuses are set in the editor |
| See it in its note | Click the block's `↗` (on mobile, tap the task to open its editor and jump to the note from there) |
| Move it | Drag the block to another time or day (15-minute steps) |
| Resize it | Drag the **top / bottom edge** of the block |
| Create a task | **Double-click** an empty time slot → type a title (smart quick-add works here) → `Enter` (`Esc` cancels). Saved to the Default Task File |
| Create from a menu | **Right-click** an empty slot → `Add Task at HH:MM` / `Add Appointment at HH:MM` (Google) |
| Set a time | Time fields open a **clock face**: drag the hand to the hour, then to the minute, or click the big numbers to type |

> 🔒 **Done (`[x]`) and cancelled (`[-]`) tasks are locked**: they can't be dragged or resized (you can still click to edit them).

### Notes open where you expect

A note opened from the planner, Dayloom Calendar or a task's ↗ doesn't replace the tab you are in: a note that is already open is focused, a daily or weekly note reuses the tab showing one, and other notes open in a new tab. Missing daily and weekly notes are created from your templates.

### Status bar

Obsidian's status bar shows the task in progress (with a progress bar and the time remaining) or the next one (with the time until it starts).

---

## 7. Touch: phones, tablets & touchscreen laptops

### Long-press to drag (every touch screen)

On a touch screen a quick swipe always scrolls, so picking a task up takes a **long-press** (about 0.3 s):

1. **Hold** a block or card until it lifts (with a short vibration where supported).
2. **Drag** it with the same finger: everything a mouse drag can do works, including the drawer, Monthly days and Board columns.
3. Lift your finger to drop it. Lifting without moving puts it back; it never opens the editor (a quick tap does).

On timeline blocks, the long-press also shows the block's **resize bars**: drag the top or bottom bar to change its times. While the bars show, a finger on the block's body drags it straight away. Tap elsewhere to end this mode.

### Two fingers

- **Pinch** in Daily, N-day and Week to make the hours taller or shorter. The time between your fingers stays in place; moving both fingers scrolls.
- **While one finger holds a card**, slide a second finger sideways to go to the next or previous day, week or month (the card comes along), or up and down to scroll the timeline under it.
- You can also **tap a view tab, a date arrow or a day pill with another finger** to carry the held task to another view or date.

### Touchscreen laptops

Dayloom tells your finger from your mouse or touchpad:

- **Finger**: long-press to drag, as above; swipes scroll. With **Touch layout: Automatic**, buttons get bigger as soon as you touch the screen.
- **Mouse / touchpad / pen**: instant drag, as on any desktop; the regular layout comes back.

### Phones (and Dayloom Compact)

- **Top row**: **Daily · Monthly · Board · More**. The first tab holds **Daily, 2-day, 3-day and List**: tap it again for a small switcher. Your last choice is remembered. (Week and N-day up to 14 days open in the main Dayloom view.)
- **Header**: the date, **‹ Today ›** and **+**.
- **Date strip**: in the Daily tab (and 2-day / 3-day), a 7-day strip centered around the days on screen: tap one to show that day. Paging 2-day or 3-day slides by one column so visible cards stay in place, and the hour column stays still while swiping.
- **Swipe** left / right to change the date (on the Board, the column). Swipes starting at the very edge of the screen still open Obsidian's sidebars. Set **Sideways swipe** to *Obsidian default* in Settings → View/Display to give the swipe back to Obsidian.
- **List** shows one day as an agenda: times on the left, colour rails, each item's length and note, and a summary of tasks done.
- **Monthly** cells show as many items as fit, then `+N`. Tap a day to open it in your last-picked day view.
- **Board** shows one column at a time; pick it in the strip above the board, or swipe.
- **More** drops down from under the top row with **Search**, **Sync** (long-press for the task sync options), **Calendars**, the **timeline zoom** slider, and the drawer's **Tasks** and **Stats** panels. Your theme's background shows through it. Tap outside, drag its grabber up or press `Esc` to close it.
- **Double-tap** an empty time slot to create a task. On mobile, inline `↗` buttons on task cards are hidden to prevent accidental taps—tap a task to open its editor and jump to the note from there.

### Tablets

Tablets get the full desktop layout, side drawer included, with long-press dragging and bigger touch targets. A trackpad, mouse or Apple Pencil works like a mouse: drag on empty space to select, drag a card to move it.

---

## 8. Task syntax & inline code blocks

### Basic format

```markdown
- [ ] Task title ⏰09:00-10:30 ⏫ ⏱ 1h 🔁 every week ⏳ 2026-10-07 📅 2026-10-10 [dueTime:: 17:00]
```

| Part | Syntax | Meaning |
| --- | --- | --- |
| Status | `[ ]` `[/]` `[x]` `[-]` | To do / in progress / done / cancelled |
| Time | `⏰09:00-10:30` | Start–end. Without an end (`⏰09:00`) it shows as 30 minutes |
| Priority | 🔺 ⏫ 🔼 🔽 ⏬ | Highest / high / medium / low / lowest (none = normal) |
| Estimate | `⏱ 30m`, `⏱ 1h30m`, `⏱ 1.5h` (or `[estimate:: 30m]`) | How long it should take: the block's length when dropped on the timeline |
| Scheduled | `⏳ YYYY-MM-DD` | The date Dayloom writes when it schedules a task |
| Due | `📅 YYYY-MM-DD` | The deadline (date only, as in Obsidian Tasks) |
| Due time | `[dueTime:: HH:mm]` | The deadline's time (set from the box beside Due Date in the editor) |
| Start | `🛫 YYYY-MM-DD` | Obsidian Tasks compatibility |
| Done / cancelled | `✅ YYYY-MM-DD` / `❌ YYYY-MM-DD` | Added automatically when you complete or cancel a task |
| Recurrence | `🔁 every day`, … | Completing it creates the next occurrence on a new line |
| Google link | `[gcalId:: …]` | Added by sync (don't write it yourself) |

#### Other ways to write a time

These are recognised as times too:

```markdown
- [ ] 09:00 - 10:00 Meeting          ← time first
- [ ] Meeting [09:00-10:00]          ← in brackets
- [ ] Meeting [startTime:: 09:00 - 10:00]
```

#### Which date counts

`⏳ scheduled` → `📅 due` → **the date in the note's file name** (daily notes).
For example, `- [ ] Workout ⏰07:00-08:00` written in `Daily/2026-10-07.md` becomes a 07:00 block on October 7.
A task with only a `📅` deadline is not shown as an all-day item; it waits in Unscheduled and Deadlines. Scheduling it adds a `⏳` and keeps the deadline.

#### Recurrence rules

`every day` (`daily`), `every week` (`weekly`), `every month` (`monthly`), `every year` (`yearly`), `every weekday`, and `every N day/week/month/year` (e.g. `every 3 days`).

### Inline code blocks: ```` ```dayloom ````

Put a Dayloom view anywhere in a note. The command **Insert Inline View (dayloom block)** inserts one for you.

````markdown
```dayloom
type: daily
height: 500px
```
````

> The older names ```` ```dayplanner ```` and ```` ```dayplanner-pro ```` still work.

| Option | Values | Meaning |
| --- | --- | --- |
| `type` | `daily` · `multiDay` · `weekly` · `monthly` · `board` · `list` | The view. Clicking a tab inside the block updates it for you |
| `date` | `YYYY-MM-DD` or `today` | The date to show |
| `height` | `500px`, `80vh`, … (a bare number means px) | Block height. Dragging the block's bottom edge saves the new height |
| `hourHeight` | number | Hour height for this block only |
| `hours` | `8-18`, `08:00-18:00`, … | Hours shown on this block's Daily, N-day and Weekly timeline (and used by Fit It In here). Overrides **Timeline Start Hour / End Hour**; a time like `17:30` rounds out to the full hour |
| `showFilters` | `true` | Start with the filter panel open |
| `days` | `2` – `14` | Days in this block's N-day view. Picking a number in the block's N-day tab saves it here |
| `boardType` | `scheduled` (or `kanban`) · `priority` · `deadline` | Which Board layout this block shows. The layout switch saves it for you |
| `collapsedColumns` | `[undated, completed]` | Board columns to keep folded |
| `filters` | (written by the filter panel) | See filters below |

- For a working-day view, click **🕗 00–24** in the block's header (Daily, N-day and Weekly) and pick a range such as 08:00–18:00, or **Custom…** to choose the start and end hour. It is saved in the block as `hours: 08:00-18:00`; other blocks and the main view keep the hours from settings. **Settings hours** removes it again.
- Inside a **daily note**, a block with no `type` / `date` shows that day; inside a **weekly note**, that week. The block then also only lists that day's / week's items.
- In a block, day headers and dates open that day in the block's **Daily** view, and week numbers open that week in its **Weekly** view, just like the planner view. The header date still opens the daily / weekly note, and List keeps its own agenda search box.
- Blocks drag with the mouse like the main view; they redraw only when they are on screen.

### 🔍 Inline block filters

Click **🔍 Filter** in the block's header to open a one-line filter bar. The button shows how many filters apply, e.g. `🔍 Filter · 2`.

```
[Match all ▾] [📁 Folder in Work ×] [# Tag contains #urgent ×] [+ Filter]
```

1. **+ Filter** → choose a filter: `Folder` · `File` · `Tag` · `Status` · `Priority` · `Date` · `Text` · `Item type`
2. In the editor row that opens, pick a condition and value, then **Done** (or `Enter`).
3. Click a chip to edit it again, `×` to remove it.
4. **Match all / any / none** at the front sets how the filters combine.
5. For more complex conditions, **+ Filter → Group (match any of…)** adds a bracketed group.

| Filter | Conditions |
| --- | --- |
| Folder | `in` / `not in` + folder (with suggestions) |
| File | `matches` / `does not match` + note name |
| Tag | `contains` / `is` … + `urgent` (the `#` is optional; subtags included) |
| Status | `is` / `is not` + To do · In progress · Completed · Cancelled |
| Priority | `is` / `above` / `below` + priority |
| Date | `is` / `before` / `after` + Today · Tomorrow · This week · This month · a specific date, or `is empty` / `is set` |
| Text | `contains` / `starts with` … + text |
| Item type | Task / Google Calendar appointment |

Filters apply live as you edit them. When the panel closes, they are saved in the code block as YAML (you can edit it by hand):

```yaml
filters:
  kind: group
  mode: all
  children:
    - kind: rule
      type: folder
      operator: contains
      value: "Work"
    - kind: rule
      type: status
      operator: notEquals
      value: "completed"
```

> 💡 Tip: put a Board block filtered on `Folder in Projects/Alpha` in a project note and you have a Kanban board for that project.

---

## 9. FAQ & troubleshooting

### Q1. My tasks don't show up in the planner.

- Check that the line starts with `- [ ] ` (`*` bullets and numbered lists are not recognised).
- The timeline only shows tasks **with a scheduled date.** Others are in the drawer's **Unscheduled** section and the Board's **Undated** column; deadline-only tasks are also under **Deadlines**.
- Check that the note isn't excluded under Settings → General → **Excluded Files & Folders**.
- Conflict copies made by sync tools (file names containing `.sync-conflict-`) are deliberately ignored.
- Is a search active? Press `Esc` to clear it.
- Press `F5` to re-read the vault.

### Q2. The planner doesn't update while I type in a note.

That's intentional: to keep typing smooth, Dayloom re-reads a note and redraws the planner about **2 seconds after you stop typing**.

### Q3. I get "invalid_grant" when Dayloom refreshes the Google token.

The refresh token has expired or been revoked.

- On desktop, click **Sign in again** on the notice, or **Sign in with Google** in Settings → Google Calendar.
- While the consent screen is in **Testing**, tokens **expire after 7 days.** Publish the app **to production**, then sign in again (or get a new token as in [Step 5](#step-5-sign-in-or-get-a-refresh-token-manually)).
- Changing your Google password, or removing the app's access in your Google account's security settings, also revokes it.

### Q4. I get "unauthorized_client" or "invalid_client" (or another token error).

Dayloom shows Google's own error reason in the notice.

- Make sure the client ID and secret were copied completely.
- If using **Sign in with Google** with a Web application client, make sure `http://127.0.0.1:42813` is listed under **Authorized redirect URIs**.
- If pasting a token manually from the Playground, it must come from **the same client ID and secret** (*Use your own OAuth credentials*).

### Q5. Google events are missing, or only some appear.

- Check that the calendar is listed and **ticked** under Settings → Google Calendar → **Google Calendars 📅**.
- Check the header **Calendars** switcher (or **More → Calendars** on mobile) in case that calendar was hidden on this device.
- Events in the calendar marked **Task sync** are not shown as events (to avoid duplicates). Don't mark a calendar with meetings as **Task sync**.
- Click the Sync button or press `F5` to refresh.

### Q6. A subscribed (.ics) calendar doesn't load.

- Check that the link is the calendar's **.ics / webcal** export link, not the address of its web page.
- Press **Refresh now** in Settings → Google Calendar → **Subscribed calendars (.ics)**. A notice names any calendar that couldn't be loaded.
- Subscribed calendars are read-only: edit their events in the app they come from.

### Q7. I changed a time in my note, but Google Calendar didn't update.

Edits typed directly into notes aren't sent automatically. Press **Sync** (or `F5`) once, or wait for the next sync after startup.
Tasks dragged or edited inside Dayloom are sent right away.

### Q8. `[gcalId:: …]` at the end of my tasks looks messy.

It links the task to its event, so don't delete it. Turn on Settings → View/Display → **Hide Inline Metadata Fields** to hide it on screen only.

### Q9. I don't get reminders.

- Check that Settings → Notifications → **Reminder Type** isn't `Off`.
- A start reminder needs **today's date** and a **start time (`⏰HH:mm`)**. All-day tasks and deadlines have their own reminder settings below.
- System notifications need your OS's permission. If you denied it, allow Obsidian's notifications in your OS settings (without permission, Dayloom shows in-app notices instead).
- If you hear no chime, check that the occasion's sound isn't **No sound**, and try the 🔊 button. On phones, you may need to tap the screen once before sound is allowed.

### Q10. The morning plan or evening review opens when I don't want it.

Set **Morning plan** or **Evening review** to Off in Settings → Notifications, or press **Done for today** in the popup. Set **Remind again** to Off to stop the follow-up reminders.

### Q11. Shortcuts don't work.

- Click the Dayloom view once to make it the **active view.**
- While the cursor is in a text field (quick capture, search, the editor…), keys type text instead. That's intentional.
- Pressing `?` again closes the open shortcut list.

### Q12. A block won't move.

- Done and cancelled tasks are locked. Uncheck one to move it again.
- On touch screens, **long-press** a block to pick it up (a quick swipe scrolls instead).

### Q13. I can't see the side drawer.

The drawer is part of the **Dayloom view on desktop and tablets**. Press `s`, or click the panel icon in the header.
On phones and in Dayloom Compact, its panels are under **More**.

### Q14. The drawer covers part of my timeline.

On a planner 900px wide or less, the drawer floats over the views instead of squeezing them. Click outside it (or press `s`) to close it, or widen the window to dock it beside the views. You can also make it narrower by dragging its left edge.

### Q15. A task from quick capture doesn't appear under Unscheduled.

- If you typed a date or time word (`tomorrow`, `3pm`…), smart quick-add scheduled it: look on that day. Put words in `"double quotes"` to keep them as text.
- If the **Default Task File Path** note has a date in its name (e.g. `2026-10-07.md`), its tasks get that date. Use a name without a date (e.g. `Inbox.md`).

### Q16. Moving an overdue task left a cancelled copy behind.

That's intentional: the old line is kept as cancelled so your notes show when it was first planned, and the new copy below it carries the new date. **Undo** removes the copy and restores the original.

### Q17. I moved or deleted something by mistake. Can I undo it?

Yes. Every change shows an **Undo** button in a notice for a few seconds. Moving or deleting several items at once is undone in one step, and deleted Google Calendar events come back as the same event.

### Q18. Where are my Google credentials stored? Is it safe?

The client secret and refresh token are stored in your vault at `.obsidian/plugins/obsidian-day-planner-pro/data.json`. Short-lived access tokens are never written to disk. Fetched Google events and subscribed calendars are cached in each device's local storage (not in the vault, so sync tools never carry them).
If you publish your vault (e.g. a public GitHub repository), make sure to exclude `data.json`.
To cut off access, remove the app under your Google account → Security → **Third-party apps & services**.

### Q19. I sync my vault with Syncthing (or similar). Anything to know?

Dayloom only rewrites `data.json` when a setting actually changes, adopts a `data.json` that arrived from another device, and ignores `.sync-conflict-` copies of notes. If `data.json` is unreadable (caught mid-sync), Dayloom runs on defaults without overwriting it. The morning plan and evening review keep their state per device.

### Q20. Dayloom shows the wrong language, or the wrong colours.

- Language: Settings → General → **Language / 언어**. `Auto` follows Obsidian's own language setting; pick a language to override it.
- Colours follow your Obsidian theme, including its background image and glass. Task blocks use the **Task sync** calendar's colour (or **Local Task Color** when no calendar is marked **Task sync**), and each calendar its own colour (Settings → Google Calendar).

---

Happy timeboxing! ⏳🧵
