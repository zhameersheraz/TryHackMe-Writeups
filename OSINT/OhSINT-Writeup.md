# OhSINT — TryHackMe Writeup

**Challenge:** OhSINT  
**Category:** OSINT  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/ohsint](https://tryhackme.com/room/ohsint)  
**Target OS:** N/A (Open Source Intelligence)  
**Solver:** zham

**Flags:**
- Avatar of: `cat`
- City: `London`
- SSID of WAP: `UnileverWifi`
- Personal email: `OWoodflint@gmail.com`
- Site email found on: `Github`
- Holiday location: `New York`
- Password: `pennYDr0pper.!`

---

## Description

"Are you able to use open source intelligence to solve this challenge?"

A pure OSINT challenge. You are given a single image file and must extract as much information as possible about the person who created it — using only publicly available online sources. No hacking, no exploits — just research skills.

---

## Prerequisites

- A web browser
- Tools: `exiftool`
- Accounts: WiGLE.net (free)

---

## Step 1: Extract Metadata from the Image

**What is metadata?** Every image file contains hidden data called metadata — information like the camera used, GPS location where the photo was taken, and sometimes the author's name. The tool `exiftool` reads this hidden data.

```bash
exiftool WindowsXP.jpg
```

**Full exiftool output:**
```
ExifTool Version Number         : 13.36
File Name                       : WindowsXP_1551719014755.jpg
Directory                       : .
File Size                       : 234 kB
File Modification Date/Time     : 2026:03:16 23:30:08-04:00
File Access Date/Time           : 2026:03:17 12:47:18-04:00
File Inode Change Date/Time     : 2026:03:17 05:48:37-04:00
File Permissions                : -rwxrwx---
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
XMP Toolkit                     : Image::ExifTool 11.27
GPS Latitude                    : 54 deg 17' 41.27" N     ← IMPORTANT
GPS Longitude                   : 2 deg 15' 1.33" W       ← IMPORTANT
Copyright                       : OWoodflint              ← IMPORTANT
Image Width                     : 1920
Image Height                    : 1080
Encoding Process                : Baseline DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:2:0 (2 2)
Image Size                      : 1920x1080
Megapixels                      : 2.1
GPS Latitude Ref                : North
GPS Longitude Ref               : West
GPS Position                    : 54 deg 17' 41.27" N, 2 deg 15' 1.33" W
```

**The 3 important fields highlighted:**

| Field | Value | Why Important |
|-------|-------|---------------|
| GPS Latitude | `54 deg 17' 41.27" N` | Location where photo was taken |
| GPS Longitude | `2 deg 15' 1.33" W` | Location where photo was taken |
| Copyright | `OWoodflint` | The username to investigate! |

---

## How to Convert GPS Coordinates for Google Maps

Exiftool shows coordinates like this:
```
54 deg 17' 41.27" N
2 deg 15' 1.33" W
```

Google Maps cannot understand `deg` — you need to replace it with the `°` symbol:
```
54°17'41.27"N 2°15'1.33"W
```

Just replace the word `deg` with `°` and remove the spaces before `'` and `"`.

Search this in Google Maps and it shows: **Hawes, North Yorkshire, United Kingdom** 🇬🇧

**Note:** You may also see it written as `54°17'41.0"N 2°15'01.0"W` in some writeups — this is just a rounded version. Both find the same location since Google Maps accepts approximate coordinates. The exact version `41.27"` and `1.33"` is more precise but both work fine.

---

## Step 2: Search the Username on Twitter/X

Search for `OWoodflint` on Twitter/X:
```
https://twitter.com/OWoodflint
```

**What we find:**
- Profile picture is a **grey cat** → Avatar = `cat`
- Bio says location: **Space** (not helpful)
- GitHub README reveals city: **London**
- A tweet says:

```
"From my house I can get free wifi ;D
Bssid: B4:5D:50:AA:86:41 - Go nuts!"
```

✅ **Avatar: `cat`**  
✅ **BSSID of his WiFi: `B4:5D:50:AA:86:41`** (needed for Step 4)

---

## Step 3: Search the Username on GitHub

The username on GitHub is slightly different — `OWoodfl1nt` (with a number 1 instead of i). Find it via Google:
```
OWoodflint github
```

**GitHub repo found:** `https://github.com/OWoodfl1nt/people_finder`

**README contains:**
```
Hi all, I am from London, I like taking photos and open source projects.
Follow me on twitter: @OWoodflint
Email me if you want to help out: OWoodflint@gmail.com
https://oliverwoodflint.wordpress.com/
```

✅ **City: `London`**  
✅ **Personal email: `OWoodflint@gmail.com`**  
✅ **Site email found on: `Github`**  
✅ **WordPress blog link found** (needed for Step 5)

---

## Step 4: Find the WiFi SSID Using WiGLE

**What is WiGLE?** WiGLE (Wireless Geographic Logging Engine) is a crowdsourced database of WiFi networks. People walk around with their phones and record every WiFi network they detect — including the BSSID (router MAC address) and SSID (WiFi name). Searching a BSSID reveals the WiFi network name.

**What is BSSID vs SSID?**
- **BSSID** = the physical MAC address of the router (like `B4:5D:50:AA:86:41`)
- **SSID** = the human-readable WiFi name (like `UnileverWifi`)

**Steps to find SSID on WiGLE:**

1. Register at `https://wigle.net` and verify your email
2. Go to **View → Basic Search**
3. In the **BSSID/MAC** field enter: `B4:5D:50:AA:86:41`
4. Leave SSID field empty
5. Click **Query**

Or use the WiGLE API via curl:
```bash
curl -H "Accept:application/json" \
-u "YOUR_API_NAME:YOUR_API_TOKEN" \
--basic "https://api.wigle.net/api/v2/network/search?netid=B4:5D:50:AA:86:41"
```

**Result:** The BSSID `B4:5D:50:AA:86:41` maps to SSID `UnileverWifi`

✅ **SSID: `UnileverWifi`**

---

## Step 5: Visit the WordPress Blog

From the GitHub README we found the blog link:
```
https://oliverwoodflint.wordpress.com/
```

The blog post says:
```
"Im in New York right now, so I will update this site right away with new photos!"
```

✅ **Holiday location: `New York`**

---

## Step 6: Find the Hidden Password

The password is hidden on the same WordPress blog page but written in **white text on a white background** — completely invisible to the naked eye!

**How to find it — View Page Source:**

Press `Ctrl+U` in the browser to view the raw HTML source, then look for the hidden text:

```html
<p style="color:#ffffff;" class="has-text-color wp-block-paragraph">pennYDr0pper.!</p>
```

`color:#ffffff` = white text. The password was sitting right there on the page — just hidden by making the font the same color as the background!

✅ **Password: `pennYDr0pper.!`**

---

## All Flags Summary

| Question | Answer | Source |
|----------|--------|--------|
| Avatar of? | `cat` | Twitter profile picture |
| City? | `London` | GitHub README |
| SSID of WAP? | `UnileverWifi` | WiGLE BSSID lookup |
| Personal email? | `OWoodflint@gmail.com` | GitHub README |
| Site email found on? | `Github` | GitHub README |
| Holiday location? | `New York` | WordPress blog post |
| Password? | `pennYDr0pper.!` | WordPress page source (white text) |

---

## Attack Chain Summary

```
exiftool on image → GPS coordinates + copyright: OWoodflint
   ↓
Twitter @OWoodflint → cat avatar + BSSID: B4:5D:50:AA:86:41
   ↓
GitHub OWoodfl1nt → city: London + email: OWoodflint@gmail.com
   ↓
WiGLE BSSID search → SSID: UnileverWifi
   ↓
WordPress blog → holiday: New York
   ↓
WordPress page source → hidden white text → password: pennYDr0pper.!
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `exiftool` | Extract metadata from image (GPS, copyright) |
| Twitter/X | Find avatar and BSSID from tweets |
| GitHub | Find city, email, and blog link |
| WiGLE.net | Look up BSSID to find WiFi SSID |
| WordPress | Find holiday location and hidden password |
| Browser (Ctrl+U) | View page source to find white text password |

---

## Key Takeaways

1. **Images contain hidden metadata** — always run `exiftool` on any given file; GPS coordinates and author names are commonly embedded
2. **Usernames are linked across platforms** — finding one username (`OWoodflint`) led to Twitter, GitHub, and WordPress
3. **BSSID ≠ SSID** — BSSID is the router's MAC address; SSID is the WiFi name. WiGLE maps one to the other
4. **White text on white background** — a classic trick to hide data on web pages; always check page source with `Ctrl+U`
5. **Google the username** — searching `OWoodflint` directly on Google showed Twitter, GitHub, and the WordPress blog all at once
6. **WiGLE requires email verification** — register and verify before the challenge or you'll be locked out of searches
7. **API rate limits exist** — WiGLE free accounts have daily search limits; if you hit the limit, wait until the next day
