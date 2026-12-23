# 7. ครัวผัดกะเพราไฟลุก (Pad Kaprao Chaos: Wok on Fire)

ผัดกะเพราเสิร์ฟลูกค้าช่วงเที่ยง ระวังกระทะไฟลุก

## Prompt

```text
Create a complete, playable 3D isometric frantic cooking game (Overcooked-style) in a single HTML file using Three.js (ES module CDN), procedural geometry, CanvasTextures (load Google Font 'Kanit' for Thai order tickets & signage), and Web Audio API (zero external assets).

Theme: "ครัวผัดกะเพราไฟลุก (Pad Kaprao Overcooked Chaos)" — manage a chaotic Thai street-side made-to-order kitchen ("ร้านตามสั่งป้าแจ่ม") during lunch rush.

Visuals & Atmosphere:
- Crisp isometric 3D diorama of an open-air Thai street restaurant: stainless steel prep counters, high-pressure jet wok stove ("เตาฟู่"), rice cooker, egg frying pan, ingredient crates (pork, crispy pork, chili, holy basil, forbidden yardlong beans), plate stack, fire extinguisher, and red plastic stools where customers wait.
- Floating overhead Thai vinyl sign ("ตามสั่ง 50 บาท - กะเพราแท้ไม่ใส่ถั่ว") and colorful floating order tickets above waiting customers.
- Stylized procedural 3D chef wearing an apron and headband who dashes around the kitchen carrying ingredients, a smoking wok, or plated dishes.

Gameplay & Comedy Mechanics:
- Controls: WASD / Arrows to move chef, Spacebar to pick up / drop / serve, E (hold or tap rapidly) to chop ingredients or toss the fiery wok, Shift to dash.
- Cooking Flow: Grab meat + chili + basil -> toss into the jet wok (massive 3D orange flame particles shoot up!) -> optionally fry a sunny-side-up egg ("ไข่ดาวไม่สุก") -> scoop steamed rice + wok mix onto plate -> deliver to the matching customer.
- Thai Chaos Twists:
  1. Chili Cough Cloud ("ควันพริกจามทั้งร้าน"): Over-stirring spicy orders releases a billowing spicy particle cloud that makes nearby customers sneeze and slows movement briefly.
  2. Wok Fire: Leaving the wok unattended too long ignites a fire — grab the extinguisher before the kitchen burns down.
  3. Picky Orders: Customers shout funny Thai demands like "ไม่ใส่ถั่วฝักยาว!!", "ไข่ดาวกรอบๆ!", "เผ็ดนรก!" — accidentally adding green beans triggers an instant angry customer reaction.

Audio (Web Audio API):
- High-pressure jet gas stove roar ("ฟู่!"), continuous sizzling frying noise, rhythmic metallic spatula-on-wok clanging ("เคร้งๆ"), comedic synthesized sneeze sound, cash ding, and fire alarm beep.

UI / HUD:
- Top bar showing active Thai order cards with patience timers, daily revenue (บาท), combo streak, funny chef callouts, and 3-minute lunch rush shift summary screen.
```

## ภาพจากในเกม

<table>
<tr><td><img src="screenshots/1.jpg" alt="ครัวผัดกะเพราไฟลุก ภาพที่ 1"></td><td><img src="screenshots/2.jpg" alt="ครัวผัดกะเพราไฟลุก ภาพที่ 2"></td></tr>
<tr><td><img src="screenshots/3.jpg" alt="ครัวผัดกะเพราไฟลุก ภาพที่ 3"></td><td><img src="screenshots/4.jpg" alt="ครัวผัดกะเพราไฟลุก ภาพที่ 4"></td></tr>
</table>

เกมที่ได้: [index.html](index.html)
