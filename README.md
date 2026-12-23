<p align="center"><img src="pictures/icon.png" width="112" alt="The Sitewick icon"></p>
<h1 align="center">Sitewick</h1>

<p align="center"><strong>Website audits. Clear insights. Practical fixes.</strong><br>
A desktop app that checks how a website is set up, and explains what it finds in plain language.</p>

<p align="center"><strong>English</strong> · <a href="README.nl.md">Nederlands</a></p>

<p align="center"><a href="#download">Download</a> · <a href="#what-it-checks">What it checks</a> · <a href="#a-look-inside">A look inside</a> · <a href="#your-scans-stay-yours">Privacy</a> · <a href="#good-to-know">Good to know</a> · <a href="#questions-and-problems">Questions</a></p>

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

**[Download the newest version](../../releases/latest)** and choose the file for your computer:

| Your computer | File |
|---|---|
| Mac with Apple silicon or Intel, macOS 15 or later | `Sitewick-…-macOS.zip` |
| Ordinary PC with Windows 10 or 11 | `Sitewick-…-Windows-x64-setup.exe` |
| Windows 11 on an ARM processor, such as Snapdragon | `Sitewick-…-Windows-ARM64-setup.exe` |
| Ordinary PC with Ubuntu 22.04 or 24.04 | `Sitewick-…-Linux-x64.deb` |
| Ubuntu 24.04 on an ARM processor | `Sitewick-…-Linux-ARM64.deb` |

The guide is in the app, under **Help**.

### On a Mac

Open the ZIP and move *Sitewick* to your *Applications* folder. Every Mac version published here is signed with a Developer ID and checked by Apple.

### On Windows

The Windows version is **not signed**, so Windows cannot tell you who made it. It shows a warning when you open the file. First check that you have the file from this page. Open PowerShell in the folder with your download and enter:

```powershell
Get-FileHash .\Sitewick-*-setup.exe
```

Compare the result with the SHA-256 on the release page. Capital letters make no difference.

- **The same?** Open the file. If Windows says that it protected your PC, choose **More info** and then **Run anyway**.
- **Different?** Delete the file and do not open it.

Some computers with Windows 11 use Smart App Control. It can block Sitewick completely, and [Windows allows no exception for a single app](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions). Leave that protection on. Sitewick then does not work on that computer.

Sitewick needs Microsoft WebView2, which is part of Windows 11. If it is missing, the setup program downloads it from Microsoft.

### On Linux

Open a terminal in the folder with your download and compare the SHA-256 with the one on the release page:

```bash
sha256sum Sitewick-*.deb
```

Is it the same? Then install the file. If not, delete it.

```bash
sudo apt install ./Sitewick-*.deb
```

Then open Sitewick from your applications. The Linux version is not signed either.

### Updates

Sitewick does not look for new versions by itself. To hear about them, choose **Watch → Custom → Releases** at the top of this page. To update, quit Sitewick first. On a Mac, move the new version over the old one. On Windows and Linux, install the new file. Your websites and scans stay.

## Good to know

- A good result does not prove that a website is secure. Sitewick reads what the server sends and does not try to break in.
- Your websites and scans are in a folder called `app.sitewick.desktop`. On a Mac it is in `~/Library/Application Support`, on Windows in `%APPDATA%` and on Linux in `~/.local/share`. They are not encrypted. An uninstaller that removes Sitewick "with its files" or "app data" removes them too. Keep a backup, under **Settings**, if you want to keep your scans.
- The Mac version is tested on macOS 15 and macOS 27.
- The Windows and Linux versions passed automatic tests on Windows 11 for ARM, Windows Server, Ubuntu 22.04 and Ubuntu 24.04. The Windows version was also tried by hand on a PC with Windows 10, and worked without errors. Not tried yet: an ordinary PC with Windows 11, and the Linux version on an ordinary PC.

## Questions and problems

- **A question, or something that does not work?** [Open an issue](../../issues/new), in English or Dutch. You need a free GitHub account. Say which version of Sitewick and which system you use. Everyone can read it, so leave out customer names, private addresses, reports and backups.
- **A security problem in Sitewick itself?** Do not open an issue. [Report it privately](../../security/advisories/new), so that only the maker can read it.

There is no fixed time for an answer.

## License

Sitewick is free to use, at home and at work, also for paid work for customers. It is not open source, and this page holds the downloads, not the source code. [License.txt](License.txt) tells what you may and may not do. The reports you make are yours.

Sitewick contains parts made by others. [Third-Party Notices.txt](<Third-Party Notices.txt>) names them, with their licenses. You can read both in the app, under **Help → License**. The Windows and Linux versions contain a few more parts, listed in [Package Notices.txt](<Package Notices.txt>).
