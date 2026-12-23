# 6. รถเมล์สาย 8 ซิ่งนรก (Line 8 Hell Bus: Fast & Furious Bangkok)

ขับรถเมล์สาย 8 ฝ่าลาดพร้าว รับผู้โดยสารให้ทันเวลา

## Prompt

```text
Create a complete, playable 3D comedy arcade bus driving game in a single HTML file using Three.js (ES module CDN), procedural geometry, CanvasTextures (load Google Font 'Kanit' before drawing Thai signage), and Web Audio API (zero external assets).

Theme: "รถเมล์สาย 8 ซิ่งนรก (Line 8 Hell Bus)" — chaotic high-speed Bangkok bus racing down a packed Lat Phrao Road.

Visuals & Atmosphere:
- Bright humid Bangkok afternoon with elevated concrete Skytrain/Monorail pillars running down the median, dense shophouses, overhead pedestrian bridges, and glowing Thai street signs ("แฮปปี้แลนด์", "ลาดพร้าว", "สะพานพุทธ", "ระวังรถเมล์").
- Player Bus: Detailed procedural Bangkok vintage bus (pink-and-white / cream-and-red livery) with a glowing front CanvasTexture route sign "สาย 8 แฮปปี้แลนด์ - สะพานพุทธ", exaggerated soft-spring suspension physics that leans/tilts violently during sharp turns, billowing black diesel exhaust particles from the rear pipe, and visible silhouettes of passengers swaying inside the open windows.
- Traffic: Procedural taxis, tuk-tuks, delivery motorcycles weaving in lanes, and slow cars.

Gameplay & Hilarious Mechanics:
- Controls: WASD / Arrows to drive, Spacebar to handbrake drift into bus stops, Shift for "เหยียบมิดไมล์" Turbo Diesel Boost (thick black smoke + camera FOV warp), H for loud multi-tone Airhorn (causes nearby AI cars to panic-swerve out of your lane).
- Loop: Pick up waiting commuters at highlighted Thai bus stops ("ป้ายรถเมล์") by braking or drifting cleanly inside the stop zone before the rush-hour timer runs out.
- Risk-Reward Twist: Driving aggressively builds a "ความมันส์ (Speed Combo)" multiplier, but sharp swerves drain the "แรงเกาะราวผู้โดยสาร (Passenger Grip)" meter — if it hits zero, comical warning callouts pop up ("เพลาๆ หน่อยพี่!", "เลยป้ายแล้ว!!").

Audio (Web Audio API):
- Roaring diesel engine oscillator, pneumatic air-brake hiss ("ฟี่!") on braking, metallic coin-cylinder clink ("กระบอกตั๋ว") when passengers board, and a loud Thai triple-tone bus horn.

UI / HUD:
- Bold Thai arcade HUD showing Speed (km/h), Fare Collected (บาท), Passenger Grip bar, Bus Stop distance radar, funny Thai status popups, and crisp Start / Game Over screens.
```

## ภาพจากในเกม

<table>
<tr><td><img src="screenshots/1.jpg" alt="รถเมล์สาย 8 ซิ่งนรก ภาพที่ 1"></td><td><img src="screenshots/2.jpg" alt="รถเมล์สาย 8 ซิ่งนรก ภาพที่ 2"></td></tr>
<tr><td><img src="screenshots/3.jpg" alt="รถเมล์สาย 8 ซิ่งนรก ภาพที่ 3"></td><td><img src="screenshots/4.jpg" alt="รถเมล์สาย 8 ซิ่งนรก ภาพที่ 4"></td></tr>
</table>

เกมที่ได้: [index.html](index.html)
