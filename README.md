<p align="center"><img src="docs/images/logo.png" width="72" alt="LR Nexus"></p>

<h1 align="center">LR Nexus</h1>

<p align="center"><b>Connect the dots across your LogRhythm SIEM.</b><br>
See what you really detect, what responds automatically, what's quietly broken, and what a change would break, in minutes.</p>

<p align="center"><a href="../../releases/latest"><b>⬇ Download the latest release</b></a> · <a href="docs/LR-Nexus-User-Guide.pdf">User guide (PDF)</a> · <a href="../../issues">Feedback &amp; issues</a></p>

![Data readiness on the ATT&CK matrix: green is detecting, blue a quick win, amber needs data, purple a blind rule.](docs/images/13-attack-data-readiness.png)

## Why "Nexus"?

A **nexus** is where everything connects. LogRhythm keeps its answers in many places: rules in the AI Engine, lists in the Admin API, and searches, alarm rules, SmartResponse actions and log sources in its databases. Each console shows one piece. LR Nexus **connects the dots** into one map, so you can follow any thread:
- from a technique to the rules that cover it;
- from a rule to the lists, log sources and automated actions it depends on;
- from a list to everything a change would touch.

**What a first run found on a LogRhythm 7.26 lab** (370 rules, 255 lists, 49 log sources):

| 22% | 78 | 24 | 1 of 370 |
|:---:|:---:|:---:|:---:|
| of relevant ATT&CK techniques actually covered | quick wins: data collected, no rule yet | log sources that had gone dark | detections with an automated response |

## What it finds, most security-critical first

| | Finds | Where |
|---|---|---|
| 🙈 | **Blind rules:** enabled detections whose data stopped arriving, so they can never fire | ATT&CK → Colour by → Data readiness |
| 🎯 | **Coverage gaps** ranked for your sector, region or a named threat group (APT34 / OilRig…) | ATT&CK matrix |
| 💔 | **Broken rules:** they point at missing, retired or empty lists | Rule health cards |
| 🤖 | **Automation gaps:** which detections trigger SmartResponse (SOAR) actions, and which high-risk ones wait for a human | SMARTRESPONSE column, SmartResponse view |
| 📢 | **Noisy, rare and silent rules** from 90 days of matches and alarms | Rule health cards |
| 🌑 | **Dark log sources:** stopped, never sent, or sending logs no parser recognises | Log sources, Hygiene board |
| 🗂️ | **Your rule inventory:** every rule classified by block types (correlation, threshold, unique values), classification, risk, and alarm or event only | AIE rules filters |
| 💣 | **Change impact:** everything that depends on a list, through nested lists | Used by, Mind Graph |
| 🧟 | **Detection debt:** orphaned lists, disabled rules, references to things that no longer exist | Hygiene board |
| 📊 | **"Are we covered?"** answered on one page, with trends | Posture report |

<table>
<tr>
<td width="50%"><img src="docs/images/12-attack-coverage.png" alt="ATT&CK coverage matrix"><br><sub>ATT&CK coverage, ranked for your sector and region</sub></td>
<td width="50%"><img src="docs/images/03-rules-health.png" alt="Rule health cards"><br><sub>Rule health: issues, noisy, silent and rare rules</sub></td>
</tr>
<tr>
<td><img src="docs/images/20-rules-classify.png" alt="Rule inventory"><br><sub>Classify rules by block types, classification, risk and alarm vs event</sub></td>
<td><img src="docs/images/21-smartresponse.png" alt="SmartResponse"><br><sub>What responds automatically, and which detection triggers it</sub></td>
</tr>
<tr>
<td><img src="docs/images/07-mind-graph.png" alt="Mind Graph"><br><sub>The Mind Graph: everything a list change would touch</sub></td>
<td><img src="docs/images/10-hygiene-board.png" alt="Hygiene board"><br><sub>The Hygiene board: detection debt in one place</sub></td>
</tr>
<tr>
<td><img src="docs/images/08-impact-check.png" alt="Impact check"><br><sub>Every change shows its impact first, and is audited</sub></td>
<td><img src="docs/images/18-posture-report.png" alt="Posture report"><br><sub>A one-page posture report for managers</sub></td>
</tr>
</table>

<sub>Screenshots come from a LogRhythm lab; host and user names are anonymised.</sub>

## Safe by design, and dark-site ready

- **Read-only by default.** List editing and rule enable / disable are separate opt-ins per connection, each with an impact check, a confirmation and an audit log. LR Nexus never creates, edits or deletes AIE rules, and never restarts the AI Engine.
- **Fully offline.** No internet, no cloud, no telemetry. The MITRE ATT&CK catalogue is built in and every report opens offline. It only ever talks to *your* LogRhythm server, so it works in air-gapped and other isolated sites.
- **Your secrets stay yours.** HTTPS only, with self-signed certificates pinned. The API token and SQL password live in Windows Credential Manager, never in a file. The optional SQL login only reads.
- **Light on the platform.** A refresh with nothing changed costs about two API calls.

## Get started in five minutes

1. **Download** `LRNexus-2.0.0-win-x64.zip` (version 2.0.0) from [Releases](../../releases/latest).
2. **Verify** the exe: `Get-FileHash .\LRNexus.exe -Algorithm SHA256` must match `SHA256SUMS.txt` in the zip.
3. **Run** `LRNexus.exe`. It's one portable file for Windows 10/11 or Windows Server 2016+, with nothing to install.
4. **Connect:** enter the Platform Manager host, API port (usually 8501) and an API token, then **Test connection** and **Save and connect**.
5. **Optional:** add a read-only SQL login (`db_datareader` on `LogRhythmEMDB`, plus optionally `LogRhythm_Alarms`, `LogRhythm_Events` and `LogRhythm_LogMart`) for rule activity, automation, data readiness, log source health and the posture report.

The exe isn't code-signed yet, so Windows SmartScreen may warn. If the hash matches, choose **More info → Run anyway**. The [user guide](docs/LR-Nexus-User-Guide.pdf) walks through every feature.

## Feedback

LR Nexus is a community tool, and your feedback decides what it checks next. Please [open an issue](../../issues/new/choose) for:
- bugs;
- ideas;
- the first thing it caught in your SIEM.

**Never post tokens, passwords, host names, IP addresses or customer data.** To report a security issue, see [SECURITY.md](SECURITY.md).

## Legal

LR Nexus is a free community tool. It is **not** an official LogRhythm or Exabeam product, and it is not supported by them. LogRhythm and Exabeam are trademarks of their respective owners.

MITRE ATT&CK® is a registered trademark of The MITRE Corporation. ATT&CK content is © The MITRE Corporation and is reproduced and distributed with its permission.

Released under the [MIT License](LICENSE).
