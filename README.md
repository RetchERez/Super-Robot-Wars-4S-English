# Super Robot Wars 4S English Translation

English translation patch for **Dai-4-ji Super Robot Taisen S** (4th Super Robot Wars S), PlayStation, 1996.

**Status: v1.1.** The complete game is in English: story, battle, menus, profiles, graphics and movies, in two editions (CAPS and Mixed Case).

## Done in v1.1
- The map menu and unit menu stay on screen when a unit stands at the far right; the Save and End Turn questions too
- Safety checks in the dialogue code, so bad text data (as after loading a save state made on another image) stops safely instead of crashing with "unknown opcode" on ePSXe
- CAPS and Mixed Case now share the same disc layout
- The data track ends with the standard gap before the audio tracks, as on the original disc
- The unit info window no longer runs off the bottom of the screen; the second pilot box no longer covers it or wraps at the right edge
- Shorter "Plug in a mouse" and "Plug in a pad" messages that fit their box

## Done in v1.0
- Combine, Getter change and battle shout captions shown over movies
- Farewell, data erased and game over lines laid out as single pages
- Robot mode names, pressure lines and many window fixes found by testing
- Every dialogue page rendered in game and checked in both fonts
- Every story choice and route split tested in game in both fonts

## Done in v0.90
- Every character profile, robot entry and ending epilogue, laid out for its window
- Mission objectives including the turn countdowns
- Full protagonist names (up to 10 + 8 letters) and full spirit names
- Name entry with proper letter pages for each font
- Title logo and title menu, chapter title cards, battle popups and marks
- Opening movie staff cards and logo, the prologue story crawl, ending movie text and the copyright card
- Karaoke lyrics for every song, fitted to the karaoke screen
- Launch shouts, transformation cut-ins, game over and quit messages, and story scenes the earlier tools had missed
- Many menu and window fixes found by testing in both fonts

## Done in v0.30
- Every battle quote (about 1,170 lines) and the defeat lines
- Spelling and grammar pass over all text

## Done in v0.20
- All menus and submenus, every unit, pilot, weapon, skill, spirit and terrain name, music and chapter titles
- Narrow windows widened so English words fit, with matching cursor bars
- Full review of the story script against the Japanese

## Done in v0.10
- The whole story script translated: about 8,600 lines covering both routes and every protagonist personality
- Two editions: Mixed Case and CAPS, both with our own lettering
- Speaker labels dropped where the portrait shows who is talking, so lines get the full 30 columns
- Names follow the game's own name tables, with the same spellings as our Super Robot Wars Complete Box translation
- Text engine adjusted so lines start flush left instead of the Japanese indent
- Tested in game through the opening on DuckStation

## Known issues
- The load screen slot list shows names cut to 6 letters each
- Keep each save to one font version; the other version shows its lower case letters oddly
- Emulator save states only work with the exact same patched image; after updating or switching CAPS/Mixed Case, load from the memory card
- The ending credit names are still in Japanese

## Screenshots (v1.0)
![](screenshots/v1.0final/srw4s_v1.0.gif)

| Mixed Case | CAPS |
|---|---|
| ![](screenshots/v1.0final/01_mixed_title.png) | ![](screenshots/v1.0final/07_caps_story_mari.png) |
| ![](screenshots/v1.0final/02_mixed_story_zambot_crew.png) | ![](screenshots/v1.0final/08_caps_story_radio_traffic.png) |
| ![](screenshots/v1.0final/03_mixed_battle_zambot_combination.png) | ![](screenshots/v1.0final/09_caps_battle_quote.png) |
| ![](screenshots/v1.0final/04_mixed_map_menu.png) | ![](screenshots/v1.0final/10_caps_weapons_list.png) |
| ![](screenshots/v1.0final/05_mixed_interlude.png) | ![](screenshots/v1.0final/11_caps_deploy.png) |
| ![](screenshots/v1.0final/06_mixed_story_choice.png) | ![](screenshots/v1.0final/12_caps_story_choice.png) |

## Screenshots (v1.0 captions)
![](screenshots/v1.0/01_combine_caption.png)
![](screenshots/v1.0/02_getter_caption.png)

## Screenshots (v0.90)
![](screenshots/v0.90/01_title.png)
![](screenshots/v0.90/02_copyright_card.png)
![](screenshots/v0.90/03_chapter_card.png)
![](screenshots/v0.90/04_getter_cutin.png)
![](screenshots/v0.90/05_karaoke.png)
![](screenshots/v0.90/06_name_entry.png)
![](screenshots/v0.90/07_profile.png)

## Screenshots (v0.30 battle)
![](screenshots/v0.30/battle_mixed.png)
![](screenshots/v0.30/battle_caps.png)

## Screenshots (v0.20 menus)
![](screenshots/v0.20/v020_final_mixed.png)
![](screenshots/v0.20/v020_final_caps.png)

## Screenshots (v0.10 story)
| Mixed Case | CAPS |
|---|---|
| ![](screenshots/01_mixed_opening.png) | ![](screenshots/05_caps_opening.png) |
| ![](screenshots/02_mixed_londo_bell.png) | ![](screenshots/06_caps_out_of_fuel.png) |
| ![](screenshots/03_mixed_first_map.png) | ![](screenshots/07_caps_lof.png) |
| ![](screenshots/04_mixed_lof.png) | ![](screenshots/08_caps_dc_remnants.png) |

## Patching
Download the zip from Releases; readme.txt inside explains patching with xdelta3. You need your own disc: Dai-4-ji Super Robot Taisen S (Japan) (Rev 1), PlayStation the Best SLPS-91014 (Redump), 3-track BIN/CUE. Only Track 1 is patched.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
