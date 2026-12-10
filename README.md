*This project has been created as part of the 42 curriculum by \<sgroenve>.*

# Born2beroot

## Description

The goal of this project is to set up a server in a virtual machine, following strict rules, as an intro to system administration. The server has no graphical interface and runs only the required services.

### Operating system: Debian 13

I chose Debian because it is stable and recommended for beginners.

- **Pros:** stable, easy to set up, large community and lots of documentation.
- **Cons:** packages are often older than in faster-moving distributions.

### Main design choices

**Security policies**

- AppArmor is enabled at startup.
- UFW allows incoming connections on port 4242 only.
- SSH listens on port 4242 and root login is disabled.
- Passwords expire after 30 days, can be changed after 2 days, and users are warned 7 days before expiry.
- Passwords need at least 10 characters with an uppercase letter, a lowercase letter and a number, no more than 3 identical consecutive characters, and not the username. A new password needs at least 7 characters not in the old one (with the exception of root).
- Sudo allows 3 attempts, shows a custom error message, logs input and output to `/var/log/sudo/`, requires a TTY and uses a restricted path.

**User management:** besides root, there is a user named after my login, in the `sudo` and `user42` groups.

**Services:** SSH for remote access, UFW as firewall, and cron to run the monitoring script at startup and every 10 minutes. Because Debian 13 no longer provides `utmp`, a second script also writes the message to SSH terminals.

## Comparisons

### Debian vs Rocky Linux

| | Debian | Rocky Linux |
|---|---|---|
| Origin | Independent community project | Compatible with Red Hat Enterprise Linux |
| Packages | `.deb`, `apt` | `.rpm`, `dnf` |
| Strength | Simple and well documented | Close to enterprise environments, long support |
| Weakness | Older packages | Harder to configure for a beginner |

### AppArmor vs SELinux

Both restrict what programs may do, on top of normal file permissions. AppArmor uses a profile per program based on file paths and is easier to read and set up. SELinux puts labels on files and processes, which gives finer control but is more complex.

### UFW vs firewalld

Both are front ends for the Linux kernel firewall. UFW has a short, simple syntax that suits a single server. firewalld organises rules into zones and separates temporary from permanent changes, which suits more complex networks.

### VirtualBox vs UTM

Both run virtual machines. VirtualBox is free and runs on Windows, Linux and macOS. UTM is made for Apple devices. I used VirtualBox.

## Instructions

1. Open the virtual machine in VirtualBox and start it.
2. Enter the disk encryption passphrase, then log in.
3. To connect over SSH from the host: `ssh -p 4242 <login>@localhost`

The repository contains `signature.txt`, the SHA1 signature of the virtual disk.

## Resources

- [Debian documentation](https://www.debian.org/doc/)
- [Debian wiki](https://wiki.debian.org/) (AppArmor, LVM, SSH, sudo, UFW)
- [Geekforgeeks](https://www.geeksforgeeks.org/)
- [W3Schools](https://www.w3schools.com/)
- [Stack overflow](https://stackoverflow.com)
- Manual pages: `man sudoers`, `man sshd_config`, `man pwquality.conf`, `man 5 crontab`

**Use of AI:** AI (claude, gemini) were used for explanations about certain problems when I couldnt find them online. AI wasnt asked for the solutions to given problems. Lastly, it was used to make a checklist of everything needed for the project.