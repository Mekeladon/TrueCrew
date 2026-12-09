# TrueCrew Change Log

Every change made to the TrueCrew wireframes through Claude, newest first. Each version has a picture of what the wireframes looked like just before that update.
The same list appears in the app under **Settings → Change Log** (the `CHANGELOG` list in `index.html`).

## Version 1.23 — 12/9/2026

<img src="img/changelog/v1.23-before.jpg" width="240" alt="Before: Settings in version 1.22 on GitHub Pages"><br>
*Before: Settings in version 1.22 on GitHub Pages, with no A/B switch for regular visitors*

### A/B switch on GitHub Pages too (App)
- Settings → Demo Tools now always has the A/B variant switch, including on the GitHub Pages site. Before, it only showed inside Claude or when previewing with `?variant=`.
- Switching keeps the new variant on that device, unless it is a `?variant=` preview, and tells Clarity the new variant.
- Switching also tags the visit `variant_switched = yes` in Clarity. These visitors didn't stay in the variant they were randomly given, so you can filter them out of the A/B comparison.

## Version 1.22 — 12/9/2026

<img src="img/changelog/v1.22-before.jpg" width="240" alt="Before: Jenna Cole's Employee Training Report in variant A, version 1.21"><br>
*Before: Jenna Cole's Employee Training Report in variant A, version 1.21. Nothing on screen changes*

### Clarity "completed" event (App)
- Saving the PDF of Jenna Cole's Employee Training Report now also sends the Clarity event `completed`, with `clarity("event", "completed")`. The `print_report` event and the `print_report` and `time_to_complete` tags are still sent too.
- As before, only the first save in each visit counts, in either variant.

## Version 1.21 — 12/9/2026

<img src="img/changelog/v1.21-before.jpg" width="240" alt="Before: Jenna Cole's Employee Training Report in variant A"><br>
*Before: Jenna Cole's Employee Training Report in variant A, version 1.20. Nothing on screen changes*

### Clarity measures printing Jenna Cole's training report (App)
- When someone saves the PDF of Jenna Cole's Employee Training Report, the app tells Microsoft Clarity. It sends the event `print_report`, the tag `print_report = completed`, and the tag `time_to_complete`. It works in both variants: from the Reports dropdown in variant A, and from Jenna's employee page in variant B.
- `time_to_complete` is the time from opening the site to saving the PDF: `0-10s`, `10-30s`, `30-60s`, `60s+` (one to two minutes) or `120s+` (two minutes or more).
- Only the first save in each visit is counted, and only if the PDF is actually saved. Nothing on screen changes, and Clarity only runs on the GitHub Pages site.

## Version 1.20 — 12/9/2026

<img src="img/changelog/v1.20-before.jpg" width="240" alt="Before: variant B employee page in version 1.19"><br>
*Before: Variant B employee page in version 1.19, with a separate Training box beside Certifications*

### Variant B: assign training from the Training Report (App)
- In variant B, the employee page no longer has a separate Training box.
- The employee's Training Report has a new Action column instead: Assign for a position they have not started, Approve for one they requested, and Remove for training in progress. Required modules show Required, because they can't be removed. Finished positions show Certified.
- The report updates right away after each action, and the page stays where it was. Certifications now uses the full width.
- Copy and the PDF leave out the Action column. Variant A is unchanged.

## Version 1.19 — 12/9/2026

<img src="img/changelog/v1.19-before.jpg" width="240" alt="Before: Reports in version 1.18"><br>
*Before: Reports in version 1.18, with the Employee Training Report picked from the dropdown. Variant A keeps this*

### A/B test: variant A and variant B (App)
- Everything up to version 1.18 is now variant A. Each first-time visitor is randomly put in variant A or B, and their browser remembers it, so they see the same variant when they come back.
- Add `?variant=a` or `?variant=b` to the address to preview a variant, for example `…/TrueCrew/?variant=b`. A preview lasts for that visit only and does not change the visitor's own assignment.
- Each visit tells Microsoft Clarity which variant it is, with `clarity("set", "variant", "A")` or `("variant", "B")`. Preview visits are also tagged `preview = yes`, so they can be filtered out.
- Inside Claude the address can't carry `?variant=`, so Settings → Demo Tools has an A/B switch there. It also shows while previewing, but never to regular visitors.

### Variant B: employee reports on employee pages (App)
- In variant B, the Manager page's report box is titled Training Report and has no dropdown. It always shows the overall report, with Download PDF and Copy.
- Each employee's page, opened from Manage Employees, has their own Training Report showing every position's status, certified date and progress, with Download PDF and Copy for that employee.

## Version 1.18 — 12/9/2026

<img src="img/changelog/v1.18-before.jpg" width="240" alt="Before: Manage Employees in version 1.17 at 820 pixels wide"><br>
*Before: Manage Employees in version 1.17 at the width of the Claude side panel (820 pixels), with columns running into each other*

### Manage Employees no longer overlaps (App)
- In version 1.17 the Manage Employees columns had fixed widths, so below about 900 pixels the role tags, phone numbers, dates and Manage buttons spilled into the next column.
- On wide screens the columns now size themselves to fit what is in them.
- When the box is narrower, such as on a tablet held upright, in the Claude side panel or on a phone, each employee becomes a small card. The card has the name and Manage button on top, and role, phone, email and start date in labeled columns below. On phones those details sit two per row.
- Every table on every page was checked at widths from 360 to 1920 pixels, and nothing overlaps.

## Version 1.17 — 12/9/2026

<img src="img/changelog/v1.17-before.jpg" width="240" alt="Before: Manager tools in version 1.16"><br>
*Before: Manager tools in version 1.16: Manage Employee was a dropdown, and the side-by-side boxes did not line up*

### Manage Employees lists everyone (App)
- On the Manager page, Manage Employees is now a table of every employee instead of a dropdown, with columns for role (Manager or Crew Member), phone number, email and start date. Each name also shows the person's job title.
- Click a row, or its Manage button, to open that employee's page. A search box filters by name, role, phone or email.
- Employees now have a phone number and start date. They can be set in Add Employee and changed on the employee page, and the Employee Training Report PDF includes them. The sample crew has made-up 555 numbers and start dates, and people who sign up get today as their start date.

### Side-by-side boxes line up (App)
- When boxes sit next to each other on wider screens, their contents now start at the top and line up across the row. Before, some boxes centered their contents vertically.
- Those boxes have less padding at the top and bottom. Create Module and Edit Module have their arrow buttons level with the heading.
- Manage Employees and Announcements now use the full width.

## Version 1.16 — 12/8/2026

<img src="img/changelog/v1.16-before.jpg" width="240" alt="Before: dashboard in version 1.15"><br>
*Before: Dashboard in version 1.15. Clarity does not change how any screen looks*

### Microsoft Clarity added (App)
- The Microsoft Clarity tracking code (project zpy9ootfun) is now on the page, so Clarity can record visits, heatmaps and session replays.
- It works on the GitHub Pages site once this is pushed to main. Inside Claude, outside scripts are blocked, so Clarity does not run in the app there.
- Nothing on screen changes.

## Version 1.15 — 12/8/2026

<img src="img/changelog/v1.15-before.jpg" width="240" alt="Before: dashboard in version 1.14 on a computer"><br>
*Before: Dashboard in version 1.14 on a computer, with a narrow column and wide side margins*

### Wider layout for computers and tablets (App)
- Pages now use up to 1280 pixels of width instead of 700, so the side margins on wide screens are much smaller. The menu bar, page title and content line up on the same edges.
- On computers and tablets held sideways, panels sit side by side. The dashboard shows Announcements next to You're Trained On. The Manager page shows its tools in two columns under Reports, and the employee page and Settings use two columns too.
- The Overall Training Report and the training tiles use the full width.
- Lessons, videos, quizzes, certificates and the module editor stay a comfortable reading width.
- Tablets held upright and phones keep a single column, with smaller margins on small screens.

## Version 1.14 — 12/8/2026

<img src="img/changelog/v1.14-before.jpg" width="240" alt="Before: the TrueCrew app in Claude, still the original version"><br>
*Before: The TrueCrew app in Claude before this update, still the original version from 12/2*

### App in Claude brought up to date (Claude)
- The TrueCrew app in Claude now has everything on the claude branch, so new changes can be tested there before they go to the live site.
- From now on, the app in Claude is updated with every change, and the live site only when you say to push.

### Download PDF works inside Claude (App)
- Inside Claude, Download PDF asks you to confirm saving the file. On the live site it downloads straight away, as before.

## Version 1.13 — 12/7/2026

<img src="img/changelog/v1.13-before.jpg" width="240" alt="Before: dashboard announcements in version 1.12"><br>
*Before: Dashboard announcements in version 1.12, showing the acknowledged count to managers*

### Acknowledgment counts only on the Manager page (App)
- The dashboard no longer shows how many people have acknowledged an announcement, even to managers. Everyone just sees the announcement and their own Acknowledge button or acknowledged date.
- The counts, and the lists of who has and has not acknowledged each announcement, are still on the Manager page under Announcements.

## Version 1.12 — 12/7/2026

<img src="img/changelog/v1.12-before.jpg" width="240" alt="Before: Overall Training Report in version 1.11"><br>
*Before: Overall Training Report in version 1.11, without top priorities*

### Top priorities in the Overall Training Report (App)
- The top of the Overall Training Report now shows the 3 positions furthest from their goal, ranked by how many more trained people each needs. Ties go to the position that has met less of its goal.
- Each card shows how many more people need training, how many are trained against the goal, and how many are in training, with a progress bar.
- See who opens that position's list of who is trained, in training and not started, so you can assign training right away.
- The list updates when a goal is changed. Positions with no goal, or whose goal is met, are left out. The PDF report starts with the same top 3.

## Version 1.11 — 12/7/2026

<img src="img/changelog/v1.11-before.jpg" width="240" alt="Before: Overall Training Report in version 1.10"><br>
*Before: Overall Training Report in version 1.10, with no goals*

### Training goals in the Overall Training Report (App)
- A new Goal column on the far right shows how many people management wants trained on each position. Managers can type a new number right in the report. It saves as soon as they leave the box, and clearing the box removes the goal.
- Each Crew ready to work it bar has a dark vertical line where the goal falls, so you can see how far the crew is from it. The count turns green once the goal is met. The line turns red if the goal is higher than the number of employees.
- Every position starts with a sample goal. The Goal column and goal lines are in the PDF too, and Copy includes the goals.

### Required switch in Edit Module (App)
- Edit Module and Create Module have a Required switch. A required module is assigned to every employee who is not trained on it, including new hires.
- Turning Required off stops automatic assigning. People who already have the module keep it until a manager unassigns it.
- Crew Handbook and Food Safety start out required.

### Shorter Required label (App)
- On the employee page, required modules now just say Required instead of Required for everyone.

## Version 1.10 — 12/7/2026

<img src="img/changelog/v1.10-before.jpg" width="240" alt="Before: Andrew's Training page in version 1.9"><br>
*Before: Andrew's Training page in version 1.9, with only Cashier assigned*

### Crew Handbook and Food Safety required for everyone (App)
- Everyone who is not yet trained on the Crew Handbook or Food Safety now has them assigned automatically, including every current employee.
- New employees get both as soon as they are added or sign up. For new sign-ups, the Crew Handbook comes first.
- Their tiles on the Training page show a Required badge. On the employee page they show Required for everyone instead of an Unassign button.
- If a manager removes one of these certifications, the module is assigned again automatically.

### TrueCrew logo on PDF reports (App)
- The PDF reports now show the TrueCrew logo in the header instead of the word TrueCrew, and a small logo in the footer of every page.
- The logo is drawn from the logo file itself, so it stays sharp at any zoom.

## Version 1.9 — 12/7/2026

<img src="img/changelog/v1.9-before.jpg" width="240" alt="Before: dashboard announcements in version 1.8"><br>
*Before: Dashboard announcements in version 1.8, with no way to acknowledge them*

### Acknowledge announcements (App)
- Each announcement on the dashboard now has an Acknowledge button. New ones are marked with an orange edge and a count of how many are new.
- After you acknowledge one, it shows the date you did.
- Managers see how many people have acknowledged each announcement. On the Manager page, they can open it to see who has acknowledged it and when, and who has not yet.
- New announcements count as acknowledged by the manager who posts them.

### Crew Handbook module (App)
- A new Crew Handbook module in General covers the basics every employee needs: Showing Up (schedules, shift swaps, calling off, staying home when sick), Looking the Part (uniform and appearance) and Working Together (following the training as the one correct way, handling upset guests, respect and reporting).
- It has three lessons with readings and quizzes, plus a video spot. Chad and Gavin are already trained on it.

### Download reports as PDF (App)
- Manager → Reports has a new Download PDF button that saves the selected report as a PDF file.
- The Overall Training Report PDF has the position table and coverage bars, plus who is trained, in training and not started for every position. The Employee Training Report PDF shows each position's status, certified date and progress.
- Copy is still there for pasting into a doc or sheet.

## Version 1.8 — 12/7/2026

<img src="img/changelog/v1.8-before.jpg" width="240" alt="Before: Cashier drop-down in version 1.7"><br>
*Before: Cashier drop-down in version 1.7, with the 4 original demo employees*

### Personas added to the crew (App)
- The four personas are now employees: Chad Doe (Owner), Gavin Custard (Manager), Emanon Butter (Cashier) and Burger Wright (Kitchen). Andrew, Priya, Luis and Jenna stay too.
- Their training follows each persona. Chad has Food Safety and Manager. Gavin is trained on almost every station. Emanon is trained on Cashier, is partway through Custard and has requested Drive Thru. Burger is trained on most kitchen stations, is assigned Food Safety and has requested Prep.
- Chad and Gavin have manager access. Owner and Manager were added to the job titles on the employee page.

## Version 1.7 — 12/7/2026

<img src="img/changelog/v1.7-before.jpg" width="240" alt="Before: Overall Training Report in version 1.6"><br>
*Before: Overall Training Report in version 1.6, without Digital*

### Digital kept, Fryers name back (App)
- Digital is back as a Front of House position, for Curdside and DoorDash orders. Its new starter module has two lessons, Curdside Pickup and DoorDash & Delivery Orders, each with a reading and a quiz, plus a video spot.
- Priya Shah's Digital certificate is back.
- Fryer is named Fryers again.

## Version 1.6 — 12/7/2026

<img src="img/changelog/v1.6-before.jpg" width="240" alt="Before: Overall Training Report in version 1.5"><br>
*Before: Overall Training Report in version 1.5, with 7 positions*

### All Culver's positions, with starter modules (App)
- Front of House is now Cashier, Set, Drive Thru, Runner and Custard. Back of House is now Dishes, Fryer, Buns, Grill, Middle and Prep.
- A new General category has a Food Safety module and a Manager module.
- Every position has a basic training module: two or three lessons, each with a short reading and a two-question quiz, plus a spot for a training video in the first lesson. Cashier keeps its existing lessons.
- The lessons use general food-service practice and public Culver's details, such as ButterBurgers and Fresh Frozen Custard. Managers can change any of it in Edit Module.
- Runner, Custard, Buns, Middle, Prep, Food Safety and Manager have simple brand-colored pictures until real photos are added.
- Digital was removed because it is not on the new list, along with its certificate on Priya Shah. Fryers is now named Fryer.

## Version 1.5 — 12/7/2026

<img src="img/changelog/v1.5-before.jpg" width="240" alt="Before: Fryers drop-down in version 1.4"><br>
*Before: Fryers drop-down in version 1.4, with no way to assign from it*

### Assign training from the report drop-down (App)
- In the Overall Training Report drop-down, everyone under Not started now has an Assign button. It assigns that position to them right away, and they move to In training. You no longer have to open their employee page.
- For someone who requested the training, the button says Approve and approves their request.
- Assign all, at the bottom of Not started, assigns the position to everyone in that list at once.
- The drop-down stays open after assigning, so you can keep going.

## Version 1.4 — 12/7/2026

<img src="img/changelog/v1.4-before.jpg" width="240" alt="Before: Overall Training Report in version 1.3"><br>
*Before: Overall Training Report in version 1.3, showing only counts*

### Report drop-downs for each position (App)
- In Manager → Reports → Overall Training Report, click a position (for example Cashier) to open a list of who is Trained, In training and Not started. Click it again to close it.
- Trained shows the date each person was certified. In training shows how far along each person is. Not started marks anyone who has requested that training.
- Click a name to go to that employee's page. Positions you open stay open when you switch the report and come back.

## Version 1.3 — 12/7/2026

<img src="img/changelog/v1.3-before.jpg" width="240" alt="Before: Change Log page in version 1.2"><br>
*Before: Change Log page in version 1.2, before pictures were added*

### Before pictures on the Change Log (App)
- Each version on the Change Log now shows a small picture of what the wireframes looked like just before that update. Click a picture to see it larger.
- The pictures are real screenshots of the earlier versions, rebuilt from the saved history and shown with the fonts they used then. The first one is the original HiFi Wireframe PDF.

### Header lettering fixed (App)
- Version 1.2 stopped headers from showing in small capitals when the stand-in header font is used. Headers show in small capitals again, as in the wireframes.

## Version 1.2 — 12/7/2026

<img src="img/changelog/v1.2-before.jpg" width="240" alt="Before: Settings in version 1.1"><br>
*Before: Settings in version 1.1, before the brand fonts and Change Log*

### Brand fonts (App)
- Headers (page titles, card headings, big buttons, percentages, certificates) now use **Brothers Bold**, and body text uses **Gotham Rounded**, as set in the Brand Guide.
- Gotham Rounded was listed after the stand-in font before, so it never showed. It now comes first.
- The fonts load from a copy installed on the computer, an Adobe Fonts web project, or licensed webfont files. Alfa Slab One and Nunito only show when a brand font is not available.

### Change Log page (App)
- Added a Change Log, opened from Settings (profile picture → Settings → View Change Log).
- It lists every change made to the wireframes through Claude, newest first.

## Version 1.1 — 12/2/2026

<img src="img/changelog/v1.1-before.jpg" width="240" alt="Before: PDF viewer page"><br>
*Before: GitHub Pages earlier on 12/2, a viewer for the HiFi Wireframe PDF screens*

### Wireframe app published to GitHub Pages (GitHub)
- Put the working TrueCrew wireframe app on the `main` and `claude` branches so GitHub Pages can serve it.
- This replaced a page made earlier the same day that only showed the HiFi Wireframe PDF screens as pictures.

### claude branch created (GitHub)
- Created the `claude` branch. Changes are made there and copied to `main`.

## Version 1.0 — before 12/2/2026

<img src="img/changelog/v1.0-before.jpg" width="240" alt="Before: original HiFi Wireframe PDF"><br>
*Before: the original HiFi Wireframe (PDF), Dashboard screen*

### Clickable wireframe app built from the HiFi Wireframes (App)
- Built in an earlier Claude chat. The individual changes from that chat were not recorded, so this entry sums up what the app had at that point.
- Crew screens: sign in and sign up, dashboard, training, video lessons, quizzes and certificates.
- Manager screens: reports, create and edit modules, assign training, manage employees and announcements.
- Settings with light and dark themes, and demo tools.
