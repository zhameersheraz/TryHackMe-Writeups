# TakeOver — TryHackMe Writeup

**Challenge:** TakeOver  
**Category:** Web  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/takeover  
**Target OS:** N/A (Web / Network)  
**Writeup by:** zham  
**Tags:** web  

---

## Description

“This challenge revolves around subdomain enumeration.”

A web enumeration challenge where the goal is to find hidden subdomains of futurevera.thm, inspect their SSL certificates for hidden SANs (Subject Alternative Names), and discover that visiting the secret subdomain over HTTP reveals the flag inside an HTTP redirect Location header.

## Background Knowledge (Read This First!)

### What is Subdomain Enumeration?

Subdomain enumeration is the process of finding hidden or unlisted subdomains belonging to a domain. A subdomain is a prefix added to a domain, like blog.futurevera.thm or support.futurevera.thm. These subdomains can host entirely different web applications and may not be linked anywhere publicly.

In CTFs and real penetration testing, subdomains are valuable because they often host admin panels, internal tools, or misconfigured services that reveal sensitive information.

### What is Virtual Host Fuzzing?

When multiple websites are hosted on the same IP address, the server uses the Host header in the HTTP request to decide which site to serve. Virtual host fuzzing means sending requests to the same IP over and over, but changing the Host header each time to guess hidden subdomains. If the response is different from the default, a real subdomain was found.

### What is a SAN (Subject Alternative Name)?

An SSL certificate secures a domain. The Subject Alternative Name field inside the certificate lists all the additional domains that the certificate covers. In CTFs, the SAN field is a common place to hide secret subdomains because the certificate has to list every domain it protects, even ones not meant to be public.

To read a certificate’s SAN field, you connect to the server with openssl s_client and dump the certificate text.

### What is an HTTP Redirect?

When a server wants to send you to a different URL, it responds with a 3xx status code and a Location header containing the new URL. By default, tools like curl follow redirects automatically without showing you the redirect itself. Using curl -v (verbose mode) shows all headers including the Location line before the redirect is followed.

## Prerequisites

- Kali Linux
- TryHackMe VPN connected
- Tools: curl, ffuf, openssl

## Mistakes Made

### Used wrong filter size in ffuf

I ran ffuf with -fs 4605 on the first attempt and got zero results because all subdomains were returning that size regardless. I ended up switching to a manual curl loop to find blog and support instead.

### Tried THM{} format for the flag

After finding the secret subdomain, I tried submitting THM{secrethelpdesk934752.support.futurevera.thm} and a few other variations. All wrong. The actual format was flag{} not THM{}, which the answer format hint ****{...} was pointing at but I initially missed.

### Only checked HTTPS

I spent a while checking the secret subdomain over HTTPS. I read the page source, ran gobuster on it, inspected the full SSL certificate again, checked all the response headers. The flag was never there. It was in the HTTP port 80 redirect the whole time, which I did not try until much later.

### Wasted time grepping page content

I used grep -i "flag\|THM\|{" on the HTML source multiple times looking for the flag in the page body. The flag was never in the HTML at all. It was in the redirect header, which only shows up when you run curl with -v for verbose output.

## All Flags Summary

| Flag | Location | Value |
|---|---|---|
| Flag | HTTP 302 redirect Location header on port 80 | flag{beea0d6edfcee06a59b83fb50ae81b2f} |

## Attack Chain Summary

```bash
Add futurevera.thm to /etc/hosts
   |
ffuf + manual curl loop → find blog and support subdomains
   |
openssl s_client on support.futurevera.thm → SAN reveals secrethelpdesk934752.support.futurevera.thm
   |
Add secret subdomain to /etc/hosts
   |
curl -v on HTTP port 80 → 302 redirect Location header contains the flag
```

## Tools Used

| Tool | Purpose |
|---|---|
| curl | Send HTTP/HTTPS requests, check response sizes, inspect headers |
| ffuf | Virtual host / subdomain fuzzing |
| openssl s_client | Inspect SSL certificates for hidden SANs |

## Key Takeaways

- Always check SSL certificates — the SAN field often reveals hidden subdomains that will not show up in normal DNS enumeration
- Filter by response size in ffuf to remove false positives, but have a fallback plan if size filtering is too aggressive
- Try both HTTP and HTTPS — the flag was in an HTTP redirect on port 80, completely invisible over HTTPS
- Check HTTP response headers with -v — flags can hide in Location, Server, X-* or other headers, not just page content
- Virtual host fuzzing means sending requests to the same IP with a different Host header each time, not different IPs
- Manual testing with a bash loop can find things that ffuf misses when size filtering goes wrong

## Step 1: Connect to TryHackMe VPN

I open a terminal and connect to the VPN:

![Terminal session showing the solve](assets/TakeOver/session.png)

```bash
┌──(zham㉿kali)-[~]
└─$ sudo openvpn /media/sf_downloads/ap-south-1-mimikatzhi-regular.ovpn
```

I wait until the terminal shows:

```bash
Initialization Sequence Completed
```

I leave that terminal open and open a new one for the rest of the steps.

## Step 2: Add to /etc/hosts

The room tells me the target site is at futurevera.thm. Since this is not a real domain, my machine cannot resolve it through DNS. I have to add it manually to /etc/hosts so it points to the machine IP:

```bash
┌──(zham㉿kali)-[~]
└─$ sudo nano /etc/hosts
```

I add this line at the bottom:

```bash
10.48.153.187    futurevera.thm
```

I save with Ctrl+O, press Enter to confirm, then exit with Ctrl+X.

## Step 3: Find the Default Response Size for Filtering

Before I start fuzzing subdomains, I need to know what a non-existent subdomain returns so I can filter those out later. I send a request to the main site and record the response size:

```bash
┌──(zham㉿kali)-[~]
└─$ curl -sk -o /dev/null -w "%{size_download}" https://futurevera.thm
4605
```

Any subdomain that returns size 4605 is just the default page. I will use this number to filter false positives during fuzzing.

## Step 4: Subdomain Enumeration with ffuf

I run ffuf to brute force subdomains by fuzzing the Host header:

```bash
┌──(zham㉿kali)-[~]
└─$ ffuf -u https://futurevera.thm -H "Host: FUZZ.futurevera.thm" \
-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
-k -fs 4605
```

The -H "Host: FUZZ.futurevera.thm" flag tells ffuf to replace FUZZ with each word from the wordlist and send it as the Host header. The -k flag ignores SSL errors since .thm domains use self-signed certificates. The -fs 4605 flag filters out any response with that exact size so I only see real results.

This returns nothing useful because all subdomains are coming back as 4605. I switch to a manual bash loop to test common names directly:

```bash
┌──(zham㉿kali)-[~]
└─$ for sub in blog support portal secret flag admin payroll helpdesk; do
  size=$(curl -sk -o /dev/null -w "%{size_download}" -H "Host: $sub.futurevera.thm" https://futurevera.thm)
  echo "$sub: $size"
done
blog: 408
support: 411
portal: 4605
secret: 4605
...
```

Two subdomains return a different size, which means they are real: blog.futurevera.thm and support.futurevera.thm.

## Step 5: Add Subdomains to /etc/hosts

I go back into /etc/hosts and add both subdomains to the same line:

```bash
┌──(zham㉿kali)-[~]
└─$ sudo nano /etc/hosts
```

I update the line to:

```bash
10.48.153.187    futurevera.thm blog.futurevera.thm support.futurevera.thm
```

I save and exit the same way as before.

## Step 6: Inspect SSL Certificates for Hidden Subdomains

I connect to support.futurevera.thm using openssl s_client and dump the full certificate:

```bash
┌──(zham㉿kali)-[~]
└─$ echo | openssl s_client -connect support.futurevera.thm:443 \
-servername support.futurevera.thm 2>/dev/null | openssl x509 -noout -text
```

Inside the output I find this:

```bash
X509v3 Subject Alternative Name: 
    DNS:secrethelpdesk934752.support.futurevera.thm
```

The certificate lists a subdomain that was never in any wordlist: secrethelpdesk934752.support.futurevera.thm.

## Step 7: Add Secret Subdomain to /etc/hosts

I go back into /etc/hosts and add the secret subdomain:

```bash
┌──(zham㉿kali)-[~]
└─$ sudo nano /etc/hosts
```

Updated line:

```bash
10.48.153.187    futurevera.thm blog.futurevera.thm support.futurevera.thm secrethelpdesk934752.support.futurevera.thm
```

## Step 8: Visit Secret Subdomain on HTTP (Port 80)

I first visit the subdomain over HTTPS and get a normal-looking page with nothing interesting. I check the source, grep for the flag format, inspect the headers — nothing. I then try HTTP on port 80 with verbose output to see all the response headers:

![The flag in the terminal output](assets/TakeOver/flag.png)

```bash
┌──(zham㉿kali)-[~]
└─$ curl -v http://secrethelpdesk934752.support.futurevera.thm 2>&1 | head -30
< HTTP/1.1 302 Found
< Location: http://flag{beea0d6edfcee06a59b83fb50ae81b2f}.s3-website-us-west-3.amazonaws.com/
```

The flag is embedded directly inside the Location header of the HTTP redirect, pointing to an S3 bucket URL.

Flag: flag{beea0d6edfcee06a59b83fb50ae81b2f}

## Step 3: Find the Response Size for Filtering

Before fuzzing, we need to know what a default (non-existent) subdomain returns so we can filter it out:

```bash
curl -sk -o /dev/null -w "%{size_download}" https://futurevera.thm
```

**Result:** `4605`

Any subdomain returning size `4605` is just the default page — not a real subdomain.

---
