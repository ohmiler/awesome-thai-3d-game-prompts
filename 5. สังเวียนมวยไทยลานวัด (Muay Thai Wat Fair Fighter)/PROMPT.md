# 5. สังเวียนมวยไทยลานวัด (Muay Thai Wat Fair Fighter)

ชกมวยไทย 3 ยกกับ AI บนเวทีงานวัด

## Prompt

```text
Create a complete, playable 3D Muay Thai arcade fighting game in a single HTML file using Three.js (ES module CDN), procedural articulated characters, CanvasTextures, and Web Audio API (zero external assets).

Theme: "สังเวียนมวยไทยลานวัด (Muay Thai Ring Fighter)" — fast-paced 3D combat set in an outdoor Thai temple fair boxing ring at night.

Visuals & Atmosphere:
- Elevated 3D boxing ring with taut red/white/blue ropes, corner posts, canvas mat painted with a procedural Thai ring logo (CanvasTexture), overhead truss spotlights with soft glow, wooden bleachers, hanging temple fair flags, and warm night atmosphere.
- Procedural Articulated Fighters: Two stylized 3D Muay Thai boxers built from articulated hierarchical limb joints (head, torso, upper/lower arms, gloves, upper/lower legs, shins) wearing traditional satin Muay Thai shorts (red vs blue corner), hand wraps, Mongkhon (มงคล) headband during intro, and Pra Jiad (ประเจียด) armbands.
- Dynamic combat camera that smoothly tracks both fighters, zooms slightly on heavy impacts, and applies hit-stop + camera shake + spark/sweat particle bursts on clean hits.

Gameplay & Combat Mechanics:
- Controls: A/D to step forward/back, W to hold High Guard (block), J = Jab/Cross combo, K = Roundhouse Kick (เตะลำตัว/ก้านคอ), U = Elbow Slash (ฟันศอกระยะประชิด), I = Flying/Clinch Knee (แทงเข่า), Space = Teep / Push Kick (ถีบสกัดระยะ).
- Skill Depth: Stamina management, Perfect Guard / Counter-Punch window (blocking right before impact flashes gold and opens a counter-attack bonus), and a smart AI opponent that reads distance, guards, and mixes kicks with punches.
- 3 Rounds match structure with KO / Knockdown physics animation.

Audio (Web Audio API):
- Synthesized traditional Thai Muay Thai ring rhythm (Pi Java oboe-like reed lead + Klong Khaek drums + Ching metallic cymbal ticks) that speeds up during the final 20 seconds of a round; crisp leather glove thuds, heavy kick impacts, bell ding (เป๊ง!), and synthesized crowd roar on knockdowns.

UI / HUD:
- Classic Muay Thai broadcast HUD with Red Corner (มุมแดง) vs Blue Corner (มุมน้ำเงิน) health & stamina bars, round indicator (ยกที่ 1-3), Thai move callouts ("ถีบ!", "ฟันศอก!", "เคาท์เตอร์!"), and a clear controls legend.
```

## ภาพจากในเกม

<table>
<tr><td><img src="screenshots/1.jpg" alt="สังเวียนมวยไทยลานวัด ภาพที่ 1"></td><td><img src="screenshots/2.jpg" alt="สังเวียนมวยไทยลานวัด ภาพที่ 2"></td></tr>
<tr><td><img src="screenshots/3.jpg" alt="สังเวียนมวยไทยลานวัด ภาพที่ 3"></td><td><img src="screenshots/4.jpg" alt="สังเวียนมวยไทยลานวัด ภาพที่ 4"></td></tr>
</table>

เกมที่ได้: [index.html](index.html)
