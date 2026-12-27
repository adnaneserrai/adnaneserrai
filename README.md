<img src="assets/banner-v7.svg" width="100%" alt="Adnane Serrai"/>

<a href="https://www.linkedin.com/in/adnaneserrai"><img src="assets/badge-linkedin.svg" height="32" alt="LinkedIn"/></a>
<a href="mailto:adnaneserrai@gmail.com"><img src="assets/badge-mail.svg" height="32" alt="Mail"/></a>
<a href="https://discord.com/users/563404990870323201"><img src="assets/badge-discord.svg" height="32" alt="Discord"/></a>
<a href="https://adnaneserrai.github.io/"><img src="assets/badge-portfolio.svg" height="32" alt="Portfolio"/></a>

<br/>

Final-year CS student, working on offensive and defensive security.
Last summer, during my Polytechnique Montréal internship, I built the licensing and
anti-tampering layer of a commercial analog-design tool for a startup affiliated with
Polytechnique Montréal ([write-up](https://github.com/adnaneserrai/polytechnique-montreal-internship)). I'm still on it part-time, remotely.

Looking for a **3-month security internship, April to July 2027**. Open to anywhere.

Portfolio: **[adnaneserrai.github.io](https://adnaneserrai.github.io/)**, with my experience, projects and CV.

### experience

```
2026  Polytechnique Montréal internship          backend & security engineering
      at a startup affiliated with Polytechnique Montréal
      - anti-tampering module in C: detects in-memory patching
        (merkle-tree hashing + watchdog thread)
      - license server, FastAPI / PostgreSQL, ES256-signed JWTs
        -> sole developer, in production
      - content-addressed delta updates, SHA-256 verified,
        admin console with audit logs
      - red-team style testing of the whole protection chain

2025  Le Lobby                                    infrastructure & web
      gaming café, Poitiers                       (May - Jul)
      - Windows Server 2022 domain controller: AD DS, DNS, DHCP
      - 22 workstations joined to the domain, OU layout,
        separate admin accounts
      - GPOs to lock down client PCs: AppLocker allow-list,
        logoff cleanup script, controlled Windows Update
      - guest Wi-Fi isolated from the workstation network
      - Laravel / MySQL REST API + admin panel: gaming sessions
        and pricing, loyalty credit, stock, bookings, tournaments
        -> the two owners run the place with it every day
      - PowerShell agent on each PC reporting status to the API

2024  Iwit Systems                                IT support (N1)
      managed IT provider, Toulouse               (Jul - Aug)
      - joined a newly launched monitoring & support team
      - 100+ tickets resolved: AD / Microsoft 365 accounts,
        Outlook, VPN, network printers and shares
      - daily RMM alert triage and client backup checks
      - PC provisioning, on-site visits, small PowerShell scripts
```

### projects

**[Polytechnique Montréal internship](https://github.com/adnaneserrai/polytechnique-montreal-internship)**: write-up of my security internship at a startup affiliated with Polytechnique Montréal. License server, in-memory integrity checks, delta updates, security POC. Architecture and lessons learned, no product code.
<sub>`Python` `FastAPI` `PostgreSQL` `C` `PySide6` `PyInstaller`</sub>

**[Active Directory Attack Lab](https://github.com/adnaneserrai/active-directory-attack-lab)**: a 3-VM Active Directory lab, deployed with PowerShell, then attacked end to end.
Physical access → AS-REP Roasting → LSASS dump → Pass-the-Hash → DCSync.
<sub>`Impacket` `NetExec` `Kali` `PowerShell`</sub>

**[ebpf-xdp-ips](https://github.com/adnaneserrai/ebpf-xdp-ips)**: drops Nmap stealth scans at the driver level, before iptables ever sees them, with live telemetry.
<sub>`C` `eBPF` `XDP` `Python/BCC`</sub>

**[cooja-rpl-blackhole](https://github.com/adnaneserrai/cooja-rpl-blackhole)**: a forged-rank node that hijacks a 6LoWPAN mesh. About 60% packet loss measured.
<sub>`C` `Contiki-NG` `Cooja` `Wireshark`</sub>

**[ct-audit](https://github.com/adnaneserrai/ct-audit)**: a small dudect-style test bench in C that looks for timing leaks in crypto code (ML-KEM, ML-DSA, AES, modexp, MAC).
<sub>`C` `statistics` `side channels`</sub>

**[pihole-livebox-raspberry-pi](https://github.com/adnaneserrai/pihole-livebox-raspberry-pi)**: network-wide ad blocking with Pi-hole on a Raspberry Pi 3 behind an Orange Livebox. DNS, DHCP, blocklists, Unbound.
<sub>`Linux` `Pi-hole` `DNS` `DHCP`</sub>

**[dead-space-3-linear-mouse-fix](https://github.com/adnaneserrai/dead-space-3-linear-mouse-fix)**: ASI plugin hooking DirectInput to kill Dead Space 3's negative mouse acceleration, in both hip-fire and ADS.
<sub>`C++` `DirectInput` `x64dbg`</sub>

**[Startup website](https://codesignai.ca)**: designed, built and deployed the startup's website. I still maintain it as a freelancer.

**homelab**: self-hosting, networking and security. It keeps changing.

<details>
<summary>older / school</summary>

- [Logo-Interpreter-OCaml](https://github.com/adnaneserrai/Logo-Interpreter-OCaml): lexer, parser and interpreter for Logo (ocamllex / ocamlyacc)
- [Tower-Defend-C](https://github.com/adnaneserrai/Tower-Defend-C): procedural tower defense in C and SDL2
- [b24-cave-adventure](https://github.com/SangFuu/b24-cave-adventure): text adventure game in Java, team project for the object-oriented programming course
- [board-game-assistant-ctrl-team](https://github.com/adnaneserrai/board-game-assistant-ctrl-team): score keeper for board and card games in C, team project for the software engineering course

</details>

### toolbox

| | |
|---|---|
| offensive | Active Directory, Kerberos, Impacket, NetExec, Nmap, Burp Suite, Kali |
| defense & RE | eBPF/XDP, Wireshark, x86 reverse engineering, x64dbg |
| systems | Linux, Windows Server, Active Directory, GPO, AppLocker, Microsoft 365, Docker, VMware, Git |
| languages | C, C++, Python, PowerShell, SQL, PHP, JavaScript, OCaml |
| frameworks | FastAPI, Laravel, Symfony, Tailwind, PostgreSQL, MySQL |
| practice | Root-Me (top 1000), TryHackMe, Hack The Box |

### activity

<div align="center">

<img width="100%" src="https://streak-stats.demolab.com/?user=adnaneserrai&hide_border=true&background=0a0a0a&ring=ff1a1a&fire=ff1a1a&currStreakNum=ececec&sideNums=ececec&currStreakLabel=ff1a1a&sideLabels=9a9a9a&dates=5f5f5f&stroke=2a2a2a" alt="streak"/>

<img width="49%" src="assets/stats.svg" alt="footprint"/>
<img width="49%" src="assets/langs.svg" alt="written in"/>

</div>

### else

B.Sc. Computer Science, Université de Poitiers (2024–2027).
French, English C1, Spanish B1. Off the keyboard: BJJ, wrestling, climbing, guitar, piano.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0a,100:8b0000&height=110&section=footer" width="100%"/>
