<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.en.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.en.svg">
  <img src="./banner-dark.en.svg" alt="Hiroshi Sumihara, Python developer in Goiânia" width="100%">
</picture>

<sub>[Versão em português](./README.md)</sub>

I'm a Python developer. I build and maintain the internal systems of the 3º Registro de Imóveis de Goiânia, a land registry office in Brazil: the intranet, the help desk and the public website. I work on all of it, from the database to the front end and from the server to automated deploys.

The code I write at work belongs to the office and lives in private repositories. Below I describe each system and my part in it. TrophyPop is personal and public.

## Projects

- **Employee portal**: the office's intranet, used every day by about 40 staff, with a feed, real-time chat, notifications, a document library and a timekeeping module integrated with the time clock system's API.<br>
  I'm the main author. I built the foundation, the chat, the feed, the timekeeping module and the operations side in Python, Flask and PostgreSQL. The suite has more than 1,700 automated tests. The updater tests each release against a copy of the database before switching over, and rolls back to the previous one if the new one fails.

- **Help desk**: IT tickets for the office, with a chat in every ticket, automatic statuses that show whose turn it is to act, reports on first-response and resolution time, and a module for internal tasks.<br>
  I started the project and built its foundation in Flask and PostgreSQL. I also wrote the rich text editor, with no library, and the automated deploy, which rolls back to the previous commit if the service fails its health check. These days the system is developed together with a teammate.

- **Public website**: the office's public site, with a catalog of services, required documents, application templates, fees and an FAQ.<br>
  I'm the main author, from the Flask back end to the tests and automated deploys. Content is versioned in code, with no database, and the Portuguese-language search is my own, tolerant of accents and plurals.

- **[TrophyPop](https://github.com/Hiroshi2909/TrophyPop)**: a personal project, a Windows tray app that shows console-inspired trophy pop-ups when the player unlocks Steam achievements.<br>
  I wrote it in C# and WPF (.NET 10) with no third-party dependencies. With no game running, the app stays idle until Windows signals a change, with no polling. Clips are recorded in H.264 through Media Foundation with hand-written COM interop, without ffmpeg.

## Technical details

<details>
<summary>Employee portal</summary>

Built with Python 3.12, Flask, SQLAlchemy 2 and PostgreSQL (SQLite in development). The pages use Jinja2 with hand-written JavaScript and CSS, no framework and no build step. On the server, nginx and systemd.

- It replaced a third-party intranet. That system's chat history was imported in full, read as a stream, with a dry-run mode.
- Real-time updates use long polling, with no WebSockets, and waiting requests don't hold a database connection.
- The timekeeping module has the monthly timesheet, adjustment and absence requests decided by HR, a live dashboard, vacations and days off. The time clock API has a tight hourly request quota, so the count is persisted, there are caches and a nightly read, and I wrote a quota simulator that runs offline.
- Official time comes from NTP instead of each person's machine clock.
- For deploys, the updater builds the new release in a separate folder, tests it against a copy of the database and only then switches. If the new release fails, it goes back to the previous one on its own.
- Tests are written with pytest and run on GitHub Actions on every push and pull request.
- On security and LGPD (Brazil's data protection law), the portal has scrypt password hashing, CSRF protection, a CSP with no inline scripts, upload validation, sensitive notes encrypted with AES-256-GCM, an audit trail and personal data kept out of the logs.
- Backups run daily, with a copy kept off the server. The move from SQLite to PostgreSQL was done with a rehearsal and a rollback path.
- The feed has posts, events, polls, comments and reactions. The chat has direct and group conversations, attachments, reactions and presence.
- The portal also has bell notifications and browser push that arrives even when the portal is closed, a document library with read receipts and search, a calendar, training with quizzes, personal notes, obligation tracking with due dates counted in business days, and group-based permissions.

</details>

<details>
<summary>Help desk</summary>

Built with Python, Flask, SQLAlchemy 2 and PostgreSQL (SQLite in development), with Jinja2 and plain JavaScript.

- Each ticket's status is derived from who wrote last and whether a technician is assigned, so it shows whose turn it is to act. Idle tickets close automatically.
- The chat updates through incremental polling with cursors. Notifications go out in the app, in the browser and by email.
- The rich text editor is my own, with no library, and its HTML is sanitized against an allowlist on the server, both on save and on display.
- Reports show first-response and resolution time (mean and median) and export to CSV.
- The module for the department's internal tasks has deadlines, checklists and review in up to 3 stages. There is also a 2D map of the workstations.
- Roles and permissions (RBAC) and auditing are part of the foundation.
- Deploys are automated: the script validates the commit, checks the service's health and returns to the previous commit if it fails.

</details>

<details>
<summary>Public website</summary>

Built with Python, Flask and Jinja2, with hand-written JavaScript and CSS. On the server, nginx and systemd. The site is public and the code is private.

- Content is versioned in code, with no database: changing the site means making a commit, and deploys are automated.
- The search is my own, in Portuguese and with no library, tolerant of accents and plurals, with field-weighted ranking and autocomplete.
- The fee calculator and the Google reviews are fetched through server routes, so the keys never reach the browser.
- The contact form has layered, invisible anti-spam, with no CAPTCHA and no external service.
- CSP with a per-request nonce, CSRF protection and rate limiting. Fonts and icons are self-hosted.
- Accessibility with VLibras, contrast, font size and keyboard navigation. Technical SEO with a sitemap and JSON-LD.
- About 90 pytest tests, including tests of security and privacy properties.

</details>

Contact: [LinkedIn](https://www.linkedin.com/in/hiroshi-sumihara)
