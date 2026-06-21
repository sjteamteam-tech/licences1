# Supabase Schema — ระบบใบประกอบวิชาชีพ HR โรงพยาบาลค้อวัง

---

## ชื่อตาราง: `professional_licenses`

---

## Columns

| # | Column Name       | Data Type    | Constraints                        | คำอธิบาย                                      |
|---|-------------------|--------------|------------------------------------|-----------------------------------------------|
| 1 | `id`              | `uuid`       | PRIMARY KEY, DEFAULT gen_random_uuid() | รหัสเฉพาะแต่ละรายการ                       |
| 2 | `full_name`       | `text`       | NOT NULL                           | ชื่อ-นามสกุลบุคลากร                           |
| 3 | `profession_type` | `text`       | NOT NULL                           | ประเภทวิชาชีพ (แพทย์, พยาบาล ฯลฯ)            |
| 4 | `license_number`  | `text`       | NOT NULL, UNIQUE                   | เลขที่ใบประกอบวิชาชีพ                         |
| 5 | `expiry_date`     | `date`       | NOT NULL                           | วันหมดอายุของใบประกอบ                         |
| 6 | `image_url`       | `text`       | NULLABLE                           | URL ภาพจาก Supabase Storage                   |
| 7 | `status`          | `text`       | NOT NULL, DEFAULT 'active'         | สถานะ: `active` / `expired` / `suspended`    |
| 8 | `notes`           | `text`       | NULLABLE                           | หมายเหตุเพิ่มเติม                             |
| 9 | `created_by`      | `text`       | NULLABLE                           | ชื่อเจ้าหน้าที่ที่บันทึกข้อมูล               |
|10 | `created_at`      | `timestamptz`| DEFAULT now()                      | วันเวลาที่บันทึกข้อมูล                        |
|11 | `updated_at`      | `timestamptz`| DEFAULT now()                      | วันเวลาที่แก้ไขล่าสุด                         |

---

## SQL สร้างตาราง (วาง SQL Editor ใน Supabase ได้เลย)

```sql
-- สร้างตาราง
CREATE TABLE professional_licenses (
  id              uuid          PRIMARY KEY DEFAULT gen_random_uuid(),
  full_name       text          NOT NULL,
  profession_type text          NOT NULL,
  license_number  text          NOT NULL UNIQUE,
  expiry_date     date          NOT NULL,
  image_url       text,
  status          text          NOT NULL DEFAULT 'active'
                                CHECK (status IN ('active', 'expired', 'suspended')),
  notes           text,
  created_by      text,
  created_at      timestamptz   NOT NULL DEFAULT now(),
  updated_at      timestamptz   NOT NULL DEFAULT now()
);

-- Auto-update updated_at เมื่อมีการแก้ไขข้อมูล
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_updated_at
BEFORE UPDATE ON professional_licenses
FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Index เพิ่มความเร็วการค้นหาตามวันหมดอายุ
CREATE INDEX idx_expiry_date ON professional_licenses (expiry_date);

-- Index ค้นหาตามประเภทวิชาชีพ
CREATE INDEX idx_profession_type ON professional_licenses (profession_type);
```

---

## Supabase Storage (สำหรับไฟล์ภาพ)

```sql
-- สร้าง bucket เก็บภาพใบประกอบ (ทำใน Supabase Dashboard > Storage)
-- Bucket name: license-images
-- Public: false (ใช้ Signed URL แทน เพื่อความปลอดภัย)
```

**โครงสร้างโฟลเดอร์ใน bucket:**
```
license-images/
  └── {license_number}/
        └── license.jpg
```

---

## ข้อมูลตัวอย่าง 5 แถว

```sql
INSERT INTO professional_licenses
  (full_name, profession_type, license_number, expiry_date, image_url, status, created_by)
VALUES
  ('นางสาวสมใจ ใจดี',        'พยาบาลวิชาชีพ',      'น.01-23456',  '2024-06-05', NULL,  'expired',  'เจ้าหน้าที่ HR'),
  ('นายวิทยา ศรีสุข',        'แพทย์',               'ว.00-98765',  '2026-08-10', NULL,  'active',   'เจ้าหน้าที่ HR'),
  ('นางเพ็ญพักตร์ พูลทรัพย์', 'เภสัชกร',             'ภ.03-11223',  '2027-01-20', NULL,  'active',   'เจ้าหน้าที่ HR'),
  ('นายประสิทธิ์ มั่นคง',    'นักกายภาพบำบัด',      'กภ.05-55667', '2026-09-15', NULL,  'active',   'เจ้าหน้าที่ HR'),
  ('นางสาวรัตนา ดวงจิตร',    'นักเทคนิคการแพทย์',   'นท.04-44112', '2026-06-18', NULL,  'expired',  'เจ้าหน้าที่ HR');
```

---

## คำแนะนำการอ่าน/เขียนข้อมูลจากหน้าเว็บ

### 1. ติดตั้ง Supabase JS Client

```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
```

```js
const { createClient } = supabase;
const sb = createClient('https://YOUR_PROJECT.supabase.co', 'YOUR_ANON_KEY');
```

---

### 2. READ — โหลดข้อมูลทั้งหมดแสดงในตาราง

```js
async function loadRecords() {
  const { data, error } = await sb
    .from('professional_licenses')
    .select('*')
    .order('expiry_date', { ascending: true });   // เรียงใกล้หมดอายุขึ้นก่อน

  if (error) { console.error(error); return; }
  records = data;
  renderTable();
}
```

**เมื่อไหร่ควรเรียก:** ตอนโหลดหน้าเว็บ (`window.onload`)

---

### 3. WRITE — บันทึกรายการใหม่

```js
async function saveRecord() {
  // --- อัปโหลดรูปก่อน (ถ้ามีไฟล์) ---
  let imageUrl = null;
  const file = document.getElementById('f-file').files[0];
  if (file) {
    const path = `${licno}/${file.name}`;
    const { error: upErr } = await sb.storage
      .from('license-images')
      .upload(path, file, { upsert: true });
    if (!upErr) {
      const { data: urlData } = sb.storage
        .from('license-images')
        .getPublicUrl(path);           // หรือ createSignedUrl ถ้า bucket เป็น private
      imageUrl = urlData.publicUrl;
    }
  }

  // --- Insert แถวใหม่ ---
  const { error } = await sb.from('professional_licenses').insert({
    full_name:       name,
    profession_type: type,
    license_number:  licno,
    expiry_date:     expiry,
    image_url:       imageUrl,
    created_by:      'เจ้าหน้าที่ HR',
  });

  if (error) { alert('บันทึกไม่สำเร็จ: ' + error.message); return; }
  showToast('✅ บันทึกข้อมูลเรียบร้อย');
  await loadRecords();
}
```

---

### 4. DELETE — ลบรายการ

```js
async function deleteRecord(id) {
  const { error } = await sb
    .from('professional_licenses')
    .delete()
    .eq('id', id);

  if (error) { alert('ลบไม่สำเร็จ: ' + error.message); return; }
  await loadRecords();
}
```

---

### 5. REALTIME — รับข้อมูลอัตโนมัติเมื่อมีการเปลี่ยนแปลง (ทางเลือก)

```js
// เปิด Realtime ใน Supabase Dashboard > Table Editor > Enable Realtime ก่อน
sb.channel('licenses')
  .on('postgres_changes',
      { event: '*', schema: 'public', table: 'professional_licenses' },
      () => loadRecords()
  )
  .subscribe();
```

**ประโยชน์:** หากเจ้าหน้าที่หลายคนเปิดหน้าเว็บพร้อมกัน ตารางจะอัปเดตทันทีเมื่อคนหนึ่งบันทึกข้อมูล

---

### 6. Row Level Security (RLS) — แนะนำให้เปิด

```sql
-- เปิด RLS
ALTER TABLE professional_licenses ENABLE ROW LEVEL SECURITY;

-- อนุญาตให้ anon อ่านได้ (สำหรับระบบภายใน ไม่ต้องล็อกอิน)
CREATE POLICY "allow_read" ON professional_licenses
  FOR SELECT USING (true);

-- อนุญาตให้ anon เพิ่ม/แก้ไข/ลบได้ (ระบบภายใน ไม่มี auth)
CREATE POLICY "allow_all" ON professional_licenses
  FOR ALL USING (true);

-- หากต้องการล็อกอิน ให้เปลี่ยน USING (true) เป็น USING (auth.role() = 'authenticated')
```

---

## สรุปการไหลของข้อมูล

```
หน้าเว็บ (license-tracker.html)
  │
  ├─ โหลดหน้า ──────────────► SELECT * FROM professional_licenses
  │                              ↓ แสดงในตาราง + คำนวณวันคงเหลือ
  │
  ├─ กดบันทึก ─────────────► Upload ภาพ → Supabase Storage
  │                          INSERT INTO professional_licenses
  │                              ↓ loadRecords() → render ใหม่
  │
  ├─ ดูรูป ────────────────► getPublicUrl / createSignedUrl
  │                              ↓ เปิด Modal แสดงภาพ
  │
  └─ ลบรายการ ─────────────► DELETE FROM professional_licenses
                                 ↓ loadRecords() → render ใหม่
```
