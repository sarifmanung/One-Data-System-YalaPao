# ODS — แผนพัฒนาให้เทียบเท่าระบบต้นแบบ

วันที่: 2 ธันวาคม 2569 (2026-12-02)
เวอร์ชันแผน: 1.1 — Second-pass manual and visual review
Baseline code: `2128cd3` — เอกสารแผนนี้ยังไม่เปลี่ยน application behavior
สถานะ: แผนพัฒนาและรายการตรวจสอบเริ่มต้น; ยังไม่มีโมดูลใดได้รับการตรวจรับ parity ครบทุกมิติ

## 1. เป้าหมายล่าสุดของเจ้าของโครงการ

ระยะ A: สร้างระบบขึ้นใหม่ให้ผู้ใช้ทำงานได้เทียบเท่า ODS ต้นแบบครบทั้งหน้าจอ สิทธิ์ ขั้นตอน ข้อมูล สูตร และเอกสาร แล้วตรวจรับด้วยกรณีเทียบกันได้จริง

ระยะ B: หลังระยะ A ผ่าน จึงปรับกระบวนงานหรือเพิ่มความสามารถเฉพาะของเรา

ขอบเขตแหล่งข้อมูลคือ [ODS — One Data System](https://docs.gmtech.co.th/category/ods--one-data-system) เท่านั้น ไม่รวม SmartTemp. เป้าหมายองค์กรเดิมยังเป็น อบจ.ยะลา/38 รพ.สต./267 บุคลากร ณ baseline เดิม; จำนวนปัจจุบันต้องตรวจใหม่ก่อนนำเข้าจริง

คำว่า 100% ต้องระบุ reference version/date, scope, requirement inventory และหลักฐานตรวจรับครบ ไม่ใช้จำนวนเมนู จำนวน test หรือความสำเร็จในการ build เป็นเปอร์เซ็นต์ความเหมือน

## 2. สิ่งที่อ่านและข้อจำกัดหลักฐาน

- อ่านเนื้อหาทั้ง 28 หน้า ODS ที่เชื่อมจาก sidebar ณ วันที่ข้างต้น รวมหน้าดัชนี 3 หน้า
- อ่านข้อความซ้ำครบ 28 หน้า และตรวจภาพประกอบครบ 100 URL/embedded images ที่ไม่ซ้ำ (101 จุดอ้างอิง) ด้วย contact sheets 13 ชุด; ขยายภาพสำคัญด้านเวร/การเงิน/เบิก/แผนเบิกเพิ่ม. นี่คือ visual inventory review ยังไม่ใช่การอ่านทุกตัวอักษรในทุกภาพหรือทดสอบ modal จริง
- ผลทบทวนและดัชนีหลักฐานภาพอยู่ที่ [Manual Review](ODS_MANUAL_REVIEW.md); เก็บเฉพาะ metadata/ข้อค้นพบใน repository
- รอบนี้ไม่ได้เข้าไปทดสอบ ODS ที่ login อยู่ และไม่ได้ยืนยันว่าคู่มือตรงกับ deployed version ปัจจุบันทุกจุด
- คู่มือเป็นหลักฐานว่าผู้ผลิตอธิบายความสามารถนั้น ไม่ใช่หลักฐานว่าสูตร edge case, permission enforcement หรือ real-time conflict ทุกแบบทำงานแล้ว
- อ่านโค้ด target ใน `apps/api`, `apps/web`, `packages/contracts`, Prisma schema และเอกสาร checkpoint เดิม; ไม่ถือ legacy Laravel/Vue หรือหน้า preview ว่า target module เสร็จ
- ไม่คัดลอกเนื้อหาคู่มือทั้งชุดหรือภาพที่มีข้อมูลบุคคลเข้า repository; ใช้ข้อสรุปที่เรียบเรียงใหม่และลิงก์ต้นทาง

ประเภทหลักฐาน: `DOC` = คู่มือระบุ; `VISUAL` = ภาพที่ตรวจแล้ว; `CODE` = มี implementation; `TEST` = ผ่านกรณีทดสอบที่ระบุ; `REFERENCE` = ทดลองกับระบบต้นแบบ; `ACCEPTED` = เจ้าของตรวจรับการเทียบ

สถานะ: `PARTIAL` = มีบางส่วนแต่ยังต่าง/ไม่ครบ, `MISSING` = ยังไม่พบ target implementation, `DIVERGENT` = กระบวนงานปัจจุบันต่าง, `VERIFY` = หลักฐานไม่พอ. ทุก requirement ด้านล่างยังต้องมี REFERENCE/TEST/ACCEPTED ก่อนปิด

## 3. ความต่างจากแผนและโค้ดเดิมที่ต้องจัดการ

| หัวข้อ | สิ่งที่มีเดิม | เป้าหมายตามคู่มือ/ทิศทางล่าสุด | แนวทางเปลี่ยน |
|---|---|---|---|
| Login | Portal SSO และ dev auth | Login ของ ODS พร้อม OTP และหลายขอบเขต | สำรวจ phone/email/OTP flow แล้วเพิ่ม local identity adapter; คง Portal code ไว้จนตัดสิน boundary |
| บุคลากร | read/projection จาก Special + mapping | มีทะเบียนที่สร้าง/แก้ไขได้พร้อมประวัติและสิทธิ์ | เพิ่ม People CRUD และกำหนด field ownership ก่อนเปิด sync ที่อาจทับข้อมูล |
| ใบลา | paper-first พร้อมบันทึกผลกระดาษ | คำขอรอพิจารณา อนุมัติ/ปฏิเสธ/ยกเลิกและพิมพ์ใบลา | ออกแบบ workflow parity แยกจากบันทึกเก่าและกำหนด migration ของสถานะ |
| OT/ฉ11 | ส่งลาให้ Special ซึ่งเป็นเจ้าของสูตร/รายงาน | ผู้ใช้ ODS มีการคำนวณจากเวร/พื้นที่/อายุงานและ PDF | ต้องมีผลลัพธ์เทียบต้นแบบใน ODS; ทบทวนว่าใช้ engine เดิมผ่าน adapter ได้ครบหรือจำเป็นต้องเพิ่ม domain |
| เอกสาร | เลื่อน Word/DOCX ออกไป | PDF/preview/print เป็นความสามารถหลัก | ตั้ง report pipeline และ golden outputs ตั้งแต่ต้น; DOCX ไม่ใช่สิ่งแทน PDF parity |
| โมดูลอื่น | coming-soon/preview และเลื่อนไปหลัง MVP | Schedule, stock, finance, affiliation อยู่ในเป้าหมายระยะ A | พัฒนาแบบ incremental ได้ แต่ห้ามเรียก MVP เดิมว่า clone ครบ |

Portal/Special เป็น assets ที่ใช้ต่อได้ แต่การมี adapter ไม่ใช่หลักฐานว่า ODS parity ผ่าน. คำสั่งพักงานลา/Special เดิมยังมีผล: รอบนี้วางแผนเท่านั้น ไม่เปลี่ยน schema/state หรือเปิด delivery

## 4. รายการเทียบความสามารถเบื้องต้น

### 4.1 เข้าใช้ระบบ องค์กร และบุคลากร

แหล่ง: [เริ่มต้น](https://docs.gmtech.co.th/ods/getting-started), [บุคลากร](https://docs.gmtech.co.th/ods/features/personnel), [พนักงานสังกัด](https://docs.gmtech.co.th/ods/affiliation/employees), [ตั้งค่าสังกัด](https://docs.gmtech.co.th/ods/affiliation/settings)

| ID | ความสามารถและกรณีตรวจรับหลัก | สถานะ/งานที่ขาด |
|---|---|---|
| ODS-A01 | Login/OTP: ส่งรหัส ยืนยัน หมดอายุ ส่งใหม่ และออกจากระบบ | DIVERGENT — ปัจจุบันเป็น Portal session; ต้องดูหน้าจริง/ข้อขัดแย้ง email-phone |
| ODS-A02 | Admin/Staff ใน tenant/affiliation; คนเดียวหลายองค์กร สลับแล้วเมนู/ข้อมูลตรงสิทธิ์ | PARTIAL — guards/session มี; switcher และหน้าจัดการสิทธิ์ยังไม่ครบ |
| ODS-A03 | Onboarding องค์กรและ admin คนแรก; field ที่ superadmin เท่านั้นแก้ได้ | MISSING — ต้องกำหนด operator surface ของระบบเรา |
| ODS-A04 | ยอมรับข้อกำหนด/นโยบาย และมีประวัติ version/time | MISSING |
| ODS-P01 | สร้าง/แก้บุคลากร ข้อมูลส่วนตัว รูป ที่อยู่ สถานะ และติดต่อ | PARTIAL — People read/sync มี; target CRUD UI/API ยังไม่ครบ |
| ODS-P02 | ตำแหน่ง ระดับ ประเภท กลุ่ม ตำแหน่งพิเศษ และอัตราต่อผลัด/ชั่วโมง | MISSING — source position fields ยังไม่ใช่ master/rate engine |
| ODS-P03 | ใบอนุญาต ประเภท เลข วันหมดอายุ; ประวัติหลายช่วงและระดับพื้นที่ | PARTIAL — membership/revision มี; license/area/service-history forms ยังขาด |
| ODS-P04 | ประวัติ correction เทียบ real change และผลเอกสารย้อนหลัง | VERIFY — ใช้หลักฐานสำรวจเดิมร่วมกับ form ปัจจุบันก่อน implement |
| ODS-P05 | แสดงรายชื่อ ลากเรียง ดูรูป และแยกสถานะอยู่/ไม่อยู่ | MISSING — ไม่ถือ list endpoint ว่าหน้าใช้งานครบ |
| ODS-P06 | สร้างคนสังกัดโดยตรง หรือให้สิทธิ์หลายคนจาก tenant พร้อมเลือก role | MISSING |
| ODS-P07 | ถอนสิทธิ์สังกัดแล้วบุคลากร/สิทธิ์ tenant ยังคงอยู่ | MISSING — membership grant/revoke ต้องแยกจาก person deletion |
| ODS-P08 | Directory ทุก tenant แบบอ่านอย่างเดียว: group/filter/sort/detail | PARTIAL — scoped read มี แต่ UI/search/read-only cases ยังไม่ครบ |
| ODS-P09 | ย้ายบุคลากรและติดตามคำขอย้าย พร้อมวันมีผล/ประวัติ | MISSING — schema membership ไม่ใช่ transfer workflow |
| ODS-P10 | ตั้งค่า tenant/signers/acting/procurement/finance/book number และ affiliation logo/crop/footer | MISSING — ต้องตรวจ logo immediate upload เทียบ explicit Save |

### 4.2 ภาพรวม ตารางเวร และปฏิบัติงาน

แหล่ง: [tenant dashboard](https://docs.gmtech.co.th/ods/tenant/dashboard), [affiliation dashboard](https://docs.gmtech.co.th/ods/affiliation/dashboard), [ผลัด](https://docs.gmtech.co.th/ods/affiliation/shift-types), [ตารางเวร](https://docs.gmtech.co.th/ods/tenant/schedule)

| ID | ความสามารถและกรณีตรวจรับหลัก | สถานะ/งานที่ขาด |
|---|---|---|
| ODS-D01 | KPI ปัจจุบัน/สัดส่วนตำแหน่ง/สถานะ/เพดานกลุ่มงานและ drilldown | PARTIAL — dashboard มี People/Leave read; ส่วนกำลังคน/สถานะต้องตรวจสูตรทุก card |
| ODS-D02 | รายชื่อเวร ลา ไปราชการวันนี้ตรงกับต้นทาง | PARTIAL — ยังไม่มี shift/duty domains ครบ |
| ODS-D03 | ภาพรวมสังกัด จำนวน/เฉลี่ย/min/max/size distribution และ filter/expand tenant | MISSING |
| ODS-S01 | ผลัดของสังกัด เวลา ชั่วโมง ฐานคิดต่อผลัด/ชั่วโมง | MISSING |
| ODS-S02 | แก้ผลัดที่ใช้แล้ว: correction ทุกที่หรือสร้าง version ใหม่ | MISSING — preserve historical assignment reference |
| ODS-S03 | Matrix รายเดือน/พ.ศ./วันหยุด/legend/รวมแถวและรวมเดือน | MISSING — เมนูยัง coming-soon |
| ODS-S04 | คลิก cell เพิ่ม/แก้/ลบเวร ระบุเวลา/ชั่วโมง; drag/drop ตามที่คู่มืออธิบาย | MISSING — ภาพเห็น checkbox หลายผลัดและค่าแบบ ช/บ4 ใน cell เดียว; ต้องรองรับหลาย assignment ต่อวัน และทดสอบ overlap จริง |
| ODS-S05 | Rate ตามตำแหน่ง/ชั่วโมง/ผลัด ช่วงพิเศษ ยกเว้นบุคคล และผู้ตรวจรายวัน | MISSING — ต้องมี golden rates/rounding/holiday cases |
| ODS-S06 | ตารางปฏิบัติงานจริง ✓/ว่าง/ลา/ราชการ และรวมวันที่ ✓ แยกจากเวร | MISSING — ต้องเป็นข้อมูลคนละชนิด ไม่คำนวณ attendance จาก shift โดยปริยาย |
| ODS-S07 | ภารกิจ/วันหยุด/ผู้ตรวจและสถานะลาเชื่อมทั้งสองตาราง | MISSING |
| ODS-S08 | ผู้ใช้สองคนแก้พร้อมกัน อัปเดต realtime และไม่ทับข้อมูลเงียบ | MISSING — concurrency guard อย่างเดียวไม่เท่ากับ realtime UI |

### 4.3 การลาและไปราชการ — รอเริ่ม implementation ตามงานพักเดิม

แหล่ง: [คุณสมบัติลา](https://docs.gmtech.co.th/ods/features/leave), [คู่มือใช้งานลา](https://docs.gmtech.co.th/ods/tenant/leave)

| ID | ความสามารถและกรณีตรวจรับหลัก | สถานะ/งานที่ขาด |
|---|---|---|
| ODS-L01 | ประเภทครบตาม reference; card ที่ใช้บ่อย/เปิดรายการทั้งหมด | PARTIAL — seed มี 3 ชนิด; ภาพคู่มือมี 11 ชนิด ต้องจัด field dictionary รายชนิด |
| ODS-L02 | โควตารายปี/รายครั้ง/ไม่จำกัด ใช้ไป/เหลือ/สะสม และกรณียกเลิก | PARTIAL — มี policy/ledger foundation แต่ยังไม่ใช่ quota engine ครบ |
| ODS-L03 | ยื่น → รอพิจารณา → อนุมัติ/ไม่อนุมัติ/ยกเลิก พร้อมเหตุผลและสิทธิ์ | DIVERGENT — paper-result ปัจจุบันยังไม่ใช่ reference online action |
| ODS-L04 | ผู้ปฏิบัติงานแทนและการตรวจสิทธิ์/วันซ้อน | MISSING |
| ODS-L05 | Form variants: ศาสนา ทหาร ศึกษา คู่สมรส คลอด/ช่วยภริยา ฯลฯ | MISSING — exact required fields/enum ต้องดู modal ทุกชนิด |
| ODS-L06 | ปฏิทิน ประวัติ filter บุคคล/ประเภท/สถานะ และรายละเอียด | PARTIAL — มี list/cards; calendar/filter/detail ยังไม่ครบ |
| ODS-L07 | พิมพ์ใบลา/ยกเลิกและเลือกผู้ลงนาม | MISSING — ต้องได้ sample PDF/print settings |
| ODS-L08 | ไปราชการแยก aggregate, companions หลายคน, training metadata | MISSING — ห้ามแทนเป็น leave type |

### 4.4 วัสดุและแผนเบิก

แหล่ง: [คุณสมบัติวัสดุ](https://docs.gmtech.co.th/ods/features/supplies), [คู่มือคลัง](https://docs.gmtech.co.th/ods/tenant/supplies)

| ID | ความสามารถและกรณีตรวจรับหลัก | สถานะ/งานที่ขาด |
|---|---|---|
| ODS-I01 | Supply master/search/category/unit/storage/min-max | MISSING |
| ODS-I02 | Vendor CRUD และ receipt หลายบรรทัด/เลขเอกสารไม่ซ้ำต่อ tenant | MISSING |
| ODS-I03 | Lot ราคา วันผลิต วันหมดอายุ และยอดคงเหลือราย lot | MISSING |
| ODS-I04 | Issue/FIFO เทียบการเลือกราคา/lot แบบ manual | VERIFY — คู่มือสองหน้าอธิบายต่างกัน ต้องดู transaction จริง |
| ODS-I05 | Quantity/value ledger และกัน over-issue/receipt reversal ที่ถูกใช้ต่อ | MISSING — ใช้หลักฐาน guard จากรอบสิงหาคมประกอบ |
| ODS-I06 | Annual plan ตามกลุ่ม/ปี ล็อก/แก้/ลบ utilization และนอกแผน | MISSING — ภาพระบุบันทึกแล้วล็อกและต้องลบเพื่อแก้; runtime/references/retroactive usage ยังต้องเทียบซ้ำ |
| ODS-I07 | เชื่อมหมวดวัสดุใน finance และรายงานรับจ่าย | VERIFY — ต้องแยกว่า reference เชื่อมยอดอัตโนมัติหรือเพียง taxonomy |

### 4.5 แผนการเงิน

แหล่ง: [features finance](https://docs.gmtech.co.th/ods/features/finance), [affiliation finance](https://docs.gmtech.co.th/ods/affiliation/finance), [tenant finance](https://docs.gmtech.co.th/ods/tenant/finance)

| ID | ความสามารถและกรณีตรวจรับหลัก | สถานะ/งานที่ขาด |
|---|---|---|
| ODS-F01 | รอบ 3 ชนิดตามปี เปิดทีละชนิด ต้องผ่าน BASE ก่อน | MISSING |
| ODS-F02 | ฉบับ Draft/Locked; affiliation ดู/lock/unlock/delete และ tenant สะท้อนทันที | MISSING |
| ODS-F03 | Revenue items/order/active/copy prior year; opening กับ SML เลือกได้หนึ่งแบบ | MISSING |
| ODS-F04 | Revenue master ลบไม่ได้เมื่อมีแผนอ้างอิง | MISSING |
| ODS-F05 | ตารางแก้ค่า inline: income, 11 expense groups × 12 fiscal months, แยกเงินบำรุง/อปท. | MISSING |
| ODS-F06 | ลูกจ้าง/ช่วงจ้าง/ค่าจ้างเติมตาราง แผนครุภัณฑ์/อาคาร/ราคาอ้างอิง | MISSING — partial-month wage formula ไม่อยู่ในคู่มือ |
| ODS-F07 | งบค่าเสื่อม/ทดแทน UC/เงินบำรุง/อื่น; KPI/summary/export/print | MISSING — อย่าสับสน replacement budget กับ asset depreciation ledger |
| ODS-F08 | สรุปทุก tenant/บุคลากร และ realtime concurrent edit/lock | MISSING |

### 4.6 ค่าตอบแทน รายงาน และระบบสนับสนุน

แหล่ง: [รายงาน](https://docs.gmtech.co.th/ods/features/reports), [tenant reports](https://docs.gmtech.co.th/ods/tenant/report), [affiliation reports](https://docs.gmtech.co.th/ods/affiliation/report), [administration](https://docs.gmtech.co.th/ods/tenant/administration), [security features](https://docs.gmtech.co.th/ods/features/administration)

| ID | ความสามารถและกรณีตรวจรับหลัก | สถานะ/งานที่ขาด |
|---|---|---|
| ODS-R01 | OT engine จาก attendance/shift/rate/special dates/exclusions | MISSING |
| ODS-R02 | ฉ11 ตามพื้นที่/อายุงาน/วันทำการ/ลา และค่ารายบุคคล/เดือน/ปี | DIVERGENT — Special adapter มีแต่ยังไม่ได้พิสูจน์ equivalent formulas/results |
| ODS-R03 | Report picker/filter/date/book number/signers, preview/PDF/print | MISSING — ทะเบียนรายการต้อง reconcile 16 ในภาพกับ 17 จาก discovery เดิม |
| ODS-R04 | ตารางเวรปกติ/พิเศษ และ OT 4 แบบ | MISSING — ตรวจว่า special เป็น template แยกหรือ option |
| ODS-R05 | ฉ11 request/disbursement/payment/month/year/annual request | MISSING — ภาพเห็น 6 แบบ; ต้องเก็บ golden ทุกแบบและหลายหน้า |
| ODS-R06 | Leave/supply balance/ledger/valuation reports | MISSING |
| ODS-R07 | Affiliation ฉ5 และสรุปลาเลือกช่วงวัน รวม tenant/signers/footer | MISSING |
| ODS-N01 | Push subscription/remind before/at shift, new leave, license expiry | MISSING — provider/retry/browser permission ยังต้องกำหนด |
| ODS-N02 | Audit ประวัติ actor/action/time/IP พร้อมหน้าตรวจตามสิทธิ์ | PARTIAL — durable event มี; reference audit UI/access/IP policy ต้องดู |
| ODS-N03 | Support/ประกาศ/theme/รูปแบบ shell ตรง reference ที่ใช้อยู่ | PARTIAL/VERIFY — หลักฐานเก่ามี announcements; คู่มือยังไม่ระบุครบ |

### 4.7 ขอบเขตที่เอกสารรอบนี้ไม่ครอบคลุม

ทะเบียนครุภัณฑ์/ที่ดิน, Vehicles forms 2–6, actual monthly finance, training report, announcement และรายละเอียด transfer มีหลักฐานจากการสำรวจเดิม แต่ไม่มีบทเฉพาะครบใน manual sidebar รอบนี้. เก็บเป็น `VERIFY` ต่อใน scope รวม ห้ามตัดออกเพียงเพราะคู่มือไม่มี. หน้า `/vehicles` ของเราระบุ FRONTEND PREVIEW และปุ่มเพิ่ม disabled ยังไม่นับว่า module ทำแล้ว

## 5. ข้อขัดแย้ง/สิ่งที่ต้องสำรวจเพิ่ม (ไม่เดาสูตรเอง)

| ID | ประเด็น | วิธีปิดหลักฐาน |
|---|---|---|
| GAP-01 | บางหน้าเขียน email+OTP แต่ขั้นตอน tenant เขียน phone+OTP | ทดลอง login/version ที่เจ้าของใช้อ้างอิง พร้อม expired/resend flow |
| GAP-02 | อนุมัติใน ODS เทียบ paper-first เดิม และผู้มีอำนาจ/acting/self-approval | เดิน workflow ด้วย Staff/Admin แยกบัญชี เก็บ action/permission matrix |
| GAP-03 | FIFO อัตโนมัติเทียบผู้ใช้เลือกราคา; กรณีหมดอายุ/คืนของ/หลาย receipt | Golden transactions หลาย lot และย้อนรายการ |
| GAP-04 | ภาพแผนเบิกยืนยัน Save-and-lock/delete-to-edit แต่ข้อความสรุปกล่าวล็อก/แก้ได้ | ปิดข้อสงสัย UI ได้ระดับ VISUAL; runtime dependency/reversal ยัง OPEN |
| GAP-05 | จำนวนรายงาน 16/17 และตารางเวรพิเศษ | Freeze catalog ของ reference version พร้อมไฟล์ตัวอย่างทุกรายงาน |
| GAP-06 | เงิน OT/ฉ11: rates, age bands, holidays, service-month cutoff, partial period, rounding | ตั้ง synthetic golden dataset แล้วเทียบเงินทุกบรรทัดกับต้นแบบ |
| GAP-07 | ความสัมพันธ์วัสดุกับ finance, wage autopopulation และการรวม revision | เปลี่ยนต้นทางหนึ่งค่าแล้วตรวจ downstream/locked plan |
| GAP-08 | ขอบเขต superadmin, transfer และหลายสังกัดพร้อมกัน | ใช้บัญชีทดสอบที่มีสิทธิ์และ 2 tenants ขึ้นไป |
| GAP-09 | ภาพยืนยันหลายผลัด/checkbox และเวรข้ามเที่ยงคืน; drag/drop/realtime conflict ยังไม่เห็นผลจริง | สอง browser sessions แก้ cell เดียว/คนละ cell พร้อมกัน ทดสอบ conflict/overlap |
| GAP-10 | คู่มือ FAQ มีข้อความ placeholder เรื่องระบบเชื่อมต่อ | ไม่ใช้รายการ integration ทั่วไปเป็นข้อกำหนด provider จนมีหลักฐาน |
| GAP-11 | ตรวจภาพครบระดับ inventory แล้ว แต่ภาพไม่แสดงทุก field/default/error/hidden options | ขยายภาพเฉพาะจุด + เปิด form จริงทุก subtype; ห้ามให้ required flag จากการเดา |
| GAP-12 | เป้าหมาย 100% รวม asset/vehicle/actual finance/Excel หรือไม่ | รวม inventory เดิมกับ navigation ปัจจุบันและให้เจ้าของตรวจรับ scope |

ขณะ GAP ยังเปิด ให้ใช้ `VERIFY` ไม่ใช้ `PASSED`. การแก้ bug ภายใน เช่น atomic write/fixed decimal ต้องรักษาไว้ และอธิบายข้อแตกต่างที่มองเห็นได้ในการตรวจรับ ไม่จำลองความเสียหายข้อมูลเพื่อเลียนแบบ defect

## 6. ลำดับพัฒนาและเงื่อนไขจบแต่ละระยะ

| Phase | งาน/ผลส่งมอบ | Dependency และ exit gate |
|---|---|---|
| P0 Reference freeze | ตรวจครบภาพ/modal/roles, inventory ราย screen/field/action/report, golden data, close gaps ที่บล็อกงาน | เจ้าของรับ scope/version และ parity matrix; ยังไม่เปลี่ยน workflow เดิม |
| P1 Platform + People | Login/OTP/roles/switcher/onboarding/settings, personnel CRUD/history/license/organization sizes, affiliation directory/dashboard | P0 auth/ownership decisions; ทดสอบ 2+ tenants/2 roles, create/update/revoke โดยไม่สูญประวัติ |
| P2 Schedule + Attendance | Shift versions/rates, work matrix/attendance/holidays/inspector/special dates, realtime/conflicts | P1; ชั่วโมง/วัน/เงินและผลสอง sessions เท่ากับ golden reference |
| P3 Leave + Official Duty | ทำเมื่อกลับมาเริ่มงานที่พักไว้: form variants/quota/substitute/approval/calendar/print inputs และ duty | P1 + P0 workflow; approved/rejected/cancelled days และผลบน attendance/dashboard ตรงกัน |
| P4 Compensation + PDF | OT/ฉ11 engines หรือ proven equivalent adapter, signers/templates/preview/print, affiliation ฉ5/leave | P2/P3 + golden formulas; ทุก report row/amount/page/signature ตรง reference |
| P5 Inventory | masters/lot/receipts/issues/valuation/FIFO/manual policy/annual plan + reports | P1 + valuation decision; reconcile movement/balance/value และ golden reports |
| P6 Finance | affiliation cycles/revenue + tenant income/expense/wages/assets/replacement + realtime/reports | P1/P5 เท่าที่มี dependency จริง; 12-month/funding/revision totals ตรงทุกระดับ |
| P7 Remaining reference scope | Assets/Vehicles/actual finance/announcements/notifications และ surface จาก discovery เดิม | Close GAP-12; ข้อมูลราชการ/history และทุก feature ในขอบเขตมีหลักฐาน |
| P8 Full parity acceptance | visual/functional/formula/PDF/role regression; data migration; production readiness และ pilot | ทุก in-scope ID ACCEPTED ไม่มี MISSING/VERIFY ค้าง จึงประกาศระยะ A สำเร็จ |
| P9 Customization | Portal/Special UX และความสามารถใหม่ที่นอกต้นแบบ | เริ่มหลัง P8 หรือ owner เปลี่ยนลำดับอย่างชัดเจน |

แต่ละ phase ส่ง demo ได้ ไม่ใช่รอเสร็จทุกโมดูลจึงดูระบบ. ยังไม่ประมาณวัน/เปอร์เซ็นต์ เพราะยังไม่มี screen/field/golden inventory ที่ปิดครบ

## 7. เกณฑ์วัด 100% และหลักฐานส่งมอบ

หนึ่ง acceptance case ต้องเก็บ `requirement_id, source URL/reference version, role/scope, preconditions, input fixture, steps, expected UI/state/amount/output, actual, evidence, commit, reviewer, status`

- Functional: create/read/update/cancel/approve/delete-or-archive และ error/permission ทุกเส้นทางที่ reference รองรับ
- Visual: reference/local viewport/theme/state เดียวกัน เทียบ layout/labels/order/format/control/modal/empty/loading/errors; ต้อง inspect ภาพครบก่อนอ้าง pixel parity
- Data: field/required/default/enum/validation, tenant isolation และ historical behavior ตรงกรณีทดสอบ
- Calculation: days/hours/OT/ฉ11/FIFO/value/finance exact decimal เท่ากันตาม approved rounding
- Documents: template/ข้อความ/ตาราง/ผลรวม/ผู้ลงนาม/date/page breaks ครบ; PDF bytes ไม่จำเป็นต้องเหมือนเพราะ metadata ต่างได้ แต่ต้องกำหนด tolerance ของ rendered output
- Realtime: สองผู้ใช้แก้พร้อมกัน receive updates และ conflict behavior ชัดเจน ไม่ใช้ polling/locking test เป็นหลักฐานแทนทุก realtime requirement
- Coverage: denominator คือ requirement ทั้งหมดที่ freeze แล้ว รวม missing/inaccessible; ห้ามเอา VERIFY ออกจาก denominator เพื่อให้ได้ 100%
- Completion: ทุก case in scope ผ่านและ owner ตรวจรับ; มี debt/known deviations ระบุแยกอย่างชัดเจน

## 8. งานเตรียมที่ทำต่อได้โดยไม่รื้อโค้ด

1. ใช้ visual inventory ที่ตรวจครบแล้วไปตรวจ actual navigation/hidden states → ทำ field/report inventory รายละเอียด (จำกัด PII)
2. เลือก reference version เดียว แล้วทำ Staff/Admin UAT accounts และ 2 tenant fixtures
3. จัดทำ auth/data ownership/compensation boundary decisions ให้โค้ด Special/Portal เดิมไม่ขวาง parity
4. แตก P1 เป็น implementation tickets พร้อม acceptance IDs; ลาและ Special implementation คงพักตามคำสั่งล่าสุด
5. เก็บ automated checks ของโค้ดเดิมเป็น regression baseline ก่อนเริ่ม implementation ใหม่

## 9. Requirement เพิ่มจากการทบทวนรอบสอง

ID เดิมคงไว้เพื่อ trace; ตารางนี้เพิ่มรายละเอียดที่เดิมถูกซ่อนอยู่ใน feature ก้อนใหญ่. จำนวน ID ไม่ใช่จำนวน atomic acceptance cases และไม่ใช่เปอร์เซ็นต์เสร็จ

| ID | สิ่งที่ต้องส่งมอบ | หลักฐาน/สถานะ |
|---|---|---|
| ODS-A05 | Login มี tenant/affiliation selector และขั้นตอนส่ง OTP ตาม scope | VISUAL; MISSING — ภาพ Login ไม่ยืนยัน OTP delivery จริง |
| ODS-A06 | Recovery/change-phone/help entry points ที่แสดงในภาพ | VISUAL; VERIFY — อ่าน flow หลังคลิกก่อนกำหนด implementation |
| ODS-P11 | รายชื่อ/ผังองค์กร พร้อม count แยกประเภทบุคลากรและกลุ่มงาน | VISUAL; MISSING |
| ODS-P12 | ตั้งขนาดองค์กรและ capacity แยกกลุ่ม; บุคคลหนึ่ง role ไม่เท่ากับ staffing slot | DOC/VISUAL; MISSING — ต้องเก็บ unlimited/no-size/overcapacity cases |
| ODS-P13 | เลขบัตร/วันเกิด/เริ่มงาน/เริ่มรับราชการ/ใบอนุญาต/ประวัติพื้นที่ ใช้ข้อมูลคนละความหมาย | DOC/VISUAL; PARTIAL — field dictionary และ exact effective dates ยังต้องตรวจ |
| ODS-S09 | แสดง/ซ่อนอัตราค่าตอบแทนและผู้ตรวจเวรจากเมนูเดียวกัน | VISUAL; MISSING |
| ODS-S10 | หนึ่งวันเลือกหลายผลัด; ยอดรวมต่อผลัดกับต่อชั่วโมงแยกหน่วย | VISUAL; MISSING — ห้าม unique แค่ person/date |
| ODS-S11 | Checkbox ฉ11 รายบุคคลใน attendance table และผลต่อรายงาน | VISUAL; VERIFY — ต้องพิสูจน์ว่าเป็น inclusion/exclusion ไม่ใช่ selection ธรรมดา |
| ODS-S12 | หน้าวันหยุดตามปีและจำนวนรายการ; ผลข้ามปี/เดือนที่มี 28–31 วัน | DOC/VISUAL; MISSING |
| ODS-L09 | ประวัติแบ่งหน้าและคำขอยกเลิก/เอกสารเดิมยังเรียกดูได้ | VISUAL + discovery เดิม; PARTIAL — exact cancel permissions/steps ยัง OPEN |
| ODS-I08 | ประเภทวัสดุเป็นตัวกำหนดหมวดอัตโนมัติ และฟิลด์หมวด disabled ก่อนเลือกประเภท | VISUAL; MISSING |
| ODS-I09 | ใบรับ/ใบเบิกมีผู้ทำรายการและวันที่; หลายบรรทัด คำนวณ line/total และห้าม save เมื่อไม่มีรายการ | VISUAL; MISSING — ต้องตรวจเลขเอกสาร/zero qty/ราคา 0 จริง |
| ODS-I10 | แผนเบิกมีปีงบ กลุ่มงาน หมายเหตุ และ action Save-and-lock | VISUAL; MISSING — ประวัติแผนต้องคงตรวจย้อนกลับตาม policy ที่ตกลง |
| ODS-F09 | ยอดยกมามีเงินตั้งต้น หนี้รอชำระ รายได้คาดรับ และวันที่อ้างอิง | VISUAL; MISSING — สูตรเครื่องหมาย/รวมต้องเทียบ golden |
| ODS-F10 | แยก tabs เงินบำรุง/งบอปท./แผนรวม และ warning วงเงินไม่ครบหรือเกิน | VISUAL; MISSING — อย่าใช้ผลรวมรวมแหล่งเงินเพียงค่าเดียว |
| ODS-F11 | แผนครุภัณฑ์/สิ่งปลูกสร้าง แยกจากเสนอแผนครุภัณฑ์ (กรม) | VISUAL; VERIFY — tab หลังยังไม่มีรายละเอียด form ในภาพ |
| ODS-F12 | ลูกจ้างแสดงค่าจ้างรายเดือน/ต่อปี ช่วงสัญญา สถานะ และหน้าจัดการ | DOC/VISUAL; MISSING — ห้ามนำตัวเลขตัวอย่างไป hard-code |
| ODS-F13 | Summary/fullscreen/Excel ของสังกัด และการเรียงหน่วยงานในรายงาน | VISUAL + discovery เดิม; MISSING |
| ODS-R08 | Report settings เป็นรายชนิด: ผู้จัดทำ/ผู้ตรวจ/ผู้อนุมัติ/วัน/เลขหนังสือ | DOC/VISUAL; MISSING — แต่ละแบบมี schema parameter ของตนเอง |
| ODS-R09 | Print settings ไม่ครบทำให้ action บางอย่าง disabled; preview/update/error ต้องชัด | DOC/VISUAL; MISSING — ทดสอบ PDF จริง ไม่เชื่อภาพเพียงอย่างเดียว |
| ODS-R10 | Report category/count/list ต้องสัมพันธ์กับ template ที่ render | VISUAL anomaly; VERIFY — พบภาพเลือก OT/ฉ11/ลา แต่ preview ดูเป็นรายงานวัสดุ จึงห้ามใช้เป็น golden ที่ถูกต้อง |
| ODS-X01 | ทะเบียนครุภัณฑ์/ที่ดิน/วงจรซ่อม/ผู้ดูแล/จำหน่าย | discovery เดิม; VERIFY scope/version และ MISSING target |
| ODS-X02 | Vehicles registry/link/authorized/request/use/accident/repair/forms 2–6 | discovery เดิม; VERIFY scope/version และ MISSING backend |
| ODS-X03 | รับจ่ายจริงรายเดือน/เปรียบเทียบแผน | discovery เดิม; VERIFY scope/version และ MISSING target |
| ODS-X04 | ประกาศ active ระดับสังกัดกระจาย tenant | discovery เดิม; VERIFY scope/version และ MISSING target |
| ODS-X05 | Training register/report และรายละเอียด training duty | discovery เดิม; VERIFY scope/version และ MISSING target |

## 10. Decisions ที่ต้องปิดก่อนลงมือในส่วนที่เกี่ยวข้อง

| ID | ข้อตัดสินที่ต้องได้ | ข้อเสนอเริ่มต้น (ยังไม่ใช่ owner approval) | Block เฉพาะงาน |
|---|---|---|---|
| DEC-01 | reference version/date และขอบเขตจากคู่มือเทียบ deployed app | ใช้คู่มือ 2 ธ.ค. + app version ที่บันทึกเพิ่ม; X01–X05 อยู่ใน denominator จนปิด scope | parity acceptance ทั้งระบบ |
| DEC-02 | phone/email/OTP, multi-scope selector, provider และ recovery | เตรียม identity interface ที่ทดสอบ OTP ด้วย local fake ได้; ห้ามผูก provider ก่อนรู้ flow | auth production/visual flow |
| DEC-03 | field ownership ของ Person/Employee/Membership | ODS ต้องแก้ข้อมูลได้ตาม reference; source sync เป็น import ที่มี provenance/conflict report ไม่ overwrite local edits เงียบ | People writes + sync |
| DEC-04 | อำนาจ Staff/Admin/ผู้ลงนาม/ผู้อนุมัติ/acting และ self-action | ไม่อนุมาน permission จากชื่อ role หรือภาพปุ่ม; เก็บ matrix เป็น operation × scope × state | approval/access changes |
| DEC-05 | reference cancel/delete เทียบ retention ของระบบเรา | เก็บการยกเลิกภายในแบบย้อนรอย; ถ้าผู้ใช้เห็นต่างให้บันทึก accepted deviation ชัดเจน | destructive flows |
| DEC-06 | ฉ11/OT engine ownership เทียบ Special | ทำ black-box equivalence test ก่อนเลือก reuse/extend engine; user experience ใน ODS ต้องครบ | money/report engine |
| DEC-07 | FIFO/manual price/lot expiry/reversal | ทดลองหลาย receipt/ราคา/lot จริงแล้วกำหนด allocation contract | stock posting |
| DEC-08 | Leave counts/half-day/carry/year boundary และ result mapping | reference-compatible rule version; ไม่แปลง PAPER_APPROVED เป็น APPROVED ทั้งฐานโดยไม่มี mapping/review | Leave migration/quota |
| DEC-09 | Finance 11 หมวด/wages/period/funding/revision/rounding | แยก plan edition, opening components, source funds และ monthly lines | finance calculations |
| DEC-10 | Pixel/layout tolerance และ PDF golden versions | desktop reference viewport ก่อน แล้วเพิ่ม responsive ตามระบบจริง; ตัวเลข exact decimal | visual/report acceptance |

DEC ที่ยังไม่ปิดไม่บล็อกทุกงาน: เริ่ม inventory, component contracts, fixture และงาน foundation ที่ไม่ขึ้นกับข้อนั้นได้. ข้อมูลที่ตัดสินแทนไม่ได้ต้องมี owner, evidence และวันที่ปิด; ไม่เริ่มเขียนสูตรจากตัวอย่างหน้าจอ

## 11. สถาปัตยกรรมข้อมูลและข้อจำกัดก่อนออก schema จริง

คง NestJS/Next.js/Prisma/MySQL เป็นฐาน. ตารางนี้เป็น domain design proposal ไม่ใช่การอ้าง schema ภายในของต้นแบบ

| Domain | Grain/ownership ที่เสนอ | Invariant และผู้ใช้ downstream |
|---|---|---|
| Identity | user, verified contact, scoped role grants แยกจาก person | คนเดียวหลาย scope; ถอน affiliation grant ไม่ลบ tenant identity |
| People | person, employee profile, effective membership/work history/license | atomic onboarding; correction เทียบ real-change; source ID ไม่ใช้ชื่อเป็น key |
| Organization | affiliation/tenant/workgroup/size/capacity/effective signers | ขนาดรวมไม่ใช่ capacity ทุกกลุ่ม; unlimited กับ missing เป็นคนละกรณี |
| Shift | shift-type version, dated rate rule, person/date/assignment | หลายผลัด/วัน, overnight, time-zone boundary; อย่าคำนวณเงินด้วย float |
| Attendance | person/date/status พร้อม provenance/manual override | แยกจาก planned shift; precedence ลา/ราชการ/attendance ต้องพิสูจน์ ไม่เดา |
| Leave/Duty | request/status events/quota ledger/substitute และ duty/companions แยกกัน | transition+balance/audit atomic; preserve paper-result history |
| Calculation | input snapshot/rule version/run/result | report อ่านผลชุดเดียว; effective dates/rounding explicit; live edit ไม่เปลี่ยนผล locked เงียบ |
| Inventory | receipt/issue lines, lot allocations, immutable movements | ไม่มี negative stock; qty/value reconcile; reversal อ้างรายการเดิม |
| Finance | cycle/edition/fund/revenue/opening/expense-month/wage/asset proposal | ล็อกตรวจ server/version; เปิด cycle ไม่ใช่สิทธิ์แก้ทุก edition |
| Reports | definition/version/parameters/data/signers/artifact | template ถูกประเภท; preview/PDF ใช้ snapshot เดียวกันและ regenerate ตาม policy |
| Realtime | event scope/entity/version + reconnect cursor | ห้ามส่ง event ข้าม tenant; save acknowledgement, conflict/reload และ reconnect test |

Data migration ก่อนเปลี่ยน schema: inventory ของข้อมูล local ปัจจุบัน → backup/restore verify → forward migration บนฐานสำเนา → reconcile person/membership/status/source IDs → rollback/roll-forward rehearsal. ห้าม reset ฐานหรือใช้ data-loss flags เพื่อให้ schema ผ่าน. Portal/Special adapter คงทำงานแบบเดิมจนมี replacement contract และ cutover ที่พิสูจน์ได้

## 12. Work packages ที่นำไปแตก ticket ได้

Report plumbing, fixture และการบันทึก expected outputs เริ่มตั้งแต่ P1 ไม่รอสร้าง PDF ทุกอย่างใน P4. Auth, settings, audit และ notification hooks ทำร่วมกับทุก phase; การส่งแจ้งเตือนจริงตรวจใน P7

| Ticket | ผลส่งมอบ | ขึ้นกับ | ตรวจจบด้วย |
|---|---|---|---|
| PRE-01 | Freeze source manifest + screen/modal inventory + requirement children | ไม่มี | ทุก source มี owner/status และรายการ hidden states |
| PRE-02 | Role/action matrix 4 profiles และ requester/approver/acting scenarios | reference accounts | allow/deny ทุก action ที่จะทำใน P1 |
| PRE-03 | Field dictionary: type/required/default/options/scope/effective date/PII | manual + form probe | ไม่มี field สำคัญที่ตั้ง required จากการเดา |
| PRE-04 | Golden dataset และ formula/report request templates | PRE-01 | expected amounts/versions/outputs ผูก source ได้ |
| PRE-05 | ADR decisions DEC-01–10 + code reuse map | code review | ปิด DEC ที่บล็อก ticket ถัดไปเท่านั้น |
| PRE-06 | Baseline test/typecheck/build + local backup/restore evidence | runtime เดิม | ทราบ fail เดิมแยกจาก change ใหม่; ไม่อ้าง test สิงหาคมเป็นผลใหม่ |
| CORE-01 | Workspace shell/menu/OTP adapter/session พร้อม reference layouts | DEC-02/04 | scope switch + expire/resend + deny paths |
| CORE-02 | Org master/size/position/workgroup/signers/logo/footer | PRE-03 | read/write/readonly/crop/save/cancel round-trip |
| CORE-03 | People CRUD/history/license/access grants | DEC-03/05 + CORE-02 | atomic failure/retry, inactive, correction/real-change และ revoke |
| CORE-04 | Affiliation personnel/directory/order/transfer requests | CORE-03 + DEC-04 | multi-select grant, read-only view, transfer preview/history |
| CORE-05 | Dashboard tenant/affiliation จาก scoped read models | CORE-02/03 | same fixture totals/filter/drilldown ทั้งสองระดับ |
| TIME-01 | Shift version/rate + multi-assignment matrix | CORE + DEC-06 | count vs hour totals, overnight และ special dates |
| TIME-02 | Attendance/holiday/inspector/inclusion/mission projections | TIME-01 + leave/duty contract | วันปฏิบัติงานไม่ปะปนเวร; reconciliation เปลี่ยนตามต้นทาง |
| TIME-03 | Realtime concurrency/reconnect | TIME-01/02 | สอง sessions ทดสอบ same/different cells และ reconnect |
| LEAVE-01 | Form variants/quota/approval/substitute/calendar/print | กลับมาเริ่มงานที่พัก + DEC-04/08 | P3 golden cases; migration ไม่ทำลายผลกระดาษเดิม |
| DOC-01 | OT/ฉ11 equivalence + report renderer/print settings | DEC-06/10 + TIME/LEAVE | ทุกรายการเงินจริงและไฟล์ PDF ตาม reference |
| STOCK-01 | Master/lot/post/reversal/annual plan/reports | DEC-07 + CORE | same fixture movements/values/exception paths |
| FIN-01 | Cycles/revenue editions/monthly funds/wages/proposals/export | DEC-09 + CORE | totals ทุกเดือน/แหล่งเงิน/tenant/สังกัด reconcile |
| REST-01 | X01–X05, notices, audit UI, push | reference inventory | แต่ละ requirement ไม่ถูกตัดออกโดยไม่มี scope decision |
| ACCEPT-01 | Full-system regression + pilot readiness | ทุก in-scope ticket | matrix accepted ทั้ง functional/visual/data/formula/report |

ระหว่างพักงานลา สามารถเดิน CORE และเก็บ TIME/LEAVE contracts ได้ แต่ห้ามนับ TIME-02 หรือ DOC-01 ว่าครบเมื่อยังใช้ fixture แทน integration จริง. ลำดับ P5/P6 อาจเดินหลัง CORE โดยไม่รอ P4 หากคนทำงานพร้อมและ dependency ที่ต้องใช้ชัดแล้ว

## 13. Golden cases ที่ต้องมีในแต่ละโมดูล

| Case | Input ที่ต้องเตรียม | Expected ที่ต้องเก็บจาก reference |
|---|---|---|
| AUTH-G01 | user หลาย scope, OTP ถูก/ผิด/หมดอายุ/ส่งใหม่ | selector, menu, session lifecycle, recovery และ deny |
| PEOPLE-G01 | 2 tenants + affiliation user, direct staff กับ granted staff | list/detail/order/revoke และไม่มีการลบข้าม scope |
| PEOPLE-G02 | แก้ชื่อ/ประวัติด้วย correction และวันที่มีผลใหม่ | รายงานก่อน/หลัง effective date ใช้ค่าถูกชุด |
| SHIFT-G01 | ต่อผลัด + ต่อชั่วโมง + 2 ผลัดวันเดียว + ข้ามคืน | per-shift counts, hours, daily/monthly money, day attribution |
| SHIFT-G02 | special dates/holiday/excluded person และ 2 editors | rates, day count, conflict message และผลหลัง reconnect |
| LEAVE-G01 | ทุกประเภท + วันหยุด + ข้ามปี + ครึ่งวันถ้ารองรับ | valid fields/day count/quota/status/history/PDF |
| LEAVE-G02 | pending/approve/reject/cancel/acting/substitute | dashboard/attendance/quota เปลี่ยนตรงกันและไม่หักซ้ำ |
| STOCK-G01 | รับ A 5 หน่วยราคา 2, รับ B 5 หน่วยราคา 3, เบิก 7 | lot allocation และ value จากต้นแบบ; FIFO hypothesis คือ 16 และเหลือมูลค่า 9 แต่ห้ามถือเป็น expected ก่อนปิด DEC-07 |
| STOCK-G02 | เบิกเกิน/หมดอายุ/ลบใบรับหลังเบิก/นอกแผน | rejection/reversal/exception และ remaining qty/value |
| FIN-G01 | opening 3 components, 2 funds × 12 months, wages กลางเดือน | signs, totals, warning, locked edits และ annual aggregation |
| FIN-G02 | BASE→close→ADDITIONAL/CHANGE และ copy previous year | edition semantics, lock/unlock propagation, used-master protection |
| REPORT-G01 | data ว่าง/1 row/หลายหน้า/ชื่อยาว/ปี พ.ศ./signer เปลี่ยน | layout/fonts/totals/parameters/template version และ repeat output |
| OPS-G01 | migration/retry/reversal/restart/restore และ access revoked | ไม่มี duplicate/lost history และ tenancy ยังถูกต้อง |

Test fixture เป็นข้อมูลสังเคราะห์ ห้ามใช้รายชื่อ/เลขบัตร/โทรศัพท์จากภาพคู่มือ. Golden case ต้องแยก reference expected กับ implementation actual; หากไม่มี expected ให้ BLOCKED/VERIFY ไม่เขียน test ให้ตรงโค้ดเราแล้วสรุปว่า parity ผ่าน

## 14. จุดพร้อมเริ่มและการจัดการงานระหว่างพัฒนา

Definition of Ready ต่อ ticket: source/requirement children, fields, role/action scope, state transitions, relevant DEC ที่ปิดแล้ว, fixtures/expected, API/UI/data contract และ acceptance reviewer ครบ. Gate นี้ใช้ราย ticket ไม่บังคับรอรู้ทุกอย่างทั้งระบบ

Definition of Done: business flow + error states + permission + audit + migration (ถ้ามี) + relevant automated/visual/golden tests + demo/evidence + review. งาน mock/preview/API-only ให้แสดง PARTIAL แม้ build ผ่าน

สถานะงาน: `DISCOVERY → READY → IMPLEMENTING → VERIFIED → ACCEPTED`; `BLOCKED` ระบุสิ่งขาดและ owner. ไม่เปลี่ยน MISSING เป็น ACCEPTED โดยดู checkbox task อย่างเดียว

ก่อนเริ่ม serious implementation ให้มี PRE-01–06 และ CORE-01–03 ที่ READY. ถ้า OTP/Special ownership ยังไม่ตัดสิน งาน field inventory/organization UI ทำต่อได้ภายใต้ interface ที่ยังไม่อ้าง parity pass

การประเมินเวลา: หลัง ticket READY ให้แยก discovery/backend/UI/data/test/review แล้วประเมินตามเวลาคนทำจริงและ dependency; วางรอบสาธิตสั้นตาม vertical slice ไม่ให้วันส่งมอบ 100% จาก 58 หรือ 84 feature groups. Scope ใหม่ใช้ ID ใหม่พร้อม source/change log และห้ามลด denominator โดยลบ VERIFY

เอกสารหลัก: ไฟล์นี้เป็นแผนปฏิบัติการล่าสุด; Blueprint เป็น requirement/history; ARCHITECTURE เป็น technical baseline; Manual Review เป็น source audit; RELEASE_READINESS เป็น deployment gate. การผ่าน parity กับการพร้อม production เป็นสองเงื่อนไขที่ต้องผ่านแยกกัน

## 15. ดัชนีแหล่งที่อ่าน — ODS เท่านั้น

| กลุ่ม | หน้าที่อ่าน |
|---|---|
| ภาพรวม/เริ่มต้น/FAQ | [overview](https://docs.gmtech.co.th/ods/overview), [getting-started](https://docs.gmtech.co.th/ods/getting-started), [faq](https://docs.gmtech.co.th/ods/faq) |
| ดัชนี | [affiliation](https://docs.gmtech.co.th/ods/affiliation), [features](https://docs.gmtech.co.th/ods/features), [tenant](https://docs.gmtech.co.th/ods/tenant) |
| สังกัด (7 หน้า) | [เริ่มต้น](https://docs.gmtech.co.th/ods/affiliation/getting-started), [dashboard](https://docs.gmtech.co.th/ods/affiliation/dashboard), [employees](https://docs.gmtech.co.th/ods/affiliation/employees), [shift-types](https://docs.gmtech.co.th/ods/affiliation/shift-types), [finance](https://docs.gmtech.co.th/ods/affiliation/finance), [report](https://docs.gmtech.co.th/ods/affiliation/report), [settings](https://docs.gmtech.co.th/ods/affiliation/settings) |
| คุณสมบัติ (7 หน้า) | [personnel](https://docs.gmtech.co.th/ods/features/personnel), [scheduling](https://docs.gmtech.co.th/ods/features/scheduling), [leave](https://docs.gmtech.co.th/ods/features/leave), [supplies](https://docs.gmtech.co.th/ods/features/supplies), [finance](https://docs.gmtech.co.th/ods/features/finance), [reports](https://docs.gmtech.co.th/ods/features/reports), [administration](https://docs.gmtech.co.th/ods/features/administration) |
| หน่วยงาน (8 หน้า) | [เริ่มต้น](https://docs.gmtech.co.th/ods/tenant/getting-started), [dashboard](https://docs.gmtech.co.th/ods/tenant/dashboard), [schedule](https://docs.gmtech.co.th/ods/tenant/schedule), [leave](https://docs.gmtech.co.th/ods/tenant/leave), [supplies](https://docs.gmtech.co.th/ods/tenant/supplies), [finance](https://docs.gmtech.co.th/ods/tenant/finance), [report](https://docs.gmtech.co.th/ods/tenant/report), [administration](https://docs.gmtech.co.th/ods/tenant/administration) |

Code evidence: `apps/web/components/app-shell.tsx`, `apps/web/app/tenant-dashboard/page.tsx`, `apps/web/app/leave/`, `apps/web/app/vehicles/page.tsx`, กลุ่มโมดูล `platform`, `people`, `leave`, `integration`, `worker` ใน `apps/api/src/`, `apps/api/prisma/schema.prisma` และ `packages/contracts/src/index.ts`. สถานะ build/test เมื่อ 30 สิงหาคมอยู่ใน IMPLEMENTATION_STATUS; รอบ 2 ธันวาคมยืนยัน build/health local แล้ว แต่ยังไม่ได้รัน test suite ทั้งหมดใหม่
