# Fairchild mafia: edit plan

## 1. At a glance

| | |
| --- | --- |
| Length | 88.0 s, 2,200 frames |
| Format | Horizontal, 1920 × 1080, 25 fps |
| Script | 302 words, 16 lines, one scene per line |
| Shots | 150: 133 video (89%), 14 stills (9%), 3 colour cards (2%) |
| Pace | A new shot every 0.59 s on average |
| Main reference | [Metro Media House reel](https://www.instagram.com/p/Dgks-ZTIi4_/), 1:16 long |
| Element types | B-roll, Special B-roll, Full Cover, Half Cover, Text Centerpiece |
| Ending | Loops straight back to the hook. No call to action, no end logo |

Sound effects and music come in a separate pass after the build. This doc is the complete brief.

## 2. Brief for Claude

You are building one editable Tesseract project (.tsrct) from this doc and the files in section 5.

- **What it is:** a fast story about the eight men who left William Shockley in 1957 and shaped Silicon Valley. It should feel like a friend telling you something surprising.
- **What to copy from the reference:** its pace, type, looks and transitions, exactly as written here. **Leave out its torn-face effect (0:11 to 0:13) and its collage of cut-out people (0:17).** The user asked for no face cutouts.
- **Who wins when things disagree:** this doc, then the reference, then your judgement. A scene beats the global sections. RawCanvas’s house look (build18.mjs) is not used in this video.
- **Load first:** `tesseract-motion` and `animation-principles`. Use `motion-curves` for the one custom curve in section 9. Use `hyperframes` only if Tesseract can’t build the tile flip or the bowed screen; Tesseract stays the master project. If a skill is missing, say so before you start.
- **Timing:** everything is timed to `VO/VO_110.wav`. Exact word times are in `VO/timings.json`. If a shot has to move, keep its place on the word.
- **Clips:** clip #n is file Bnn. “from 0.80 s” means 0.80 s after the moment starts in that file (`moment_starts_at` in `report.json`). If the footage cuts away before the shot ends, slide to the nearest clean part of the same moment.
- **Audio:** the voiceover only.
- **Skip Tesseract’s critic review.** Check your work once against section 12, fix what fails and send it.
- **Export at 720p** until the user approves the picture. Make one full-quality export after that.
- **If something can’t be built,** build the closest version and list it.
- **Deliver:** the .tsrct project, a 720p MP4, a contact sheet with one frame per shot, and a list of anything you changed or couldn’t do.

## 3. Voiceover

- **File:** `VO/VO_110.wav`, the 110% version the user picked. Raw length 112.4 s, processed length 88.0 s.
- It’s already processed. Don’t cut or speed it up again.
- The pause after “But this” is deliberate, about 0.6 s.
- “Traitors” can sound like “traders” in this voice, so the word TRAITORS must be on screen as it’s spoken.

## 4. Format and frame

- **Canvas:** 1920 × 1080, 25 fps, frames 0 to 2199. Coordinates run from the top left, in px. Text positions are the centre of the text unless they say “left edge”.
- **Footage:** always fills its frame, cropped, never stretched and never with black bars. Most of the archive film is 4:3, so scale it to the full width and crop top and bottom. Keep faces in the crop.
- **Watermarks:** crop out the Pathé logo (top right on B04, B14 and B71) and the AP logo (top right on B49). If a crop can’t hide it, use the backup.
- **Low resolution:** most archive films only exist at 640 × 480, and B15 and B21 at 320 × 240. Don’t sharpen them. The grain and scan lines cover it. The Fairchild factory film (B08, B17, B19, B20, B55, B57, B73, B74) is a sharp 2048 × 1536 scan, so use it for the closest crops.
- **Safe zone:** all text inside x 96 to 1824, y 60 to 1020.
- **Smallest text:** 76 px for captions. Nothing smaller appears.
- **Logo:** `assets/logo.png` (white), x 56, y 48, 60 px tall, on every frame, above everything, never animated. On the white split cards the top left is always covered by the picture, so white stays readable. No text inside x 40 to 160, y 36 to 124.

## 5. Files you’ll get

| File | What it is |
| --- | --- |
| `plan.md` | This doc |
| `VO/VO_110.wav`, `VO/timings.json` | The voiceover and exact word times |
| `fonts/` | TeX Gyre Heros: Regular, Bold and Condensed Bold |
| `assets/logo.png`, `assets/grain.png` | The RawCanvas mark and the film grain |
| `broll.json` | Every clip, its times and its backups |
| `BROLL/` and `report.json` | The 88 downloaded clips and stills, and where each moment starts |
| The reference reel | Watch it before you build |

**Cutouts to make:** none. **AI images:** none needed. **User’s reference images:** none were added.

## 6. The look

Taken from the reference, not the RawCanvas house look. Layer order, from the top:

1. Logo.
2. Vignette: black radial gradient, clear to 55%, 45% black at the corners.
3. Scan lines: 1 px black line every 4 px, blend multiply, opacity 0.12.
4. Grain: `grain.png`, blend overlay, opacity 0.18, jumping to a new offset every 2 f.
5. Glow: a copy of everything below, 14 px blur, blend screen, opacity 0.18.
6. Text.
7. Footage and cards.

- **Every clip:** contrast up about 10%, blacks slightly crushed, a black dim layer at 0.15 to 0.30 so white captions stay readable. Black and white film stays black and white; colour film keeps its colour.
- **Colours:** red #F90001, black #0B0B0D, dark card #1C1A1D, white card #F2F1F4, text white #FFFFFF.
- **White flash cuts:** none.

## 7. Pace rules

- The reference changes picture about every 0.73 s in its first 10 seconds and every 0.60 s after that. This plan averages 0.64 s for the first 15 shots and 0.59 s overall.
- Longest hold: 32 f (1.3 s), on the green curve in Scene 15.
- No clip runs twice in a row, and there are no gaps.
- When a clip comes back, it uses a different part of the moment or a closer crop.

## 8. Looks used on shots

| Look | How to make it | Scenes |
| --- | --- | --- |
| Scatter card | Dark #1C1A1D background. One 560 × 760 card in the centre whose picture keeps changing, with words of different sizes around it. One slow camera move across everything (0:00 to 0:02 in the reference) | 1, 16 |
| Split card | Picture on the left (x 0 to 1000), white #F2F1F4 on the right with stacked black capitals (0:03) | 2, 3, 12, 14, 16 |
| Warped screen | The clip on a slightly bowed screen, corners pulled out about 3%, on black (0:05) | 1, 3, 8, 11 |
| Red duotone | Desaturate, then map blacks to #140000 and whites to #FF2A1F (0:45) | 1, 2, 5, 7, 12, 15, 16 |
| Pixel tint | Desaturate, tint red, start at 48 px blocks and sharpen in steps of 48, 24, 12 px and full, 2 f each (0:27) | 3, 6 |
| Number card | Full red #F90001 with a white number and a giant see-through copy behind it (0:22) | 10, 11, 15 |
| Floating clips | Three tilted clips drifting on black (0:04) | 10 |
| Plain | Just the global look | All |

## 9. Typography and motion

**Fonts:** TeX Gyre Heros, a free Helvetica clone that matches the reference. If the user sends Helvetica Neue, swap it in at the same sizes.

| Style | Font | Size | Tracking | Used for |
| --- | --- | --- | --- | --- |
| Caption | Heros Regular, white | 76 px | −6% | Every word that isn’t big type |
| Scatter small | Heros Regular, white | 84 px | −6% | Small words around the card |
| Scatter big | Heros Cn Bold, capitals | 138 to 150 px | −3% | Big words around the card, and stacked white words |
| Stack | Heros Cn Bold, capitals, black | up to 172 px, line height 0.78 | −4% | The white split cards |
| Hero | Heros Cn Bold, capitals, red or white | up to 264 px, line height 0.86 | −3% | The words people remember |
| Number | Heros Bold, white | 620 px or as listed | −5% | 1957, 35, \$1.4M, 2014, 92 |

**Curves.** Nothing is linear.

| Name | Values | For |
| --- | --- | --- |
| `out-expo` | 0.16, 1, 0.3, 1 | Everything arriving |
| `in-expo` | 0.7, 0, 0.84, 0 | Everything leaving with movement |
| `in-out-expo` | 0.87, 0, 0.13, 1 | Card zooms and camera moves |
| `sine` | 0.37, 0, 0.63, 1 | Slow drifts and pushes |
| `slam` | Custom, made with `motion-curves`: 130% at 0 f, 97% at 5 f, 100% at 9 f, `out-expo` into the dip, `sine` back up | NIGHTMARE only |

**Rules**

- A word appears on the frame it’s spoken. One frame early is fine, late is not.
- Captions snap on and swap. They never fade, bounce or slide.
- In a stack, each line arrives on its own spoken word. The exceptions are DIDN’T EXIST YET and \$1.4M, which arrive whole.
- Captions may sit over a face, like in the reference, but never over the eyes. If one does, move it to y 760.
- A caption still on screen when a white split card arrives cuts out with the old picture.

## 10. Transitions

| Name | What happens | Between scenes |
| --- | --- | --- |
| Hard cut | On the first frame of the word | Everywhere else, and every cut inside a scene |
| Blurry camera move | Old picture slides 40% off and blurs to 40 px over 4 f, `in-expo`. New one arrives from the other side and sharpens over 4 f, `out-expo` | 2 to 3, 12 to 13 |
| Vertical smear | Old picture stretches vertically with 300 px of motion blur over 2 f, `in-expo`. New one un-stretches over 2 f, `out-expo` | 4 to 5, 13 to 14 |
| Colour-split blur | Red, green and blue slide 60 px apart with 50 px of blur, peaking on the cut: 2 f in, `in-expo`, 2 f out, `out-expo` | 6 to 7 |
| Tile flip | Frame splits into 4 × 4 tiles that flip to the next shot, each over 6 f, `in-out-expo`, 1 f between diagonal rows, 14 f in all. The caption stays still on top | 9 to 10 |
| Black gap | 3 f of black | 10 to 11 |

Transitions sit across the cut. They don’t change any frame range below.

## 11. Scene by scene

### Scene 1 · frames 0–233 (0.00–9.36 s)

**Voiceover:** “Everyone knows about the PayPal Mafia, even the Palantir Mafia. But this, this is the most powerful mafia in Silicon Valley, and it was started by a group of traitors.”

**Element type:** Full Cover, Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #1, #2, #3, #4, #5, #6

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 0–15 (16 f) | B02 from 0.00 s · Young Elon Musk in 1999, CNN | Video | Scatter card | Card 560 × 760 at 960, 540 on #1C1A1D, picture cropped to fill. Camera on the whole composition: scale 104 to 100%, `in-out-expo` over the first 12 f, then x 0 to −16 px, `sine` |
| 2 | 16–25 (10 f) | B70 from 0.00 s · Peter Thiel, co-founder of both PayPal and Palantir | Video | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 3 | 26–47 (22 f) | B01 · Peter Thiel and Max Levchin with the PayPal logo, photo shown in an interview | Still | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 4 | 48–55 (8 f) | B03 from 0.00 s · Alex Karp inside Palantir's office | Video | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 5 | 56–81 (26 f) | B69 from 0.00 s · Alex Karp, Palantir's boss, interview | Video | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 6 | 82–109 (28 f) | B04 from 0.00 s · Frank Costello at the 1951 Senate crime hearings | Video | Plain | Fill frame. Slow push, scale 100 to 107%, `sine`, whole shot |
| 7 | 110–131 (22 f) | B05 from 0.00 s · 1951 crime hearings: faces at the microphones | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 8 | 132–148 (17 f) | B06 from 0.00 s · Silicon Valley from the air, 1960s | Video | Warped screen | Picture on a bowed screen 1520 × 860 at 960, 540 on black. Scale 92 to 100%, blur 12 to 0 px, `out-expo`, 8 f, then 1.5% push, `sine` |
| 9 | 149–164 (16 f) | B71 from 0.00 s · Packed 1951 crime hearing, wide shot | Video | Red duotone | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 10 | 165–186 (22 f) | B72 from 0.00 s · Silicon Valley rooftops, 1960s, for the loop back to the hook | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 11 | 187–191 (5 f) | B35 from 0.00 s · Two men alone in a dark room | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 12 | 192–209 (18 f) | B25 from 0.00 s · Three men staring each other down | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 13 | 210–221 (12 f) | B34 from 0.00 s · Two men closing in on a third | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 14 | 222–233 (12 f) | B51 from 0.00 s · Two men turn to look back, dark room | Video | Warped screen | Picture on a bowed screen 1520 × 860 at 960, 540 on black. Scale 92 to 100%, blur 12 to 0 px, `out-expo`, 8 f, then 1.5% push, `sine` |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 0–81 | Everyone | Heros Regular, 84 px, #FFFFFF | centre 430, 240 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 10–81 | knows | Heros Regular, 84 px, #FFFFFF | centre 560, 400 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 16–81 | about the | Heros Regular, 84 px, #FFFFFF | centre 330, 520 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 26–81 | PAYPAL | Heros Cn Bold, 150 px, #FFFFFF | centre 400, 690 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 34–81 | MAFIA | Heros Cn Bold, 150 px, #FFFFFF | centre 430, 850 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 48–81 | even the | Heros Regular, 84 px, #FFFFFF | centre 1450, 220 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 56–81 | PALANTIR | Heros Cn Bold, 138 px, #FFFFFF | centre 1536, 390 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 68–81 | MAFIA | Heros Cn Bold, 150 px, #FFFFFF | centre 1470, 560 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 80–81 | But | Heros Regular, 84 px, #FFFFFF | centre 1420, 760 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 82–109 | this | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 110–128 | this is | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 129–131 | the | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 132–148 | MOST (from 132) / POWERFUL (from 139) | Heros Cn Bold, 264 px, lines 227 px apart, #F90001 | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |
| 149–159 | mafia | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 160–171 | in Silicon | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 172–186 | Valley | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 187–191 | and it was | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 192–206 | started by | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 207–221 | a group of | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 222–233 | TRAITORS | Heros Cn Bold, 264 px, #F90001 | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |

**Build notes:** The card is one composition: pictures swap inside a fixed frame on hard cuts, while one camera move drifts across the words. Each word settles 2 f after its neighbour starts, so they overlap. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 2:** Hard cut. The red word leaves with the picture.

**Do:** Hold Costello’s face through the whole pause after “this”. Nothing cuts, nothing moves except a slow push. Sound pass: pull everything out here, then a big hit on “most powerful”.

**Don’t:** Don’t fill the pause with extra cuts. The silence is the hook.

### Scene 2 · frames 234–444 (9.36–17.80 s)

**Voiceover:** “They were eight nerds who betrayed their boss who was a Nobel Prize winner and ended up behind some of the biggest companies in the world. Intel. AMD. Apple. Even PayPal.”

**Element type:** Full Cover, Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #7, #8, #9, #10, #11, #12

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 234–240 (7 f) | B08 from 0.00 s · Engineers in a Fairchild lab, colour film | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 2 | 241–258 (18 f) | B07 · The eight founders at Fairchild, 1960 | Still | Split card | Left side (x 0 to 1000) is #1C1A1D, right side #F2F1F4. The whole photo, uncropped, 960 × 637 at 500, 540, so all eight faces show. Scale 100 to 103%, `sine`, whole shot |
| 3 | 259–272 (14 f) | B52 from 0.00 s · Young man in front of his boss’s desk | Video | Red duotone | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 4 | 273–290 (18 f) | B23 from 0.00 s · Stern boss behind his desk, 1954 drama | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 5 | 291–313 (23 f) | B14 from 0.00 s · Nobel Prize ceremony, 1950 | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 6 | 314–328 (15 f) | B09 · Staff toasting Shockley's Nobel Prize, 1956 | Still | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 7 | 329–345 (17 f) | B55 from 0.00 s · Fairchild assembly line, colour | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 8 | 346–370 (25 f) | B68 from 0.00 s · Nasdaq tower in Times Square, 2015 | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 9 | 371–385 (15 f) | B64 from 0.30 s · Stock exchange trading floor, warm light | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 10 | 386–397 (12 f) | B10 · Intel 4004 chip, close up | Still | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |
| 11 | 398–414 (17 f) | B11 from 0.00 s · Jerry Sanders, AMD's first president, on stage | Video | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |
| 12 | 415–423 (9 f) | B12 from 0.00 s · Young Steve Jobs on stage, 1984 | Video | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |
| 13 | 424–444 (21 f) | B01 · Peter Thiel and Max Levchin with the PayPal logo, photo shown in an interview | Still | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 234–240 | They were | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 241–258 | EIGHT (from 241) / NERDS (from 246) | Heros Cn Bold, 172 px, lines 134 px apart, #0B0B0D | left edge x 1060, centre y 540 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 255–258 | who | Caption | centre 500, 900 | snap on, 1 f | replaced by the next words |
| 259–272 | BETRAYED | Heros Cn Bold, 264 px, #FFFFFF | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |
| 268–279 | their boss | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 280–290 | who was a | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 291–306 | Nobel Prize | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 307–313 | winner | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 314–328 | and ended up | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 329–342 | behind some of | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 343–354 | the biggest | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 355–364 | companies | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 365–385 | in the world. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 386–444 | INTEL | Heros Cn Bold, 172 px, #0B0B0D | left edge x 1060, centre y 330 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 398–444 | AMD | Heros Cn Bold, 172 px, #0B0B0D | left edge x 1060, centre y 470 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 415–444 | APPLE | Heros Cn Bold, 172 px, #0B0B0D | left edge x 1060, centre y 610 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 424–444 | PAYPAL | Heros Cn Bold, 172 px, #0B0B0D | left edge x 1060, centre y 750 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |

**Build notes:** “Even” appears as part of the PAYPAL beat and has no text of its own. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 3:** Blurry camera move, 8 f: 4 f out of the split card, 4 f into the 1957 film.

**Do:** Build the four company names as one stacked list. The picture on the left changes with each name; earlier names stay. Sound pass: one hit per name, the biggest on PAYPAL.

**Don’t:** Don’t place the names as four separate cards. The stack is what makes it land.

### Scene 3 · frames 445–662 (17.80–26.52 s)

**Voiceover:** “In 1957 they worked for William Shockley, A Nobel Prize winner and the man who helped invent the transistor, the tiny switch that's inside literally every computer on Earth.”

**Element type:** Special B-roll, Half Cover (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #13, #14, #15, #16, #17, #18

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 445–460 (16 f) | B16 from 0.00 s · Room-sized UNIVAC computer, 1954 | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 2 | 461–484 (24 f) | B20 from 0.00 s · Wide shot down a busy Fairchild lab | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 3 | 485–507 (23 f) | B13 from 0.00 s · William Shockley himself on TV, Firing Line | Video | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |
| 4 | 508–515 (8 f) | B14 from 1.16 s · Nobel Prize ceremony, 1950 | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 5 | 516–536 (21 f) | B18 · Bardeen, Shockley and Brattain, 1948 | Still | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 6 | 537–548 (12 f) | B13 from 1.16 s · William Shockley himself on TV, Firing Line | Video | Plain | Crop in 170% on the key detail, then scale 106%, x −18 to +18 px, `sine`, whole shot |
| 7 | 549–565 (17 f) | B27 · Shockley in front of his equations | Still | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 8 | 566–583 (18 f) | B15 from 0.00 s · An early transistor, black and white close up | Video | Warped screen | Picture on a bowed screen 1520 × 860 at 960, 540 on black. Scale 92 to 100%, blur 12 to 0 px, `out-expo`, 8 f, then 1.5% push, `sine` |
| 9 | 584–600 (17 f) | B73 from 0.00 s · Test needles touching a chip | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 10 | 601–614 (14 f) | B17 from 0.00 s · Rows of tiny chips on a wafer, close up | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 11 | 615–634 (20 f) | B82 from 0.00 s · Two men working a UNIVAC | Video | Pixel tint | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 12 | 635–652 (18 f) | B16 from 0.88 s · Room-sized UNIVAC computer, 1954 | Video | Plain | Crop in 170% on the key detail, then scale 106%, x +18 to −18 px, `sine`, whole shot |
| 13 | 653–662 (10 f) | B06 from 0.92 s · Silicon Valley from the air, 1960s | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 445–446 | In | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 447–460 | 1957 | Heros Bold, 620 px, #FFFFFF | centre 960, 540 | scale 80 to 100%, `out-expo`, 10 f; ghost copy at 200% scale, 25% white, 3 f later | hard cut |
| 461–478 | they worked | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 479–484 | for | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 485–507 | WILLIAM (from 485) / SHOCKLEY (from 494) | Heros Cn Bold, 172 px, lines 134 px apart, #0B0B0D | left edge x 1060, centre y 540 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 508–525 | A Nobel Prize | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 526–531 | winner | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 532–544 | and the man | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 545–560 | who helped invent | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 561–565 | the | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 566–583 | TRANSISTOR | Heros Cn Bold, 264 px, #F90001 | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |
| 582–600 | the tiny switch | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 601–614 | that's inside | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 615–634 | literally every | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 635–652 | computer on | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 653–662 | Earth. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** Crop the bottom of B15 to hide the “1951” printed on it. 1957 sits over the film, not on a red card, like the “02” at 0:47 in the reference. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 4:** Hard cut.

**Do:** Give Shockley his name card: his real face on the left, his name stacked on the right.

**Don’t:** Don’t cover his eyes with a caption. On B13 close shots, move the caption to y 760.

### Scene 4 · frames 663–713 (26.52–28.56 s)

**Voiceover:** “He had handpicked all eight to work for him.”

**Element type:** B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #19, #20, #21

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 663–669 (7 f) | B19 from 0.00 s · Man in a suit lecturing young engineers at a blackboard | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 2 | 670–690 (21 f) | B20 from 1.20 s · Wide shot down a busy Fairchild lab | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 3 | 691–701 (11 f) | B08 from 0.52 s · Engineers in a Fairchild lab, colour film | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 4 | 702–713 (12 f) | B21 from 0.00 s · Two scientists at a blackboard | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 663–682 | He had handpicked | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 683–696 | all eight | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 697–710 | to work for | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 711–713 | him. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** Captions only. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 5:** Vertical smear, 4 f: 2 f out, 2 f in.

**Do:** Keep it warm and hopeful in colour, so the next line turns dark.

**Don’t:** Don’t add big type here. It needs to breathe before NIGHTMARE.

### Scene 5 · frames 714–783 (28.56–31.36 s)

**Voiceover:** “And Shockley? He was a genuine NIGHTMARE of a boss.”

**Element type:** Text Centerpiece, Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #22, #23, #24

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 714–729 (16 f) | B22 from 0.00 s · Shockley on TV, black and white, hand to his ear | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 2 | 730–739 (10 f) | B24 from 0.00 s · Boss barking from a leather armchair | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 3 | 740–750 (11 f) | B23 from 0.96 s · Stern boss behind his desk, 1954 drama | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 4 | 751–773 (23 f) | B22 from 0.88 s · Shockley on TV, black and white, hand to his ear | Video | Red duotone | Crop in 170% on the key detail, then scale 100 to 104%, `sine`, whole shot |
| 5 | 774–783 (10 f) | B88 from 0.00 s · Man jabbing his finger | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 714–729 | And Shockley? | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 730–739 | He was a | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 740–750 | genuine | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 751–773 | NIGHTMARE | Heros Cn Bold, 264 px, #FFFFFF | centre 960, 540 | scale 130 to 97 to 100%, custom curve `slam` (section 9), 9 f; blur 18 to 0 px, `out-expo`, 5 f | hard cut |
| 764–783 | of a boss. | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |

**Build notes:** NIGHTMARE is the one word that overshoots, and that curve is made with motion-curves. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 6:** Hard cut.

**Do:** NIGHTMARE is the biggest word of the scene. Sound pass: a big hit exactly on it.

**Don’t:** Don’t put red type on the red picture. This word is white.

### Scene 6 · frames 784–927 (31.36–37.12 s)

**Voiceover:** “Shockley treated his own employees like competitors. He was paranoid, insulted them, tried to steal credit for their work.”

**Element type:** Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #25, #26, #27, #28

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 784–798 (15 f) | B27 · Shockley in front of his equations | Still | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 2 | 799–821 (23 f) | B74 from 0.00 s · Rows of workers in white caps | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 3 | 822–846 (25 f) | B26 from 0.00 s · Two men face to face | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 4 | 847–850 (4 f) | B78 from 0.00 s · Man alone at a desk at night | Video | Pixel tint | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 5 | 851–869 (19 f) | B85 from 0.00 s · Man in the shadows, then reaching for his coat | Video | Pixel tint | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 6 | 870–888 (19 f) | B88 from 0.64 s · Man jabbing his finger | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 7 | 889–895 (7 f) | B28 from 0.00 s · Extreme close up of a mouth talking | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 8 | 896–909 (14 f) | B22 from 2.04 s · Shockley on TV, black and white, hand to his ear | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 9 | 910–917 (8 f) | B21 from 0.72 s · Two scientists at a blackboard | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 10 | 918–927 (10 f) | B83 from 0.00 s · Hard stare, close up | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 784–798 | Shockley treated | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 799–821 | his own employees | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 822–846 | like competitors. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 847–850 | He was | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 851–869 | PARANOID | Heros Cn Bold, 150 px, #FFFFFF | centre 960, 540 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 870–888 | insulted them | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 889–892 | tried | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 893–909 | to steal credit | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 910–927 | for their work. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** The pixel tint resolves from 48 px blocks to the full picture as he turns paranoid. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 7:** Colour-split blur, 4 f.

**Do:** Cut on every accusation: paranoid, insulted, steal.

**Don’t:** Don’t use the torn-face effect from the reference, even though this scene invites it.

### Scene 7 · frames 928–1106 (37.12–44.28 s)

**Voiceover:** “When a secretary accidentally cut her finger at work, Shockley decided it was a plot against him and literally ordered lie detector tests for everyone.”

**Element type:** Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #29, #30, #31, #32, #33

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 928–933 (6 f) | B29 from 0.00 s · Secretary writing at her desk, 1950 | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 2 | 934–940 (7 f) | B81 from 0.00 s · Typewriter arm against the paper | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 3 | 941–955 (15 f) | B30 from 0.00 s · Hands on an old typewriter, dark colour film | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 4 | 956–967 (12 f) | B81 from 0.52 s · Typewriter arm against the paper | Video | Red duotone | Crop in 170% on the key detail, then scale 106%, x +18 to −18 px, `sine`, whole shot |
| 5 | 968–973 (6 f) | B31 from 0.00 s · A finger being wired to a lie detector | Video | Plain | Crop in 170% on the key detail, then scale 100 to 104%, `sine`, whole shot |
| 6 | 974–986 (13 f) | B90 from 0.00 s · Woman looking up, alarmed | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 7 | 987–1003 (17 f) | B13 from 1.88 s · William Shockley himself on TV, Firing Line | Video | Plain | Crop in 170% on the key detail, then scale 106%, x −18 to +18 px, `sine`, whole shot |
| 8 | 1004–1013 (10 f) | B78 from 0.40 s · Man alone at a desk at night | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 9 | 1014–1035 (22 f) | B35 from 0.44 s · Two men alone in a dark room | Video | Red duotone | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 10 | 1036–1061 (26 f) | B88 from 1.64 s · Man jabbing his finger | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 11 | 1062–1070 (9 f) | B31 from 0.48 s · A finger being wired to a lie detector | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 12 | 1071–1077 (7 f) | B32 from 0.00 s · Man hooked up to the lie detector | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 13 | 1078–1093 (16 f) | B33 from 0.00 s · Second man being tested, needle operator behind | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 14 | 1094–1106 (13 f) | B80 from 0.00 s · Three men crowd round a desk | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 928–940 | When a secretary | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 941–955 | accidentally | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 956–973 | cut her finger | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 974–986 | at work | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 987–1003 | Shockley decided | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 1004–1013 | it was a | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1014–1020 | PLOT | Heros Cn Bold, 264 px, #FFFFFF | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |
| 1021–1035 | against him | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1036–1049 | and literally | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1050–1061 | ordered | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1062–1086 | LIE (from 1062) / DETECTOR (from 1071) / TESTS (from 1078) | Heros Cn Bold, 150 px, lines 135 px apart, #FFFFFF | centre 960, 540 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 1087–1106 | for everyone. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** LIE, DETECTOR and TESTS arrive on their own words and stack. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 8:** Hard cut.

**Do:** The finger is the trick. Show it tight on “finger”, then show the same finger wide on “lie detector”, so viewers realise what they were looking at. Sound pass: typewriter hit on “cut”.

**Don’t:** No blood and no injury. The cut is a hard red flash of the typewriter.

### Scene 8 · frames 1107–1149 (44.28–46.00 s)

**Voiceover:** “And everyone finally got fed up.”

**Element type:** Text Centerpiece (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #34, #35, #36

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1107–1120 (14 f) | B36 from 0.00 s · Man in the office glaring down at a colleague | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 2 | 1121–1137 (17 f) | B34 from 0.72 s · Two men closing in on a third | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 3 | 1138–1149 (12 f) | B85 from 0.40 s · Man in the shadows, then reaching for his coat | Video | Warped screen | Picture on a bowed screen 1520 × 860 at 960, 540 on black. Scale 92 to 100%, blur 12 to 0 px, `out-expo`, 8 f, then 1.5% push, `sine` |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1107–1120 | And everyone | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1121–1137 | finally got | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1138–1149 | FED UP | Heros Cn Bold, 264 px, #F90001 | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |

**Build notes:** Same warped screen as NEVER WINS at 0:05 in the reference. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 9:** Hard cut.

**Do:** He reaches for his coat as FED UP lands.

**Don’t:** Don’t cut again after FED UP.

### Scene 9 · frames 1150–1278 (46.00–51.16 s)

**Voiceover:** “So they decided to leave and start their own company. But there was a problem. Venture capital didn't exist yet-”

**Element type:** B-roll, Text Centerpiece (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #37, #38, #39, #40

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1150–1166 (17 f) | B52 from 0.80 s · Young man in front of his boss’s desk | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 2 | 1167–1183 (17 f) | B37 from 0.00 s · Man in a hat walking out along a street | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 3 | 1184–1213 (30 f) | B57 from 0.00 s · People at a Semiconductor Ltd. door | Video | Plain | Played backwards. Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 4 | 1214–1227 (14 f) | B39 from 0.00 s · Two men facing off across a bank desk | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 5 | 1228–1237 (10 f) | B78 from 1.04 s · Man alone at a desk at night | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 6 | 1238–1253 (16 f) | B40 from 0.00 s · New York Stock Exchange floor from above, very dark | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 7 | 1254–1278 (25 f) | B38 from 0.00 s · Giant bank vault door | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1150–1166 | So they decided | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1167–1178 | to leave | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1179–1195 | and start their | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1196–1213 | own company. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1214–1222 | But there was | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1223–1237 | a problem. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1238–1253 | VENTURE (from 1238) / CAPITAL (from 1246) | Heros Cn Bold, 150 px, lines 135 px apart, #FFFFFF | centre 960, 540 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 1254–1278 | DIDN’T / EXIST YET | Heros Cn Bold, 264 px, lines 227 px apart, #F90001 | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |

**Build notes:** VENTURE and CAPITAL each arrive on their own word. The red line comes in whole on “didn’t”. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 10:** Tile flip, 14 f, centred on the cut.

**Do:** The vault door fills the frame when venture capital doesn’t exist. Sound pass: heavy door slam on “exist”.

**Don’t:** Don’t explain venture capital with icons or a diagram.

### Scene 10 · frames 1279–1386 (51.16–55.48 s)

**Voiceover:** “So they approached literally 35 different companies, but they all refused to fund them.”

**Element type:** Full Cover, Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #41, #42, #43, #44, #45

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1279–1285 (7 f) | B42 from 0.00 s · Two silhouettes on the phone, orange and blue | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 2 | 1286–1292 (7 f) | B43 from 0.00 s · Businessman listening on the phone | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 3 | 1293–1305 (13 f) | B39 from 0.80 s · Two men facing off across a bank desk | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 4 | 1306–1323 (18 f) | Graphic, no clip | Graphic | Number card | Red box 520 × 220 at 960, 540 grows to the full frame, `in-out-expo`, 8 f. Number holds still |
| 5 | 1324–1333 (10 f) | B44 from 0.00 s · Banker writing, not looking up | Video | Floating clips | Three clips at 620 px wide (this shot, the last one and the next), tilted −14°, +8° and −6°. Group rotates −10° to 0° and scales 90 to 100%, `out-expo`, 10 f |
| 6 | 1334–1348 (15 f) | B45 from 0.00 s · Banker at his desk with a customer | Video | Floating clips | Three clips at 620 px wide (this shot, the last one and the next), tilted −14°, +8° and −6°. Group rotates −10° to 0° and scales 90 to 100%, `out-expo`, 10 f |
| 7 | 1349–1359 (11 f) | B43 from 0.52 s · Businessman listening on the phone | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 8 | 1360–1369 (10 f) | B41 from 0.00 s · A red REJECT button lighting up, filmed at Fairchild | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 9 | 1370–1379 (10 f) | B75 from 0.00 s · Hand hanging up a telephone | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 10 | 1380–1386 (7 f) | B76 from 0.00 s · A silent phone on a desk | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1279–1285 | So they | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1286–1292 | approached | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1293–1305 | literally | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1306–1323 | 35 | Heros Bold, 620 px, #FFFFFF | centre 960, 540 | scale 80 to 100%, `out-expo`, 10 f; ghost copy at 200% scale, 25% white, 3 f later | hard cut |
| 1324–1333 | different | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1334–1348 | companies | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1349–1359 | but they all | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1360–1369 | refused | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1370–1383 | to fund them. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** The red card opens by scaling from a small box to the full frame, like the “01” at 0:22. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 11:** Black gap: the last 3 f of shot 10 (1384–1386) go to full black, no text.

**Do:** The REJECT button lights up right on the word “refused”. The clip is already timed so it switches on 1 to 2 f after the cut. Sound pass: buzzer or clunk.

**Don’t:** Don’t write REFUSED on screen. The button already says it.

### Scene 11 · frames 1387–1509 (55.48–60.40 s)

**Voiceover:** “But then a company called Fairchild Camera decided to give them 1.4 million dollars.”

**Element type:** Full Cover, B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #46, #47, #48, #49

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1387–1395 (9 f) | B79 from 0.00 s · Pilot in a small plane, seen from behind | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 2 | 1396–1414 (19 f) | B46 from 0.00 s · Straight-down aerial view, like a survey camera | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 3 | 1415–1438 (24 f) | B79 from -0.15 s · Pilot in a small plane, seen from behind | Video | Warped screen | Picture on a bowed screen 1520 × 860 at 960, 540 on black. Scale 92 to 100%, blur 12 to 0 px, `out-expo`, 8 f, then 1.5% push, `sine` |
| 4 | 1439–1453 (15 f) | B46 from 1.00 s · Straight-down aerial view, like a survey camera | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 5 | 1454–1461 (8 f) | B47 from 0.00 s · Signing a cheque, close up | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 6 | 1462–1483 (22 f) | Graphic, no clip | Graphic | Number card | Red box 520 × 220 at 960, 540 grows to the full frame, `in-out-expo`, 8 f. Number holds still |
| 7 | 1484–1492 (9 f) | B48 from 0.00 s · Dollar bill being inspected | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 8 | 1493–1509 (17 f) | B49 from 0.00 s · US banknotes being printed, newsreel | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1387–1401 | But then a | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1402–1414 | company called | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1415–1438 | FAIRCHILD (from 1415) / CAMERA (from 1429) | Heros Cn Bold, 264 px, lines 227 px apart, #FFFFFF | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |
| 1439–1448 | decided | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1449–1461 | to give them | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1462–1483 | \$1.4M | Heros Bold, 620 px, #FFFFFF | centre 960, 540 | scale 80 to 100%, `out-expo`, 10 f; ghost copy at 200% scale, 25% white, 3 f later | hard cut |
| 1484–1509 | million dollars. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** The card says $1.4M, so “million dollars” gets small captions over the notes. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 12:** Hard cut.

**Do:** Fly over the valley as if you’re looking through the survey camera, then cut to the money.

**Don’t:** Don’t show a random camera and imply it’s a Fairchild.

### Scene 12 · frames 1510–1609 (60.40–64.40 s)

**Voiceover:** “So all eight quit on the same day, and Shockley called them the Traitorous Eight.”

**Element type:** Text Centerpiece, Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #50, #51, #52

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1510–1520 (11 f) | B50 · Fairchild co-founders in discussion | Still | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 2 | 1521–1528 (8 f) | B51 from 0.72 s · Two men turn to look back, dark room | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 3 | 1529–1533 (5 f) | B85 from 1.40 s · Man in the shadows, then reaching for his coat | Video | Red duotone | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 4 | 1534–1540 (7 f) | B37 from 0.92 s · Man in a hat walking out along a street | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 5 | 1541–1557 (17 f) | B52 from 1.72 s · Young man in front of his boss’s desk | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 6 | 1558–1575 (18 f) | B22 from 2.84 s · Shockley on TV, black and white, hand to his ear | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 7 | 1576–1585 (10 f) | B13 from 2.80 s · William Shockley himself on TV, Firing Line | Video | Plain | Crop in 170% on the key detail, then scale 106%, x −18 to +18 px, `sine`, whole shot |
| 8 | 1586–1609 (24 f) | B07 · The eight founders at Fairchild, 1960 | Still | Split card | Left side (x 0 to 1000) is #1C1A1D, right side #F2F1F4. The whole photo, uncropped, 960 × 637 at 500, 540, so all eight faces show. Scale 100 to 103%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1510–1528 | So all eight | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1529–1533 | QUIT | Heros Cn Bold, 264 px, #FFFFFF | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |
| 1534–1548 | on the same | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1549–1557 | day | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1558–1569 | and Shockley | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1570–1583 | called them | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1584–1585 | the | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 1586–1609 | TRAITOROUS (from 1586) / EIGHT (from 1600) | Heros Cn Bold, 144 px, lines 112 px apart, #0B0B0D | left edge x 1060, centre y 540 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |

**Build notes:** If the Magnum licence isn’t cleared, use B50 in both split cards. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 13:** Blurry camera move, 8 f.

**Do:** TRAITOROUS EIGHT gets the same split card as EIGHT NERDS, with the same photo, so the two moments connect.

**Don’t:** Don’t crop any of the eight out of the photo.

### Scene 13 · frames 1610–1724 (64.40–69.00 s)

**Voiceover:** “Their company became Fairchild Semiconductor, and soon they left to start companies of their own too.”

**Element type:** B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #53, #55, #56, #57, #58

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1610–1619 (10 f) | B58 · The original Fairchild building | Still | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 2 | 1620–1642 (23 f) | B53 from 0.00 s · The Fairchild name on a glowing oscilloscope | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 3 | 1643–1664 (22 f) | B55 from 0.92 s · Fairchild assembly line, colour | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 4 | 1665–1680 (16 f) | B56 from 0.00 s · Fairchild's own TV briefing, 1967 | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 5 | 1681–1689 (9 f) | B57 from 1.44 s · People at a Semiconductor Ltd. door | Video | Plain | Played backwards. Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 6 | 1690–1701 (12 f) | B37 from 1.44 s · Man in a hat walking out along a street | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 7 | 1702–1714 (13 f) | B74 from 1.16 s · Rows of workers in white caps | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 8 | 1715–1724 (10 f) | B87 from 0.00 s · New office block, blue sky | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1610–1619 | Their company | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1620–1642 | became Fairchild | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 1643–1664 | Semiconductor | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1665–1680 | and soon they | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1681–1685 | left | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1686–1694 | to start | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1695–1706 | companies of | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1707–1724 | their own too. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** Captions only. Move the caption to y 760 on B53 so it doesn’t sit on the Fairchild name. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 14:** Vertical smear, 4 f.

**Do:** Let the real Fairchild name on the oscilloscope do the work on the word “Fairchild”.

**Don’t:** Don’t use the furnace shot (#54). It was left out of the plan.

### Scene 14 · frames 1725–1861 (69.00–74.48 s)

**Voiceover:** “Two of the eight started Intel, another group? They started AMD, and the guy who ran sales started Sequoia Capital.”

**Element type:** Half Cover (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #59, #60, #61, #62, #63

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1725–1730 (6 f) | B59 · Moore and Noyce at Intel, 1970 | Still | Plain | Whole photo at full height, 1097 × 1080, centred on #1C1A1D, so both faces show. Scale 100 to 102%, `sine`, whole shot |
| 2 | 1731–1737 (7 f) | B61 from 0.00 s · Gordon Moore, older, laughing | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 3 | 1738–1745 (8 f) | B60 from 0.00 s · Robert Noyce giving a lecture | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 4 | 1746–1759 (14 f) | B59 · Moore and Noyce at Intel, 1970 | Still | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |
| 5 | 1760–1772 (13 f) | B62 from 0.00 s · Engineers at computers, 1980s | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 6 | 1773–1782 (10 f) | B84 from 0.00 s · Red buttons, close up | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 7 | 1783–1800 (18 f) | B11 from 0.92 s · Jerry Sanders, AMD's first president, on stage | Video | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |
| 8 | 1801–1804 (4 f) | B62 from 0.60 s · Engineers at computers, 1980s | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 9 | 1805–1812 (8 f) | B63 from 0.00 s · Don Valentine, Sequoia's founder | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 10 | 1813–1838 (26 f) | B87 from -0.20 s · New office block, blue sky | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 11 | 1839–1861 (23 f) | B63 from 0.56 s · Don Valentine, Sequoia's founder | Video | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1725–1734 | Two of the | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1735–1745 | eight started | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1746–1759 | INTEL | Heros Cn Bold, 172 px, #0B0B0D | left edge x 1060, centre y 540 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 1760–1772 | another group? | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1773–1782 | They started | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1783–1800 | AMD | Heros Cn Bold, 172 px, #0B0B0D | left edge x 1060, centre y 540 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 1801–1808 | and the guy | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1809–1826 | who ran sales | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1827–1838 | started | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1839–1861 | SEQUOIA (from 1839) / CAPITAL (from 1850) | Heros Cn Bold, 172 px, lines 134 px apart, #0B0B0D | left edge x 1060, centre y 540 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |

**Build notes:** Jerry Sanders is on the AMD card because he ran it from the start. He wasn’t one of the eight. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 15:** Hard cut.

**Do:** Same split layout for all three, always with the real founder on the left.

**Don’t:** Don’t use company logos. Type and faces only.

### Scene 15 · frames 1862–2014 (74.48–80.60 s)

**Voiceover:** “By 2014, 92 public companies worth about 2.1 trillion dollars traced back to Fairchild.”

**Element type:** Full Cover, Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #64, #65, #66, #67, #68

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 1862–1892 (31 f) | B67 from 0.00 s · Nasdaq opening bell, June 2014 | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 2 | 1893–1899 (7 f) | Graphic, no clip | Graphic | Number card | Red box 520 × 220 at 960, 540 grows to the full frame, `in-out-expo`, 8 f. Number holds still |
| 3 | 1900–1911 (12 f) | B64 from 1.20 s · Stock exchange trading floor, warm light | Video | Plain | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 4 | 1912–1922 (11 f) | B65 from 0.00 s · Stock ticker screen, close up | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 5 | 1923–1934 (12 f) | B86 from 0.00 s · Hands grabbing order slips | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 6 | 1935–1966 (32 f) | B89 from 0.00 s · Green curve shooting up a scope | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 7 | 1967–1981 (15 f) | B66 from 0.00 s · Glowing red digits climbing on a meter | Video | Red duotone | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 8 | 1982–1994 (13 f) | B40 from 0.88 s · New York Stock Exchange floor from above, very dark | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 9 | 1995–2014 (20 f) | B53 from 1.16 s · The Fairchild name on a glowing oscilloscope | Video | Plain | Crop in 170% on the key detail, then scale 105 to 101%, `sine`, whole shot |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 1862–1863 | By | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1864–1892 | 2014 | Heros Bold, 620 px, #FFFFFF | centre 960, 540 | scale 80 to 100%, `out-expo`, 10 f; ghost copy at 200% scale, 25% white, 3 f later | hard cut |
| 1893–1899 | 92 | Heros Bold, 620 px, #FFFFFF | centre 960, 540 | scale 80 to 100%, `out-expo`, 10 f; ghost copy at 200% scale, 25% white, 3 f later | hard cut |
| 1900–1922 | public companies | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1923–1934 | worth about | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1935–1981 | \$2.1 (from 1935) / TRILLION (from 1959) | Heros Cn Bold, 264 px, lines 227 px apart, #FFFFFF | centre 960, 540 | blur 24 to 0 px and scale 112 to 100%, `out-expo`, 7 f | hard cut |
| 1982–1994 | traced back | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 1995–2014 | to Fairchild. | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |

**Build notes:** $2.1 lands on “2.1” and TRILLION on “trillion”, in one stack. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 16:** Hard cut.

**Do:** The scope starts on a flat line and the green curve shoots up behind $2.1 TRILLION. The clip is already timed to the jump. Sound pass: a riser into it.

**Don’t:** Don’t build a chart. The oscilloscope is the chart.

### Scene 16 · frames 2015–2199 (80.60–88.00 s)

**Voiceover:** “Palantir traces back to it too, and the PayPal mafia everyone knows about? Well it was backed by Sequoia, so both of those mafias lead right back to this one.”

**Element type:** Full Cover, Special B-roll (as recommended, kept by the user)

**From my plan:** no written notes and no reference images. Chosen clips: #69, #70, #71, #72

| Shot | Frames | Source | Video or still | Look | Framing and motion (with curves) |
| --- | --- | --- | --- | --- | --- |
| 1 | 2015–2032 (18 f) | B69 from 1.28 s · Alex Karp, Palantir's boss, interview | Video | Scatter card | Card 560 × 760 at 960, 540 on #1C1A1D, picture cropped to fill. Camera on the whole composition: scale 104 to 100%, `in-out-expo` over the first 12 f, then x 0 to −16 px, `sine` |
| 2 | 2033–2045 (13 f) | B03 from 0.56 s · Alex Karp inside Palantir's office | Video | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 3 | 2046–2053 (8 f) | B70 from 0.64 s · Peter Thiel, co-founder of both PayPal and Palantir | Video | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 4 | 2054–2066 (13 f) | B01 · Peter Thiel and Max Levchin with the PayPal logo, photo shown in an interview | Still | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 5 | 2067–2088 (22 f) | B02 from 0.88 s · Young Elon Musk in 1999, CNN | Video | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 6 | 2089–2098 (10 f) | B05 from 1.12 s · 1951 crime hearings: faces at the microphones | Video | Scatter card | Same card and same camera move, still running. New picture on a hard cut |
| 7 | 2099–2110 (12 f) | B87 from 0.40 s · New office block, blue sky | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 8 | 2111–2134 (24 f) | B63 from 1.72 s · Don Valentine, Sequoia's founder | Video | Split card | Picture fills x 0 to 1000, full height; right side #F2F1F4. Picture drifts scale 100 to 104%, `sine`, whole shot |
| 9 | 2135–2148 (14 f) | B71 from 0.88 s · Packed 1951 crime hearing, wide shot | Video | Red duotone | Fill frame. scale 106%, x +18 to −18 px, `sine`, whole shot |
| 10 | 2149–2161 (13 f) | B04 from 1.36 s · Frank Costello at the 1951 Senate crime hearings | Video | Plain | Fill frame. scale 100 to 104%, `sine`, whole shot |
| 11 | 2162–2175 (14 f) | B72 from 1.12 s · Silicon Valley rooftops, 1960s, for the loop back to the hook | Video | Plain | Fill frame. scale 105 to 101%, `sine`, whole shot |
| 12 | 2176–2187 (12 f) | B46 from 1.84 s · Straight-down aerial view, like a survey camera | Video | Plain | Fill frame. scale 106%, x −18 to +18 px, `sine`, whole shot |
| 13 | 2188–2199 (12 f) | B02 from 2.00 s · Young Elon Musk in 1999, CNN | Video | Scatter card | Card 560 × 760 at 960, 540 on #1C1A1D. Starts at 140% scale, settles to 100% over the last 7 f, `out-expo`. Freeze B02 on its first frame |

**Text**

| Frames | Words | Font and size | Position | In (curve, frames) | Out |
| --- | --- | --- | --- | --- | --- |
| 2015–2098 | PALANTIR | Heros Cn Bold, 138 px, #FFFFFF | centre 1536, 390 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 2026–2098 | traces | Heros Regular, 84 px, #FFFFFF | centre 1420, 230 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 2033–2098 | back to it | Heros Regular, 84 px, #FFFFFF | centre 1480, 560 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 2046–2098 | too | Heros Regular, 84 px, #FFFFFF | centre 1420, 700 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 2054–2098 | and the | Heros Regular, 84 px, #FFFFFF | centre 330, 520 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 2059–2098 | PAYPAL | Heros Cn Bold, 150 px, #FFFFFF | centre 400, 690 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 2067–2098 | MAFIA | Heros Cn Bold, 150 px, #FFFFFF | centre 430, 850 | snap on, then scale 106 to 100%, `out-expo`, 8 f | hard cut |
| 2075–2098 | everyone | Heros Regular, 84 px, #FFFFFF | centre 430, 240 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 2084–2098 | knows about? | Heros Regular, 84 px, #FFFFFF | centre 400, 400 | snap on, then position +24 px to 0, `out-expo`, 8 f | with the card, hard cut |
| 2099–2110 | Well it was | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 2111–2121 | backed by | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 2122–2134 | SEQUOIA | Heros Cn Bold, 172 px, #0B0B0D | left edge x 1060, centre y 540 | snap on, then x +40 px to 0 with 6 px blur to 0, `out-expo`, 6 f | hard cut |
| 2135–2148 | so both of | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 2149–2167 | those mafias lead | Caption | centre 960, 760 | snap on, 1 f | replaced by the next words |
| 2168–2182 | right back | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |
| 2183–2199 | to this one. | Caption | centre 960, 540 | snap on, 1 f | replaced by the next words |

**Build notes:** The card shrinks back into place over the last 7 f so the loop point is invisible. Type, looks and transitions are built with `tesseract-motion`, timed per `animation-principles`.

**Into Scene 1:** Loops to Scene 1. The last frame has the same dark background and the same card, with B02 on its first frame and no words, so it runs straight into frame 0.

**Do:** Mirror Scene 1: same card, same word positions, this time the viewer knows what the words mean. Then drop back into the hook with no gap.

**Don’t:** No end card, no call to action, no end logo and no fade to black.

## 12. Before you render

- Shot lengths match the tables. Average about 0.6 s, longest 32 f.
- The pause in Scene 1 (frames 82 to 109) is one unbroken shot.
- Every spoken word is on screen, on its frame. The only word dropped on purpose is “Even” in Scene 2.
- TRAITORS and TRAITOROUS EIGHT are spelled right.
- No torn faces, no cut-out people, no furnace shot (#54).
- No Pathé, AP or other watermark shows.
- All text is inside the safe zone, at 76 px or larger, clear of the logo and off people’s eyes.
- Logo on every frame, above everything.
- Every move is eased as written, built with `tesseract-motion` and timed per `animation-principles`. `slam` is made with `motion-curves`. Nothing is linear.
- At least 85% of shots are video. The user agreed to as low as 75%.
- The last frame runs into the first with no jump.
- The only audio is the voiceover.
- Contact sheet checked once. No critic rounds.
- Exported at 720p, project still editable.

## 13. Read-through

Everyone knows about the PayPal Mafia, even the Palantir Mafia. But this,
this is the most powerful mafia in Silicon Valley, and it was started by a group of traitors.

They were eight nerds who betrayed their boss who was a Nobel Prize winner and ended up behind some of the biggest companies in the world. Intel. AMD. Apple. Even PayPal.

In 1957 they worked for William Shockley, A Nobel Prize winner and the man who helped invent the transistor, the tiny switch that's inside literally every computer on Earth.

He had handpicked all eight to work for him.

And Shockley? He was a genuine NIGHTMARE of a boss.

Shockley treated his own employees like competitors. He was paranoid, insulted them, tried to steal credit for their work.

When a secretary accidentally cut her finger at work, Shockley decided it was a plot against him and literally ordered lie detector tests for everyone.

And everyone finally got fed up.

So they decided to leave and start their own company. But there was a problem. Venture capital didn't exist yet-

So they approached literally 35 different companies, but they all refused to fund them.

But then a company called Fairchild Camera decided to give them 1.4 million dollars.

So all eight quit on the same day, and Shockley called them the Traitorous Eight.

Their company became Fairchild Semiconductor, and soon they left to start companies of their own too.

Two of the eight started Intel, another group? They started AMD, and the guy who ran sales started Sequoia Capital.

By 2014, 92 public companies worth about 2.1 trillion dollars traced back to Fairchild.

Palantir traces back to it too, and the PayPal mafia everyone knows about? Well it was backed by Sequoia, so both of those mafias lead right back to this one.

*302 words.*

## 14. B-roll and images

88 files: 79 videos and 9 stills. Clip #n is file Bnn. #73 to #90 weren’t on the planning page. They were added from films the user had already picked from, to keep up the pace.

59 come from the Internet Archive, and every use of them in this plan was checked on the downloaded files, first frame and last. Keep their in-points as written. 23 come from YouTube, where only preview frames could be checked, so **their start times are approximate**. Look at each one after downloading.

| # | Type | Title | From | Scenes |
| --- | --- | --- | --- | --- |
| 1 | Still | [Peter Thiel and Max Levchin with the PayPal logo, photo shown in an interview](https://www.youtube.com/watch?v=vV7YgnPUxcU&t=931s) | 15:31 | 1, 2, 16 |
| 2 | Video | [Young Elon Musk in 1999, CNN](https://www.youtube.com/watch?v=s9mczdODqzo&t=29s) | 0:29 | 1, 16 |
| 3 | Video | [Alex Karp inside Palantir's office](https://www.youtube.com/watch?v=RG9fdLzxTaw&t=614s) | 10:14 | 1, 16 |
| 4 | Video | [Frank Costello at the 1951 Senate crime hearings (crop the Pathé logo)](https://www.youtube.com/watch?v=WKGganSXFTc&t=55s) | 0:55 | 1, 16 |
| 5 | Video | [1951 crime hearings: faces at the microphones](https://www.youtube.com/watch?v=FAFy0wPqxJA&t=157s) | 2:37 | 1, 16 |
| 6 | Video | [Silicon Valley from the air, 1960s](https://archive.org/details/casjhsj_000080?start=567) | 9:27 | 1, 3 |
| 7 | Still | [The eight founders at Fairchild, 1960 (Wayne Miller, Magnum: needs a licence)](https://www.computerhistory.org/revolution/digital-logic/12/275/1388) |  | 2, 12 |
| 8 | Video | [Engineers in a Fairchild lab, colour film](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=58) | 0:58 | 2, 4 |
| 9 | Still | [Staff toasting Shockley's Nobel Prize, 1956](https://www.computerhistory.org/revolution/digital-logic/12/275/1390) |  | 2 |
| 10 | Still | [Intel 4004 chip, close up](https://www.youtube.com/watch?v=cVD5qKIY6ZM&t=99s) | 1:39 | 2 |
| 11 | Video | [Jerry Sanders, AMD's first president, on stage](https://www.youtube.com/watch?v=cZAY1zAWKhE&t=884s) | 14:44 | 2, 14 |
| 12 | Video | [Young Steve Jobs on stage, 1984](https://www.youtube.com/watch?v=2B-XwPjn9YY&t=155s) | 2:35 | 2 |
| 13 | Video | [William Shockley himself on TV, Firing Line](https://www.youtube.com/watch?v=7JOIqkh2ms8&t=892s) | 14:52 | 3, 7, 12 |
| 14 | Video | [Nobel Prize ceremony, 1950 (crop the Pathé logo)](https://www.youtube.com/watch?v=j6jV9n1XswA&t=111s) | 1:51 | 2, 3 |
| 15 | Video | [An early transistor, black and white close up](https://archive.org/details/ShockleyBardeenBrattainTheTransistor?start=418) | 6:58 | 3 |
| 16 | Video | [Room-sized UNIVAC computer, 1954](https://archive.org/details/univac1954?start=8) | 0:08 | 3 |
| 17 | Video | [Rows of tiny chips on a wafer, close up](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=525) | 8:45 | 3 |
| 18 | Still | [Bardeen, Shockley and Brattain, 1948](https://www.nobelprize.org/uploads/2018/06/bardeen-shockley-brattain-1948.jpg) |  | 3 |
| 19 | Video | [Man in a suit lecturing young engineers at a blackboard](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=19) | 0:19 | 4 |
| 20 | Video | [Wide shot down a busy Fairchild lab](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=330) | 5:30 | 3, 4 |
| 21 | Video | [Two scientists at a blackboard](https://archive.org/details/ShockleyBardeenBrattainTheTransistor?start=345) | 5:45 | 4, 6 |
| 22 | Video | [Shockley on TV, black and white, hand to his ear](https://www.youtube.com/watch?v=PczRdOUI5wQ&t=125s) | 2:05 | 5, 6, 12 |
| 23 | Video | [Stern boss behind his desk, 1954 drama](https://archive.org/details/gov.archives.arc.657141?start=482) | 8:02 | 2, 5 |
| 24 | Video | [Boss barking from a leather armchair](https://archive.org/details/Telephone_Courtesy?start=1404) | 23:24 | 5 |
| 25 | Video | [Three men staring each other down](https://archive.org/details/gov.archives.arc.657141?start=932) | 15:32 | 1 |
| 26 | Video | [Two men face to face](https://archive.org/details/gov.archives.arc.657141?start=418) | 6:58 | 6 |
| 27 | Still | [Shockley in front of his equations](https://www.youtube.com/watch?v=PczRdOUI5wQ&t=83s) | 1:23 | 3, 6 |
| 28 | Video | [Extreme close up of a mouth talking](https://archive.org/details/gov.archives.arc.657141?start=1190) | 19:50 | 6 |
| 29 | Video | [Secretary writing at her desk, 1950](https://archive.org/details/0241_Office_Etiquette_E00923_12_00_57_00?start=425) | 7:05 | 7 |
| 30 | Video | [Hands on an old typewriter, dark colour film](https://archive.org/details/0581_Vista_Stock_Shots_Office_Communications_and_Machines_06_12_06_00?start=530) | 8:50 | 7 |
| 31 | Video | [A finger being wired to a lie detector](https://archive.org/details/gov.archives.arc.657141?start=675) | 11:15 | 7 |
| 32 | Video | [Man hooked up to the lie detector](https://archive.org/details/gov.archives.arc.657141?start=804) | 13:24 | 7 |
| 33 | Video | [Second man being tested, needle operator behind](https://archive.org/details/gov.archives.arc.657141?start=997) | 16:37 | 7 |
| 34 | Video | [Two men closing in on a third](https://archive.org/details/gov.archives.arc.657141?start=1447) | 24:07 | 1, 8 |
| 35 | Video | [Two men alone in a dark room](https://archive.org/details/gov.archives.arc.657141?start=160) | 2:40 | 1, 7 |
| 36 | Video | [Man in the office glaring down at a colleague](https://archive.org/details/0241_Office_Etiquette_E00923_12_00_57_00?start=625) | 10:25 | 8 |
| 37 | Video | [Man in a hat walking out along a street](https://archive.org/details/Telephone_Courtesy?start=498) | 8:18 | 9, 12, 13 |
| 38 | Video | [Giant bank vault door](https://archive.org/details/Usingthe1947?start=169) | 2:49 | 9 |
| 39 | Video | [Two men facing off across a bank desk](https://archive.org/details/Usingthe1947?start=221) | 3:41 | 9, 10 |
| 40 | Video | [New York Stock Exchange floor from above, very dark](https://archive.org/details/0803_Vista_Stock_Shots_New_York_Stock_Exchange_13_00_55_00?start=457) | 7:37 | 9, 15 |
| 41 | Video | [A red REJECT button lighting up, filmed at Fairchild](https://archive.org/details/0562_Vista_Stock_Shots_Fairchild_Semiconductor_Roll_F-11_13_31_25_00?start=740) | 12:20.80 | 10 |
| 42 | Video | [Two silhouettes on the phone, orange and blue](https://archive.org/details/0581_Vista_Stock_Shots_Office_Communications_and_Machines_06_12_06_00?start=218) | 3:38 | 10 |
| 43 | Video | [Businessman listening on the phone](https://archive.org/details/StoryWit1950?start=938) | 15:38 | 10 |
| 44 | Video | [Banker writing, not looking up](https://archive.org/details/Usingthe1947?start=273) | 4:33 | 10 |
| 45 | Video | [Banker at his desk with a customer](https://archive.org/details/Usingthe1947?start=325) | 5:25 | 10 |
| 46 | Video | [Straight-down aerial view, like a survey camera](https://archive.org/details/casjhsj_000080?start=441) | 7:21 | 11, 16 |
| 47 | Video | [Signing a cheque, close up](https://archive.org/details/Usingthe1947?start=429) | 7:09 | 11 |
| 48 | Video | [Dollar bill being inspected](https://www.youtube.com/watch?v=gH602iQ3wXg&t=871s) | 14:31 | 11 |
| 49 | Video | [US banknotes being printed, newsreel (crop the AP logo)](https://www.youtube.com/watch?v=FdzR1onyYjE&t=43s) | 0:43 | 11 |
| 50 | Still | [Fairchild co-founders in discussion (check the licence)](https://www.computerhistory.org/revolution/digital-logic/12/329/1420) |  | 12 |
| 51 | Video | [Two men turn to look back, dark room](https://archive.org/details/gov.archives.arc.657141?start=611) | 10:11 | 1, 12 |
| 52 | Video | [Young man in front of his boss’s desk](https://archive.org/details/gov.archives.arc.657141?start=353) | 5:53 | 2, 9, 12 |
| 53 | Video | [The Fairchild name on a glowing oscilloscope](https://archive.org/details/0562_Vista_Stock_Shots_Fairchild_Semiconductor_Roll_F-11_13_31_25_00?start=180) | 3:00 | 13, 15 |
| 55 | Video | [Fairchild assembly line, colour](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=136) | 2:16 | 2, 13 |
| 56 | Video | [Fairchild's own TV briefing, 1967](https://www.youtube.com/watch?v=z47Gv2cdFtA&t=896s) | 14:56 | 13 |
| 57 | Video | [People at a Semiconductor Ltd. door (play it backwards so they leave)](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=720) | 12:00 | 9, 13 |
| 58 | Still | [The original Fairchild building](https://upload.wikimedia.org/wikipedia/commons/b/b8/Fairchild_Bldg.jpg) |  | 13 |
| 59 | Still | [Moore and Noyce at Intel, 1970](https://en.wikipedia.org/wiki/File:Gordon_Moore_and_Robert_Noyce_at_Intel_in_1970.png) |  | 14 |
| 60 | Video | [Robert Noyce giving a lecture](https://www.youtube.com/watch?v=AfxUq_QrpyY&t=1253s) | 20:53 | 14 |
| 61 | Video | [Gordon Moore, older, laughing](https://www.youtube.com/watch?v=aFk6ul4fE-g&t=278s) | 4:38 | 14 |
| 62 | Video | [Engineers at computers, 1980s](https://archive.org/details/Intel3861987?start=276) | 4:36 | 14 |
| 63 | Video | [Don Valentine, Sequoia's founder](https://www.youtube.com/watch?v=U0zcwDig58s&t=224s) | 3:44 | 14, 16 |
| 64 | Video | [Stock exchange trading floor, warm light](https://archive.org/details/0803_Vista_Stock_Shots_New_York_Stock_Exchange_13_00_55_00?start=1538) | 25:38 | 2, 15 |
| 65 | Video | [Stock ticker screen, close up](https://archive.org/details/0803_Vista_Stock_Shots_New_York_Stock_Exchange_13_00_55_00?start=1455) | 24:15 | 15 |
| 66 | Video | [Glowing red digits climbing on a meter](https://archive.org/details/0562_Vista_Stock_Shots_Fairchild_Semiconductor_Roll_F-11_13_31_25_00?start=490) | 8:10 | 15 |
| 67 | Video | [Nasdaq opening bell, June 2014](https://www.youtube.com/watch?v=ts30iesal5s&t=338s) | 5:38 | 15 |
| 68 | Video | [Nasdaq tower in Times Square, 2015](https://www.youtube.com/watch?v=cOnZzE5mMws&t=325s) | 5:25 | 2 |
| 69 | Video | [Alex Karp, Palantir's boss, interview](https://www.youtube.com/watch?v=wWxWTfjTR5A&t=608s) | 10:08 | 1, 16 |
| 70 | Video | [Peter Thiel, co-founder of both PayPal and Palantir](https://www.youtube.com/watch?v=ax4IsNzPcXU&t=208s) | 3:28 | 1, 16 |
| 71 | Video | [Packed 1951 crime hearing, wide shot (crop the Pathé logo)](https://www.youtube.com/watch?v=iY88eb4tfDk&t=26s) | 0:26 | 1, 16 |
| 72 | Video | [Silicon Valley rooftops, 1960s, for the loop back to the hook](https://archive.org/details/casjhsj_000080?start=2460) | 41:00 | 1, 16 |
| 73 | Video | [Test needles touching a chip](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=564) | 9:24 | 3 |
| 74 | Video | [Rows of workers in white caps](https://archive.org/details/Vista_Color_Fairchild_Reel_65?start=759) | 12:39 | 6, 13 |
| 75 | Video | [Hand hanging up a telephone](https://archive.org/details/StoryWit1950?start=869) | 14:29 | 10 |
| 76 | Video | [A silent phone on a desk](https://archive.org/details/Telephone_Courtesy?start=679) | 11:19 | 10 |
| 78 | Video | [Man alone at a desk at night](https://archive.org/details/Usingthe1947?start=377) | 6:17 | 6, 7, 9 |
| 79 | Video | [Pilot in a small plane, seen from behind](https://archive.org/details/casjhsj_000080?start=63) | 1:03 | 11 |
| 80 | Video | [Three men crowd round a desk](https://archive.org/details/gov.archives.arc.657141?start=868) | 14:28 | 7 |
| 81 | Video | [Typewriter arm against the paper](https://archive.org/details/0581_Vista_Stock_Shots_Office_Communications_and_Machines_06_12_06_00?start=717) | 11:57 | 7 |
| 82 | Video | [Two men working a UNIVAC](https://archive.org/details/univac1954?start=24) | 0:24 | 3 |
| 83 | Video | [Hard stare, close up](https://archive.org/details/gov.archives.arc.657141?start=1383) | 23:03 | 6 |
| 84 | Video | [Red buttons, close up](https://archive.org/details/0562_Vista_Stock_Shots_Fairchild_Semiconductor_Roll_F-11_13_31_25_00?start=800) | 13:20 | 14 |
| 85 | Video | [Man in the shadows, then reaching for his coat](https://archive.org/details/gov.archives.arc.657141?start=96) | 1:36 | 6, 8, 12 |
| 86 | Video | [Hands grabbing order slips](https://archive.org/details/0803_Vista_Stock_Shots_New_York_Stock_Exchange_13_00_55_00?start=1788) | 29:48 | 15 |
| 87 | Video | [New office block, blue sky](https://archive.org/details/casjhsj_000080?start=2207) | 36:47 | 13, 14, 16 |
| 88 | Video | [Man jabbing his finger](https://archive.org/details/gov.archives.arc.657141?start=1125) | 18:45 | 5, 6, 7 |
| 89 | Video | [Green curve shooting up a scope](https://archive.org/details/0562_Vista_Stock_Shots_Fairchild_Semiconductor_Roll_F-11_13_31_25_00?start=854) | 14:14.50 | 15 |
| 90 | Video | [Woman looking up, alarmed](https://archive.org/details/gov.archives.arc.657141?start=289) | 4:49 | 7 |

**About the photos**

The user has #7, #9, #50 and #59 and adds them to `BROLL/` as B07, B09, B50 and B59. They aren’t in the repo, because it’s public. The first three are only 600 px wide, so keep them no larger than the shot tables say, and swap in bigger copies if the user sends them.

- **#7:** the eight founders, 1960, by Wayne Miller. It belongs to Magnum Photos and needs a licence. If it isn’t cleared, use #50.
- **#9 and #50:** Computer History Museum. Check the terms, or ask the museum for a larger file.
- **#59:** Moore and Noyce at Intel, 1970, from Wikipedia’s file page. Check its licence there.
- **#1, #10 and #27:** still pictures inside YouTube videos. Take a clean frame from the clip.

**Rights:** a lot of this footage is copyrighted or has unclear rights, including the TV interviews, the newsreels and the Firing Line clip. Check it before posting.

## 15. Fact check and sources

| Claim | What’s confirmed | Source |
| --- | --- | --- |
| Shockley, Nobel Prize, transistor | He shared the 1956 Nobel Prize with Bardeen and Brattain, and all three are credited with the transistor. “Helped invent” is right | [Transistor](https://en.wikipedia.org/wiki/Transistor) |
| Lie detector tests | He thought a secretary’s cut finger was a plot and ordered tests on everyone in the company | [Shockley’s lab](https://en.wikipedia.org/wiki/Shockley_Semiconductor_Laboratory) |
| All eight quit on the same day | 18 September 1957 | [Traitorous eight](https://en.wikipedia.org/wiki/Traitorous_eight) |
| “Shockley called them the Traitorous Eight” | **Disputed.** Several sources credit him, but this one says nobody knows who coined it. Kept at the user’s choice | [Traitorous eight](https://en.wikipedia.org/wiki/Traitorous_eight) |
| 35 companies said no | “35 in total, and all of them turned us down”, says Arthur Rock | [Computer History Museum interview](https://archive.computerhistory.org/resources/access/text/2012/05/102658253-05-01-acc.pdf) |
| 1.4 million dollars | A loan of 1.38 million dollars. Rock remembers 1.5 million | [Traitorous eight](https://en.wikipedia.org/wiki/Traitorous_eight) |
| Intel | Started by Noyce and Moore in 1968 | [Fairchild Semiconductor](https://en.wikipedia.org/wiki/Fairchild_Semiconductor) |
| AMD | Eight Fairchild engineers left together in 1969 and asked Jerry Sanders to run it | [Jerry Sanders](https://en.wikipedia.org/wiki/Jerry_Sanders_(businessman)) |
| Sequoia | Started in 1972 by Don Valentine, who ran sales at Fairchild | [Don Valentine](https://en.wikipedia.org/wiki/Don_Valentine) |
| 92 companies, 2.1 trillion dollars, Palantir | From a 2014 Endeavor study. It counts loose ties such as investors | [TechCrunch](https://techcrunch.com/2014/07/26/the-first-trillion-dollar-startup/) |
| PayPal backed by Sequoia | Partnered in 1999 | [Sequoia](https://www.sequoiacap.com/companies/paypal/) |
| Apple (hook) | Its first investor was a former Fairchild employee, and Sequoia invested in 1978. Not explained in the script | [TechCrunch](https://techcrunch.com/2014/07/26/the-first-trillion-dollar-startup/) |
| Handpicked all eight; treated staff like competitors; tried to steal credit; venture capital didn’t exist yet | **Not checked.** The user supplied these lines from their own source and asked for no fact check | User |
