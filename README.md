# TrueCrew

Training platform that lets franchises deliver modular training to team members, who earn position roles as they complete it.

## Wireframe app

A working, clickable wireframe of TrueCrew, served by GitHub Pages from `index.html`. It is a single static page (no build step) with its images in `img/`.

- **Sign in:** the demo account is pre-filled; any username signs in as Andrew (a manager). Sign-up business code: `CULV-1024`.
- **Crew:** dashboard, training tiles, video lessons, quizzes, certificates, training requests.
- **Manager:** reports, create/edit modules (paragraphs, videos, tests), assign modules, manage employees, announcements.
- **Settings** (avatar menu): light/dark theme, the **Change Log** (every change made through Claude; also in `CHANGELOG.md`), "View as" another employee, and "Reset demo data".
- **Fonts:** Brothers Bold (headers) and Gotham Rounded (body) per the Brand Guide. They're licensed, so see `fonts/README.md` for how they're loaded.

Data is saved in the browser's localStorage, so each visitor has their own copy of the demo.
