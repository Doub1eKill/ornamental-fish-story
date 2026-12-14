# Prompt สำหรับ Claude Code — แก้ตาม Review จาก Claude Design

```
บทบาท: Senior Frontend Developer (React + TS + GSAP ScrollTrigger) ตอบเป็นภาษาไทย

## บริบท
โปรเจกต์นี้ (C:\Fish) คือเว็บ "การเลี้ยงปลาสวยงาม" deploy บน GitHub Pages
Claude Design รีวิวแล้วส่ง screenshot ไว้ที่ "Claude outputs/":
- desktop-anatomy-exit.jpg — ตอนออกจากฉาก 03
- desktop-section-seams.jpg — รอยต่อระหว่างฉาก 05→08 บน desktop
- mobile-issues.jpg — มือถือ 4 จอ (ฉาก 01, 03, 07, 06)
เปิดดูภาพทั้ง 3 ก่อนเริ่ม แล้วเทียบกับโค้ดปัจจุบัน

## ปัญหาที่ต้องแก้ (เรียงตามความสำคัญ)

### P1 — ข้อความอ่านไม่ออก / โดนทับ
1. ฉาก 01 มือถือ: หัวข้อ "การเลี้ยงปลาสวยงาม" สีขาวอยู่บนท้องฟ้าสีอ่อน → เพิ่ม gradient มืดด้านบน (--overlay-top ใน tokens) เฉพาะช่วงข้อความ ให้ contrast ≥ 4.5:1
2. ฉาก 07 มือถือ: รายการ "หลักเกณฑ์ทั่วไป" 6 ข้อทับภาพไม้น้ำลายเยอะ → วางในแผงพื้นทึบโปร่ง (เช่น rgba ของ --depth-4 ~0.78 + backdrop-filter blur) หรือ gradient เข้มรองข้อความ
3. Scene indicator (ตัวนับ "0X / 09" มุมขวาบน) ทับเนื้อหาหลายฉาก (ข้อความเกริ่นฉาก 06 มือถือ, หัวการ์ด, label "ปาก" ฉาก 03)
   → กันพื้นที่ด้านบน: เพิ่ม padding-top ของเนื้อหาให้พ้น indicator (ใช้ CSS variable ความสูง indicator)
   และ/หรือ ย่อ indicator เหลือแค่ตัวเลขบนมือถือ · ห้ามมี label/ข้อความอยู่ใต้ indicator

### P2 — ฉาก 03 อวัยวะปลา
4. ตอนปล่อย pin ป้ายทั้ง 9 จุด (และเส้น/จุด) ค้างแล้วเลื่อนขึ้นไปพร้อมปลา → ให้ label+leader+dot ทั้งหมด fade out ช่วงท้าย timeline (~0.96–1.0)
   หรือ fade เมื่อ section เริ่มออกจอ · ต้องยังเห็นครบ 9 จุดที่จุด snap 1.0 ไม่ได้ ⇒ ปรับ snap ของ seq-2-anatomy ใน src/data/sequences.ts
   เป็น [0, 0.48, 0.76, 0.95] ให้ตรงกับจังหวะที่ครบ 9 จุดก่อนเริ่ม fade (snap ต้องตรงกับ timeline เสมอ)
5. มือถือ: ปลาเล็กมาก (ใช้ ~1/4 จอ) ด้านล่างว่าง → ตาม safe area ใน design/sequences/SEQ-2-anatomy.md:
   ปลากว้าง ~90% ของจอ อยู่ช่วง y 38–62% · chip label อยู่ y 66–80% · พิจารณาเปลี่ยน fit มือถือของ seq-2 เป็น cover + focal ที่ตัวปลา
   หรือ scale overlay+canvas ให้ใหญ่ขึ้น — overlay SVG ต้องตรงกับเฟรมเสมอ (ใช้ fitRect เดิม)

### P3 — รอยต่อระหว่างฉาก (desktop + mobile)
6. เห็นขอบฉากเป็นแถบสีตัดกันชัด (05/06, 06/07, 07/08 และ 03/04) → ทำให้ "ดำดิ่งต่อเนื่อง":
   - พื้นของแต่ละ section โปร่ง แล้วให้ <OceanBackdrop> (fixed) เป็นสีน้ำต่อเนื่องที่ไล่ตาม depth
   - หรือใส่ gradient fade บน/ล่างของ section (mask-image / ::before ::after สูง ~20vh) ไล่เข้าสีของฉากถัดไป
7. ภาพในฉาก (ภาพพืชน้ำ 06, ตู้ปลา 07) โผล่แบบโดนตัดตรงรอยต่อ → ให้ fade/scale เข้าเมื่อเข้าจอ (reveal ที่มีอยู่) และขอบภาพมี mask ไล่จาง
8. ระวัง: อย่าทำให้ pin/scrub เดิมเพี้ยน และ backdropMotion crossfade ใน src/lib/motion.ts ยังทำงาน

### P4 — ฉาก 06 ภาพพืชน้ำบนมือถือ
9. ป้าย "ระดับผิวน้ำ" ทับเลข 1 และเลข 2 เล็กมาก → ป้ายระดับผิวน้ำย้ายไปขอบขวาของเส้น หรือซ่อนบนมือถือ (คำอธิบายอยู่ในการ์ดด้านล่างแล้ว)
   ตัวเลข 1–4 ขนาดอย่างน้อย 28px มีขอบ/เงา เห็นชัดบนภาพ และไม่ทับกัน

## ข้อห้าม / ของเดิมที่ต้องรักษา
- path ไฟล์ใน public/ ต้องใช้ ${BASE} จาก src/lib/asset.ts (GitHub Pages อยู่ใต้ /<repo>/) ห้ามเขียน "/images/..." ตรงๆ
- ห้ามเรียก getTotalLength()/getBBox() กับ SVG ที่อาจถูกซ่อน (display:none) — เคยทำให้ทั้งเว็บว่างบนมือถือ
- scroll assist (src/lib/scrollAssist.ts) และค่า snap ใน sequences.ts / TropicalScene.tsx ต้องตรงกับ timeline หลังแก้
- prefers-reduced-motion: ทุกอย่างต้องอ่านได้และไม่ทับกันแม้ไม่มี animation
- ข้อความเนื้อหาห้ามเปลี่ยน (src/data/scenes.ts มาจาก PDF)

## วิธีทำงาน
1. ดู screenshot 3 ภาพ + อ่านโค้ดที่เกี่ยวข้อง แล้วเสนอแผนสั้นๆ ต่อข้อ (ไฟล์ที่จะแก้) — รอฉันยืนยัน
2. แก้ทีละกลุ่ม P1 → P4
3. ตรวจด้วยตา: ถ่าย screenshot ของจุดเดียวกับในรีวิว ที่ 1440×900 และ 390×844 (Playwright หรือ dev server)
   ก่อน/หลังแก้ เทียบให้ฉันดู · เช็ก console ไม่มี error
4. รัน npm run build ให้ผ่าน
5. commit (ข้อความสรุปสิ่งที่แก้) แต่ไม่ต้อง push — ฉันจะดับเบิลคลิก push-to-github.bat เอง
```
