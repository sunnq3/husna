# BB10 Itinerary · Punta Cana 2026

© 2026 Saaima Saleh. All other rights reserved.

The Beach & Beyond 10 guest itinerary (Nickelodeon Punta Cana, Dec 19 – 24, 2026).

|---|---|
| `data/itinerary.json` | Every day and every item, in the order shown. One item per line. |
| `data/signups.json` | The Sign-ups page: competitions grouped Open / Men / Women / Kids (Girls, Boys), with sign-up links. |
| `data/faq.json` | FAQ questions, answers and topic chips. |
| `data/contacts.json` | The Contact page. |
| `data/settings.json` | Category names and colours, shared links (BRX, waiver, spa, booking email), disclaimer, hub link, logo. |
| `itinerary.css` / `itinerary.js` | Look and behaviour. No content in here. |
| `ics/` | One calendar file per item, for Add to calendar on iPhone. Generated: after editing `data/itinerary.json`, run `python3 tools/build-ics.py`. |

### Itinerary item fields

```json
{"start": "4:00 PM", "end": "6:00 PM", "title": "3 Point Shoot Out Contest", "cat": "husna",
 "location": "Basketball Court", "ages": "Ages 13+", "note": "…", "link": "excursions", "signup": "three-point", "tbc": true, "desc": "Longer text shown only in the detail sheet"}
```

- `cat`: `husna`, `nick`, `food`, `women`, `sliming`, `hours` (Open Hours)
- `tbc: true` puts a red star on the item and "To be confirmed" in its detail sheet
- `link`: a key from `settings.json → links` (e.g. `excursions`, `waiver`, `nickEmail`, `spa`, `dinnerApp`)
- `signup`: an `id` from `signups.json`. The itinerary item and the Sign-ups page share that one URL
- `{"heading": "Lunch"}` starts a meal group; the food items right after it sit inside it
- Any link with an empty `url` still shows as a link. Paste the URL in and it works

Email links (`nickEmail`) open the guest's mail app with the address, subject "Husna Guest" and a short message (event, day, time) filled in.

## Decisions made when converting the Excel (Oct 19, 2026; updated Oct 26 from the commented copy)

Left off the guest page: "Notes for Nick" and "Task" columns, dark-blue and red rows (volunteer meetings, booth shifts, set-up, show run-sheet), the Friday Dec 18 team tab, Team Info, ATTN Overview, Sheet4.

Red star (to be confirmed):
- Sunday 10:45 Morning Session (sheet says TBC for the title). Holistically Muslim stays Tue & Wed; removed from Mon (red row). The three pre-show slots are now named (Harmony & Noor / Kids Game Show / Nasheed Karaoke) and no longer starred
- Baba's Village, Illusion Show, Up Close & Personal (teen program), Kids Table Tennis Tournament (yellow)
- The Husna Night Show: Newlywed Show (Sun) and Grand Finale (Wed, time in red)
- BRX Excursions Table (cells say 8 AM – 6 PM, text says 7 AM – 7 PM)
- Men's Fastest Swimmer Contest (location Infinity Pool taken from Sheet4)
- It's Pizza Time (Sun) and Meet & Greet Santiago of the Seas (sheet: confirm)
- Isha · Second Jama'ah (Sat) and Husna Table (Thu): location TBD

Wording: "Ladies" → "Women" everywhere (Ladies Only Pool → Women's Pool); "Sisters' Move N Improve" kept (business name). Club Nick → Nickelodeon Place. Sweetery filed under Food. Night show titles from the Night Shows tab, then from the Oct 26 sheet (Mon: Giveback Night with HCI; Tue: Theatrical Night). Sunday's Sunshine Cruise kept at 7:45 AM (the sheet blanked the time; the Oct 23 email says 7:45). Oct 28 edits doc: Fitness Center hours rewritten (Sun/Mon: all 6–8 AM, women 8 AM–7 PM, men 7–10 PM; Tue/Wed: all 6–8 AM & 7–11 PM, men 8 AM–12 PM, women 1–7 PM) and the separate women-only / men-only fitness slots dropped; Move N Improve now Sunday only; Morning Session (TBC) on Sun, Tue, Wed; night shows Sat Welcome to Dominican Tropical Beach Party, Mon Theatrical Night, Tue Palestine Night (Giveback Night with HCI dropped), Wed Harmony & Noor 8:30 then Grand Finale 9–10 PM; Up Close & Personal removed. Oct 28 sheet comments: Fitness Center confirmed as open to all 6 AM–10 PM, women only 10 AM–2 PM, men only 10–11 PM (Sun–Wed); other uncommented sheet differences (BRX info row, Newlywed colour, Mon Move N Improve) deliberately not applied.

Nov 6 edits doc: Morning Session (TBC) → Morning Breeze with Ustadh Ubaydullah, 10:00–10:45 AM Show Lounge (Sun, Tue, Wed), star removed; Super Hijabi Movie added Sun 6:30–7:50 PM and Wed 2:00–3:20 PM (Show Lounge); Women's Volleyball Tournament moved to Wed 2:00 PM.

Not on any day yet (from ATTN Overview): Under the Stars, Marriage Retreat sessions.

Oct 30 edits doc: Beach Walk with Dr. Saira (Sun, Tue) → Tides & Tadabbur with Dr. Saira, with a session line on the card and a longer `desc` in the detail sheet only; Contact page rebuilt as who-to-contact-for-what (Sr. Iman, Husna bookings, BRX, Nickelodeon, Spa, Husna programming) and mirrored on the hub; spa link now emails madrian@nick-resorts.com.

Competition sign-up links point to husna.com/bb10-tournaments/<slug>/ (Rules & sign up); the tournaments page says Sand Castle needs no sign-up. Nov 1 spa email: Vassa Spa panel on the hub (packages, 20% off by Dec 18, spa week, how to book); Saturday Dec 19 spa day (open to everyone 8 AM – 7 PM) added to the itinerary; spa email subject now "Husna Group Spa Booking | HUSNA ID: ". Nov 24 resort-version sheet comments (44, all applied): Friday Dec 18 added as an un-numbered "Early arrivals" day (Jumu'ah 3:15, BRX info 4:00, guided tour 5:00, meals, prayers); Sat Fajr Congregation and Food Truck (Infinity Pool 12:30–4) added; Sun Mommy & Me: Bend & Bond and BRX Info Presentation added; Mon HCI session and Up Close & Personal added; Mon golf and Mon/Wed 2:30 PM Personal Sliming removed; Aqua Nick 10–5 and Aqua Bites 11–5 every day; Spanish lessons split (Sat/Mon women only at Lighthouse Covered Terrace, Sun family at Bar Mango); Pool Basketball → Infinity Pool, men 15+; Squidward meet & greet → between Buildings 4 & 6; Mon Ninja Turtles → single 6:30 PM meet & greet; Super Sliming marked complimentary; night volleyball family / Sun women only; Baba's Village variants (Sun brothers 10+, Mon Parents Ed., Tue brothers 18+); Dinner meal headings carry a time and a reservations note (`{"heading":"Dinner","time":…,"note":…}`). Uncommented Sun 10:15 PM Baba's Village 18+ Sisters (Prestige Lobby) not added. Dec 1–6 sheet comments (30, all applied): Food Truck Sun–Wed; Aqua Nick lunch pop-ups 1–3 PM; Gourmet Village evening pop-ups 6:30–9 (Mon Asian, Tue Mexican, Wed Taste of the World); Open Board Games nightly Sat–Wed; Baba's Village (Sisters) Sun–Tue at Prestige Lobby; Taste of the DR 5:30–8; cooking classes at Sweetery, ages 2+; Sun 8:30 renamed "Ilyas Mao & Amin Davis — Taking the Stage!"; Sun night show → Marriage Edition; dinner buffet themes in titles; Tue Character Flash 5:00 PM Show Lounge; Wed Spanish lessons family. Dec 11: breakfast at Explorer's Table, Verdello & Burgers (Sat–Wed); dinner notes and the `dinnerApp` link point to the Karisma app (hub sheet #karisma with App Store / Google Play). Placeholders waiting for links: (hub link set to https://husna.com/beach-beyond-punta-cana-2026-dashboard/).
