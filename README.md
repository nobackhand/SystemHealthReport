# System Health Report

Double-click one file and get a health report about your Windows PC, with a grade from A to F.
It looks at blue screens, disks, memory, start-up time, crashed programs and failed updates, and suggests what to do about anything it finds.

![Example report with grade A, a scorecard and details per section](docs/report-example.png)

*Example with invented data.*

## Run it

1. Download `SystemHealthReport.bat` and put it in a folder of your own, for example `Documents\HealthReport`.
2. Double-click it and answer **Yes** when Windows asks for administrator rights.
3. Press **Enter** to run every section, or type a number to switch a section off first.
4. Open the newest `HealthReport_….html` in the same folder.

It is made for Windows 10 and 11 and uses only what is already part of Windows.
Windows may warn you because the file was downloaded and is not signed. It is plain text: right-click it and choose **Edit** to read it before you run it.

## Why it asks for administrator rights

Windows shows some facts only to administrators: how long the PC takes to start, disk temperature and wear, and details about sleep and battery.

With these rights the script only reads. It changes no settings, installs nothing and sends nothing over the internet. It writes these files, all next to the script:

| File | Content |
|---|---|
| `HealthReport_<date>_<time>.html` | the report, for your browser |
| `HealthReport_<date>_<time>.txt` | the same report as plain text |
| `HealthHistory.json` | grade and key numbers of the last 30 runs, to show what changed |

One temporary file with sleep data is created in your temp folder and deleted again.

If someone else types in their administrator password for you, the report belongs to that account and only an administrator can open it.

## Before you share a report

Read it first. A report contains:

- the computer name, Windows version and processor
- disk models, drive names and free space
- network adapter names, which can include the name of a VPN
- names of programs that crashed, stopped responding or slowed down the start
- dates and times of starts, shutdowns and crashes

It does not collect serial numbers, passwords, documents, IP addresses or your user name. A name you gave to a drive or computer yourself is shown as it is.

## How the grade works

| Check | Points |
|---|---|
| Blue screens and power loss, last 30 days | 25 |
| Disk health | 20 |
| Windows stability index | 15 |
| Memory in use | 10 |
| Start-up time | 10 |
| Crashed or frozen programs, last 30 days | 10 |
| Failed updates, last 30 days | 10 |

90 points or more is an A, 75 a B, 60 a C, 40 a D.
Only what could be measured counts, and the points are scaled to 100. If less than half could be measured, the report shows `?` instead of a grade. A disk that reports a problem gives a D at best.

A good grade is not a guarantee. Keep a backup either way.

## Options

For the command line:

| Option | Effect |
|---|---|
| `/all` | run every section without the menu |
| `/quiet` or `/q` | the same, without the menu |
| `/sections:disk,memory` | run only these sections |
| `/clipboard` | also copy the text report to the clipboard |

Sections: `sysinfo`, `stability`, `boot`, `memory`, `disk`, `crashes`, `network`.

The window stays open at the end until you press a key.

## Remove it

Delete `SystemHealthReport.bat`, the `HealthReport_…` files and `HealthHistory.json`. Nothing else is left on your PC.
