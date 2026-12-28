MEETING MINUTES APP - App version 16
====================================

Free app for writing meeting minutes on an Android phone.
Short typed notes or voice become proper English minutes, which can be
shared on WhatsApp or as a Word file.

FILES IN THIS PACKAGE (upload all 6 to GitHub)
----------------------------------------------
index.html     - the app itself
config.js      - must stay EMPTY (never put the key in it)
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


2b. GIVING THE KEY TO OTHERS (private setup link)
-------------------------------------------------
- NEVER put the key on GitHub (config.js or anywhere). Google finds it and
  blocks it ("reported as leaked"), and then the AI stops working.
- On your own phone/computer: Settings (gear) -> paste key -> Save and test.
- For Sir or others: Settings -> "Copy setup link for another phone".
  Send that link privately on WhatsApp (one person, not a group).
  When they tap it, the key saves on their phone and the app is ready.
- If a key is ever blocked: create a new key in AI Studio and send new
  setup links.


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
- Tap + to start a new meeting. All fields start empty (only today's date is set).
  Fill in whatever you need: heading, date, time, chaired by, venue, prepared by,
  organisation, attendees, circulated to, signed by, designation.
- Type a short note and tap send (Enter on a computer), or on a phone tap the mic,
  speak, and tap the red arrow.
- The AI only corrects grammar, spelling and punctuation and makes complete
  sentences. It adds nothing and removes nothing.
- Each point: Correct again, Use original, Edit (you can add a heading,
  Action and Target yourself), Delete.
- In Edit: start a line with "•" for a bullet. For a table, type each row with "|".
- Share: "Share on WhatsApp", "Share Word file", "Download Word", "Copy minutes".
  The Word file follows the Senior Management Meeting layout.
- History (clock icon) opens past meetings.


5. GOOD TO KNOW
---------------
- Meetings are saved only on that phone. Clearing Chrome data deletes them,
  so share each meeting on WhatsApp or as Word as your record.
- If AI says "busy" or "limit reached", wait a minute and tap Improve again.
  The point is already saved.
- To update the app later: upload the new index.html to GitHub, wait 5 minutes,
  close and reopen the app. Check the version in Settings.
