# Searchlight - IMINT — TryHackMe Writeup

**Challenge:** Searchlight - IMINT  
**Category:** OSINT  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/searchlightosint  
**Target OS:** N/A (Open Source Intelligence)  
**Writeup by:** zham  
**Tags:** osint  

---

## Description

“OSINT challenges in the imagery intelligence category.”

A room focused on IMINT (Imagery Intelligence) and GEOINT (Geospatial Intelligence). Each task gives you an image or video and asks you to geolocate it or answer questions about it using only open-source tools.

## Prerequisites

- A web browser
- Tools: exiftool, ffmpeg
- Accounts: Google, WiGLE.net (optional)
- Extensions: RevEye Reverse Image Search (optional)

## All Flags Summary

| Task | Description | Answer |
|---|---|---|
| Task 1 | Flag format | sl{ready} |
| Task 2 | Street name | sl{carnaby street} |
| Task 3 | Tube city | sl{london} |
| Task 3 | Tube station | sl{piccadilly circus} |
| Task 3 | Year opened | sl{1906} |
| Task 3 | Platforms | sl{4} |
| Task 4 | Building | sl{vancouver international airport} |
| Task 4 | Country | sl{canada} |
| Task 4 | City | sl{richmond} |
| Task 5 | Coffee shop city | sl{blairgowrie} |
| Task 5 | Street | sl{allan street} |
| Task 5 | Phone | sl{+447878 839128} |
| Task 5 | Email | sl{theweecoffeeshop@aol.com} |
| Task 5 | Owner surname | sl{cochrane} |
| Task 6 | Restaurant | sl{katz's deli} |
| Task 6 | Editor name | sl{andrew knowlton} |
| Task 7 | Statue name | sl{rudolph the chrome nosed reindeer} |
| Task 7 | Photographer | sl{kjersti stensrud} |
| Task 8 | Character | sl{lady justice} |
| Task 8 | Location | sl{alexandria, virginia} |
| Task 8 | Opposite building | sl{the westin alexandria old town} |
| Task 9 | Hotel name | sl{novotel singapore clarke quay} |

## Attack Chain Summary

```bash
Task 2: Eyes → visible street sign → Carnaby Street
   |
Task 3: Visual style → Google → Piccadilly Circus + context dorking
   |
Task 4: Poster clues → Google → Vancouver International Airport
   |
Task 5: Reverse image search → Google Maps listing → coffee shop details
   |
Task 6: Reverse image search → Katz's Deli → Bon Appetit article
   |
Task 7: exiftool (no data) → visual description → Google → Rudolph sculpture → Alamy credit → photographer
   |
Task 8: Watermark (The Verge V logo) → article → courthouse → Street View → opposite hotel
   |
Task 9: ffmpeg extract frames → Singapore skyline landmarks → Clarke Quay hotel search
```

## Tools Used

| Tool | Purpose |
|---|---|
| exiftool | Check image metadata for hidden clues |
| ffmpeg | Extract frames from video for analysis |
| Google Search | Text-based dorking and keyword searches |
| Google Lens | Reverse image search |
| Yandex Images | Alternative reverse image search |
| Google Maps / Street View | Locate buildings and identify surroundings |
| Alamy.com | Find image credits and photographer names |
| RevEye (browser ext.) | Quick reverse image search from any image |

## Key Takeaways

- **Your eyes are the first tool** — always scan images for visible text, signs, logos, and watermarks before using any software
- **Watermarks and logos are clues** — the The Verge V logo in Task 8 led directly to the location
- **Reverse image search is powerful** — when text searches fail, search the image itself
- **Yandex beats Google for reverse image search** — Yandex often finds obscure images that Google misses
- **Videos are just many images** — use ffmpeg to extract frames and apply normal image IMINT techniques
- **Use Street View after finding a location** — drop into Street View to look around for context like nearby buildings and street names
- **Google dorking finds specific facts fast** — searching a place name plus a specific question is faster than browsing Wikipedia
- **Check image credits on stock photo sites** — on Alamy or Getty the photographer name is always listed on the image page
- **Run exiftool first, always** — even if there is no GPS data, it sometimes reveals software, author, or camera metadata

## Task 1: Welcome

The room explains the flag format is sl{your answer}. The answer is given in the task text itself.

**Answer:** sl{ready}

## Task 2: Your First Geolocation Challenge

**Question:** What is the name of the street where this image was taken?

I download the task file and look at the image carefully before doing anything else. There is a street sign visible in the photo. I read it and it says Carnaby Street, which is a well-known shopping street in London.

**Answer:** sl{carnaby street}

Lesson here: scan the image top-to-bottom for any readable text before reaching for any tool. Your eyes are the first IMINT tool.

## Task 3: Just Google It!

**Qu****estions:** - Which city is the tube station located in? - Which tube station do these stairs lead to? - Which year did this station open? - How many platforms are there in this station?

I open the image and look at the architecture. The style of the tiles and the staircase design look like a classic London Underground station.

I search Google for london underground station ornate tiles stairs and the results point toward Piccadilly Circus station. I then search piccadilly circus station opening year and find it opened in 1906. For the platforms I search piccadilly circus station platforms and find there are 4.

**Answers:** - City: sl{london} - Station: sl{piccadilly circus} - Year opened: sl{1906} - Platforms: sl{4}

## Task 4: Keep At It!

**Questions:** - Which building is this photo taken in? - Which country is this building located in? - Which city is this building located in?

The task image shows a stylized poster or illustration of an airport with a plane silhouette. I look for any text or design element I can use to search. I search vancouver airport poster illustration plane silhouette and the results lead to Vancouver International Airport (YVR).

**Answers:** - Building: sl{vancouver international airport} - Country: sl{canada} - City: sl{richmond}

Note: Vancouver International Airport is technically in the city of Richmond, BC — not Vancouver itself. Worth verifying city versus airport name.

## Task 5: Coffee and a Light Lunch

**Questions:** - Which city is this coffee shop located in? - Which street is this coffee shop located in? - What is their phone number? - What is their email address? - What is the surname of the owners?

Two food images are provided. I do a reverse image search on one of them using Google Lens. The results suggest a small cafe in Scotland. I search coffee shop scotland best lunch and combine that with details I can see in the image — the menu style and decor — and end up finding The Wee Coffee Shop in Blairgowrie, on Allan Street.

I then go to their Facebook page and Google Maps listing to get the rest of the details: - Phone: +447878 839128 - Email: theweecoffeeshop@aol.com - Owner surname: Cochrane

**Answers:** - City: sl{blairgowrie} - Street: sl{allan street} - Phone: sl{+447878 839128} - Email: sl{theweecoffeeshop@aol.com} - Owner surname: sl{cochrane}

## Task 6: Reverse Your Thinking

**Questions:** - Which restaurant was this picture taken at? - What is the name of the Bon Appetit editor that worked 24 hours at this restaurant?

The task title says “Reverse Your Thinking” — that is a hint to use reverse image search. I use the RevEye browser extension on the task image and the results point to Katz’s Delicatessen in New York, a well-known deli.

For the second question I search katz's deli bon appetit editor 24 hours and find an article about Andrew Knowlton who spent 24 hours at Katz’s Deli for Bon Appetit magazine.

**Answers:** - Restaurant: sl{katz's deli} - Editor: sl{andrew knowlton}

## Task 7: Locate This Sculpture

**Questions:** - What is the name of this statue? - Who took this image?

I open the task image and see a large sculpture of a deer or stag with motorcycle parts — antlers made from handlebars, chrome legs. There is a modern building in the background.

I first run exiftool to check for metadata:

![Terminal session showing the solve](assets/Searchlight-IMINT/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool task7_1602636111226.png
```

No useful metadata comes back — no GPS, no author field.

I then describe what I see and search Google for motorcycle deer stag sculpture chrome modern building. The top result is a sculpture called Rudolph the Chrome Nosed Reindeer, located in Tjuvholmen, Oslo, Norway.

For the photographer I go to Alamy and search Rudolph Chrome Nosed Reindeer. I open the matching image and check the credits section — the photographer is listed as Kjersti Stensrud.

**Answers:** - Statue name: sl{rudolph the chrome nosed reindeer} - Photographer: sl{kjersti stensrud}

## Task 8: And Justice for All

**Questions:** - What is the name of the character that the statue depicts? - Where is this statue located? - What is the name of the building opposite from this statue?

I open the image and immediately look at all four corners. In the bottom right corner I spot a small V logo — that is the watermark for The Verge, a tech news website.

The statue in the image is a woman holding scales and wearing a blindfold — that is Lady Justice.

I search lady justice statue site:theverge.com and find an article that places the statue at the Albert V. Bryan United States Courthouse in Alexandria, Virginia.

For the building across the street I open Google Maps, search for the courthouse, and drop into Street View out front. I spin 180 degrees to face the other side of the street and The Westin Alexandria Old Town hotel is directly opposite.

**Answers:** - Character: sl{lady justice} - Location: sl{alexandria, virginia} - Opposite building: sl{the westin alexandria old town}

## Task 9: The View from My Hotel Room

**Question:** What is the name of the hotel that my friend stayed in a few years ago?

The task gives a video file. I use ffmpeg to pull out individual frames so I can analyze them like regular images:

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ffmpeg -i task9_1602643917499.mp4 -vf fps=1 frame_%03d.png
```

I open frame_001.png and see a city skyline. I can identify: - Marina Bay Sands — the three-tower hotel with the boat structure on top - Singapore Flyer — large ferris wheel on the left - Clarke Quay — colorful shophouses in the foreground - A Central mall sign on the right

Everything points to Singapore, specifically the Clarke Quay area. I search hotel clarke quay singapore marina bay sands view singapore flyer and find that the Novotel Singapore Clarke Quay has exactly this view angle from its rooms.

**Answer:** sl{novotel singapore clarke quay}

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
