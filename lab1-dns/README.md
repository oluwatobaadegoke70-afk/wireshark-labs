# Lab 1: DNS Analysis with Wireshark

## Goal
Learn to read DNS queries and responses.

## Setup
- **Tool:** Wireshark on Windows
- **Capture:** `dns.cap` from the [Wireshark Wiki sample captures](https://wiki.wireshark.org/samplecaptures)
- **Size and date:** 38 packets, captured March 2005
- **Filter used:** `dns`
- **Scope:** packets 1–20

![Capture overview](screenshots/01-overview.png)

## Findings
Client `192.168.170.8` queries DNS server `192.168.170.20` on UDP port 53.

| Packets | Type | Observation |
|---|---|---|
| 1–2 | TXT | Text record for google.com |
| 3–4 | MX | Mail servers for google.com |
| 5–6 | LOC | No error, but no answer |
| 7–8 | PTR | Reverse lookup of 66.192.9.104 |
| 9–10 | A | www.netbsd.org → 204.152.190.12 |
| 11–14 | AAAA | IPv6 address for www.netbsd.org |
| 15–16 | AAAA / CNAME | www.google.com is an alias for www.l.google.com |

![DNS filter](screenshots/02-dns-filter.png)

## A closer look: packet 6
- Reply code: **No error**
- Answer RRs: **0**
- Response time: about **139 ms**

The server reported no problem but returned no LOC record (a NODATA response). This differs from NXDOMAIN, where the name does not exist.

![Packet 6 details](screenshots/03-packet6.png)

## What I learned
The packet list is only a summary. Expanding the protocol layers shows the reply code, record counts and timing.

## Next
HTTP and the TCP three-way handshake.
