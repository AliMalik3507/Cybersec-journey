# Project 001 — Ubuntu Server

## Building a Linux practice environment

**Status** — The lab is ready. I'm working through Linux fundamentals. The independent service recovery exercise is still ahead.

### What this lab covers

**Learning Objectives**
- Explain how SSH reaches a guest behind VirtualBox NAT
- Verify the active account and working directory
- Interpret file and directory permissions

### Lab setup

```text
Windows workstation running VS Code Remote SSH
    |
    Host loopback on TCP 2222
    |
    VirtualBox NAT port forwarding
    |
    Ubuntu Server 24.04 LTS on TCP 22
```

I installed Ubuntu Server, set up OpenSSH, connected through VS Code and prepared a workspace. I took a clean snapshot so I could roll back lab changes.

### What I checked

```bash
whoami
hostname
pwd
echo ~
ls -ld ~
```

The first time I compared `pwd` and `echo ~`, they printed the same path. I was in my home directory. If I move to `/etc`, `pwd` will show the new directory and `~` will still expand to my home directory.

### Key takeaways

- **Reading a mode:** In `drwxr-x---`, the first character identifies a directory. The owner has full access, the group can list and traverse it, and others have no access through those mode bits.
- **Directory permissions:** Read lets me list names. Execute lets me traverse the directory to reach an entry.
- **Snapshots:** I can return to a known state before an exercise. I still need a separate backup for data I can't afford to lose.

### Why it matters

I used the same permission rules on a [separate physical Linux machine](ssh-troubleshooting.md). The SSH directory needed traversal permission. The file holding authorized keys only needed read and write access for its owner.

**Next exercise** — Diagnose a failed local health check with service status and logs, restore the service and verify the fix after a restart.
