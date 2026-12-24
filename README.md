# Certification Refresh Tracker (Demo)

A browser tool that flags employees who are about to lose an operational certification because they haven't used it recently. Team leads can send them to a refresher before the deadline and track progress.

> **This is a portfolio demo.** All names, IDs, teams and certifications are fictional and generated in the browser. It isn't connected to any company system or data. It's a generic version of a tool I designed and launched for a training team.

**[Live demo](https://yoshi8989.github.io/cert-refresh-tracker/)** · Built by **Jashua Lopez** · [GitHub](https://github.com/Yoshi8989) · [Handshake](https://snhu.joinhandshake.com/profiles/waftub)

![Screenshot](screenshot.png)

## The problem

In a large operation, employees hold certifications for specific equipment and processes. If someone doesn't use a certification for a while, it has to be refreshed. If it isn't refreshed in time, it's lost, and the employee needs full retraining. The information was in a large report with thousands of rows, so the employees at risk were hard to spot, and nobody tracked who had been sent to a refresher.

## The solution

A single-page tracker that:

- **Applies the refresh rules automatically.** A refresher is due after **90 days** without using a certification, and the certification is lost at **180 days**. Certifications can have their own window. In the demo, *Hazmat Handling* is due at 80 days and lost at 90.
- **Tracks only active employees.** People on leave are exempt.
- **Sorts by urgency:** days until the certification is lost, with flags for already lost, 14 days or less, 15–30 days and more than 30 days.
- **Tracks refresher status:** Not sent, Sent to refresher, In progress, Completed. You can update one employee or select many at once, and every change can be undone.
- **Filters by shift** (Day / Night / Flex), team lead, team, certification, status or search. The shift choice is remembered.
- **Plans ahead:** a "Coming up in 14 days" view shows employees about to reach the refresher mark.
- **Generates a team alert:** a ready-to-paste summary of urgent employees grouped by team lead, for a team chat channel.

  ![Team alert example](alert.png)

- **Imports and exports CSV:** upload a new roster at any time and export the filtered list.

Day counts are recalculated from today's date every time the page opens.

## How to run it

No build step and no dependencies. Open `index.html` in any modern browser, or publish the repo with **GitHub Pages** (Settings → Pages → deploy from the `main` branch).

To try your own data, use **Upload roster CSV** with a file in the same format as `sample-roster.csv`:

| Column | Example |
|---|---|
| Employee ID | E20003 |
| Name | Riley Hollis |
| Team Lead | Dana Whitfield |
| Shift | Night |
| Team | Picking |
| Certification | Forklift |
| Status | Active |
| Last Used | 2026-09-10 |
| Last Refresh | 2026-03-02 |

Statuses and the uploaded roster are saved in your browser (localStorage). **Reset demo** clears them.

## Tech

- Plain HTML, CSS and JavaScript in one file
- Seeded random data generator, so every visitor sees realistic data that stays current
- CSV parsing and export without libraries
- Accessible controls: labeled inputs, keyboard-friendly buttons, WCAG AA color contrast

## My role

- Found the problem: employees were losing certifications because refreshers were missed
- Wrote the business rules (refresh and loss windows, per-certification exceptions, active employees only, splitting by shift)
- Designed the workflow for team leads and trainers and tested it against real report data
- Rolled the internal version out to the training team and managers, with automated chat reminders on night shift
- Built it with an AI app-building assistant and checked its output against the business rules

## Results

*(Add your own numbers once you have them, for example: certifications refreshed before the deadline, or the drop in lost certifications.)*

## About me

**Jashua Lopez**, Learning and Training

- GitHub: [Yoshi8989](https://github.com/Yoshi8989)
- Handshake: [snhu.joinhandshake.com/profiles/waftub](https://snhu.joinhandshake.com/profiles/waftub)
- Live demo: [https://yoshi8989.github.io/cert-refresh-tracker/](https://yoshi8989.github.io/cert-refresh-tracker/)
