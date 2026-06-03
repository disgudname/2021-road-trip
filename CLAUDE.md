# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## What this project is

A personal web viewer for the 2021 cross-country road trip (Charlottesville VA → Central Coast California and back, June 21–29, 2021). The second annual solo western road trip. Web-only — no Python viewer.

Home base: **104 Sunset Ave, Charlottesville, VA** (Pat's apartment at the time — different from later trips).

## Running the viewer

```
python -m http.server 8080
```

Then open `http://localhost:8080` in a browser. Must be served (not file://) for fetch() to work.

## Media files (126 total)

| Type | Count | Naming |
|---|---|---|
| Photos | 99 | `IMG_XXXX.JPG` (iPhone sequential roll) + 2 oddly named JPGs |
| Videos | 25 | `IMG_XXXX.MOV` (iPhone sequential roll) + 1 UUID mov |
| Screenshots | 2 | `IMG_0686.PNG`, `IMG_0707.PNG` |

Days: June 21–29, 2021 (9 days)

**This is iPhone media, not Android.** Filenames are sequential roll numbers (`IMG_0579` through `IMG_0708`, plus `IMG_28xx` series), NOT timestamps. You must read EXIF to get date/time.

## Special / oddly named files

| File | Notes |
|---|---|
| `64616477078__CF85B1C3-...fullsizerender.JPG` | June 23, iCloud full-size render — treat as a regular photo |
| `64671803644__FAEBF1D4-...JPG` | June 29, last file of the trip |
| `3A6CFD80-D0CA-4682-A5BB-8F3B76940E00.mov` | UUID-named MOV — no ffprobe timestamp; date unknown, use visual content to estimate |
| `IMG_0602(1).MOV` | Different video from `IMG_0602.mov` (19 MB vs 58 MB) — both are real, include both in catalog |
| `IMG_0623(1).JPG` | Different file from `IMG_0623.JPG` — same timestamp, both should be included |
| `IMG_0686.PNG` | Screenshot — has EXIF but no timezone offset; visually determine local time from content |
| `IMG_0707.PNG` | Screenshot — no EXIF DateTimeOriginal; estimate date from surrounding files |
| `IMG_0678.JPG`, `IMG_0683.JPG`, `IMG_0708.JPG` | No EXIF DateTimeOriginal — estimate from roll sequence position |

## Data files

| File | Purpose |
|---|---|
| `web_catalog.json` | 126 entries: filename, ISO timestamp, lat/lon, location, description, is_video |
| `day_by_day.json` | 9 day entries: label, summary, highlight filename, image list |
| `timeline_trip.json` | Extracted from full Google Maps history (Timeline.json from 2024 trip folder) — 81 GPS segments for June 21–29, 2021 |
| `thumbs/` | 90×68px JPEG thumbnails for the film strip (one per media file, named `<basename>.jpg`) |

The skeleton `web_catalog.json` was generated with EXIF extraction. Timestamps are populated where EXIF was available. **Review and correct them** — see timezone section below.

## Key architecture notes

Same viewer as 2020 — see that project for UI layout details. Title reads "2021 ROAD TRIP". localStorage key is `roadtrip2021_notes`.

**Timestamp format**: `web_catalog.json` uses ISO 8601 with timezone offset.

- iPhone photos have `OffsetTimeOriginal` in EXIF, so offsets are already embedded in most timestamps.
- iPhone MOV files store `creation_time` in UTC via ffprobe — offset must be inferred from GPS location at the time.
- A few files have timestamps without offsets (PNGs, some JPGs) — infer from neighboring files and GPS.

## Timezone offsets (inferred from EXIF — verify carefully)

| Date | Zone | Offset | Notes |
|---|---|---|---|
| 2021-06-21 | EDT | `-04:00` | Charlottesville departure |
| 2021-06-22 | EDT→CDT | `-04:00` or `-05:00` | Transition somewhere in TN/AR/OK |
| 2021-06-23 | CDT→MDT | `-05:00` or `-06:00` | Mix visible in EXIF; transitions through OK/NM |
| 2021-06-23–24 | MDT→MST | `-06:00` or `-07:00` | Into AZ/NV — phone may flip at state line |
| 2021-06-24–26 | PDT or MST | `-07:00` | Nevada + California |
| 2021-06-27 | CDT | `-05:00` | Return — phone back in CDT by TX/OK |
| 2021-06-28–29 | CDT→EDT | `-05:00` or `-04:00` | Transition back east; last photo on June 29 is `-04:00` |

**For MOV files**: subtract the UTC creation_time offset from the inferred local timezone to get local time. Cross-reference with nearby JPG timestamps.

## GPS / location

- iPhone photos: GPS embedded in EXIF — use `lat`/`lon` already populated in web_catalog.json.
- iPhone MOVs: no GPS in the file — infer location from timeline_trip.json segments or neighboring photos.
- Second camera series (IMG_2862–2909): separate iCloud roll, same phone. Some overlap in timestamp with IMG_0xxx shots — they were shot simultaneously/nearly.

## Route as reconstructed (from EXIF GPS samples)

- **Day 1 (June 21)**: Charlottesville departure (late evening; "day one was insane")
- **Day 2 (June 22)**: Overnight driving west — first videos show early AM CDT; photos in CDT by evening
- **Day 3 (June 23)**: New Mexico + AZ/NM border; large cluster of photos through the day
- **Day 4 (June 24)**: AZ/NM area morning → Nevada desert (37.5°N, -115.2°W ~ Rachel/Area 51 corridor) afternoon
- **Day 5 (June 25)**: Nevada → Bay Area (37.7°N, -121.8°W ≈ Livermore/East Bay) evening
- **Day 6 (June 26)**: Central Coast CA (35.4°N, -120.9°W ≈ SLO/Morro Bay area) — likely turnaround
- **Day 7 (June 27)**: Return — TX Panhandle (35.2°N, -100.8°W ≈ Shamrock/McLean on Route 66) by evening
- **Day 8 (June 28)**: Memphis area / TN (35.6°N, -89.05°W) — late-night drive MOVs
- **Day 9 (June 29)**: Final push to Charlottesville; last photo 11:53 PM EDT at home

## Thumbnail generation

Generate `thumbs/<basename>.jpg` at 90×68px for every media file:
- Photos/PNGs: resize with Pillow
- MOVs: extract a representative frame with ffmpeg, then resize

```bash
# Photos
python -c "
from PIL import Image; from pathlib import Path
for f in Path('.').glob('*.JPG'):
    img = Image.open(f); img.thumbnail((90,68)); img.save(f'thumbs/{f.stem}.jpg')
"

# Videos (extract frame at 1 second)
for f in *.MOV *.mov; do
  ffmpeg -ss 1 -i "$f" -vframes 1 -vf scale=90:68 "thumbs/${f%.*}.jpg" -y 2>/dev/null
done
```

## Workflow to fill in content

1. **Read each photo using the Read tool** (Claude can view images directly). For videos, extract a frame first with ffmpeg. Write a one-sentence description matching the 2020 catalog tone.
2. Update `web_catalog.json`: set `location`, `description`, `lat`/`lon` (use EXIF GPS where available), and verify `timestamp` timezone offset.
3. Update `day_by_day.json`: fill in day labels, summaries, pick a highlight per day.
4. Generate thumbnails into `thumbs/`.

**Caption style guide** (match 2020 catalog tone):
- One sentence, present tense, visual-first.
- Road/driving shots: note the road, direction, terrain, sky.
- Landmarks: name them if recognizable.
- Videos: describe the action or subject visible in the clip.
- Avoid generic filler. Be specific.

## EXIF verification workflow

See project memory for the full workflow, but the key rules:

1. **Trust EXIF GPS as ground truth for location** — cross-check longitude against state boundary values before accepting skeleton location labels.
2. **For MOV UTC timestamps** — subtract known timezone offset; cross-reference with GPS in `timeline_trip.json` and neighboring photos to confirm the offset.
3. **For photos without GPS** — use `timeline_trip.json` segments (filter by timestamp) to estimate position.
4. **State boundary longitude references**: TX/NM ≈ -103.05, NM/AZ ≈ -109.05, AZ/CA (Colorado River) ≈ -114.6, CA coast SLO area ≈ -120.7 to -121.0.

## Known issues to resolve in session

- `IMG_0602(1).MOV` filename has parentheses — verify it displays correctly in browser or rename.
- `IMG_0623(1).JPG` — same issue; same timestamp as `IMG_0623.JPG`, both should be cataloged.
- Files with no timestamp (`IMG_0678.JPG`, `IMG_0683.JPG`, `IMG_0708.JPG`, UUID `.mov`) — estimate from roll sequence and visual content.
- Day 2 videos are UTC — their "date" in the catalog sorts them to June 22 but local time may still be June 21 night. Verify and adjust day_by_day.json image lists accordingly.
