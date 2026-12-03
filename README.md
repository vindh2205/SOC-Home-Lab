# SOC Home Lab – Hands-on Security Operations Center

## 1. Project Overview

This project demonstrates a hands-on Security Operations Center (SOC) home lab built to understand network security monitoring, attack simulation, log collection, and security event analysis.

The lab uses Kali Linux as the attacker machine, Ubuntu Server as the victim machine, and Splunk Enterprise as the SIEM platform.

## 2. Lab Architecture

- **Attacker:** Kali Linux
- **Victim:** Ubuntu Server
- **SIEM:** Splunk Enterprise
- **Log Forwarding:** Splunk Universal Forwarder
- **Virtualization:** VMware

## 3. Tools & Technologies

| Tool | Purpose |

| Kali Linux | Attack simulation |
| Ubuntu Server | Target machine |
| Splunk Enterprise | Security monitoring and log analysis |
| Splunk Universal Forwarder | Log forwarding |
| Nmap | Network scanning |
| Ping | Network connectivity testing |

## 4. Implementation

The following activities were performed:

1. Set up Kali Linux and Ubuntu Server virtual machines.
2. Configured network connectivity between both machines.
3. Tested connectivity using Ping.
4. Performed network scanning using Nmap.
5. Installed and started Splunk Enterprise.
6. Installed and started Splunk Universal Forwarder.
7. Configured Splunk monitoring and explored available logs.
8. Verified Splunk services and the receiving port configuration.

## 5. Screenshots & Evidence

The `Screenshots` folder contains evidence of:

- Kali Linux network scanning.
- Splunk Universal Forwarder monitoring.
- Ubuntu Server and Splunk Enterprise configuration.
- Splunk Search & Reporting interface.

## 6. Learning Outcomes

- Understanding basic SOC architecture.
- Hands-on experience with SIEM.
- Network scanning and reconnaissance.
- Linux server administration.
- Introduction to log collection and monitoring.
- Exploring security events using Splunk.

## 7. Project Status

**Ongoing Project**

Further activities will include validating endpoint log forwarding, generating security events, investigating alerts, and performing practical SOC L1 analysis.

---

**Author:** Vindhya S  
**Domain:** Cybersecurity | Security Operations Center (SOC)
