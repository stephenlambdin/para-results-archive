# USA Taekwondo Para Results Archive

A static front end for the Para taekwondo results database. The database is a Google Sheet; this site reads it and never writes to it. Scope: Para taekwondo kyorugi, all sport classes (K41 to K44), national and international events, 2017 onward. Para poomsae is not included.

This is the Para counterpart of the Academy Results Archive (`stephenlambdin/academy-results-archive`) and uses the same code, sheet layout and import rules. The two archives are kept separate: Para results are never added to the senior archive.

## Setup

- **Sheet:** "Para Results Archive", ID `12fF1wlRh-xjYRf-U2SrYs-5_hFuJTlTjIbIiMaRfp8s`, tabs `Events`, `Results`, `Matches`, `Roster`. Shared as "Anyone with the link: Viewer" so the site can read it.
- **Site:** `SHEET_ID` in `index.html` points at that sheet. Published with GitHub Pages from the repository root.

## Athletes tab

The `Roster` tab is empty on purpose: the Athletes tab lists every athlete in the archive, one card per printed name and country, with gender and sport classes taken from the divisions they fought in. Adding rows to `Roster` (Display Name, Member No, Gender, NOC, Photo) switches the tab to a curated list instead.

## Data model

| Tab | Columns |
| --- | --- |
| Events | EventID, Event Name, Start Date (YYYY-MM-DD), Location, Level |
| Results | EventID, Division, Athlete, NOC, Placement (1, 2, 3, or blank) |
| Matches | EventID, Division, Round, Match No, Winner, Winner NOC, Loser, Loser NOC, Method, Score (winner first) |

- **Division labels** follow World Taekwondo's results format with the class after the gender: `Men K44 -58kg`, `Women K41 -47kg`. Results before the September 2021 rule change keep their printed class and weight (K41 to K44, men -61/-75/+75kg, women -49/-58/+58kg); they are not mapped to the current weights.
- **Levels** carry the WT grade: `Para Grand Prix, G6`, `Para Grand Prix Final, G10`, `World Para Championships, G14`, `Para Open Challenge, G4` (Chuncheon), `Continental Para Championships, G4`, `Paralympic Qualification Tournament, G1`, `Parapan American Games Qualification Tournament, G1` (its repechage tournament has no grade of its own), `Asian Youth Para Games, G2`; opens and President's Cups with Para divisions use the senior archive's `International, G1` to `International, G3`.
- **Round codes:** R64, R32, R16, QF, SF, BR (single bronze medal contest between the semifinal losers, as at the Grand Prix Final and the 2024 Paralympic qualifiers), F; at the Paralympic Games and the Parapan American Games, RPC (repechage) and BRZ (bronze medal contest). **Methods** as printed: PTF, PTG, PTS (Para "Win by Point Sealing"), GDP, SUP, RSC, WDR, DSQ, DQB, PUN, CSC (Para "Win by change of sport class").
- **Placements:** World Championships place both semifinal losers third; the Paralympic Games place the two bronze contest winners third. An athlete who won a division unopposed has a gold result row and no match.
- Scores are winner first; 0:0 and 1:0 scores are stored blank. Events scored on cumulative points (through 2024) have blank scores, as in the senior archive; events scored in rounds (from 2025) store the round score, such as 2:0 or 2:1.
- **Countries:** Russian athletes competing under neutral codes (RTU, RPC, NPA, AIN and the like) are stored as RUS. Other country codes are kept as printed, so an athlete who changed country (or competed for a refugee team) has one card per country.
- **Medals-only events:** where no bracket results were published (2017 Sofia European Para Open, 2019 Antalya World Para Championships, 2022 Paris Para Grand Prix, 2023 Turkish Open, Dubai 2025 Asian Youth Para Games), the event has medal rows and no matches.
- **Names** are kept as printed, except where the same athlete was printed differently across events (case, spacing, a truncation or an extra given name or surname); those are stored under one spelling.

## Batches

| Batch | Events | Rows |
| --- | --- | --- |
| 1 | 2026 Roma, Muju and Paris Para Grand Prix; 2026 World Para Championships (Muju); 2026 Astana Para Grand Prix Final | 5 events, 602 results, 557 matches |
| 2 | 2020 Tokyo Paralympic Games; 2021 World Para Championships (Istanbul); 2023 World Para Championships (Veracruz); 2024 Paris Paralympic Games | 4 events, 579 results, 617 matches |
| 3 | 2022 Sofia, Paris and Manchester Para Grand Prix; 2022 Riyadh Para Grand Prix Final; 2023 Paris, Veracruz and Taiyuan Para Grand Prix; 2023 Manchester Para Grand Prix Final | 8 events, 590 results, 500 matches (2022 Paris: medals only) |
| 4 | 2025 and 2026 Chuncheon World Para Open Challenge; 2025 Asian Para Championships (Kuching); 2026 Pan American Para Championships (Rio de Janeiro); 2026 European Para Championships (Munich) | 5 events, 396 results, 315 matches (2025 Chuncheon: medals only) |
| 5 | 2021, 2022, 2023 and 2024 European Para Championships (Istanbul, Manchester, Rotterdam, Belgrade); 2023 and 2024 Chuncheon World Para Open Challenge | 6 events, 456 results, 390 matches |
| 6 | 2021, 2022 and 2024 Pan American Para Championships (Cancun, Rio de Janeiro, Rio de Janeiro); 2021 Asian Para Open (Beirut); 2022 African Para Championships (Niamey); 2023 Oceania Para Open (Brisbane); Santiago 2023 Parapan American Games | 7 events, 344 results, 305 matches |
| 7 | 2024 African, European, Asian and Pan American qualification tournaments for the Paris 2024 Paralympic Games (Dakar, Sofia, Tai'an, Santo Domingo) | 4 events, 117 results, 96 matches |
| 8 | 2026 U.S. Open (Las Vegas), Presidents Cup Europe (Nuremberg), Presidents Cup Oceania and Australian Open (Gold Coast), Swiss Open (St. Gallen), Brazil Open (Londrina) | 6 events, 239 results, 195 matches |
| 9 | 2024 Bahrain Para Open (Manama); 2025 Turkish Open (Antalya), British Open (Manchester), Presidents Cup Asia (Tai'an), Rio Open, Presidents Cup Oceania and Australian Open (Gold Coast) | 7 events, 400 results, 342 matches |
| 10 | 2022 Presidents Cup Europe (Durres); Santiago 2023 Parapan American Games qualification tournament and repechage (Rio de Janeiro); 2023 Pan Am Series Brazil; 2023 European Para Open and Solidarity Center Open (Montargis); 2024 Rio Open; Dubai 2025 Asian Youth Para Games | 8 events, 445 results, 343 matches (Dubai: medals only) |
| 11 | 2022 Pan Am Series III (Sao Paulo); 2023 Turkish Open (Istanbul); 2023 Presidents Cup Oceania and Australian Open (Brisbane) | 4 events, 187 results, 109 matches (Turkish Open: medals only, K44 and K41) |
| 12 | 2018 and 2019 U.S. Open (Las Vegas) | 2 events, 58 results, 43 matches |
| 13 | 2017 Pan Am Para Open (San Jose); 2018 European Para Open (Plovdiv); 2019 African (Hurghada), Oceania (Gold Coast), Asian Para Open (Amman) and European (Bari) Para Championships | 6 events, 544 results, 463 matches |
| 14 | 2017 World Para Championships (London); 2017 IWAS World Games (Vila Real de Santo António); 2017 WTE Open European Para Championships (Sofia); 2019 Pan Am Para Open (Portland) | 4 events, 342 results, 254 matches (Sofia: medals only) |
| 15 | 2019 World Para Championships (Antalya); Lima 2019 Parapan American Games; 2020 Mexico Open (Mexico City) | 3 events, 131 results, 66 matches (Antalya: medals only) |
| 16 | READY STEADY TOKYO 2019, Tokyo 2020 Paralympic test event (Chiba) | 1 event, 24 results, 32 matches |
| 17 | 2020 African and Oceania, 2021 European and Asian qualification tournaments for the Tokyo 2020 Paralympic Games (Rabat, Gold Coast, Sofia, Amman) | 4 events, 65 results, 43 matches |

Batch files are in `data/`. Earlier batch files were updated as later batches were loaded, to carry merged name spellings and country-code fixes.
