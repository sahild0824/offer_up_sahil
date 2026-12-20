# Week 15 lineup: playoffs Round 1 (Thursday 12/17)

**How this was built**
- **Roster:** from today's ESPN screenshot. Your record is 7-7, and ESPN projects 134.5 for your
  current lineup.
- **Engine:** nflverse data through Week 14 plus the FantasyPros Week 15 consensus (scraped 12/17)
  and Vegas lines. Output: `reports/week15_engine.md`.
- **Research agent:**
  - Covered: practice reports, rankings from ESPN, Athlon, Yahoo/Boone, Draft Sharks, CBS, SI and
    Fantasy Footballers, game lines, and Lambeau weather.
  - Not reachable: fantasypros.com, nbcsports.com and Reddit are blocked here, so these are search
    summaries.

## Start

| Slot | Player | Engine proj | Consensus | Why |
|---|---|---|---|---|
| QB | **Jordan Love** (vs MIA) | 21.3 | QB3-4 | GB is favored by 13.5; the weather is cold with gusts but not a factor. Goff is QB12-19 at MIN. |
| RB | **Chuba Hubbard** (vs CIN) | 22.8 | RB1-2 | 174 yards and 3 TD in Week 14; 76-82% of snaps; highest game total (55.5). His Wednesday DNP was **rest**, not injury. |
| RB | **Chase Brown** (@CAR) | 16.5 | RB13-16 | About 82% of snaps in Week 14; CIN implied about 29.5. |
| WR | **CeeDee Lamb** (@LAR) | 19.7 | WR4 | 20+ points in five straight games. The ankle is expected to be fine. |
| WR | **Carnell Tate** (vs IND) | 17.0 | WR3-14 | Three straight 100-yard games; 28% target share. |
| TE | **Cade Otton** (vs NO) | 9.8 | TE10-12 | 21 targets over the last three games; NO allows the 7th-most TE points. |
| FLEX | **George Pickens** (@LAR) | 14.2 | WR10-18 | Beats Hall (12.0), who trails Braelon Allen in carries two weeks running, and Smith (12.8), who faces the #1 pass defense. |
| D/ST | **Buccaneers** (vs NO) | | DST5 | NO is implied for about 18. The Steelers are DST7. |
| K | **Evan McPherson** (@CAR) | | K7 | Highest-scoring game environment. |

The engine projects this lineup at about 121 skill points. Its confidence against the next-best
option in each slot:

| Slot | Choice | Confidence |
|---|---|---|
| QB | Love over Goff | 70% |
| RB | Brown over Hall | 67% |
| WR | Tate over Smith | 64% |
| FLEX | Pickens over Smith | 55% |

**Bench**
- Goff
- Breece Hall
- DeVonta Smith (glute; practiced fully; plays Saturday)
- Ollie Gordon II (ankle sprain, inactive in Week 14, DNP Wednesday, about a 13% chance to play)
- Steelers D/ST
- Lamar Jackson (IR)

## Checks (Pacific time)
1. **Friday:** final injury reports.
   - Confirm there is no designation for Lamb, Pickens or Hubbard.
   - Gordon will likely be listed doubtful or out; he stays benched either way.
2. **Saturday 2:00 PM:** Smith's game locks. He stays on the bench, so he cannot be a Sunday backup.
3. **Sunday about 8:30 AM:** inactives for the 10 AM games. If Love is out, start Goff (Sunday night).
4. **Sunday about 11:35 AM:** late inactives. If Lamb or Pickens is out, put Hall in before his
   1:05 PM kickoff.

## Waivers (Thursday afternoon, from the ESPN available-player screenshots)

| Position | Best available | vs yours | Verdict |
|---|---|---|---|
| D/ST | **Packers** (vs MIA): FP DST2, 9.4 | Bucs DST5 (8.1); Steelers DST7 (8.1, bench) | **Add Packers, drop the Steelers, start Packers.** MIA is implied for 14.5 (GB -13.5) vs NO's 18. ESPN has Packers 6.9 vs Bucs 7.9, so this is a modest edge, but the Steelers cost nothing to drop. |
| K | ESPN likes Smack 9.7, Tucker 9.6, McManus 9.5 | McPherson K7, 9.0 (FP) | **Keep McPherson.** FP ranks Smack K21, Tucker K19, McManus K12; CIN-CAR has the slate's highest total (55.5). |
| TE | Tremble 9.0, Higbee 8.3 (ESPN) | Otton 9.2 (ESPN), TE11 (FP) | **Keep Otton.** |
| FLEX | Bucs player vs NO, 14.2 ESPN (cut off in the screenshot; likely Bucky Irving). Also R. Sanders 12.5, RJ Harvey 12.1 (Q), Sampson 11.7 | Pickens 14.0 ESPN, WR15 (FP) | **Keep Pickens.** If the Bucs player is Irving, FantasyPros projects him at only 3.7, a sign of an injury question; check his status before considering him. |

## Sunday morning check (12/20)

Data refreshed with the FantasyPros Sunday scrape and the final injury report. **No changes to the
lineup.**

**Injury report**
- **Burrow:** no designation; Zac Taylor says he is good to go
  ([Fantasy Footballers](https://www.thefantasyfootballers.com/news/653877/joe-burrow-cleared-for-week-15/)).
  This is good news for Hubbard, Brown and McPherson.
- **Samaje Perine:** questionable (hip, DNP), so there should be more work for Chase Brown.
- **No designation:** Hubbard (full practice), Lamb, Pickens, Tate and Otton.
- **Gordon:** questionable (ankle). Stays benched.
- **Miami:** Malik Willis is questionable (groin), with Kyle McCord behind him.
- **Micah Parsons:** limited, no designation.

**Engine on Sunday's data**
- Love 21.3 vs Goff 16.3.
- At FLEX, Pickens 14.5 vs Hall 12.5. Sean Tucker is 8.0 on the engine (FantasyPros has him at RB16,
  14.4), but he played 9% of snaps before this week. Keep Pickens.

**Still to check**
- I could not find a live Lambeau forecast. Check the app or NWS before 10 AM PT, and switch to Goff
  only if steady wind is 20+ mph or snow is heavy.
- Late inactives: if Pickens or Lamb is out, put Hall in before 1:05 PM PT.
