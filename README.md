
<h1 align="center">Nostraxiten</h1>

<p align="center">
  I work in cybersecurity, both offensive and defensive.
I like to test my limits, not just the digital ones.
</p>

---

## About

Student of offensive and defensive cybersecurity. I have a knack for creating tools that provide significant support for my research. High school student and self-taught in my free time. I have some interesting skills in the subject. 

- Offensive security: Web penetration testing, network analysis and attacks, scanning and pre-attack preparation in secure environments.

- Defensive security: network forensics, PCAP analysis, detection.
- Cloud security on AWS

---

## LookTheShark

**The human translation of a complex network language.**

Wireshark, one of the most important, if not the most important, cybersecurity tools. It allows us to see network traffic live, in real time, without any artificial manipulation. 
But the network can create false positives that Wireshark won't explain. It gives them to you without explanation; that's why it exists:

LookTheShark. sits on top of that noise and translates it. You give it a
capture, and instead of a wall of packets you get the story: who talked to
whom, what was exposed, what looks wrong, and the raw evidence behind every
finding, without the extra noise. The more traffic there is, the deeper it
digs.

It is built for the moment after the capture: when an auditor, a student or a
defender needs to understand what happened, document it, and act on it,
without spending an hour filtering packets by hand. Sessions, cleartext
credentials, DNS tunneling and DGA, TLS fingerprints, extracted files,
beaconing patterns and MITRE ATT&CK mapping, presented as findings a human
can read, verify and put in a report.

My most ambitious project, and the one I will put the most effort into so it
becomes one of the best translators out there. And I am not talking about
languages.

[**LookTheShark on GitHub**](https://github.com/Nostraxiten/LookTheShark)

---

## PHP2Shell

A small, sharp one: an unauthenticated remote code execution chain for PHP
core, CVE-2026-109618 + CVE-2026-109619. Memory corruption through an
out-of-memory condition, chained with stale global state, tested on Debian 12
with Apache mod_php in a controlled lab. It exists to understand how a
language runtime fails from the inside, and to prove it with evidence instead
of claims.

[**PHP2Shell on GitHub**](https://github.com/Nostraxiten/PHP2shell)

---

## Method

- I test the tools with publicly available artifacts, using artificial intelligence to write code in certain complex areas and to test options, settings, etc. 
- Ground-truth matrices: what a tool detects, what it misses, what it invents.
- Regression tests after every fix.
- Evidence levels stated honestly: demonstrated, confirmed in code, hypothesis.

---

## Stack

| Area | Tools |
|---|---|
| **Languages** | Python · Bash · JavaScript |
| **Systems** | Kali Linux · Debian · Ubuntu · Windows · Android |
| **Security** | Nmap · Wireshark/tshark · Scapy · Nuclei · ffuf · Gobuster · sqlmap · Nikto · sslscan · dig · curl · Netcat |
| **Workflow** | Git · GitHub · Obsidian |

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,100:3a3a3a&height=100&section=footer" alt="footer"/>
</p>
