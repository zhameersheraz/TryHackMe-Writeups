# Dig Dug — TryHackMe Writeup

**Challenge:** Dig Dug  
**Category:** Networking  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/digdug  
**Target OS:** N/A (DNS Server)  
**Writeup by:** zham  
**Tags:** networking  

---

## Description

“Turns out this machine is a DNS server - it’s time to get your shovels out!”

A DNS enumeration challenge. The target machine is running a DNS server that responds to a special domain givemetheflag.com. I query it with dig to retrieve the flag hidden in a TXT record.

## Background Knowledge (Read This First!)

### What is DNS?

DNS (Domain Name System) is the internet’s phone book. When you type a website address, DNS translates it into an IP address so your computer knows where to connect. DNS stores different types of records: A records for IPv4 addresses, AAAA for IPv6, MX for mail servers, and TXT records for arbitrary text data. Flags and verification tokens are commonly stored in TXT records.

### What is dig?

dig (Domain Information Groper) is a command-line tool for querying DNS servers. By default it asks your system’s DNS server, but you can point it at any server using the @ syntax:

```bash
dig domain.com @TARGET_IP
```

This tells dig to send the query to TARGET_IP instead of your default DNS resolver. That is how I query the target machine’s DNS server directly.

## Prerequisites

- Kali Linux
- TryHackMe VPN connected
- Tools: dig

## All Flags Summary

| Flag | Location | Value |
|---|---|---|
| Flag | DNS TXT record | flag{0767ccd06e79853318f25aeb08ff83e2} |

## Attack Chain Summary

```bash
Start machine → note IP (10.48.137.19)
   |
dig givemetheflag.com @10.48.137.19
   |
TXT record returns the flag
```

## Tools Used

| Tool | Purpose |
|---|---|
| dig | Query the DNS server for the flag |

## Key Takeaways

- **dig** **can query any DNS server directly** — the @IP syntax overrides your default DNS and sends the query to a specific server
- **TXT records store arbitrary data** — flags, verification tokens, and SPF records are all commonly stored as DNS TXT records
- **DNS is not just****for IP addresses** — beyond A records, DNS holds TXT, MX, CNAME, NS records and more — always enumerate all record types during recon

## Step 1: Start the Machine

I deploy the target machine from Task 1 and note the IP address — in this case 10.48.137.19.

## Step 2: Query the DNS Server

The task hints that the machine responds to requests for the givemetheflag.com domain. I use dig with the @ syntax to point the query directly at the target:

![Terminal session showing the solve](assets/Dig-Dug/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ dig givemetheflag.com @10.48.137.19
```

**Result:**

```bash
; <<>> DiG 9.18.1-1ubuntu1.3-Ubuntu <<>> givemetheflag.com @10.48.137.19
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 38323
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;givemetheflag.com.             IN      A

;; ANSWER SECTION:
givemetheflag.com.      0       IN      TXT     "flag{0767ccd06e79853318f25aeb08ff83e2}"

;; Query time: 3 msec
;; SERVER: 10.48.137.19#53(10.48.137.19)
;; WHEN: Mon Apr 28 12:00:00 UTC 2026
;; MSG SIZE  rcvd: 86
```

The flag is returned in a TXT record from the DNS server.

**Flag:** flag{0767ccd06e79853318f25aeb08ff83e2}
