---
name: geographic-documentary-ms-skill-v12
description: Geographic Documentary MS Skill V12 — vertical geographic documentary on the REAL map. Actual boundary/coordinate data (geoBoundaries/BBS GeoJSON, CC BY credited), terrain/satellite-style shading with relief shadow, smooth camera fly (pan+zoom) between actual locations, district/place highlight + pin + pulse on the naming word, polaroid photo card of the famous item, counter + place-name heading only, no subtitle, no brand, small AI tag corner, lite cream surround. NEVER flat 2D cartoon map, never imagined geography (Shahin, 19 Dec 2026 17:28 SGT). Two routes — code render now, Muse Video 2 prompt route when access opens. Use for district/place identity lists, river journeys, route/region documentaries.
---

# Geographic Documentary MS Skill V12

## Quick start
- **Inputs:** topic, verified place list (name, actual lat/lon, famous item/fact with source), approved Bengali script, voice.
- **Output:** 1080×1920 vertical MP4, 30 fps, real-map camera fly, heading ≥88px + counter, no subtitle/brand, AI tag corner, map credit small bottom.
- **Example:** `examples/geographic-documentary-ms-skill-v12-example-20s.mp4` (18.3s, 64-district intro colour-fill → Rajshahi/Sylhet/Khulna camera fly, highlight+pin+polaroid).
- **Gates:** topic → script → place/element list → render → frame-check → show → upload only with permission.

## 1. Purpose & scope
Geography told on the actual map: the viewer sees where each place really is, how far, what shape, what it is known for. Solves flat/imagined maps that teach wrong geography and look cheap.
- **In scope:** district/division identity lists, river journeys (source→sea), routes between real places, region/heritage/food geography, border/coast/island explainers.
- **Out of scope:** flat 2D cartoon maps (banned), invented boundaries/routes, non-geographic explainers (V9/V10/V11), Islamic subtitle-routed topics (channel rule wins).

## 2. Fixed vs variable
| Fixed every run | Variable per topic |
|---|---|
| **Real geography only:** actual boundary polygons + actual lat/lon from a credited open source (geoBoundaries ADM2/ADM3, BBS/OCHA, CC BY 3.0 IGO; Natural Earth public domain for country outline). Credit small on screen + caption. Never draw a map from imagination, never move a place | Country/region, dataset level |
| Terrain/satellite look: green-brown terrain shading, relief drop-shadow, rivers drawn on real courses, sea tinted; lite cream surround. Not flat colour blocks as the final look (colour-fill only as intro reveal) | Terrain palette within natural family |
| **Camera fly:** smoothstep pan+zoom between actual locations, slow push-in per scene, no cuts/jumps; labels/heading never cover the highlighted place | Camera path, zoom level per place |
| Per place: counter pill (০১/৬৪) + place-name heading ≥88px top, district/area highlight fades in on naming word, pin drops + pulse rings at actual coordinates, polaroid photo card (real subject photo, caption) slides/rotates in after pin | Place order, photo per place |
| Intro: districts colour-fill one by one over terrain, then fade to terrain map | Intro length |
| No subtitle, no brand/page text, small "AI" tag one corner, map credit bottom small | — |
| Voice-matched: spoken place = highlighted place + its photo; one place at a time; previous highlight out before next | Script lines |
| Approval gates; frame/motion-strip check before showing | — |

## 3. Steps
1. **Verify places/facts** from trusted sources; get actual coordinates; unverifiable = leave out.
2. **Script + place table** (counter / place / lat-lon / line / photo / naming word). Gate: Shahin approves.
3. **Map data:** download GeoJSON boundary (geoBoundaries/BBS), project lon/lat→pixels, build terrain layer (shading, relief shadow, rivers, sea), district highlight layers, colour-fill stages.
4. **Voice + timing** per line (Bengali TTS), durations measured, silencedetect check.
5. **Camera storyboard:** keyframe (centre lon/lat + view width) per scene; smoothstep interpolation ≥2s between places; push-in 5% per scene.
6. **Render** PIL/FFmpeg 30 fps: crop terrain by camera box each frame, highlight+pin+pulse+polaroid timed to naming word, heading/counter/AI/credit overlay. Mux voice + soft music half volume, loudnorm I=-16 TP=-1.5.
7. **Frame-check:** motion strip fps=1 — camera moving smoothly, highlight on correct district, pin at real location, heading readable, no black crop edges, no subtitle/brand. Fix broken frames only, versioned filename.
8. **Show; upload only with permission.** Thumbnail with video, AI label, caption with map credit + source.

## 4. Muse Video 2 route (when Shahin's access/limit opens)
Code render cannot do true 3D terrain flyover, presenter walking on map, or photoreal satellite motion. When Muse Video 2 access is confirmed, generate per scene with this direction, then edit with heading/counter/credit overlay + voice:
```
Scene: aerial geographic documentary, real [country/region] terrain from above, satellite
greenery, rivers visible, camera flies smoothly from [place A lat/lon] to [place B lat/lon],
slow push-in, [district] boundary glows orange, location pin drops, soft daylight, lite
cream edges, no text, no watermark, vertical 9:16, photorealistic map documentary.
```
Verify generated geography against real map before use — AI video can distort boundaries; wrong shape/position = regenerate or fall back to code render. Never present AI-distorted geography as real.

## 5. Do's & Don'ts
**Do:** real data + credit; camera fly smooth; highlight/pin at actual location on naming word; polaroid of exact subject; counter+heading big; lite surround; one place at a time.
**Don't:** flat 2D cartoon map; imagined/moved geography; static map with cards popping; subtitle/brand; labels covering highlighted place; black crop edges; copy reference photos/text/branding; upload without permission.

## 6. No guessing / limitations (plain)
- Code demo terrain is shaded relief style, not true satellite imagery or 3D flyover; polaroid in example uses map crop — production uses real subject photos (stock/generated exact subject).
- Boundary data is generalised open data, not survey/legal grade; reference year per dataset (BBS 2020 via geoBoundaries).
- Exact reference font/easing/music unknown — defaults Baloo Da 2, smoothstep, soft copyright-free music.
- Muse Video 2 access for Shahin not yet confirmed (weekly video limit ended 19 Dec 2026); test only when he says.

## Prompt template
```
Topic: <geographic documentary> | Channel: <page> | Places: <counter, name, lat/lon, famous item, source>
Script lines + naming word per place: <...>
Style: Geographic Documentary MS Skill V12 — real boundary data credited, terrain shading,
camera fly pan+zoom between actual locations, highlight+pin+pulse on naming word, polaroid
photo card, counter+heading only, no subtitle/brand, AI corner, lite cream surround.
Route: code render now / Muse Video 2 when access opens (verify geography).
Gates: script → places/elements → render → frame-check → show → upload permission.
```

## Checklist
- [ ] Places/facts/coords verified; map dataset + licence noted, credit on screen
- [ ] Script + place table approved
- [ ] Terrain look, relief, rivers, sea; no flat cartoon map
- [ ] Camera fly smooth between actual locations, push-in, no jumps/black edges
- [ ] Highlight+pin at real location on naming word; polaroid exact subject
- [ ] Heading ≥88px + counter; no subtitle/brand; AI tag corner
- [ ] Motion strip frame-check passed; shown to Shahin; upload only with permission
