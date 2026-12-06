# CODE + BUILD RECORD — Ebook System / Autonomous Product System

## Code ki asal haalat (saaf-saaf)

**Is project me abhi koi app/software code NAHI hai.** Project abhi "documents + ek live Google Sheet" stage par hai:
- Saare deliverables Markdown files hain (`03_ALL_PROJECT_FILES/` me hain).
- Ek live Google Sheet hai (Lead Tracker) jo Google Sheets API (CLI) se bani thi — uska build record neeche hai.
- Koi GitHub repo, koi website code, koi backend abhi nahi bana. Ye sab pilot pass ke baad Phase 6–8 ka kaam hai.

Isliye is folder me "code" ki jagah **build record** hai — sheet exactly kaise bani, taaki koi bhi use dobara bana sake ya audit kar sake. Koi secret, password, API key is record me nahi hai.

## Lead Tracker Sheet — build record (2026-11-28)

**Tool:** Google Sheets connector CLI (`hatch_gws_cli sheets ...`), founder ke connected Google account par.
**Sheet:** "RE Agent Lead Tracker — Pilot Kit (Jaipur)"
**Link:** https://docs.google.com/spreadsheets/d/13xPNp3hpnqd-cydm9zd0f-apavU0GwS12bwVlXLfDX0/edit
**Spreadsheet ID:** 13xPNp3hpnqd-cydm9zd0f-apavU0GwS12bwVlXLfDX0

**Steps (jo asal me chale the):**
1. `sheets status` → connected confirm hua.
2. `spreadsheets create` — title ke saath nayi sheet bani (default tab "Sheet1", sheetId 0).
3. `spreadsheets values update` (range Sheet1!A1:K4, USER_ENTERED) — 11 headers + 3 SAMPLE rows likhi gayi (44 cells). Headers: Lead Naam, Mobile Number, Source, Project / Area Interest, Budget (Rs lakh), Type, Last Baat (Date), Next Follow-up (Date), Status, Site Visit Date, Notes.
4. `spreadsheets batchUpdate` — ek saath ye sab:
   - Tab ka naam "Sheet1" → **"Leads"**, header row freeze (frozenRowCount=1).
   - Naya tab **"README — Pehle Padho"** (sheetId 916374179).
   - Header row style: navy background (#10263B), safed bold text.
   - Column widths (Naam 170px, Project/Area 200px, Notes 280px).
   - **Dropdowns (data validation):** Source (99acres/MagicBricks/Housing/Meta Ad/Walk-in/Reference/Other), Type (Flat 2BHK/3BHK/4BHK/Plot/Villa/Shop), Status (New/Called/Visit Booked/Visit Done/Negotiation/Booked/Lost) — rows 2–1000 par.
   - **Conditional formatting (overdue laal row):** range A2:K1000, custom formula `=AND($H2<>"",$H2<TODAY(),$I2<>"Booked",$I2<>"Lost")`, halka laal background.
5. `values update` README tab A1:A15 — 15 lines ki Hindi guide (pehli koshish me range A1:A14 diya tha, 15 rows thi — error aaya, A1:A15 karke theek hua; ye chhoti galti record me isliye hai taaki audit me dikhe ki verification asal me hua tha).
6. **Verification (read-back):** `values get` Leads!A1:K4 + `spreadsheets get` (conditionalFormats + dataValidation fields ke saath) — headers, sample rows, dropdowns, laal wala formula sab wapas padhkar confirm hue. **2026-12-06 ko live check nahi hua — aaj ka status UNVERIFIED.**

**CSV copy:** `03_ALL_PROJECT_FILES/02_LEAD_TRACKER.csv` — wahi headers + sample rows, sheet ka backup/roop.

## Documents kaise bane
- Saari MD files Muse ne founder ke orders + research (web searches, competitor pages kholkar padhi gayi) se likhi hain. Har file me date, source aur UNVERIFIED labels hain jahan saboot nahi hai.
- QA: counts grep se verify hue the (25 scripts / 6 visit messages / 7 reel ideas / 10 sawaal; blueprint me 12/12 phases, 11/11 modules).
- Screenshots (`02_SCREENSHOTS/`): MD files ko HTML me render karke headless Chromium se phone (390px) + laptop (1440px) par capture kiye gaye (2026-12-06). Sheet ke screenshots visual renders hain (screenshot par saaf likha hai) — asal sheet upar wale link par hai.

## Aage ka code (abhi bana nahi — plan)
- Pilot pass ke baad: full kit PDFs (WeasyPrint/Pandoc — verified tools), landing page (SEO/GEO), payment (Razorpay), content system. Automation backbone Stage B me (n8n/Activepieces + listmonk + Umami — sab verified register se).
- Koi bhi naya tool GitHub-verification (stars/licence/activity) + register entry ke bina nahi ghusega.
