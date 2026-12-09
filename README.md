# ssh-geoblock

[![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)](sshCountryFilter.sh)
[![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)](https://www.debian.org)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&logoColor=white)](https://discord.gg/zHqg7uDzJZ)

Based of https://www.axllent.org/docs/ssh-geoip/ i've created/modified a script to block all SSH Login Attempts not from a Whitelist OR whitelist Country. Tested on Debian. If there is no geoiplookup, cou can modify the script to whatveer lookuptool you have.

Installation:

 1. Download Script: `wget https://raw.githubusercontent.com/dMopp/ssh-geoblock/main/sshCountryFilter.sh`
 2. Modify Script. (Modify Whitelist, Separated by Space, Modify Country Whitelist)
 3. install geoip:  `apt install geoip-database geoip-bin`
 4. Test script: `sshCountryFilter.sh <addIPhere>`
 5. **ATTENTION: If you did something wrong, you need local/KVM access to the VM to repair**
 6. Modify `/etc/hosts.deny` --> add `sshd: ALL`
 7. Modify `/etc/hosts.allow` --> add `sshd: ALL: aclexec /path/to/sshCountryFilter.sh %a`
 8. **ATTENTION: Keep current SSH session open and TEST if you can connect!!**
 9. If yes --> you can close the connection
