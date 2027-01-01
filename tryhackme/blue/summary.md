# Blue: summary

**TryHackMe** · **Easy** · **Machine** · Completed 2027-01-01

Full walkthrough: [writeup.md](writeup.md)

## In short

Blue is a Windows Server 2012 R2 machine missing the 2017 update for EternalBlue, the flaw used by the WannaCry ransomware. Attacking its file sharing service with Metasploit gave me full control as SYSTEM, without a password. I then copied and cracked two users' password hashes.

## Attack path

1. **Recon:** a full port scan found file sharing (SMB), remote desktop and remote PowerShell.
2. **Enumeration:** an nmap script confirmed that the MS17-010 update was missing.
3. **Initial access:** Metasploit's EternalBlue module gave me a shell as SYSTEM, so no privilege escalation was needed.
4. **Password hashes:** I copied the stored hashes and cracked two of them with John the Ripper.

## Weaknesses and fixes

| Weakness | Fix |
| --- | --- |
| MS17-010 update missing | Install the update, and track missing updates across all machines |
| SMBv1 turned on | Turn it off |
| SMB reachable from any machine | Allow port 445 only from machines that need it |
| Common passwords | Block common passwords, and use Windows LAPS for local administrator accounts |

## Key takeaways

- One missing update can hand over a whole machine, with no password and no mistake by a user.
- Confirm a weakness safely before attacking it.
- Turning off old protocols protects you even when an update has been missed.

## Skills and tools

**Skills:** Windows enumeration, vulnerability checking, using Metasploit, copying and cracking NTLM hashes

**Tools:** nmap, searchsploit, Metasploit, John the Ripper
