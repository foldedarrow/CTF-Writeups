# Valley: summary

**TryHackMe** · **Easy** · **Machine** · Completed 2027-01-01

Full walkthrough: [writeup.md](writeup.md)

## In short

Valley is a Linux web server for a photography company. Notes left on the website and reused passwords led to an SSH login without using a single software exploit. Root came from a Python library that a normal user's group could edit and a root job loaded.

## Attack path

1. **Recon:** a full port scan found SSH, a website, and FTP on the unusual port 37370.
2. **Web enumeration:** a forgotten developer note revealed a hidden login page, with its username and password in the JavaScript.
3. **FTP:** the same credentials worked on FTP, which held three packet captures.
4. **Initial access:** one capture contained a login sent over plain HTTP, and it also worked for SSH as `valleyDev`.
5. **Second user:** a custom program contained two MD5 hashes. Cracking them gave the login for `valley`.
6. **Root:** `valley` could edit Python's `base64.py`, which a root job loads, so code added there ran as root.

## Weaknesses and fixes

| Weakness | Fix |
| --- | --- |
| Developer notes and directory listings exposed on the website | Turn off directory listing and keep notes off the web server |
| Login checked in the browser, with the password in the JavaScript | Check logins on the server |
| Passwords reused across services | Use unique passwords, and SSH keys instead of passwords |
| Login sent over plain HTTP | Use HTTPS everywhere |
| Password stored in a program as unsalted MD5 | Keep credentials out of programs, and use a slow, salted hash |
| System Python library editable by a normal user's group | Make system libraries writable by root only |

## Key takeaways

- Small leaks add up: each step here only worked because of something found in the one before.
- When you find credentials, try them on every service.
- Check what a privileged script loads, as well as the script itself.

## Skills and tools

**Skills:** web enumeration, JavaScript review, packet capture analysis, unpacking a binary, hash cracking, Python library hijacking

**Tools:** nmap, gobuster, ftp, tshark, strings, UPX, John the Ripper
