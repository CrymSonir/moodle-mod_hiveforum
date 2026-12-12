# Hiveforum: a modern forum for Moodle 5.3

> [!NOTE]
> **Disclaimer:** This plugin was developed entirely in my spare time. As a result, I can't promise
> that new features will be added, or that it will be maintained in the long run. Bug reports and
> pull requests are always welcome, but please be patient, and feel free to fork the project if you
> need something faster or more specific. Thanks for understanding! 🙂
>
> ☕ Enjoying my plugins?
>
> If you'd like to support my work, feel free to visit my Ko-fi page and buy me a coffee!
>
> Every contribution is greatly appreciated. Thank you for your support! ❤️
> 
> [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Y7P72C1WWC)

A discussion forum designed for engagement: reactions, questions with an accepted answer, tags,
unread tracking, discussion subscriptions with notifications, and weekly contribution streaks.
The interface is written in **React + TypeScript** using Moodle 5.3's new ESM stack (`js/esm`,
`react_autoinit`, `@moodlehq/design-system`).

## Installation

1. Copy the folder to `<moodle>/public/mod/hiveforum` (Moodle 5.1+: under `public/`).
2. Go to *Site administration > Notifications* to install or upgrade the database.
   Upgrading from 0.1.0 is supported (`db/upgrade.php`), with data migration.
3. Add the "Hiveforum" activity to a course.

The compiled `js/esm/build/` files are shipped with the plugin: nothing to build to use it.

## Features

| | |
|---|---|
| **List** | filters (all, unread, followed, open questions, unanswered, mine) with counters, instant search (titles and contents), clickable popular tags, sorting (activity, newest, most active, most reactions, most 👍, most replies), "Show more", "Mark all as read", synced URL (reload, back button, link sharing) |
| **New discussion** | inline panel: Discussion / Question type, title, tags (chips), Markdown editor; link to the full editor (TinyMCE + files) |
| **Thread** | opening post, collapsible nested replies, inline reply under any post, inline editing, deletion with confirmation (including the replies that depend on it), permalink `#p123` |
| **Questions** | "Accept answer" (author or moderator), a single accepted answer, shortcut to it below the question, "Mark as resolved" / "Reopen" |
| **Reactions** | 👍 ❤️ 💡 with optimistic updates |
| **Real time** | checks for new replies every 30 s while the tab is visible, "2 new replies" banner |
| **Groups** | separate and visible groups: list, counters, search, statistics, thread, web services, notifications and mentions limited to what the user is allowed to see; target group selection on creation; `moodle/site:accessallgroups` for "All participants" |
| **Subscriptions** | optional / automatic / forced / disabled modes (like mod_forum), forum subscription + per-discussion follow, "Notifications" menu (subscription, one notification per post or daily digest), "Subscriptions" page for teachers (bulk subscribe / unsubscribe) |
| **Notifications** | Moodle messages (popup, email, app) via ad hoc task; daily digest via scheduled task (5 pm); global switch `mod_hiveforum/enablenotifications` and per-activity setting |
| **Mentions** | `@` in the editor → autocomplete of participants who can see the discussion, link to the profile, single notification (even if the subscription is disabled) |
| **Posting** | "Students can start" setting: discussions and questions / discussions only / questions only / nothing |
| **Completion** | rules: discussions started, replies, posts, accepted answers |
| **Engagement report** | by period and by group: indicators, posts per week, sortable and exportable (CSV, Excel…) per-participant table |
| **Gamification** | 🔥 streak of consecutive weeks with a contribution (in the header and next to the name), "Teacher" badge |
| **Moderation** | pin, edit or delete any post, rename and re-tag a discussion |
| **Accessibility** | keyboard navigation, `aria-pressed` / `aria-live`, visible focus, `prefers-reduced-motion`, server-side `<noscript>` rendering |
| **Theming** | theme colors (`--bs-*`), Moodle dark mode (`data-bs-theme="dark"`), responsive |

## Architecture

```
hiveforum/
├── view.php, discuss.php       Pages: mount the React components (initial props = first page of data)
├── post.php                    Full editor (TinyMCE + files) and reply without JavaScript
├── classes/
│   ├── local/forum.php         Loaded activity (instance, cm, context) + ALL permission checks
│   ├── local/api.php           Business logic (read/write), no N+1 queries
│   ├── local/exporter.php      Data formatting for React and for web services
│   ├── external/*.php          11 AJAX web services (core_external), shared structures
│   ├── output/                 forum_page / thread_page (react_component_renderable), renderer, strings
│   ├── privacy/provider.php    Privacy API (GDPR): export, deletion
│   ├── task/notify_followers.php
│   └── event/                  Events (creation, update, deletion, reaction…)
├── backup/moodle2/             Backup / restore (with user data)
├── js/esm/src/                 React/TypeScript sources
│   ├── Forum.tsx, Thread.tsx   Root components
│   ├── forum/, thread/         Sub-components
│   └── common/                 repository (web services), i18n, Composer, ReactionBar, Icon…
├── js/esm/build/               Compiled modules (+ .dev.js used in developer mode)
├── templates/                  <noscript> rendering
├── styles.css                  Design (theme Bootstrap variables + "honey" color)
└── tests/                      PHPUnit (API, web services, privacy, backup/restore) + generator
```

Components are mounted by `core/react_autoinit` from
`data-react-component="@moodle/lms/mod_hiveforum/Forum"`. Language strings are sent
in the props for an immediate display in the right language.

## Development

From the Moodle root (after `npm install`):

```bash
npx grunt esm          # compiles js/esm/src -> js/esm/build (all components)
npx grunt esm:watch    # recompiles on the fly
vendor/bin/phpunit --testsuite mod_hiveforum_testsuite
```

In developer mode (`$CFG->cachejs = false`), Moodle serves the `.dev.js` files with sourcemaps.
`js/esm/src/swizzle.json` declares which components a theme can override (`scripts/swizzle.mjs`).

Version history: see [CHANGELOG.md](CHANGELOG.md).

## Compatibility

Moodle 5.3 minimum (`$plugin->requires = 2026100500`): the interface relies on the React/ESM stack
introduced in that version.

## Ideas for the future

- Behat tests
- Grading of contributions (`FEATURE_GRADE_HAS_GRADE`)
- User-configurable digest sending time
