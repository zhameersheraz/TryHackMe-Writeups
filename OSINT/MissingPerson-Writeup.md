# Missing Person — TryHackMe Writeup

**Challenge:** Missing Person  
**Category:** OSINT  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/missingperson](https://tryhackme.com/room/missingperson)  
**Target OS:** Web-based (OSINT)  
**Solver:** zham

**Flags / Answers:**
- Circuit name: `Pertamina Mandalika International Street Circuit`
- Event date: `03-05/10/2025`
- Restaurant name: `Cantina Mexicana`
- Photo time: `19:55:30`
- Bar address: `Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar`
- DJ stage name: `Bong Leleh`
- Cave name: `Gua Sumur`
- Phone number: `085333137345`

---

## Description

"My friend went on holiday in 2025 and shared some photos, but I haven't heard from him since. Can you help me track him down for the police report?"

An OSINT challenge where you are given two photos from a missing person's trip. Using image analysis, EXIF metadata extraction, reverse image search, and social media investigation, you must answer 8 questions to track down the missing person's last known location and contacts.

---

## Prerequisites

- Kali Linux
- Tools: `exiftool`, browser, Google Maps, Google reverse image search, Facebook/Instagram

---

## Step 1: Download and Extract the Task Files

Download the zip from the TryHackMe task page, then extract it:
```bash
unzip osint-1767765507985.zip
```

**Result:**
```
inflating: MotoGP.jpg
inflating: food.jpg
```

Two images to investigate: a MotoGP circuit photo and a Mexican restaurant photo.

---

## Step 2: Extract EXIF Metadata from Both Images

EXIF data is hidden metadata embedded in photos — it can reveal the date and time a photo was taken.
```bash
exiftool MotoGP.jpg
```

**Key result:**
```
Date/Time Original : 2025:10:05 12:33:12
Create Date        : 2025:10:05
```
```bash
exiftool food.jpg
```

**Key result:**
```
Date/Time Original : 2025:10:05 19:55:30
```

✅ Both photos were taken on **October 5, 2025**. The food photo was taken at **19:55:30**.

---

## Step 3: Identify the Circuit (MotoGP.jpg)

Opening the MotoGP.jpg, the image shows a racing circuit with a large sign reading **"PERTAMINA"** in the background.

Searching Google for `Pertamina racing circuit MotoGP Indonesia`:

**Result:** This is the **Pertamina Mandalika International Street Circuit** located in Lombok, Indonesia — the venue for the 2025 Indonesian MotoGP.

Searching for the 2025 Indonesian MotoGP event dates:

**Result:** The 2025 Indonesian MotoGP ran from **October 3–5, 2025**, confirmed by the EXIF date of October 5.

✅ **Circuit name:** `Pertamina Mandalika International Street Circuit`  
✅ **Event date:** `03-05/10/2025`

---

## Step 4: Identify the Restaurant (food.jpg)

Opening food.jpg, the image shows a colorful Mexican-themed outdoor restaurant. Looking closely at the yellow table in the foreground, text is visible reading:
```
CANTINA MEXICANA
TEQUILA MADE ME DO IT
```

Searching Google Maps for `Cantina Mexicana Kuta Lombok` confirms the location near the Mandalika circuit area.

✅ **Restaurant name:** `Cantina Mexicana`

The EXIF timestamp from Step 2 already gives us the photo time:

✅ **Photo time:** `19:55:30`

---

## Step 5: Find the After Party Bar

The last message from the missing person said:

> "Went to this cool MotoGP after party, and became friends with one of the local DJs who played that night. We're going to visit a cave tomorrow."

Searching Facebook for `MotoGP after party Kuta Lombok October 5 2025`:

**Result:** **Surfers Bar Kuta Lombok** hosted a MotoGP after party on October 5, 2025. Their Facebook page (`@SurfersBarKutaLombok`) confirms the event.

Searching Google Maps for the full address of Surfers Bar Kuta Lombok:

**Result:**
```
Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar
```

✅ **Bar address:** `Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar`

---

## Step 6: Identify the DJ

From the Surfers Bar Facebook post about the MotoGP after party, the local DJ who played that night is tagged.

Searching Facebook for `DJ Bong Leleh Kuta Lombok`:

**Result:** The DJ's stage name is **Bong Leleh** — a local DJ from Lombok with a Facebook profile `@bongleleh`.

✅ **DJ stage name:** `Bong Leleh`

---

## Step 7: Find the Cave

Investigating Bong Leleh's other online accounts (Facebook/Instagram), his profile mentions tourism activities and cave tours near Mandalika.

Searching `Bong Leleh cave tour Lombok`:

**Result:** He takes tourists to **Gua Sumur** (Sumur Cave) — a cave near the Mandalika area in Lombok.

✅ **Cave name:** `Gua Sumur`

---

## Step 8: Find the Phone Number

On Bong Leleh's Facebook profile, his tour business contact number is listed publicly.

**Result:**
```
085333137345
```

✅ **Phone number:** `085333137345`

---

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

## Attack Chain Summary
```
Download zip → extract MotoGP.jpg + food.jpg
   ↓
exiftool MotoGP.jpg → Date: 2025:10:05 12:33:12
exiftool food.jpg → Date: 2025:10:05 19:55:30 ← photo time answer
   ↓
MotoGP.jpg → PERTAMINA sign → Google search
→ Pertamina Mandalika International Street Circuit
→ 2025 Indonesian MotoGP: October 3–5
   ↓
food.jpg → yellow table text → Cantina Mexicana
   ↓
Last message: "MotoGP after party" + "local DJ" + "cave tomorrow"
→ Facebook search → Surfers Bar Kuta Lombok hosted the after party
→ Google Maps → full address
   ↓
Surfers Bar Facebook post → DJ tagged → Bong Leleh (@bongleleh)
   ↓
Bong Leleh Facebook/Instagram → cave tours → Gua Sumur
   ↓
Bong Leleh profile → tour business phone → 085333137345
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `exiftool` | Extract date and time metadata from images |
| `unzip` | Extract the task zip file |
| Browser | View images, Google search, Google Maps |
| Facebook | Find the after party event and DJ profile |
| Instagram | Investigate DJ's other online accounts |
| Google Maps | Confirm bar address |

---

## Key Takeaways

1. **Always run exiftool first** — EXIF metadata can instantly reveal when and where a photo was taken without any guesswork
2. **Read everything in the image** — the restaurant name was written directly on the table in the photo
3. **Use the clues in the message** — "MotoGP after party", "local DJ", and "cave" were all direct search keywords
4. **Facebook events reveal venues** — searching for the specific event on Facebook led directly to the bar
5. **Cross-reference social media accounts** — following the DJ from Facebook to Instagram uncovered the cave tour business
6. **Public profiles leak real data** — phone numbers, locations, and business details are often posted publicly on social media
