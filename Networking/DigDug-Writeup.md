# Dig Dug — TryHackMe Writeup

**Challenge:** Dig Dug  
**Category:** Networking  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/digdug](https://tryhackme.com/room/digdug)  
**Target OS:** N/A (DNS Server)  
**Solver:** zham

**Flag:** `flag{0767ccd06e79853318f25aeb08ff83e2}`

---

## Description

"Turns out this machine is a DNS server - it's time to get your shovels out!"

A DNS enumeration challenge. The target machine is running a DNS server that responds to a special domain `givemetheflag.com`. Query it with `dig` to retrieve the flag hidden in a TXT record.

---

## Prerequisites

- Kali Linux
- TryHackMe VPN connected
- Tools: `dig`

---

## Step 1: Start the Machine

Deploy the target machine from Task 1 and note the IP address — in this case `10.48.137.19`.

---

## Step 2: Query the DNS Server

The task hints that the machine responds to requests for the `givemetheflag.com` domain. Use `dig` to query the target DNS server directly using the `@` syntax to specify a custom DNS server:

```bash
dig givemetheflag.com @10.48.137.19
```

**Result:**
```
;; ANSWER SECTION:
givemetheflag.com.   0   IN   TXT   "flag{0767ccd06e79853318f25aeb08ff83e2}"
```

The flag is returned in a **TXT record** from the DNS server.

✅ **Flag: `flag{0767ccd06e79853318f25aeb08ff83e2}`**

---

## All Flags Summary

| Flag | Location | Value |
|------|----------|-------|
| Flag | DNS TXT record | `flag{0767ccd06e79853318f25aeb08ff83e2}` |

---

## Attack Chain Summary

```
Start machine → note IP (10.48.137.19)
   ↓
dig givemetheflag.com @10.48.137.19
   ↓
TXT record returns the flag
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `dig` | Query the DNS server for the flag |

---

## Key Takeaways

1. **`dig` can query any DNS server directly** — the `@IP` syntax overrides your default DNS and sends the query to a specific server
2. **TXT records store arbitrary data** — flags, verification tokens, and SPF records are all commonly stored as DNS TXT records
3. **DNS is not just for IPs** — beyond A records, DNS holds TXT, MX, CNAME, NS records and more — always enumerate all record types during recon
