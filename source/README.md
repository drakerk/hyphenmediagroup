# Hyphen app: source and daily refresh

The app's source lives in `source/hyphen-src.tar.gz.enc` (AES-GCM, encrypted). The key is kept only in
the daily scheduled task. This file is the only plain part of the source in this repo.

## Unpack

    HYPHEN_SRC_KEY=<key> python3 -I tools/pack.py unpack <repo>/source/hyphen-src.tar.gz.enc <work dir>

(`source/pack.py` is a plain copy of the same tool, so a fresh run can unpack with it.)
Photos and media images come back from the published site; PDFs and demos are published encrypted with the site media key (carried in the bundle as site/media.key), and unpack decrypts the PDFs. Plain demo audio and plain PDFs are never stored here.

## Where each part of the data lives (edit these, never the built files)

| Part | File | How it updates |
| --- | --- | --- |
| Macy's dates, day sheets, people | `ref/macy_data.json` | `tools/pull_macy.py` from her own tour book |
| Stephen's dates, day sheets, people | `ref/ss_data.json` | edit from his calendar / tracker / advances |
| colby!'s dates | `merge.py` (colby! section) | edit from her calendar / CAA mail |
| Zach John King's dates | `raw/cal_zjk.json` → `tools/zjk_days.py` → `ref/zjk_days.json` | re-pull zachjking@gmail.com (Calendar list_events, Dec 1 onward, all pages; save the events list as-is), run `tools/zjk_days.py`. Shows only; holds/blocks skipped; day sheets from the event descriptions; lines with $ dropped |
| Deals (management) | `merge.py` (FEE / RUN / colby deal) and `ref/ss_deals.json` | edit from offers and memos |
| Key dates | `ref/keydates.json` | edit (artist, date, kind, title, sub) |
| Writes | `raw/cal_macy.json`, `raw/cal_stephen.json`, `COLBY_WRITES` and `ZJK_WRITES` in `writes.py` (ZJK writes are "Name/Name/Name" titles on his calendar) | re-pull calendars, run `writes.py` |
| Demos / masters | `ref/mgmt.json` → `music` | add a track entry; new audio goes in `src/media/audio/` |
| Travel (artists' tour book bookings) | `raw/travel_{macy,stephen,colby}.json` → `ref/travel.json` | re-pull each artist's App Data Travel tab, run `tools/pull_travel.py` |
| Merch reports | `merch.py` → `ref/merch.json`, PDFs in `src/files/` | edit, run `merch.py` |
| Projects (starter checklists) | `ref/projects.json` | edit from email + Drive: add new projects/items, mark items done when a source shows it happened; never remove or rename an item id (the team's edits are keyed by it) |
| Hero slideshow | `HERO` in `src/app.js`, photos in `src/photos/hero/` | edit |

`mgmt.py` and `keydates.py` were the first imports and are not re-run.

## Build and publish

    tools/refresh.sh <work dir> <repo clone> <app password> <api.json>

Then commit and push the repo, and patch the claude.ai version with `out/index.html` plus any new files.

## Rules

- Never commit the app password, the api token or the source key.
- Unreleased audio is only ever published encrypted.
- No fees or deal terms outside the deals section.

## Sign-in (Dec 12, 2026)
The GitHub site opens with email sign-in (6-digit code by email), not a password. Build it with the long data key
(the same DATA_KEY that's in the App Data Apps Script) and an api.json that has "auth": true. Who can sign in is the
People tab of the App Data sheet, managed in the app (Team + alerts). After changing ref/projects.json, also write it to
the App Data sheet's "Projects seed" tab (pid, artist, title, due, items JSON) so the 8 AM due-date alerts see it.
Personnel (Hyphen staff, admins only, second lock "hyphen" or Face ID): ref/staff.json, edited by hand when Drake asks. GitHub site only.

## Zach John King (added Dec 12, 2026)
- Artist key `zjk`. Calendar zachjking@gmail.com. Adam Knowles (adam@hyphenmediagroup.com) is a Day to Day Manager at Hyphen and tour-manages ZJK dates.
- Demos: Drive folder 1nHBxhj_vzjPolKm_xO9N3yB7qAxL6Mj- (8 newest in the app as 128k mp3; add new ones to `ref/mgmt.json` music.zjk and `src/media/audio/`, under 10 MB each).
- Stage plot 1TTIxrxjSjYszARkGPQCBGz2gEQWGS4LI and input list 1HB4Tyca5oEDMnMQp5F-85CeSyKNUFB2O (src/files/zjk-*.pdf).
- Brand (ZJK_BrandBook_V3): #4EA3D0 sky blue, #E6DAC5 sand, #CDA788 tan, #AF5C37 rust; Futura Condensed Extra Bold wordmark.
- No deals or travel tab for ZJK yet; payroll sheet stays out of the app.

## Church partners (added Dec 12, 2026)
- James River Worship (`jrw`), Lakewood Music (`lakewood`), Red Worship (`redworship`). They live ONLY under the home tile "Church partners" (#churches, #church-<key>): not in ARTISTS, the artist filters, tour dates, key dates or the music player.
- Layout: a full-width "Church partners" band at the very bottom of Home (after Settings). Each church (#church-<key>) opens like an artist: hero, At a glance, then tiles Touring / Music / Marketing / Projects / Key dates (#church-<key>-<section>). Music = Drive-playing masters from `ref/church_music.json` (picked from the church album folders) plus release/upload key dates and Drive folders.
- Church demos (Dec 12, 2026): `ref/church_music.json` holds each church's demos (kind "demo") and masters. Demo folders: JRW "2026 Demos" 1N8gJlJXn1M_W5fS32A9mONpmHIfkFqxY and "2025 Demos" 1Mf310eCap2vfdfVYrE9lTvCgoGuJmtsL; Lakewood "DEMOS" 1EO9cjw6psXuQ-30OEPZAQklfUv3r5gi8 (Red Worship has no demo folder). Under 10 MB: encoded to src/media/audio/<church>-<slug>[-memo|-suno|-2025].mp3 (128k) with "file" + "dur" and play in the app; 10 MB or more: "drive" only, plays from Drive. build_site.py carries church audio over like artist audio.
- Source of truth: `tools/churches.py` (edit it, then run it). It writes `ref/churches.json` (partners, dates, key dates, notes) and merges the church entries into `ref/projects.json` (same shared checklist backend as the artists; ids must stay stable) and `ref/mgmt.json` (marketing + Drive folders). Never re-run it without carrying over anything the refresh added to those church entries in the script.
- Sources: Lauren Sieh's weekly "<Church> Meeting Recap" emails, Fireflies recaps ("Lakewood x Hyphen", "James River Worship - Weekly Call", "Red Worship x Hyphen", "Hyphen Team: Churches"), and the "Red Worship | Tour Launch 2027" sheet 1U3xlAGsWb1rXcjDfvplFAT8nu6S5dXlF1EoQV6grBUE. No budgets, invoices or ticket money in the app.

## Guest lists (Dec 12, 2026)
One shared list per show. The App Data Apps Script (site/Code.hyphen.gs, live as deployment version 7) reads and writes
Macy's, Stephen's and colby!'s guests straight from each artist's own tour book App Data sheet (Guests tab), so a guest
added, approved or removed in either app shows in the other right away. Zach John King has no tour book, so his
guests live on this App Data sheet's Guests tab. The old macy/stephen rows on that tab are a leftover copy the app no
longer reads; don't copy guests between sheets. Guests added in the Hyphen app get source "app", so each artist's
daily refresh files them onto that show's invite sheet like any other app guest.

## Ticket sales (Dec 12, 2026)
ref/tix.json holds headline-run ticket counts per artist (today: colby! 2027 Headline Run). It shows as a card on Home when
that artist is selected, a "Ticket sales" tile in Touring, and a dashboard at #tix-<artist>. Each show: date, city, venue,
cap (sellable cap from CAA's count), note, counts = [[label, sold], ...] oldest first, where label is "YYYY-MM-DD" or
"YYYY-MM-DD AM"/"PM" when CAA sends two counts in a day. Every show gets the same labels in the same order. Sources: CAA's
"TICKET COUNTS: colby! - US 2027" email thread (Seamus Masterson / Jayan Fibiger) and Drake's sheet
"colby! 2027 Headline Run - Ticket Counts" (1nWFQW1_HbIqwWeZKlyRrDkZOipGFocIGpuWZxfv8DMY). Set "updated" to the newest count's
date. Counts only: no grosses or ticket money.

## Personnel titles (Dec 12, 2026)
ref/staff.json is the built-in staff list (locked behind the Personnel password). Admins can edit anyone's title and add
staff members in the app (Personnel > Edit title / Add a staff member); those are saved in the App Data sheet's "Staff" tab
(email, name, role, updatedBy, updatedAt; backend version 8, actions staffList/staffSet) and shown over the built-in list.
Don't overwrite the Staff tab from the refresh.

## Desktop layout (Dec 12, 2026)
Same site, same backend. At 1100 px and wider (src/extra.css "Desktop" block) the bottom tab bar becomes a left sidebar
(extra desktop-only items in body.html with class "dsk": Key dates, Writes, Church partners, Personnel for admins,
Settings), pages widen to 1200 px, Home puts the glance beside the tiles, and grids go three or four across.
Phones and iPads in portrait keep the phone layout. It installs on a Mac from Chrome (Install) or Safari (Add to Dock).

## Social growth (Marketing)
- Source: Kayla's "ARTIST GROWTH TRACKING" sheet 10W0cMSohS3AZRjxlF2YtHupYh72IJwYYxgAFX4IAPSc (one tab per artist; week rows + "[Week Over Week Growth]" rows).
- Refresh: Drive download_file_content with exportMimeType xlsx -> raw/growth.xlsx, then `python3 tools/social.py` -> ref/social.json, then the normal build.
- A week is only counted once most platforms are filled in. Followers = IG, TikTok, Facebook, YouTube subs (+ HQ/second accounts). Spotify, YouTube views and Laylo/SMS show in the detail view only. Merch columns are never read.
- App: card at the top of Marketing (follows the artist filter); #social-all and #social-<artist> for the breakdown.
