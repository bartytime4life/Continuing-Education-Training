<p align="center">
  <a href="docs/tour.md"><img width="100%" src="docs/banner.png" alt="Continuing Education &amp; Training. Whose renewal is still open? Desktop and phone views with fictional records."></a>
</p>

<p align="center">
  <strong><a href="https://github.com/bartytime4life/Business-Central-storage-Backup/releases/latest/download/BusinessSuiteDemoKit.zip">⬇ Download the customer demo kit (ZIP)</a></strong><br>
  11 interactive demos, screenshots and printable briefs · Extract the ZIP and open <strong>Start here.html</strong> · No installation required
</p>

<p align="center">
  <a href="https://github.com/bartytime4life/Continuing-Education-Training/actions/workflows/checks.yml"><img src="https://github.com/bartytime4life/Continuing-Education-Training/actions/workflows/checks.yml/badge.svg?branch=main" alt="Continuing Education &amp; Training checks on main"></a>
  <a href="docs/demo.html"><img src="https://img.shields.io/badge/interactive_demo-offline-07685c" alt="Offline interactive demo"></a>
  <a href="docs/brief.pdf"><img src="https://img.shields.io/badge/customer_brief-PDF-225675" alt="Printable customer brief"></a>
  <a href="#try-the-sample"><img src="https://img.shields.io/badge/Node.js-24%2B-24654b" alt="Node.js 24 or newer for the full app"></a>
</p>

<p align="center">
  <b><a href="docs/tour.md">Take the tour</a></b> ·
  <b><a href="#try-the-sample">Try the sample</a></b> ·
  <b><a href="docs/install.md">Install</a></b> ·
  <b><a href="docs/README.md">All guides</a></b> ·
  <b><a href="docs/brief.pdf">One-page PDF</a></b>
</p>

# Continuing Education & Training

**Who may drive the lift truck today, whose certificate runs out this month, and did last week's retry change anything?**

This is a training register for a small business. It keeps courses, deadlines, results and education hours for employees and contractors, and prints a transcript for each person. The whole team can use it, with an account for each user. It runs on your own computer, with no cloud account and nothing else to install beside Node.js.

![Ten sample deadlines on a time line. Two are overdue and five are due within 30 days.](docs/images/deadlines.png)

*Fictional people from the built-in sample.*

## Who is qualified today?

![Training matrix with learners down the side, courses across the top and the date each qualification runs out](docs/matrix.png)

**Matrix** answers that for the whole team. A check mark means the learner has passed and the renewal date has not gone by. Filter by role, search for a person, or save the view as CSV.

| Job | Where |
| --- | --- |
| Give every technician the same courses, new hires included | **Courses → Add requirement** |
| Sign off a whole class at once | **Courses → Record class** |
| Bring in your staff list from a spreadsheet | **People → Import CSV** |
| Fix a wrong entry without losing the history | **History → Void** |
| Move a deadline or excuse someone | **Assignments → Change** |
| Stop deadlines for someone who left and keep their transcript | **People → Transcript → Archive** |

[Phone layout](docs/phone.png) · [Business Suite connections](docs/suite.md)

## A retry never hides a deadline

![A retry gives no hours and leaves the deadline overdue. A pass adds three hours and moves the deadline 365 days ahead.](docs/images/retry-or-pass.png)

Only a pass moves the date and adds hours. The retry stays in the history. [How dates and hours work](docs/how-it-works.md#dates-and-hours).

## Try the sample

**In a browser, no installation.** [Open the offline example](docs/demo.html), choose **Download raw file** and open the saved file. Compare a retry with a pass.

**The real app, with a sample team.** Get [the ZIP](https://github.com/bartytime4life/Continuing-Education-Training/archive/refs/heads/main.zip), extract it, and with [Node.js 24](https://nodejs.org/) or newer run **Demo.cmd**, or `node server.mjs --demo` on any system. Then open [http://127.0.0.1:4401/](http://127.0.0.1:4401/).

1. Find Maya Chen's overdue lift truck evaluation. Choose **Record**, then **Needs retry**, and make up an instructor and evidence ID. She is still overdue.
2. Record a pass for the same assignment. See the new date and hours under **People > Transcript**.
3. Open **Matrix**. Her lift truck box now has a check mark.
4. Under **People**, add a person with the role Technician. Equipment isolation is assigned already, because the sample requires it for that role.

Stop with Ctrl+C. The sample forgets everything, and never contacts Workflow.

## Install

| You want | Do this |
| --- | --- |
| **The whole suite on Windows** | Run [BusinessSuiteSetup.exe](https://github.com/bartytime4life/Business-Central-storage-Backup/releases/latest/download/BusinessSuiteSetup.exe), then open **Start > Business Suite > Continuing Education & Training**. It includes daily backups and automatic updates. |
| **Only Training on Windows** | Extract the ZIP to a permanent folder and run **Install.cmd**, then **Launch.cmd**. |
| **Linux or macOS** | Run `node server.mjs` and open [http://127.0.0.1:4400/](http://127.0.0.1:4400/). |

The first visit creates the first manager. The [installation guide](docs/install.md) has each step, including importing your staff, phones and moving to another computer. The installer isn't signed, so Windows may warn you first.

## How it fits together

![Browsers connect to one server, which keeps one database. Workflow and Central Storage Backup are optional.](docs/images/how-it-works.png)

Training works alone. Connected to Workflow in the [Business Suite](docs/suite.md), each open course becomes a task that closes by itself after a pass. Names, hours and evidence stay in Training.

## All the guides

| Learn it | Run it | Look it up |
| --- | --- | --- |
| [Tour](docs/tour.md) | [Install](docs/install.md) | [Settings](docs/settings.md) |
| [User guide](docs/user-guide.md) | [Backups and recovery](docs/backup.md) | [Troubleshooting](docs/troubleshooting.md) |
| [How it works](docs/how-it-works.md) | [Security and privacy](docs/security.md) | [Development](docs/development.md) |
| [Business Suite connections](docs/suite.md) | [Uninstall](docs/uninstall.md) | [Help index](docs/README.md) |

## Know before you rely on it

- **Every account sees everyone.** Learners can't be limited to their own record.
- **No password reset.** [Make two managers](docs/security.md#passwords) on the first day.
- **It follows your dates and nothing else.** It doesn't know the law, accredit a course or decide that someone may do a job.
- **It keeps references, not documents.** Store certificates somewhere else and enter where they are.
- **Tested** on Windows and Linux by [the checks on every change](https://github.com/bartytime4life/Continuing-Education-Training/actions/workflows/checks.yml). [What they cover](docs/development.md#what-the-checks-cover).
