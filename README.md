<p align="center"><img src="pictures/icon.png" width="112" alt="The Sitewick icon"></p>
<h1 align="center">Sitewick</h1>

<p align="center"><strong>Website audits. Clear insights. Practical fixes.</strong><br>
A desktop app that checks how a website is set up, and explains what it finds in plain language.</p>

<p align="center"><strong>English</strong> · <a href="README.nl.md">Nederlands</a></p>

<p align="center"><a href="#download">Download</a> · <a href="#what-it-checks">What it checks</a> · <a href="#a-look-inside">A look inside</a> · <a href="#your-scans-stay-yours">Privacy</a> · <a href="#good-to-know">Good to know</a></p>

Enter the address of a page. Sitewick shows what the server sends back, what that means and what you can do about it. You do not need to be a developer to read the result, and your developer finds the evidence and examples behind it.

![The result of a scan in Sitewick: the grade C, and three points to start with](pictures/result.webp)

## Who it is for

- **Website owners** see which points to start with.
- **Freelancers and agencies** keep the pages of each customer together, compare scans over time and share a report with their own branding.
- **Developers and administrators** see the recorded evidence and the rule behind it.

## What it checks

Security gives a score and a grade. Eight optional modules read the same page: technical SEO, HTTP performance, resources, links, launch, accessibility, privacy and discoverability. They show observations without a grade.

Reports can be saved as PDF, HTML, Markdown, JSON or CSV. The app and the reports are in English and Dutch.

## A look inside

| Every finding is explained | See what changed |
|---|---|
| ![An opened finding with what it means and what you can do](pictures/explained.webp) | ![Two scans of the same page side by side, from C to A+](pictures/compare.webp) |

| A report for your customer | All websites together |
|---|---|
| ![The preview of a customer report](pictures/report.webp) | ![Four saved websites with their last grade](pictures/websites.webp) |

There is a light and a dark theme:

![The overview in the dark theme, with the pages that need attention](pictures/overview.webp)

*The websites in these pictures are invented.*

## Your scans stay yours

- **On your own computer.** There is no account, no tracking and no cloud service.
- **Small requests.** A scan reads the reply to one anonymous request, plus redirects on the same host. Sitewick runs no scripts, submits no forms and opens no links it finds. Extra requests, such as robots.txt, need your permission.

Only scan websites that you own or have permission to review.

## Download

You need a Mac with Apple silicon or Intel, and macOS 15 or later.

**[Download the newest version](../../releases/latest)**

1. Open [Releases](../../releases) and download `Sitewick-…-macOS.zip` of the newest version.
2. Open the ZIP and move *Sitewick* to your *Applications* folder.
3. Open Sitewick and enter an address. The guide is in the app, under **Help**.

Every version published here is signed with a Developer ID and checked by Apple.

### Updates

Sitewick does not look for new versions by itself. To hear about them, choose **Watch → Custom → Releases** at the top of this page. To update, quit Sitewick and move the new version over the old one. Your websites and scans stay.

## Good to know

- A good result does not prove that a website is secure. Sitewick reads what the server sends and does not try to break in.
- Your websites and scans are in `~/Library/Application Support/app.sitewick.desktop`. They are not encrypted. An uninstaller that removes Sitewick "with its files" removes them too. Keep a backup, under **Settings**, if you want to keep your scans.
- This page has a version for the Mac only.
- It is tested on macOS 15 and macOS 27.

## License

Sitewick is free to use, at home and at work, also for paid work for customers. It is not open source, and this page holds the downloads, not the source code. [License.txt](License.txt) tells what you may and may not do. The reports you make are yours.

Sitewick contains parts made by others. [Third-Party Notices.txt](<Third-Party Notices.txt>) names them, with their licenses. You can read both in the app, under **Help → License**.
