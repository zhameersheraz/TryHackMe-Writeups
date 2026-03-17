# TakeOver — TryHackMe Writeup

**Challenge:** TakeOver  
**Category:** Web  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/takeover](https://tryhackme.com/room/takeover)  
**Target OS:** N/A (Web / Network)  
**Solver:** zham

**Flags:**
- Flag: `flag{beea0d6edfcee06a59b83fb50ae81b2f}`

---

## Description

"This challenge revolves around subdomain enumeration."

A web enumeration challenge where the goal is to find hidden subdomains of `futurevera.thm`, inspect their SSL certificates for hidden SANs (Subject Alternative Names), and discover that visiting the secret subdomain over HTTP reveals the flag inside an HTTP redirect Location header.

---

## Prerequisites

- Kali Linux
- TryHackMe VPN connected
- Tools: `curl`, `ffuf`, `openssl`

---

## Step 1: Connect to TryHackMe VPN

```bash
sudo openvpn /media/sf_downloads/ap-south-1-mimikatzhi-regular.ovpn
```

Wait until you see:
```
Initialization Sequence Completed
```

Keep this terminal open. Open a new terminal for the next steps.

---

## Step 2: Add to /etc/hosts

The room tells us the website is at `futurevera.thm`. Add it to `/etc/hosts` so our machine can resolve it:

```bash
sudo nano /etc/hosts
```

Add:
```
10.48.153.187    futurevera.thm
```

Save with **Ctrl+O → Enter → Ctrl+X**

---

## Step 3: Find the Response Size for Filtering

Before fuzzing, we need to know what a default (non-existent) subdomain returns so we can filter it out:

```bash
curl -sk -o /dev/null -w "%{size_download}" https://futurevera.thm
```

**Result:** `4605`

Any subdomain returning size `4605` is just the default page — not a real subdomain.

---

## Step 4: Subdomain Enumeration with ffuf

Use ffuf to brute force subdomains by fuzzing the Host header:

```bash
ffuf -u https://futurevera.thm -H "Host: FUZZ.futurevera.thm" \
-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
-k -fs 4605
```

**What the flags mean:**
- `-H "Host: FUZZ.futurevera.thm"` — fuzz the Host header to discover virtual hosts
- `-k` — ignore SSL errors (needed for `.thm` domains)
- `-fs 4605` — filter out responses with size 4605 (default page)

This returned no clean results since everything returned 4605. Test common subdomains manually:

```bash
for sub in blog support portal secret flag admin payroll helpdesk; do
  size=$(curl -sk -o /dev/null -w "%{size_download}" -H "Host: $sub.futurevera.thm" https://futurevera.thm)
  echo "$sub: $size"
done
```

**Result:**
```
blog: 408
support: 411
portal: 4605
secret: 4605
...
```

✅ **Found 2 live subdomains:** `blog.futurevera.thm` and `support.futurevera.thm`

---

## Step 5: Add Subdomains to /etc/hosts

```bash
sudo nano /etc/hosts
```

Update the line to:
```
10.48.153.187    futurevera.thm blog.futurevera.thm support.futurevera.thm
```

---

## Step 6: Inspect SSL Certificates for Hidden Subdomains

SSL certificates can contain a **Subject Alternative Name (SAN)** field that lists additional domains the certificate is valid for. This is a common place to hide secret subdomains in CTFs.

Check support's certificate:

```bash
echo | openssl s_client -connect support.futurevera.thm:443 \
-servername support.futurevera.thm 2>/dev/null | openssl x509 -noout -text
```

**Key finding in the output:**
```
X509v3 Subject Alternative Name: 
    DNS:secrethelpdesk934752.support.futurevera.thm
```

✅ **Hidden subdomain found:** `secrethelpdesk934752.support.futurevera.thm`

---

## Step 7: Add Secret Subdomain to /etc/hosts

```bash
sudo nano /etc/hosts
```

Update:
```
10.48.153.187    futurevera.thm blog.futurevera.thm support.futurevera.thm secrethelpdesk934752.support.futurevera.thm
```

---

## Step 8: Visit Secret Subdomain on HTTP (Port 80)

Visiting over HTTPS returns a normal-looking page with no flag. The key is to check HTTP (port 80) with verbose output to see the redirect:

```bash
curl -v http://secrethelpdesk934752.support.futurevera.thm 2>&1 | head -30
```

**Result:**
```
< HTTP/1.1 302 Found
< Location: http://flag{beea0d6edfcee06a59b83fb50ae81b2f}.s3-website-us-west-3.amazonaws.com/
```

The flag is embedded inside the **HTTP redirect Location header** pointing to an S3 bucket URL!

✅ **Flag: `flag{beea0d6edfcee06a59b83fb50ae81b2f}`**

---

## Mistakes Made

### ❌ Used wrong filter size in ffuf
Ran ffuf with `-fs 4605` on the first attempt but got zero results because all subdomains were returning 4605. The fix was to use `-ac` (auto-calibrate) and manually test with a curl loop instead.

### ❌ Tried THM{} format for the flag
After finding the secret subdomain, tried submitting `THM{secrethelpdesk934752.support.futurevera.thm}` and several variations — all wrong. The actual format was `flag{}` not `THM{}`, which the answer format `****{...}` hinted at.

### ❌ Only checked HTTPS
Spent a long time checking the secret subdomain over HTTPS — reading the page source, checking response headers, running gobuster, inspecting the full SSL certificate. The flag was actually hiding in the HTTP (port 80) redirect Location header, which was never checked until much later.

### ❌ Wasted time grepping page content
Used `grep -i "flag\|THM\|{"` on the page HTML multiple times looking for the flag in the content. The flag was never in the HTML — it was in the HTTP redirect header, which requires `-v` (verbose) curl output to see.

---

## All Flags Summary

| Flag | Location | Value |
|------|----------|-------|
| Flag | HTTP 302 redirect Location header on port 80 | `flag{beea0d6edfcee06a59b83fb50ae81b2f}` |

---

## Attack Chain Summary

```
Add futurevera.thm to /etc/hosts
   ↓
ffuf + manual curl loop → find blog and support subdomains
   ↓
openssl s_client on support.futurevera.thm → SAN reveals secrethelpdesk934752.support.futurevera.thm
   ↓
Add secret subdomain to /etc/hosts
   ↓
curl -v on HTTP port 80 → 302 redirect Location header contains the flag
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `curl` | Send HTTP/HTTPS requests, check response sizes, inspect headers |
| `ffuf` | Virtual host / subdomain fuzzing |
| `openssl s_client` | Inspect SSL certificates for hidden SANs |

---

## Key Takeaways

1. **Always check SSL certificates** — the SAN field often reveals hidden subdomains that won't show up in normal DNS enumeration
2. **Filter by response size** — use `-fs` in ffuf to remove false positives (default pages)
3. **Try both HTTP and HTTPS** — the flag was in an HTTP redirect on port 80, completely invisible over HTTPS
4. **Check HTTP response headers** — flags can hide in `Location`, `Server`, `X-*` or other headers, not just page content
5. **Virtual host fuzzing** — fuzz the `Host` header to discover subdomains hosted on the same IP
6. **Manual testing beats wordlists sometimes** — a simple bash loop with common names found `blog` and `support` when ffuf missed them due to size filtering issues
