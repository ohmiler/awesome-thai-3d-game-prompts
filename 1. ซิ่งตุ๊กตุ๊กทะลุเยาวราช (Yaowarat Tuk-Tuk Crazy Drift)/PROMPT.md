# 1. ซิ่งตุ๊กตุ๊กทะลุเยาวราช (Yaowarat Tuk-Tuk Crazy Drift)

ขับตุ๊กตุ๊กดริฟต์รับส่งผู้โดยสารกลางเยาวราชยามค่ำคืน

## Prompt

```text
Create a complete, playable 3D browser game in a single HTML file using Three.js (via ES module CDN), procedural geometry, procedural CanvasTextures, and Web Audio API (zero external assets).

Theme: "Yaowarat Tuk-Tuk Crazy Drift" — an arcade nighttime driving & passenger delivery game set on Bangkok's iconic Yaowarat Road (Chinatown).

Visuals & Atmosphere:
- Nighttime urban scene with dark indigo sky, exponential fog, and Three.js UnrealBloomPass for glowing neon lights.
- Multi-lane wet asphalt road with subtle specular reflections, crosswalks, and sidewalks lined with Thai shophouses and glowing street-food carts (orange umbrella, warm lantern glow).
- Dense vertical & overhanging glowing neon billboards generated via CanvasTexture with real Thai & Chinese street text (e.g., "เยาวราช", "ก๋วยจั๊บ", "หูฉลาม", "ร้านทอง", "ผัดไทย", "บะหมี่เกี๊ยว") in bright magenta, cyan, gold, and red.
- Player vehicle: Iconic Thai 3-wheeled Tuk-Tuk built procedurally (curved blue/yellow/red body, open passenger cabin, roof canopy, twin glowing headlights, brake lights, handlebars, spinning wheels, exhaust smoke particles, and chassis lean/tilt physics when drifting).
- AI Traffic: Procedural red-and-cream Bangkok city buses (รถเมล์ครีมแดง), taxis (pink/yellow-green), and parked food carts.

Gameplay & Controls:
- Controls: WASD / Arrow Keys to drive, Spacebar to drift/handbrake (charges a "ซิ่งทะลุไมล์" Nitro Boost meter), Shift to trigger blue exhaust flame boost, H for Tuk-Tuk horn.
- Loop: Pick up glowing tourists/passengers on the sidewalk and race to highlighted drop-off zones (e.g., "วงเวียนโอเดียน", "ตลาดเก่า", "สำเพ็ง") before the countdown timer hits zero.
- Scoring: Fare in THB (บาท) + Near-Miss drift combo multiplier + Speed bonuses.

Audio (Web Audio API):
- Synthesized sputtering 2-stroke Tuk-Tuk engine rumble whose pitch scales with RPM, drift tire screech (filtered noise), double-beep horn, and cash-register chime on drop-off.

UI / HUD:
- Thai/English arcade HUD with speedometer (km/h), fare earned (บาท), countdown timer, boost bar, directional arrow pointing to next destination, and crisp Start / Game Over screens.
```

## ภาพจากในเกม

<table>
<tr><td><img src="screenshots/1.jpg" alt="ซิ่งตุ๊กตุ๊กทะลุเยาวราช ภาพที่ 1"></td><td><img src="screenshots/2.jpg" alt="ซิ่งตุ๊กตุ๊กทะลุเยาวราช ภาพที่ 2"></td></tr>
<tr><td><img src="screenshots/3.jpg" alt="ซิ่งตุ๊กตุ๊กทะลุเยาวราช ภาพที่ 3"></td><td><img src="screenshots/4.jpg" alt="ซิ่งตุ๊กตุ๊กทะลุเยาวราช ภาพที่ 4"></td></tr>
</table>

เกมที่ได้: [index.html](index.html)
