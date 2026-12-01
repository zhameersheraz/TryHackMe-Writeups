# OhSINT — TryHackMe Writeup

**Challenge:** OhSINT  
**Category:** OSINT  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/ohsint  
**Target OS:** N/A (Open Source Intelligence)  
**Writeup by:** zham  
**Tags:** osint  

---

## Description

“Are you able to use open source intelligence to solve this challenge?”

A pure OSINT challenge. You are given a single image file and have to extract as much information as possible about the person who created it using only publicly available online sources. No hacking, no exploits — just research.

## Prerequisites

- A web browser
- Tools: exiftool
- Accounts: WiGLE.net (free)

## All Flags Summary

| Question | Answer | Source |
|---|---|---|
| Avatar of? | cat | Twitter profile picture |
| City? | London | GitHub README |
| SSID of WAP? | UnileverWifi | WiGLE BSSID lookup |
| Personal email? | OWoodflint@gmail.com | GitHub README |
| Site email found on? | Github | GitHub README |
| Holiday location? | New York | WordPress blog post |
| Password? | pennYDr0pper.! | WordPress page source (white text) |

## Attack Chain Summary

```bash
exiftool WindowsXP.jpg → GPS coordinates + copyright: OWoodflint
   |
Twitter @OWoodflint → cat avatar + BSSID: B4:5D:50:AA:86:41
   |
GitHub OWoodfl1nt → city: London + email: OWoodflint@gmail.com + blog link
   |
WiGLE BSSID search → SSID: UnileverWifi
   |
WordPress blog → holiday: New York
   |
WordPress page source (Ctrl+U) → white text → password: pennYDr0pper.!
```

## Tools Used

| Tool | Purpose |
|---|---|
| exiftool | Extract metadata from image (GPS, copyright) |
| Twitter/X | Find avatar and BSSID from tweets |
| GitHub | Find city, email, and blog link |
| WiGLE.net | Look up BSSID to find WiFi SSID |
| WordPress | Find holiday location and hidden password |
| Browser (Ctrl+U) | View page source to find white text password |

## Key Takeaways

- **Images contain hidden metadata** — always run exiftool on any given file; GPS coordinates and author names are commonly embedded
- **Usernames link across platforms** — finding OWoodflint on one platform led to Twitter, GitHub, and WordPress
- **BSSID is not the same as SSID** — BSSID is the router’s MAC address; SSID is the WiFi name. WiGLE maps one to the other
- **White text on white background** — a classic trick to hide data on web pages; always check page source with Ctrl+U
- **Search the username on Google directly** — it showed Twitter, GitHub, and WordPress all at once without having to guess each platform
- **WiGLE requires email verification** — register and verify before you start or you will be locked out of searches

## Step 1: Extract Metadata from the Image

I run exiftool on the image to check for any hidden metadata. Every image file contains metadata — things like the camera used, GPS coordinates, or the author’s name.

![Terminal session showing the solve](assets/OhSINT/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool WindowsXP.jpg
```

**Full output:**

```bash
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
GPS Latitude                    : 54 deg 17' 41.27" N
GPS Longitude                   : 2 deg 15' 1.33" W
Copyright                       : OWoodflint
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

Three fields stand out:

| Field | Value | Why it matters |
|---|---|---|
| GPS Latitude | 54 deg 17' 41.27" N | Location where the photo was taken |
| GPS Longitude | 2 deg 15' 1.33" W | Location where the photo was taken |
| Copyright | OWoodflint | The username to investigate |

I take the GPS coordinates and convert them for Google Maps. Exiftool shows them like 54 deg 17' 41.27" N — I replace deg with ° to get 54°17'41.27"N 2°15'1.33"W and search that in Google Maps. It points to Hawes, North Yorkshire, United Kingdom.

The copyright field gives me the username OWoodflint. That is the starting point for the rest of the investigation.

## Step 2: Search the Username on Twitter/X

I search OWoodflint on Twitter/X and go to the profile at https://twitter.com/OWoodflint.

I find: - The profile picture is a grey cat — that answers the avatar question - A tweet that reads: “From my house I can get free wifi ;D Bssid: B4:5D:50:AA:86:41 - Go nuts!”

I note down the BSSID B4:5D:50:AA:86:41 — I will need that for Step 4.

**Avatar:** cat

## Step 3: Search the Username on GitHub

I search OWoodflint github on Google. The GitHub account uses a slightly different username — OWoodfl1nt with a number 1 instead of the letter i. I find the repo at https://github.com/OWoodfl1nt/people_finder.

The README contains:

```bash
Hi all, I am from London, I like taking photos and open source projects.
Follow me on twitter: @OWoodflint
Email me if you want to help out: OWoodflint@gmail.com
https://oliverwoodflint.wordpress.com/
```

**City:** London **Personal email:** OWoodflint@gmail.com **Site email found on:** Github

I also note the WordPress blog link for Step 5.

## Step 4: Find the WiFi SSID Using WiGLE

WiGLE is a crowdsourced database of WiFi networks. People walk around recording every WiFi network they detect — including the BSSID (the router’s MAC address) and the SSID (the human-readable WiFi name). I can search a BSSID to find out what WiFi network it belongs to.

I register at https://wigle.net, verify my email, then go to View and click Basic Search. I paste B4:5D:50:AA:86:41 into the BSSID/MAC field and click Query.

The result comes back:

```bash
SSID: UnileverWifi
```

**SSID of WAP:** UnileverWifi

## Step 5: Visit the WordPress Blog

From the GitHub README in Step 3, I have the blog link: https://oliverwoodflint.wordpress.com/. I open it in the browser.

The blog post says he is in New York and will update the site with new photos soon.

**Holiday location:** New York

## Step 6: Find the Hidden Password

The password is on the same WordPress blog page but it is invisible. It is written in white text on a white background. I press Ctrl+U in the browser to view the raw HTML source and search for any hidden text.

I find:

```bash
<p style="color:#ffffff;" class="has-text-color wp-block-paragraph">pennYDr0pper.!</p>
```

color:#ffffff is white. The password was sitting on the page the whole time, just hidden by matching the font color to the background.

**Password:** pennYDr0pper.!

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
