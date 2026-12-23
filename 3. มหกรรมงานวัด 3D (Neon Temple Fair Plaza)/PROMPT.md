# 3. มหกรรมงานวัด 3D (Neon Temple Fair Plaza)

เดินเที่ยวงานวัด เล่นปาโป่ง สาวน้อยตกน้ำ และยิงปืนจุกน้ำปลา

## Prompt

```text
Create a complete, playable 3D walkable Thai Temple Fair ("งานวัด 3D") mini-game plaza in a single HTML file using Three.js (ES module CDN), procedural geometry, CanvasTextures, and Web Audio API (zero external assets).

Visuals & Atmosphere:
- Vibrant nighttime Thai temple fair courtyard with glowing colorful lighting, UnrealBloomPass, strings of triangular multicolored pennant flags (ธงราว) criss-crossing overhead, and a distant glowing golden Thai pagoda (เจดีย์) silhouette.
- Centerpiece landmark: A giant rotating neon Ferris Wheel (ชิงช้าสวรรค์) with animated rainbow LED light tubes cycling in Thai temple-fair patterns.
- 3 brightly lit wooden fairground stalls with Thai CanvasTexture banners ("ปาโป่ง 20 บาท", "สาวน้อยตกน้ำ", "ยิงปืนจุกน้ำปลา") and floating glowing marker rings in front of each stall.

Gameplay & 3 Playable Physics Mini-Games:
- Free-roam First-Person mode (WASD + Mouse) to walk around the fairground and press E at any stall to seamlessly zoom into that mini-game (ESC to exit back to plaza):
  1. ปาโป่ง (Balloon Dart Throw): Wall of swaying colorful balloons. Aim with mouse and hold/release click for throw power + arc physics; popping combos award bonus tickets.
  2. สาวน้อยตกน้ำ (Dunk Tank): A stylized procedural character sitting on a hinged seat above a glowing water tank. Hit the moving circular bullseye target with a thrown ball to trigger the trapdoor and drop them into a burst of 3D water splash particles.
  3. ยิงปืนจุกน้ำปลา (Cork Gun Gallery): 3 moving conveyor shelves with procedural dolls, cans, and plushies. Aim down sights and knock targets off the shelf with physics impulse.
- Progression: Earn Fair Tickets (ตั๋วงานวัด) across all 3 stalls to unlock virtual Thai fair prizes shown in your HUD trophy shelf (ตุ๊กตาหมี, ปลาทองในถุง, สายไหม).

Audio (Web Audio API):
- Toggleable upbeat procedural Thai temple-fair / Ramwong style synth rhythm loop, plus crisp balloon pops, water splash noise bursts, cork gun thwacks, and celebratory bell chimes.
```

## ภาพจากในเกม

<table>
<tr><td><img src="screenshots/1.jpg" alt="มหกรรมงานวัด 3D ภาพที่ 1"></td><td><img src="screenshots/2.jpg" alt="มหกรรมงานวัด 3D ภาพที่ 2"></td></tr>
<tr><td><img src="screenshots/3.jpg" alt="มหกรรมงานวัด 3D ภาพที่ 3"></td><td><img src="screenshots/4.jpg" alt="มหกรรมงานวัด 3D ภาพที่ 4"></td></tr>
</table>

เกมที่ได้: [index.html](index.html)
