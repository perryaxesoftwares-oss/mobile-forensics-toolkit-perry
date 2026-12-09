# 📱 Mobile Forensics Study Notes

Open-source mobile forensics tooling — notes, workflows, and hands-on lab guidance
for students, DFIR practitioners, and security researchers.

> ⚠️ **Authorization required.** Every tool and workflow here is for devices you
> **own** or have **explicit written permission** to examine. Unauthorized device
> access is illegal in most jurisdictions (CFAA, UK Computer Misuse Act, etc.).
> See [legal-and-ethics.md](legal-and-ethics.md) before you start.

---

## Why this repo

Commercial mobile forensics suites are expensive and opaque. The open-source
ecosystem covers a surprising amount of the same ground — acquisition, parsing,
and IOC hunting — and reading the source teaches you *how* artifacts are
recovered, not just that they were. These notes are my working study material;
fork them, run the labs on your own devices, and build on them.

---

## Study guide

Start with [iOS malware research: safe, comprehensive overview](research/ios-malware-research.md) for a defensive introduction to iOS threats, platform protections, safe analysis methods, lab setup, detection, and incident response.

---

## The toolkit (7 tools)

| # | Tool | Platform | What it does | Repo |
|---|------|----------|--------------|------|
| 1 | **MVT** — Mobile Verification Toolkit | iOS / Android | Scans backups & filesystems for traces of Pegasus, Predator, and stalkerware. Built by Amnesty Security Lab. | `mvt-project/mvt` |
| 2 | **pymobiledevice3** | iOS | Pure-Python implementation of Apple device protocols. Full iTunes-style backups from the CLI. | `doronz88/pymobiledevice3` |
| 3 | **UFADE** — Universal Forensic Apple Device Extractor | iOS | GUI automation for Apple acquisition; output loads directly into Cellebrite Physical Analyzer. | `Picocecy/UFADE` |
| 4 | **androidqf** | Android | Single Go binary — pulls a triage package over ADB. Built by Amnesty Tech. | `mvt-project/androidqf` |
| 5 | **ALEAPP** — Android Logs, Events, and Protobuf Parser | Android | Parses an extraction into a searchable HTML report; 833+ artifact parsers. | `abrignoni/ALEAPP` |
| 6 | **iLEAPP** — iOS Logs, Events, and Plist Parser | iOS | iOS counterpart to ALEAPP. Validates and surfaces artifacts commercial tools miss. | `abrignoni/iLEAPP` |
| 7 | **whapa** — WhatsApp Parser Toolset | Android / iOS | Parses WhatsApp data, decrypts crypt12/14/15, pulls backups from Google Drive. | `B16f00t/whapa` |

All open-source. All on GitHub under those exact names. ⭐ them, read the code,
file issues — that's how you learn.

---

## Suggested lab workflow

### iOS triage
1. **Acquire** — `pymobiledevice3` (CLI, scriptable) or `UFADE` (GUI, Cellebrite-ready output)
2. **Hunt** — `mvt-ios check-backup` against the acquisition for mercenary-spyware IOCs
3. **Parse** — `iLEAPP` for the deep artifact sweep

### Android triage
1. **Acquire** — `androidqf` over ADB (triage package, fast)
2. **Hunt** — `mvt-android check-androidqf` for spyware traces
3. **Parse** — `ALEAPP` for the full HTML report
4. **Chat artifacts** — `whapa` for WhatsApp databases and backups

Full command-level walkthroughs live in [`workflows/`](workflows/).

---

## How to study this

- **Set up a lab device.** Old iPhone + cheap Android. Wipe them. You own them.
- **Reproduce, don't memorize.** Run each tool, break it, read the errors.
- **Read the parsers.** ALEAPP/iLEAPP modules are short and teach you *how* on-device artifacts are represented.
- **Document IOCs.** MVT output is a great starting point for a personal IOC notes file.

---

## Legal & ethics

Read [legal-and-ethics.md](legal-and-ethics.md). Short version: **own it or get it in writing.**
Forensic soundness (write-blocking, hashing, chain of custody) matters too — these
notes flag where open-source tooling diverges from evidentiary standards.

---

## Contributing

PRs welcome — new parsers, corrections, lab walkthroughs. See [CONTRIBUTING.md](CONTRIBUTING.md).
Keep it authorized-use-only.

---

*Maintained by [your name] — DFIR / mobile security research.*
