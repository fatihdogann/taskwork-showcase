# TaskWork

**English** · [Türkçe](README.tr.md)

**Tasks, calendar and habits in one place.**

TaskWork is a web and mobile planner combining tasks, scheduling, habits,
focus sessions and daily reviews in one personal workspace.

| Link | Access |
| --- | --- |
| [Live web app](https://taskwork.mehmetfatihdogan.com.tr/) | Use in your browser |
| [Product and usage guide](https://taskwork.mehmetfatihdogan.com.tr/bilgi) | Features, screenshots and FAQs |
| [App Store](https://apps.apple.com/app/id6817678838) | iPhone app |
| [Google Play](https://play.google.com/store/apps/details?id=com.mehmetfatihdogan.taskwork) | Android app |

![TaskWork: task cards, categories and daily planning board](assets/pano-en.webp)

## Features

- **Task boards:** categories, cards, subtasks, labels, priorities and dates; drag-and-drop organization.
- **Daily workflow:** Today, Inbox and Completed views, search and filters.
- **Calendar:** events and tasks in the same schedule; ICS import/export and two-way Google Calendar transfer that runs only when you ask.
- **Habits:** recurring routines and daily completion tracking.
- **Focus:** work sessions and a timer; compare only your weekly focus total with friends.
- **Daily reviews:** notes, reflections and past entries.
- **Shared boards:** invite people by username, edit and assign cards together and see the change history.
- **Cross-device use:** start without an account, optional account sync, offline work, Turkish/English and light/dark themes.
- **Mobile extras:** Android and iPhone/iPad apps, a home screen widget and reminder notifications.
- **Your data:** export as JSON backup, CSV/Markdown tasks, PDF journal and ICS calendar.

<details>
<summary>Mobile journal view</summary>

<img src="assets/gunluk.png" alt="TaskWork mobile daily review" width="360">

</details>

## Technology

| Layer | Technology and purpose |
| --- | --- |
| Web | React, TypeScript, Vite; shared UI and application logic |
| Local data | Browser/device storage; offline records and editing |
| Accounts and sync | Supabase Auth, PostgreSQL and access policies |
| Mobile | Capacitor; packaging the shared web core for Android/iOS |
| Device integrations | Local notifications, calendar, sharing and platform bridges |
| Automated checks | Vitest, TypeScript, Biome and build checks |

## Architecture

```mermaid
flowchart LR
    Browser[Web browser] --> Core[React / TypeScript application core]
    Mobile[Android / iOS - Capacitor] --> Core
    Core --> Local[(Local device data)]
    Core <-->|Optional account sync| Cloud[Supabase Auth / PostgreSQL]
    Mobile --> Native[Notifications, calendar and platform bridges]
```

Web and mobile use the same application core. Platform features connect through
dedicated bridges. Local storage and account sync work together; server-side
policies restrict access to account data and shared boards.

## Developer

**Mehmet Fatih Doğan** — product/UI design, application logic, data and sync,
mobile integrations, tests and publishing.

[Portfolio & contact](https://mehmetfatihdogan.com.tr/en/) · [GitHub](https://github.com/fatihdogann)

This repository contains the product showcase and architecture overview.
Screenshots use sample data; privacy policies and terms are available on the live site.
