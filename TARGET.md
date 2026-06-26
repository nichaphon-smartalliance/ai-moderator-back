**✅ โครงการ AI Moderator สำหรับ Board Game (Werewolf, Dying Message, Insider)**

### 1. ภาพรวมโครงการ
สร้างระบบ AI Moderator อัตโนมัติสำหรับเล่นเกมสังคมแบบ Werewolf / One Night Ultimate Werewolf, Dying Message และ Insider โดยใช้ **Raspberry Pi 5 4GB** เป็นหลัก  
- ใช้กล้องจับใบหน้าและทิศทางการมองของผู้เล่น  
- ประกาศด้วยเสียงภาษาไทยล้วน (ทั้งแบบทางการและตลก)  
- ทำงานแบบเรียลไทม์บนโต๊ะเล่นเกม

### 2. ฮาร์ดแวร์ที่แนะนำ (งบรวมไม่เกิน 5,000 บาท)

**Raspberry Pi 5 4GB** (มีอยู่แล้ว)

**กล้องแนะนำ (เลือก 1):**
- **ตัวเลือกที่ดีที่สุด**: Raspberry Pi Camera Module 3 (Standard หรือ Wide Angle)  
  - ราคาประมาณ 1,200 - 1,600 บาท  
  - มี Autofocus, คุณภาพดีพอสำหรับจับหน้า 4-6 คน  
  - Wide Angle เหมาะกับโต๊ะมากกว่า

- **ตัวเลือกทางเลือก**: Arducam Camera Module 3 (IMX708) หรือ Arducam 16MP AF  
  - ราคาใกล้เคียงหรือถูกกว่าเล็กน้อย  
  - คุณภาพใกล้เคียงหรือดีกว่าในบางด้าน

**อุปกรณ์อื่น ๆ:**
- ลำโพง USB หรือ Bluetooth Speaker (ราคา 300-800 บาท)
- Ribbon Cable สำหรับ Pi 5 (ถ้ากล้องมาพร้อมสาย Zero ต้องเปลี่ยน)
- Power Supply 27W สำหรับ Pi 5
- ฐานยึดกล้อง + ไฟ Ring Light ขนาดเล็ก (optional แต่แนะนำ)
- MicroSD Card 64GB+ (A2)

**งบโดยประมาณรวม**: 2,500 - 4,500 บาท (ขึ้นอยู่กับกล้องและลำโพง)

### 3. ฟีเจอร์หลัก (Priority Order)

**Phase 1: MVP (ต้องทำก่อน)**
- ตรวจจับและระบุตัวผู้เล่น 4-8 คน (Face Recognition)
- ตรวจจับ "ใครกำลังพูด" หรือ "ใครยกมือ/ชี้"
- ประกาศเสียงภาษาไทย (TTS) แบบสุ่มระหว่างทางการ ↔ ตลก
- รองรับเกม Werewolf, Dying Message, Insider (กฎพื้นฐาน)
- Timer อัตโนมัติสำหรับ Night / Discussion Phase

**Phase 2: Enhanced**
- ตรวจจับอารมณ์เบื้องต้น (ยิ้ม, จริงจัง, ตกใจ)
- Voice Command (พูดคำสั่งภาษาไทยได้ เช่น “เริ่มเกม”, “โหวต”)
- ตรวจสถานะบอร์ดเบื้องต้น (เช่น ใครวางการ์ดอะไร)
- เสียงเอฟเฟกต์ + เพลงประกอบตามสถานการณ์
- บันทึกไฮไลต์อัตโนมัติ

**Phase 3: Advanced**
- กล้อง 2 ตัว (หน้า + มุมบนบอร์ด)
- Integration กับแอพมือถือสำหรับผู้เล่น
- Custom Voice (เสียง moderator เป็นตัวละครต่าง ๆ)

### 4. โครงสร้างซอฟต์แวร์ (สำหรับ Claude)

```markdown
/project-ai-moderator/
├── main.py                    # ตัวหลัก เรียลไทม์ loop
├── config.py                  # การตั้งค่าทั้งหมด
├── modules/
│   ├── face_recognition.py    # จับ + จำหน้า
│   ├── game_logic.py          # กฎเกมแต่ละเกม
│   ├── audio_manager.py       # TTS + Sound Effect
│   ├── state_manager.py       # จัดการสถานะเกม (Night, Day, Voting)
│   └── utils.py
├── known_faces/               # โฟลเดอร์เก็บรูปผู้เล่น
├── sounds/                    # ไฟล์เสียงเอฟเฟกต์
├── voices/                    # โมเดล TTS (Piper หรือ Coqui)
└── logs/                      # บันทึกเกม
```

### 5. เทคโนโลยีที่ใช้

- **OS**: Raspberry Pi OS (Bookworm)
- **หลัก**: Python 3.11+
- **Computer Vision**: MediaPipe + OpenCV + face_recognition หรือ InsightFace
- **TTS ภาษาไทย**: Piper TTS (offline, เร็ว) หรือ Coqui TTS + Thai model
- **Sound**: pygame + playsound
- **Game State**: Finite State Machine
- **Interface**: CLI + ปุ่มกดง่าย ๆ (หรือ Gradio Web UI สำหรับตั้งค่า)

### 6. ขั้นตอนการพัฒนา (ให้ Claude ทำทีละขั้น)

1. Setup Raspberry Pi + Camera + ทดสอบกล้อง
2. สร้าง Face Recognition Module (Train ใบหน้า)
3. สร้าง Audio Manager (TTS ไทย + เสียงตลก/ทางการ)
4. สร้าง Game Logic สำหรับ Werewolf ก่อน (แล้วค่อยขยาย)
5. รวมทุกอย่างใน Main Loop
6. เพิ่ม Dying Message และ Insider
7. Tuning Performance + Stability

### 7. ข้อควรระวังสำคัญ

- แสงสว่างสม่ำเสมอ (สำคัญมากสำหรับ Face Recognition)
- มุมกล้อง (แนะนำ Overhead หรือด้านหน้าโต๊ะตรงกลาง)
- Performance บน Pi 5 4GB → ใช้โมเดลเบา ๆ (MediaPipe Lite)
- Privacy: แจ้งผู้เล่นก่อนถ่ายหน้า
- Offline-first (ไม่พึ่ง internet ระหว่างเล่น)
