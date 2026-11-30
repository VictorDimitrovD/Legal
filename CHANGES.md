# What changed

## Layout only (no change in meaning)
- Short "In short" box at the top. It only repeats things the page already says.
- "Contents" list with numbered links, and numbered sections.
- Bullet lists are real lists, with a bold label at the start (for example "Account:").
- Links to the Community Guidelines and the Privacy Policy where the Terms mention them.
- **All 10 pages now look and work the same:** same header (the logo goes to the home page), same menu at the top
  and bottom: Privacy Policy, Terms, Community Guidelines, Accessibility, Contact (BG pages: in Bulgarian;
  Accessibility is only in English, so it says "Достъпност (на английски)").
- Community Guidelines (EN + BG) and Accessibility now also have a Contents list, numbered sections and
  "↑ Contents" links. Their wording and dates did not change.
- Accessibility now shows the real logo instead of a "W" letter. Open-source licences now sits inside the normal
  page frame (it had no header or menu, only "← Back").
- Menu at the top too (Privacy Policy, Terms, Guidelines, Contact), the WATHub logo goes to the home page, and
  every section ends with "↑ Contents" (BG: "↑ Съдържание") to jump back to the list.
- Same head block, colours, brand header and footer menu as before. On phones, tables turn into stacked cards.
- EN and BG have the same 15 (Privacy) and 21 (Terms) sections, the same number of list items and table rows.
- Every sentence of the old texts is still there word for word, except the ones turned into tables (same content)
  and the small fixes below.

## Changes in meaning: Privacy Policy (EN + BG)
1. **New: App updates.** Section 3 has a new item: the app contacts Expo to check for and download updates;
   Expo receives your IP address, app version and device information. The Expo row in the providers table
   now says "Delivering notifications (together with Apple) and app updates".
2. **New: legal basis for app updates** = "our legitimate interests" (new row in the table in section 7).
   I chose this; ask the lawyer to confirm.
3. **New section 4: "Information kept only on your phone".** Recent searches (moved here, same meaning) and the
   "OK, it's fine" answers on the "This paycheck may be short" message, saved with the paycheck amounts. Says these
   are never sent to our servers, we can't see them, and both are deleted from the phone when you delete your account.
   The app fix that makes this true is in wathub-app-fix.zip (Nov 30).
4. **Legal basis is now a table** (section 7). Same reasons as before. The single "legitimate interests" bullet is
   split into rows (safety, crash reports, website, your emails). "Optional things" is now "Optional things you choose to use".
5. **Providers are now a table** (section 8). Same providers, roles and places.
6. Small fixes: missing comma in "events, trips, which events or trips you joined" and in the legal-basis list
   (EN + BG); missing comma after the email address in BG section 1.
7. Date: November 30, 2026.

8. **Bulgarian version: app labels in English.** The app has no Bulgarian labels, so the BG text now shows the
   real English button and menu names, with the Bulgarian meaning in brackets. Example:
   „Show my route to others“ („Покажи маршрута ми на другите“), Settings → Privacy (Настройки → Поверителност).
   Changed: Ask, Let students ask me about my seasons, Show my route to others, Show my city, Settings → Privacy,
   Profile → Delete account. The English version did not need this.

## Changes in meaning: Terms of Service (EN + BG)
1. **New line in "No guarantees":** "This does not affect your rights as a consumer under the law, for example if the
   app does not work as described." It only adds protection for users and takes nothing away.
2. BG: Profile → Delete account shown in English, like in the Privacy Policy.
3. Date: November 30, 2026.

## Your answers (Nov 30)
1. **Ratings:** stay hidden until after the lawyer. No change to the text.
2. **Paycheck marks (checked in the code and database, Nov 30):**
   - Server: jobs, shifts (including cash and card tips), paychecks and expenses are all deleted together with the
     profile, and the profile together with the login. The `tips` table is Tips & FAQs content, not users' money.
   - Phone: the "OK, it's fine" answers (key `paycheckChecksOk` in finance.tsx) contain paycheck amounts and are
     NOT deleted by `deleteMyAccount` today. They are also not per account and don't use the "this phone only" setting.
   - **Fixed in wathub-app-fix.zip:** deleted in `deleteMyAccount`, saved per account, "this phone only" setting
     (new file src/lib/paycheckChecks.ts). The old shared list is removed the first time the new app opens.
3. **Bulgarian labels:** none in the app, so the BG text now uses the English labels (see point 8 above).
4. **Lawyer question, checked as far as I can (not legal advice):** the EU Digital Content Directive (2019/770) also
   covers free apps where users give personal data. But it does NOT apply when the data is used only to provide the
   service or to follow the law. WATHub mostly fits that exception, but crash reports, the bot check and the safety
   tools are a grey area. Bulgaria made this directive into law with the Закон за предоставяне на цифрово съдържание и
   цифрови услуги и за продажба на стоки (in force since Jan 1, 2022). Rather than guess, I added the one line above,
   which is safe either way. Still show the Terms to a lawyer when you can.

Not a substitute for a Bulgarian lawyer's review (GDPR + consumer law).
