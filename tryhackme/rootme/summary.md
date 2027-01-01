# RootMe: summary

**TryHackMe** · **Easy** · **Machine** · Completed 2027-01-01

Full walkthrough: [writeup.md](writeup.md)

## In short

RootMe is a Linux web server with a hidden file upload page. Its filter blocked `.php` files but accepted `.phtml`, which the server also runs as PHP, so I could upload a reverse shell. Root came from Python having the SUID permission, which it should never have.

## Attack path

1. **Recon:** a full port scan found SSH and a website running PHP.
2. **Web enumeration:** gobuster found an upload page at `/panel` and the uploaded files at `/uploads`.
3. **Initial access:** a PHP reverse shell renamed to `.phtml` got past the filter and gave a shell as `www-data`.
4. **Privilege escalation:** Python 2.7 had SUID and belonged to root, so it could open a root shell.

## Weaknesses and fixes

| Weakness | Fix |
| --- | --- |
| Upload filter that only blocks some file endings | Only allow the file types you need, and check the contents too |
| Uploaded files can be run as code | Store uploads outside the website's folder, or turn off PHP there |
| Upload page open to anyone | Require a login |
| SUID set on Python | Remove the SUID permission (Python itself can stay), and check regularly for unexpected SUID files |

## Key takeaways

- A list of allowed file types is safer than a list of blocked ones.
- An upload only becomes a shell if the site accepts the file and the server runs it.
- For each SUID file, ask whether it needs root to do its job.

## Skills and tools

**Skills:** web enumeration, bypassing an upload filter, reverse shells, SUID privilege escalation

**Tools:** nmap, gobuster, netcat, GTFOBins
