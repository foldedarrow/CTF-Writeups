# [Challenge name]

<!--
Full walkthrough. Guidance sits in comments like this one and does not show on GitHub.
Replace everything in [square brackets], except [REDACTED]. Delete the comments and any section that does not apply.
For a single challenge (crypto, forensics, reversing), replace Reconnaissance to
Privilege escalation with one "Solution" section.
-->

| | |
| --- | --- |
| **Platform** | [TryHackMe / Hack The Box / other] |
| **Link** | [URL] |
| **Category** | [Machine / Web / Forensics / Crypto / Reversing / Pwn / OSINT] |
| **Difficulty** | [Easy / Medium / Hard] |
| **Target OS** | [Linux / Windows / n/a] |
| **Completed** | [YYYY-MM-DD] |

Short version: [summary.md](summary.md)

## Overview

<!-- Two or three sentences: what the target is and the route from first scan to final flag. -->

## Reconnaissance

<!-- What is exposed? Keep only the output that mattered. -->

```bash
export TARGET=TARGET_IP
nmap -sC -sV -p- -oN nmap.txt "$TARGET"
```

```text
<relevant output>
```

| Port | Service | Version | Notes |
| --- | --- | --- | --- |
| | | | |

## Enumeration

<!-- One subsection per service. Say what you looked for and what it told you. -->

### [Service, for example HTTP on port 80]

## Initial access

**Weakness:** [name, with CVE or CWE if there is one]

<!-- Why the target is vulnerable, the exact steps, and proof it worked. -->

```bash
<command>
```

<!-- Screenshot: ![Describe what it shows](images/initial-access.png) -->

## Privilege escalation

**From:** `[user]` **To:** `[root / SYSTEM / other user]`

**Weakness:** [name]

<!-- How you found it, why it works, and the steps. Repeat this section for each hop. -->

```bash
<command>
```

## Flags

| Flag | Where it was found | Value |
| --- | --- | --- |
| User | `[path]` | `[REDACTED]` |
| Root | `[path]` | `[REDACTED]` |

## Dead ends

<!-- What you tried that failed, how you could tell, and what moved you on. -->

- 

## Fixing and detecting it

<!-- One row per weakness used above. Detection: which log, event or alert would show it? -->

| Weakness | Fix | Detection |
| --- | --- | --- |
| | | |

## Lessons learned

- 

## Tools and references

<!-- Tools used, plus advisories, documentation and any other writeup you relied on. -->

- 
