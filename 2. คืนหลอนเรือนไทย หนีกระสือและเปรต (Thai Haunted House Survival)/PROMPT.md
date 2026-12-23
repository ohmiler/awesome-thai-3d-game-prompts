# 2. คืนหลอนเรือนไทย: หนีกระสือและเปรต (Thai Haunted House Survival)

หนีกระสือและเปรต ตามหาผ้ายันต์ 5 ผืนรอบเรือนไทย

## Prompt

```text
Create a complete, playable 3D first-person survival horror game in a single HTML file using Three.js (ES module CDN), procedural geometry, CanvasTextures, and Web Audio API (zero external assets).

Theme: "คืนหลอนเรือนไทย (Thai Haunted House)" — survive a moonlit night in a rural Thai village haunted by legendary Thai ghosts: Krasue (กระสือ) and Pret (เปรต).

Visuals & Atmosphere:
- Pitch-black moonlit night with heavy dark-blue FogExp2, flickering pale moon, and firefly particles.
- Player holds a realistic flickering flashlight (SpotLight attached to camera with slight sway while walking).
- Environment: A large traditional elevated Thai teak wooden house (เรือนไทยใต้ถุนสูง) with steep gabled roofs (จั่ว), wooden pillars, stairs, and dark under-house crawlspace; surrounded by dense procedural banana trees (ดงกล้วย), bamboo fences, a creepy wooden spirit house (ศาลพระภูมิ) lit by glowing red candles and rising incense smoke particles, and a village well.
- Procedural Ghosts:
  1. Krasue (กระสือ): Floating pale stylized head with long dark hair and glowing pulsating green/red spectral organs trailing beneath, emitting an eerie PointLight and floating particle embers. She patrols and chases the player when spotted.
  2. Pret (เปรต): Towering, ultra-tall elongated dark silhouette looming above the distant treeline that periodically appears in lightning flashes, emitting a chilling whistle.

Gameplay & Controls:
- Pointer Lock FPS controls: WASD to move, Shift to sprint (with stamina bar), F to toggle flashlight (turning it off reduces Krasue detection range), E to interact/collect.
- Objective: Locate and collect 5 glowing golden Thai sacred talismans ("ผ้ายันต์" generated with intricate geometric Yant patterns on CanvasTexture) hidden around the house, banana grove, and well, then bring them to the Spirit House altar to banish the ghosts and win.
- Tension mechanics: Dynamic heartbeat sound & red vignette intensifies as Krasue gets closer; hiding under the elevated house with flashlight off helps break line-of-sight.

Audio (Web Audio API):
- Procedural rural Thai night ambience (crickets, distant frogs), wooden creaking footsteps, eerie high-pitched Pret whistling (oscillator with slow vibrato), low resonant drone when Krasue approaches, heartbeat thump, and jump-scare chord on capture.

UI / HUD:
- Minimalist Thai horror HUD showing talismans collected (ผ้ายันต์ 0/5), flashlight battery/stamina bar, subtle Thai objective prompts, and atmospheric Start / Victory / Game Over screens.
```

## ภาพจากในเกม

<table>
<tr><td><img src="screenshots/1.jpg" alt="คืนหลอนเรือนไทย: หนีกระสือและเปรต ภาพที่ 1"></td><td><img src="screenshots/2.jpg" alt="คืนหลอนเรือนไทย: หนีกระสือและเปรต ภาพที่ 2"></td></tr>
<tr><td><img src="screenshots/3.jpg" alt="คืนหลอนเรือนไทย: หนีกระสือและเปรต ภาพที่ 3"></td><td><img src="screenshots/4.jpg" alt="คืนหลอนเรือนไทย: หนีกระสือและเปรต ภาพที่ 4"></td></tr>
</table>

เกมที่ได้: [index.html](index.html)
