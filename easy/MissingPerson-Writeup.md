# Missing Person — TryHackMe Writeup

**Challenge:** Missing Person  
**Category:** OSINT  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/missingperson  
**Target OS:** Web-based (OSINT)  
**Writeup by:** zham  
**Tags:** osint  

---

## Description

“My friend went on holiday in 2025 and shared some photos, but I haven’t heard from him since. Can you help me track him down for the police report?”

An OSINT challenge where you are given two photos from a missing person’s trip. Using image analysis, EXIF metadata extraction, reverse image search, and social media investigation, you have to answer 8 questions to track down the missing person’s last known location and contacts.

## Prerequisites

- Kali Linux
- Tools: exiftool, browser, Google Maps, Google reverse image search, Facebook/Instagram

## All Flags Summary

| Question | Answer |
|---|---|
| Commercial name of the circuit | Pertamina Mandalika International Street Circuit |
| When did the event take place | 03-05/10/2025 |
| Name of the Mexican restaurant | Cantina Mexicana |
| Time the food photo was taken | 19:55:30 |
| Full address of the bar | Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar |
| DJ stage name | Bong Leleh |
| Cave the DJ takes tourists to | Gua Sumur |
| DJ tour business phone number | 085333137345 |

## Attack Chain Summary

```bash
unzip → MotoGP.jpg + food.jpg
   |
exiftool MotoGP.jpg → Date: 2025:10:05 12:33:12
exiftool food.jpg   → Date: 2025:10:05 19:55:30 (photo time answer)
   |
MotoGP.jpg → PERTAMINA sign → Google search
→ Pertamina Mandalika International Street Circuit
→ 2025 Indonesian MotoGP: October 3-5
   |
food.jpg → yellow table text → Cantina Mexicana
   |
Last message clues: "MotoGP after party" + "local DJ" + "cave tomorrow"
→ Facebook search → Surfers Bar Kuta Lombok
→ Google Maps → full address
   |
Surfers Bar Facebook post → DJ tagged → Bong Leleh (@bongleleh)
   |
Bong Leleh Facebook/Instagram → cave tours → Gua Sumur
   |
Bong Leleh profile → tour business phone → 085333137345
```

## Tools Used

| Tool | Purpose |
|---|---|
| exiftool | Extract date and time metadata from images |
| unzip | Extract the task zip file |
| Browser | View images, Google search, Google Maps |
| Facebook | Find the after party event and DJ profile |
| Instagram | Check DJ’s other online accounts |
| Google Maps | Confirm bar address |

## Key Takeaways

- **Always run exiftool first** — EXIF metadata can instantly answer questions like photo time and date without any guesswork
- **Read everything in the image** — the restaurant name was written directly on the table in the photo
- **Use the clues in the me****ssage** — “MotoGP after party”, “local DJ”, and “cave” were all direct search keywords
- **Facebook events reveal venues** — searching for the specific event on Facebook led directly to the bar
- **Cross-reference social media accounts** — following the DJ from Facebook to Instagram uncovered the cave tour business
- **Public profiles leak real data** — phone numbers, locations, and business details are often posted openly on social media

## Step 1: Download and Extract the Task Files

I download the zip from the TryHackMe task page, then extract it:

![Terminal session showing the solve](assets/Missing-Person/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ unzip osint-1767765507985.zip
```

**Result:**

```bash
inflating: MotoGP.jpg
inflating: food.jpg
```

Two images to work with: a MotoGP circuit photo and a Mexican restaurant photo.

## Step 2: Extract EXIF Metadata from Both Images

EXIF data is hidden metadata embedded in photos. It can reveal the date and time a photo was taken, and sometimes the GPS location. I run exiftool on both images.

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool MotoGP.jpg
```

Key result:

```bash
Date/Time Original : 2025:10:05 12:33:12
Create Date        : 2025:10:05
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool food.jpg
```

Key result:

```bash
Date/Time Original : 2025:10:05 19:55:30
```

Both photos were taken on October 5, 2025. The food photo was taken at 19:55:30 — that answers one of the questions already.

## Step 3: Identify the Circuit (MotoGP.jpg)

I open MotoGP.jpg and look at it carefully. There is a large sign in the background that reads “PERTAMINA”. I search Google for Pertamina racing circuit MotoGP Indonesia and it comes back as the Pertamina Mandalika International Street Circuit in Lombok, Indonesia.

I then search for the 2025 Indonesian MotoGP event dates and find the race ran from October 3 to 5, 2025. The EXIF date from Step 2 showing October 5 lines up with the last day of the event.

**Circuit name:** Pertamina Mandalika International Street Circuit **Event date:** 03-05/10/2025

## Step 4: Identify the Restaurant (food.jpg)

I open food.jpg. It shows a colorful outdoor Mexican-themed restaurant. I look at the yellow table in the foreground and can read text on it:

```bash
CANTINA MEXICANA
TEQUILA MADE ME DO IT
```

I search Google Maps for Cantina Mexicana Kuta Lombok to confirm the location near the Mandalika circuit area. The EXIF timestamp from Step 2 already gives me the photo time.

**Restaurant name:** Cantina Mexicana **Photo time:** 19:55:30

## Step 5: Find the After Party Bar

The last message from the missing person says he went to a MotoGP after party and made friends with a local DJ. I search Facebook for MotoGP after party Kuta Lombok October 5 2025 and find that Surfers Bar Kuta Lombok hosted the event that night. Their Facebook page confirms it.

I then search Google Maps for the full address of Surfers Bar Kuta Lombok:

```bash
Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar
```

**Bar address:** Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar

## Step 6: Identify the DJ

I go back to the Surfers Bar Facebook post about the MotoGP after party and find the local DJ is tagged in the post. I click through to his profile and his stage name is Bong Leleh. His Facebook handle is @bongleleh.

**DJ stage name:** Bong Leleh

## Step 7: Find the Cave

I look through Bong Leleh’s Facebook and Instagram profiles. He posts about taking tourists on cave tours near the Mandalika area. Searching Bong Leleh cave tour Lombok confirms he takes people to Gua Sumur.

**Cave name:** Gua Sumur

## Step 8: Find the Phone Number

I go back to Bong Leleh’s Facebook profile. His tour business contact number is listed publicly on the page.

**Phone number:** 085333137345

## All Answers Summary

| Question | Answer |
|----------|--------|
| Commercial name of the circuit | `Pertamina Mandalika International Street Circuit` |
| When did the event take place | `03-05/10/2025` |
| Name of the Mexican restaurant | `Cantina Mexicana` |
| Time the food photo was taken | `19:55:30` |
| Full address of the bar | `Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar` |
| DJ's stage name | `Bong Leleh` |
| Cave the DJ takes tourists to | `Gua Sumur` |
| DJ's tour business phone number | `085333137345` |

---
