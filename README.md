# ACTIVE-RECONNAISSANCE-
```markdown
# Active Reconnaissance – OWASP Juice Shop Local Lab Investigation

> **Course:** IKB21403 Vulnerability Assessment  
> **Lab:** Week 5 • Lab 4  
> **Student:** Puteri Delia Tihani binti Mohd Sabri  
> **Student ID:** 52215125492

---

## 📋 Table of Contents

- [1. Introduction and Objective](#1-introduction-and-objective)
- [2. Lab Setup](#2-lab-setup)
- [3. Own Host and Network Information](#3-own-host-and-network-information)
- [4. Target Service Discovery and Enumeration](#4-target-service-discovery-and-enumeration)
  - [4.1 Confirm the Local Target is Reachable](#41-confirm-the-local-target-is-reachable)
  - [4.2 Nmap Service Detection](#42-nmap-service-detection)
- [5. Findings Summary](#5-findings-summary)
- [6. Limitations and Scope Notes](#6-limitations-and-scope-notes)
- [7. Conclusion](#7-conclusion)

---

## 1. Introduction and Objective

This report documents a **controlled active reconnaissance investigation** of OWASP Juice Shop running locally in a Kali Linux environment. The objective is to:

- Identify the local lab host configuration
- Observe the target service
- Collect basic service and HTTP information
- Interpret the evidence with appropriate limitations

> **Scope:** The target examined in the recorded scan is `127.0.0.1`, TCP port `3000`, where the Juice Shop container is published on the Kali host. The investigation is limited to the user's own local lab.

---

## 2. Lab Setup

| Component | Details |
|---|---|
| **Attacker / Analysis System** | Kali Linux 2026.3 |
| **Target Application** | OWASP Juice Shop Docker container |
| **Deployment Arrangement** | Docker container published on the same Kali machine |
| **Virtualisation Software** | Oracle VirtualBox |
| **VM Network Adapter Mode** | NAT Network |
| **Assigned Interface and CIDR** | `eth0` — `10.0.2.3/24` (network: `10.0.2.0/24`) |
| **Default Gateway / Route** | Default route via `10.0.2.1`, using interface `eth0` (source IP: `10.0.2.3`) |

> ⚠️ **Important Scope Note:** Because the selected Option A arrangement runs the target container on the same Kali host, the observed target address `127.0.0.1` is the **loopback address**. This setup does **not** provide a separate target VM for network host-discovery testing.

---

## 3. Own Host and Network Information

### Commands Used

```bash
ip -br addr
ip route
```

Interpretation

· ip -br addr — lists network interfaces and their assigned addresses/prefixes.
· ip route — displays the routing table, including the default gateway when configured.

Observed Output

ip -br addr

```
lo               UNKNOWN
eth0             UP
docker0          UP
veth8b198a5@if2  UP
```

ip route

```
default via 10.0.2.1 dev eth0
10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.3
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1
```

Transcribed Details

Interface Address / Prefix State
lo Loopback UNKNOWN
eth0 10.0.2.3/24 UP
docker0 172.17.0.1/16 UP
veth8b198a5@if2 Container veth pair UP

Default Gateway: 10.0.2.1 via eth0

📌 The docker0 bridge (172.17.0.0/16) confirms the Juice Shop container is running locally on the same Kali host.

---

4. Target Service Discovery and Enumeration

4.1 Confirm the Local Target is Reachable

```bash
curl -I http://127.0.0.1:3000
```

Result: HTTP/1.1 200 OK

This indicates that the local web application responded successfully to the HTTP HEAD request at the time of testing.

Evidence from HTTP Response

The curl output revealed the following HTTP headers and page metadata:

```http
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: *
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Content-Type: text/html; charset=utf-8
Content-Length: ...
ETag: ...
Vary: Accept-Encoding
Date: ...
Connection: keep-alive
```

HTML title observed:

```html
<title>OWASP Juice Shop</title>
```

Meta description:

```html
<meta name="description" content="Probably the most modern and sophisticated insecure web application">
```

This confirms the target is indeed OWASP Juice Shop.

---

4.2 Nmap Service Detection

```bash
sudo nmap -sV -p 3000 127.0.0.1
```

Scan Output (Transcribed)

```
Starting Nmap 7.99 ( https://nmap.org ) at 2026-11-19 00:25 -0600
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00018s latency).

PORT     STATE SERVICE VERSION
3000/tcp open  ppp?

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in ...
```

Interpretation

· Port 3000/tcp is open.
· Nmap's initial service label was uncertain — it reported ppp? with a question mark.
· The label ppp is a port/service-name association (port 3000 is historically registered for PPP) and should not be treated as proof that the application uses the PPP protocol.
· The HTTP response fingerprint contained the OWASP Juice Shop page title, confirming the actual service is an HTTP web application (Node.js/Express), not PPP.

💡 Key Takeaway: Nmap service detection is heuristic-based. When the service banner does not match a known signature, Nmap falls back to the port's registered service name, which can be misleading.

---

5. Findings Summary

Item Finding
Target Host 127.0.0.1 (loopback)
Target Port 3000/tcp — OPEN
Service (Actual) HTTP — OWASP Juice Shop (Node.js/Express)
Service (Nmap Label) ppp? (uncertain / misleading)
HTTP Response HTTP/1.1 200 OK
Page Title OWASP Juice Shop
Host IP (eth0) 10.0.2.3/24
Default Gateway 10.0.2.1
Docker Bridge 172.17.0.1/16 (container running locally)

---

6. Limitations and Scope Notes

1. Loopback Target: The target 127.0.0.1 is the loopback address. No separate target VM exists in this lab arrangement, so network host-discovery testing was not possible.
2. Nmap Service Label: The ppp? label is a false positive based on port number association, not actual protocol detection.
3. Single-Port Scan: Only port 3000 was scanned. A full port scan was outside the scope of this exercise.
4. Local Lab Only: All activity was confined to the user's own local environment. No external systems were contacted.
5. Truncated Nmap Output: The recorded Nmap output contained repeated debug/fingerprint lines that were truncated for readability; the key result is 3000/tcp open.

---

7. Conclusion

The active reconnaissance of the local OWASP Juice Shop instance successfully:

· ✅ Confirmed the host network configuration (eth0 = 10.0.2.3/24, gateway 10.0.2.1)
· ✅ Verified the target web service is reachable at 127.0.0.1:3000 (HTTP 200 OK)
· ✅ Identified the service as OWASP Juice Shop via HTTP fingerprinting
· ✅ Demonstrated that Nmap's ppp? label is a port-association artifact, not a real protocol detection

This lab reinforces the importance of correlating multiple evidence sources (HTTP headers, page content, and Nmap output) rather than relying on a single tool's service label.

---

🛠️ Commands Reference

```bash
# Host & network info
ip -br addr
ip route

# Confirm target reachability
curl -I http://127.0.0.1:3000

# Service detection
sudo nmap -sV -p 3000 127.0.0.1
```

---

Disclaimer: This investigation was performed in a controlled, local lab environment for educational purposes only. All testing was limited to the user's own systems.

```
