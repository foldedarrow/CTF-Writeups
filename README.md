# CTF Writeups

Writeups of capture the flag (CTF) rooms, machines and challenges I have solved. Each one covers how I got in, why it worked, and how the weakness could be fixed or detected.

**Use of AI:** I use AI to help turn my rough notes into these writeups. While I'm learning, I also use it as a tutor for explanations and hints. I run the commands and work through each room myself.

## Writeups

Newest first.

| Date | Challenge | Platform | Difficulty | Topics | Read |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Blue | TryHackMe | Easy | Windows, SMB, Metasploit | [Summary](tryhackme/blue/summary.md) · [Writeup](tryhackme/blue/writeup.md) |
| 2027-01-01 | RootMe | TryHackMe | Easy | Web, file upload, Linux | [Summary](tryhackme/rootme/summary.md) · [Writeup](tryhackme/rootme/writeup.md) |
| 2027-01-01 | Valley | TryHackMe | Easy | Web, Linux, packet analysis | [Summary](tryhackme/valley/summary.md) · [Writeup](tryhackme/valley/writeup.md) |

Each challenge has two documents:

- **Summary**: a one-page version with the attack path, the key lessons and the fixes. Start here.
- **Writeup**: the full walkthrough, with commands, output and dead ends.

## Layout

```text
CTF-Writeups/
├── README.md
├── templates/
│   ├── summary.md
│   └── writeup.md
└── <platform>/
    └── <challenge>/
        ├── summary.md
        ├── writeup.md
        └── images/
```

Folder names are lower case with hyphens, for example `tryhackme/example-room/`.

## Adding a writeup

1. Copy the templates into a new folder:

   ```bash
   platform=tryhackme
   challenge=example-room
   mkdir -p "$platform/$challenge/images"
   cp templates/summary.md templates/writeup.md "$platform/$challenge/"
   ```

2. Fill in `writeup.md` while solving the challenge, then condense it into `summary.md`.
3. Replace the placeholder row in the table above, or add a new row at the top:

   ```markdown
   | YYYY-MM-DD | Example Room | TryHackMe | Easy | Web, Linux | [Summary](tryhackme/example-room/summary.md) · [Writeup](tryhackme/example-room/writeup.md) |
   ```

4. Run through the checklist below and push.

### Before publishing

- [ ] The platform allows a public writeup. Hack The Box machines must be retired, and live competitions must be over.
- [ ] Flags, and passwords that answer a question, are replaced with `[REDACTED]`, in screenshots too.
- [ ] No VPN files, API keys, session cookies or personal details appear in the text, output or images.
- [ ] No `[placeholder]` text, template comments or unused sections are left.

## Spoilers and responsible use

These pages contain full solutions, so try the challenge first.

Everything here was done on platforms and lab machines that permit it. Only use these techniques on systems you own or have written permission to test.
