# WATHub legal pages: new layout (Privacy Policy + Terms, EN + BG)

In this zip:
- privacy.html, privacy-bg.html, terms.html, terms-bg.html (the four new pages)
- CHANGES.md (what changed in meaning, plus 4 questions for you)

Timing: upload these pages when the new app build (with wathub-app-fix.zip) is approved by Apple,
so the website and the app say the same thing.

## Steps

1. **Unzip.** Double-click the zip in Finder (Downloads). You get a folder `legal-redesign`.

2. **Preview on your Mac.** Open `privacy.html` in Safari (right-click → Open With → Safari).
   The logo will look broken in the preview. That's normal: it only loads on wathub.app.
   Check the 4 pages on your iPhone too after publishing (step 5).

3. **Read CHANGES.md.** It lists every change in meaning and your answers to the 4 questions.

4. **Set the date.** All four pages say "Last updated: November 30, 2026" (BG: "30 ноември 2026 г.").
   If you publish on a later day, ask me to change it to that day (all four files must match).

5. **Publish (same way you uploaded last time).**
   - Go to github.com/VictorDimitrovD/legal
   - Click **Add file → Upload files**
   - Drag in the 4 HTML files (only these 4; GitHub replaces the old ones)
   - Commit message: `Legal pages: new layout, table of contents, Expo updates, on-phone data`
   - Click **Commit changes**
   - Wait 1–2 minutes, then open https://wathub.app/privacy.html, privacy-bg.html, terms.html, terms-bg.html
     on your iPhone and check that they load and the "Contents" links jump to the right section.

6. **App texts:** already done in wathub-app-fix.zip (same texts in the app, LEGAL_VERSION 2026-11-30).
   On launch day, set the server's terms version to 2026-11-30 (CHECKLIST.md, step F 1b).

7. **Save a copy in the project notes.** Add a line to DECISIONS.md: date, "legal pages moved to the
   numbered layout; Expo updates and on-phone paycheck marks added to the Privacy Policy".
