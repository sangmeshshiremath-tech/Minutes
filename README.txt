MEETING MINUTES APP - App version 12
====================================

Free app for writing meeting minutes on an Android phone.
Short typed notes or voice become proper English minutes, which can be
shared on WhatsApp or as a Word file.

FILES IN THIS PACKAGE (upload all 6 to GitHub)
----------------------------------------------
index.html     - the app itself
config.js      - holds the built-in Gemini key (paste your key here on GitHub)
manifest.json  - app name, icon and colours (needed to install as an app)
sw.js          - lets the app install and open without internet
icon-192.png   - app icon (small)
icon-512.png   - app icon (large)
README.txt     - this guide (optional to upload)


1. GET THE FREE AI KEY (once)
-----------------------------
- Go to aistudio.google.com and sign in with a Gmail account.
- Tap the key icon (Get API key), then "Create API key". Copy the key (starts with AIza...).
- Never add billing or a card to this Google account. Then it always stays free.
- Note: on the free tier, Google may use the text sent to improve its AI.
  Avoid very confidential figures.


2. PUT THE APP ON GITHUB (once)
-------------------------------
- Unzip this package first (GitHub does not unzip files).
- github.com -> your repository "Minutes" -> Add file -> Upload files.
- Select all 5 files (index.html, manifest.json, sw.js, icon-192.png, icon-512.png).
- Tap "Commit changes".
- Settings -> Pages -> Deploy from a branch -> main -> / (root) -> Save (already done).
- App link: https://sangmeshshiremath-tech.github.io/Minutes/


2b. BUILT-IN KEY (so nobody needs to paste the key)
---------------------------------------------------
- On GitHub open config.js -> pencil icon (Edit).
- Replace PASTE_YOUR_KEY_HERE with your key, keeping the quotes:
    window.MINUTES_KEY = "AIzaSy...";
- Commit changes. Every phone and laptop that opens the link now has AI.
- The key is public in this file. Never add billing to that Google account.
- If the AI stops working one day, Google may have switched the key off:
  create a new key in AI Studio and paste it into config.js again.


3. INSTALL ON A PHONE (GM's phone too)
--------------------------------------
- Open the app link in Google Chrome.
- Tap the gear icon (Settings), paste the AI key, tap "Save and test".
  It should say "Key works. AI is ready".
- Chrome menu (3 dots) -> Add to Home screen -> Install.
- Allow the microphone the first time you tap the mic.


3b. USE ON A LAPTOP OR DESKTOP (same link, no voice button)
------------------------------------------------------------
- Open https://sangmeshshiremath-tech.github.io/Minutes/ in Google Chrome or Microsoft Edge.
- The app sees it is a computer: wider screen, no mic button.
  Type a point and press Enter (Shift+Enter for a new line).
- Settings (gear icon): paste the Gemini key once on this computer.
- To install: click the install icon at the right end of the address bar
  (or Chrome menu -> Cast, save and share -> Install page as app).
- Word files go to the Downloads folder.
- Meetings saved on the laptop and on the phone are separate (not synced).


4. HOW TO USE
-------------
- Tap + to start a new meeting. Fill in heading (e.g. Senior Management Meeting),
  meeting date, venue, and Signed by + Designation for the signature at the end.
  Everything else is optional.
- Choose a style: Detailed (2-4 sentences), Formal, or Simple.
- Type a short note and tap send, or tap the mic, speak, and tap the red arrow.
  The AI writes the minute in directive style ("All Area Heads should..."),
  gives it a heading (e.g. "Excess Vehicles Parked") and fills Action when the note says so.
- In Edit: start a line with "•" for a bullet. For a table, type each row with "|",
  e.g.  Commodity | Rate per kg | From | To | Action
- Each point: Improve again, Use original, Edit, Delete.
- "Write summary" adds a short overview at the top.
- Share: "Share on WhatsApp" (text), "Share Word file", "Download Word", "Copy minutes".
  The Word file follows the Senior Management Meeting format: Date at top right,
  bold heading line, "Important Points", numbered headings, Action lines,
  page numbers, and the signatory name and designation at the end.
  The Date at the top is the day you download the file.
- History (clock icon) opens past meetings.
- Settings: voice language (English, Hindi, Kannada, Marathi, Telugu, Tamil, Gujarati).
  Minutes are always written in English.


5. GOOD TO KNOW
---------------
- Meetings are saved only on that phone. Clearing Chrome data deletes them,
  so share each meeting on WhatsApp or as Word as your record.
- If AI says "busy" or "limit reached", wait a minute and tap Improve again.
  The point is already saved.
- To update the app later: upload the new index.html to GitHub, wait 5 minutes,
  close and reopen the app. Check the version in Settings.
