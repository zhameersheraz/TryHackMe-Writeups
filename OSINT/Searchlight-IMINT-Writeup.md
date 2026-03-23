# Searchlight — IMINT — TryHackMe Writeup

**Challenge:** Searchlight - IMINT  
**Category:** OSINT  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/searchlightosint](https://tryhackme.com/room/searchlightosint)  
**Target OS:** N/A (Open Source Intelligence)  
**Solver:** zham

**Flags:**
- Task 1: `sl{ready}`
- Task 2: `sl{carnaby street}`
- Task 3: `sl{london}` / `sl{piccadilly circus}` / `sl{1906}` / `sl{4}`
- Task 4: `sl{vancouver international airport}` / `sl{canada}` / `sl{richmond}`
- Task 5: `sl{blairgowrie}` / `sl{allan street}` / `sl{+447878 839128}` / `sl{theweecoffeeshop@aol.com}` / `sl{cochrane}`
- Task 6: `sl{katz's deli}` / `sl{andrew knowlton}`
- Task 7: `sl{rudolph the chrome nosed reindeer}` / `sl{kjersti stensrud}`
- Task 8: `sl{lady justice}` / `sl{alexandria, virginia}` / `sl{the westin alexandria old town}`
- Task 9: `sl{novotel singapore clarke quay}`

---

## Description

"OSINT challenges in the imagery intelligence category."

A room focused on **IMINT (Imagery Intelligence)** and **GEOINT (Geospatial Intelligence)**. Each task gives you an image or video and asks you to geolocate it or answer context questions about it using only open-source tools.

---

## Prerequisites

- A web browser
- Tools: `exiftool`, `ffmpeg`
- Accounts: Google, WiGLE.net (optional)
- Extensions: RevEye Reverse Image Search (optional)

---

## Task 1: Welcome

**Question:** Did you understand the flag format?

The room explains the flag format is `sl{your answer}`. The answer is given directly in the task text.

**Answer:** `sl{ready}`

---

## Task 2: Your First Geolocation Challenge

**Question:** What is the name of the street where this image was taken?

**Method — Eyes First:**

Download the task file and visually scan it for any text, signs, or landmarks. The image shows a street with a visible **street sign**.

The sign reads **Carnaby Street** — a famous shopping street in London.

**Answer:** `sl{carnaby street}`

**Writeup note:** Always scan the image top-to-bottom for any readable text before reaching for any tool. Your eyes are the first and most important IMINT tool.

---

## Task 3: Just Google It!

**Questions:**
- Which city is the tube station located in?
- Which tube station do these stairs lead to?
- Which year did this station open?
- How many platforms are there in this station?

**Method — Google Dorking:**

The task image shows stairs leading into an underground tube station. Visually identify clues:
- London Underground (tube) style architecture
- Visible tile patterns and design typical of old London stations

**Step 1:** Google `london underground station ornate tiles stairs` → results point to **Piccadilly Circus**

**Step 2:** Google `piccadilly circus station opening year` → opened in **1906**

**Step 3:** Google `piccadilly circus station platforms` → has **4 platforms**

**Answers:**
- City: `sl{london}`
- Station: `sl{piccadilly circus}`
- Year opened: `sl{1906}`
- Platforms: `sl{4}`

---

## Task 4: Keep At It!

**Questions:**
- Which building is this photo taken in?
- Which country is this building located in?
- Which city is this building located in?

**Method — Visual Clues + Google:**

The task image shows a stylized poster/illustration of an airport with a plane silhouette. Look for any text or recognizable design in the image.

Searching `vancouver airport poster illustration plane silhouette` leads to **Vancouver International Airport (YVR)**.

**Answers:**
- Building: `sl{vancouver international airport}`
- Country: `sl{canada}`
- City: `sl{richmond}`

**Writeup note:** Vancouver International Airport is technically located in the city of **Richmond**, BC — not Vancouver itself. Always verify city vs. airport name.

---

## Task 5: Coffee and a Light Lunch

**Questions:**
- Which city is this coffee shop located in?
- Which street is this coffee shop located in?
- What is their phone number?
- What is their email address?
- What is the surname of the owners?

**Method — Reverse Image Search + Google:**

Two images of food are provided. Perform a reverse image search on one of the food photos using **Google Lens** or **Yandex**. Results suggest a small café in Scotland.

Searching `coffee shop scotland best lunch` combined with clues from the image (menu, decor) leads to **The Wee Coffee Shop** in **Blairgowrie**, on **Allan Street**.

The rest of the details (phone, email, owner surname) are found on their public **Facebook page** or **Google Maps listing**:
- Phone: `+447878 839128`
- Email: `theweecoffeeshop@aol.com`
- Owner surname: `Cochrane`

**Answers:**
- City: `sl{blairgowrie}`
- Street: `sl{allan street}`
- Phone: `sl{+447878 839128}`
- Email: `sl{theweecoffeeshop@aol.com}`
- Owner surname: `sl{cochrane}`

---

## Task 6: Reverse Your Thinking

**Questions:**
- Which restaurant was this picture taken at?
- What is the name of the Bon Appétit editor that worked 24 hours at this restaurant?

**Method — Reverse Image Search:**

The task image shows a gear shift close-up — this is the clue to use **reverse image search** (as hinted by the task title "Reverse Your Thinking").

Use **RevEye** browser extension or **Google Lens** on the task file image. Results lead to **Katz's Delicatessen** (Katz's Deli), a famous New York deli.

For the second question, Google: `katz's deli bon appetit editor 24 hours` → article about **Andrew Knowlton** who spent 24 hours at Katz's Deli for Bon Appétit magazine.

**Answers:**
- Restaurant: `sl{katz's deli}`
- Editor: `sl{andrew knowlton}`

---

## Task 7: Locate This Sculpture

**Questions:**
- What is the name of this statue?
- Who took this image?

**Method — Visual Clues → Google → Source Page:**

The task image (`task7_1602636111226.png`) shows a large sculpture of a **deer/stag with a motorcycle body** — antlers on handlebars, chrome legs, modern building in the background.

**Step 1 — Run exiftool:**
```bash
exiftool task7_1602636111226.png
```
No useful metadata — standard PNG with no GPS or author fields.

**Step 2 — Describe and search:**
Google: `motorcycle deer stag sculpture london modern building`

Top result: **"Rudolph the Chrome Nosed Reindeer"** — a sculpture located in **Tjuvholmen, Oslo, Norway** (not London despite the building style).

**Step 3 — Find the photographer:**
The image was found on **Alamy** stock photo site. Open the Alamy source page → image credit shows **Kjersti Stensrud** as the photographer.

If AI is banned in competition, go directly to `alamy.com` and search `Rudolph Chrome Nosed Reindeer` → click the matching image → credits section shows the photographer name.

**Answers:**
- Statue name: `sl{rudolph the chrome nosed reindeer}`
- Photographer: `sl{kjersti stensrud}`

**Writeup note:** Yandex Reverse Image Search often returns better results than Google for obscure sculptures and artworks. When Google fails, try Yandex.

---

## Task 8: …And Justice for All

**Questions:**
- What is the name of the character that the statue depicts?
- Where is this statue located?
- What is the name of the building opposite from this statue?

**Method — Watermark → Article → Street View:**

The task image shows a **Lady Justice statue** (blindfolded woman holding scales) in front of a large window. Look at the **bottom right corner** of the image — there is a **V logo watermark** belonging to **The Verge** (tech news website).

**Step 1 — Identify the character:**
The statue is clearly **Lady Justice** — a well-known symbol of the legal system.

**Step 2 — Find the location:**
Google: `lady justice statue site:theverge.com`

The article references **Alexandria, Virginia** — specifically the **Albert V. Bryan United States Courthouse**.

Alternative method (no AI): Crop the background of the image where text is partially visible through the glass → reverse image search → leads to the same courthouse.

**Step 3 — Find the opposite building:**
Open **Google Maps** → search `Albert V. Bryan United States Courthouse, Alexandria, Virginia` → drop Street View in front of the building → spin 180° to face across the street → **The Westin Alexandria Old Town** hotel is directly opposite.

**Answers:**
- Character: `sl{lady justice}`
- Location: `sl{alexandria, virginia}`
- Opposite building: `sl{the westin alexandria old town}`

**Writeup note:** Always check all corners and edges of an image for watermarks, logos, or partial text — these are often the biggest clues in IMINT challenges.

---

## Task 9: The View from My Hotel Room

**Question:** What is the name of the hotel that my friend stayed in a few years ago?

**Method — FFmpeg Frame Extraction → Landmark Recognition:**

The task provides a video file (`task9_1602643917499.mp4`). Extract frames using FFmpeg:

```bash
ffmpeg -i task9_1602643917499.mp4 -vf fps=1 frame_%03d.png
```

This extracts one frame per second. Viewing `frame_001.png` immediately reveals the full skyline:

**Visible landmarks:**
- **Marina Bay Sands** — the iconic 3-tower hotel with the infinity pool/boat on top (center)
- **Singapore Flyer** — giant ferris wheel (left)
- **Clarke Quay** — colorful heritage shophouses (foreground)
- **"Central" mall sign** — right side of frame
- **White tensile roof structure** — foreground

All landmarks confirm this is **Singapore**, specifically the **Clarke Quay** area.

**Step 2 — Identify the hotel:**
Search `hotel clarke quay singapore marina bay sands view singapore flyer` → **Novotel Singapore Clarke Quay** is the hotel with exactly this view angle from its rooms.

**Answer:** `sl{novotel singapore clarke quay}`

**Writeup note:** A video is just a sequence of images. FFmpeg extracts those images so you can analyze them frame by frame. Always extract at `fps=1` first — if no clues, go higher.

---

## All Flags Summary

| Task | Description | Answer |
|------|-------------|--------|
| Task 1 | Flag format | `sl{ready}` |
| Task 2 | Street name | `sl{carnaby street}` |
| Task 3 | Tube city | `sl{london}` |
| Task 3 | Tube station | `sl{piccadilly circus}` |
| Task 3 | Year opened | `sl{1906}` |
| Task 3 | Platforms | `sl{4}` |
| Task 4 | Building | `sl{vancouver international airport}` |
| Task 4 | Country | `sl{canada}` |
| Task 4 | City | `sl{richmond}` |
| Task 5 | Coffee shop city | `sl{blairgowrie}` |
| Task 5 | Street | `sl{allan street}` |
| Task 5 | Phone | `sl{+447878 839128}` |
| Task 5 | Email | `sl{theweecoffeeshop@aol.com}` |
| Task 5 | Owner surname | `sl{cochrane}` |
| Task 6 | Restaurant | `sl{katz's deli}` |
| Task 6 | Editor name | `sl{andrew knowlton}` |
| Task 7 | Statue name | `sl{rudolph the chrome nosed reindeer}` |
| Task 7 | Photographer | `sl{kjersti stensrud}` |
| Task 8 | Character | `sl{lady justice}` |
| Task 8 | Location | `sl{alexandria, virginia}` |
| Task 8 | Opposite building | `sl{the westin alexandria old town}` |
| Task 9 | Hotel name | `sl{novotel singapore clarke quay}` |

---

## Attack Chain Summary

```
Task 2: Eyes → visible street sign → Carnaby Street
   ↓
Task 3: Visual style → Google → Piccadilly Circus + context dorking
   ↓
Task 4: Poster clues → Google → Vancouver International Airport
   ↓
Task 5: Reverse image search → Google Maps listing → coffee shop details
   ↓
Task 6: Reverse image search → Katz's Deli → Bon Appétit article
   ↓
Task 7: Visual description → Google → Rudolph sculpture → Alamy credit → photographer
   ↓
Task 8: Watermark (The Verge V logo) → article → courthouse → Street View → opposite hotel
   ↓
Task 9: ffmpeg extract frames → Singapore skyline landmarks → Clarke Quay hotel search
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `exiftool` | Check image metadata for hidden clues |
| `ffmpeg` | Extract frames from video for analysis |
| Google Search | Text-based dorking and keyword searches |
| Google Lens | Reverse image search |
| Yandex Images | Alternative reverse image search (often better) |
| Google Maps / Street View | Locate buildings and identify surroundings |
| Alamy.com | Find image credits and photographer names |
| RevEye (browser ext.) | Quick reverse image search from any image |

---

## Key Takeaways

1. **Your eyes are the first tool** — always scan images for visible text, signs, logos, and watermarks before using any software
2. **Watermarks and logos are clues** — The Verge V logo in Task 8 led directly to the location
3. **Reverse image search is powerful** — when you can't find an answer by text search, search the image itself
4. **Yandex > Google for RIS** — Yandex Reverse Image Search often finds obscure images that Google misses
5. **Videos = many images** — use `ffmpeg` to extract frames, then apply normal image IMINT techniques
6. **Google Maps Street View** — after finding a location, always use Street View to look around for context questions (nearby buildings, street names)
7. **Google dorking finds specific facts** — searching `"place name" + specific question` (e.g., `piccadilly circus station opening year`) is faster than browsing Wikipedia
8. **Check image credits on stock sites** — when a photo is on Alamy, Getty, or similar, the photographer name is always listed on the image page
9. **Exiftool first, always** — even if it has no GPS data, it sometimes reveals software, author, or camera metadata that helps narrow things down
