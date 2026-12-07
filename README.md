# SOC Home Lab

I built this home lab to get hands-on experience with how attacks are carried out, detected, and monitored, all inside an isolated environment. It also taught me what it takes to build and set up a monitoring system from scratch.

## Lab design

| VM | Role | OS | IP |
|---|---|---|---|
| Kali | Attacker | Kali Linux | 10.10.10.10 |
| Windows target | Target | Windows 11 Enterprise (evaluation) | 10.10.10.20 |
| Wazuh server | SIEM | Ubuntu Server 24.04 + Wazuh 4.14 | 10.10.10.30 |

**Network:** all three VMs sit on one VirtualBox Internal Network named `soclab`.

**Why isolated:** traffic on an Internal Network only travels between the VMs and never reaches my home Wi-Fi, my home devices, or the internet. If an attack test went wrong, or something behaved unexpectedly, it could not spread beyond the lab. I also took snapshots of each VM at key stages so I can roll back after an experiment.

## What I built

1. **Installation.** I installed VirtualBox as my virtualization software and set up three virtual machines: a pre-built Kali Linux image as the attacker, a Windows 11 Enterprise evaluation ISO as the target, and an Ubuntu Server 24.04 ISO as the SIEM host. I verified the Ubuntu ISO's SHA-256 checksum against the published value before using it.

2. **Network.** I put each VM on a VirtualBox Internal Network named `soclab`, which keeps the lab isolated from my home network. An Internal Network has no DHCP server, so I gave each VM a static IP (Kali 10.10.10.10, Windows 10.10.10.20, Wazuh 10.10.10.30). Static addresses also keep each VM easy to find and make sure the addresses never change. The Windows agent reports to the Wazuh server by IP, so that address has to stay fixed. I tested connectivity with `ping` between the VMs.

3. **Installed Wazuh.** Wazuh is an open-source SIEM that works out of the box with built-in detection rules, so it produces useful results quickly. I also considered Splunk, but I plan to use Splunk in my TryHackMe labs, so using a different SIEM here lets me learn the core ideas that SIEMs share and how they differ. I used Wazuh's all-in-one installer script on the Ubuntu Server VM, which installs the manager, indexer, and dashboard together. The VM has 8 GB of RAM, 4 CPUs, and two network adapters: a NAT adapter used only for downloading packages, and the internal adapter that connects it to the lab. Once the install finished, I confirmed the services were running and opened the dashboard from the Kali VM at `https://10.10.10.30`.

4. **Enrolled the Windows VM as an agent.** The challenge here was that the Windows VM is on the Internal Network, so it has no internet and can't download the agent itself. My solution was to download the agent installer on the Wazuh VM, which had internet through its NAT adapter, serve it to the Windows VM over the internal network with a temporary web server, and then stop the server afterward. That kept the target isolated. I installed the agent with the manager's address set so it knew where to report:

   ```
   msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="10.10.10.30"
   ```

   Then I checked on the Wazuh VM with `agent_control -l`, and the Windows machine showed as Active.

5. **Confirmed logs arrive.** I confirmed the pipeline worked by filtering the Threat Hunting view to the Windows agent and seeing its events arrive in Wazuh. Wazuh also flagged about 496 vulnerabilities on the unpatched Windows image. I expected a high number for an image that hasn't been fully updated, and in a real environment I would prioritize the Critical and High findings first.

6. **Added Sysmon.** Windows' default logs don't show much about what runs on a machine, so I installed Sysmon on the Windows VM. Sysmon is a free Microsoft tool that records details like which programs start and which program launched them. Before installing it, I checked the file's digital signature to confirm it was signed by Microsoft and not changed. Sysmon writes its events to its own Windows log channel, so I added that channel to the Wazuh agent's `ossec.conf` file and restarted the agent. The agent then started reading Sysmon's events and sending them to Wazuh. My notes on the Windows logon events I looked at are in the [Windows logon events cheat sheet](windows-event-cheatsheet.md).

## Problems I hit

### 1. Wazuh install failed: disk full

**What failed:** The Wazuh installer stopped partway through and rolled itself back with a "disk full" error while unpacking the dashboard package.

**How I found the cause:** I searched the installer log (`/var/log/wazuh-install.log`) for errors and found the failed file writes. Running `df -h /` showed that my root volume was only 24 GB, even though I had given the VM a larger virtual disk. Ubuntu Server's default guided setup, which uses LVM (Logical Volume Manager), had not allocated the whole disk to the root volume.

**How I fixed it:** I extended the logical volume into the unused space and resized the filesystem in one step:

```
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

The root volume grew to about 48 GB. I then reran the installer with the overwrite option and it finished successfully.

**What I learned:** Check the actual size of the root volume before installing something large. A big virtual disk doesn't help if the operating system only uses part of it.

### 2. No Sysmon events: wrong channel name

**What failed:** After I added Sysmon, no Sysmon events showed up in the Wazuh dashboard. My first edit to the agent's config also stopped the agent from starting, so I restored my backup copy of `ossec.conf` and redid the change.

**How I found the cause:** I read the agent's log (`ossec.log`). It showed error 15007 for the Sysmon channel. I had typed the channel as `Microsoft-Windows-Sysmon` and left off `/Operational`, so Windows couldn't find it.

**How I fixed it:** I corrected the channel name to `Microsoft-Windows-Sysmon/Operational`, restarted the agent, and checked the log again. It then showed the agent analyzing the correct channel with no new error, and Sysmon events started showing up in the dashboard.

**What I learned:** The exact channel name matters, and the agent's log tells you what went wrong. I also learned to back up a config file before editing it.

## Proof it works

![Wazuh overview page showing one active agent](images/wazuh-dashboard.png)
*Wazuh dashboard overview, showing the connected Windows agent.*

![Wazuh Agents page showing the Windows VM as active](images/wazuh-agents.png)
*Agents page, showing the Windows VM enrolled and Active.*

![Threat Hunting view filtered to the Windows agent](images/wazuh-threat-hunting.png)
*Threat Hunting view filtered to agent ID 001, showing events arriving from the Windows VM.*

## What I learned / next steps

- **Networking basics have real effects.** Isolation, static IPs, and the lack of DHCP on an Internal Network decided how the whole lab had to be built.
- **Troubleshooting means reading logs.** The installer's own log, the agent's log, and a simple `df -h` located both problems faster than guessing.
- **Vulnerability counts need context.** A large number of findings on an unpatched machine is expected, and the useful step is prioritizing by severity.
- **Next:** run a controlled attack simulation from Kali against the Windows VM, and write up how I detected it, mapped to MITRE ATT&CK.
