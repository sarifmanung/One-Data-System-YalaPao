# ODS Manual — Second-pass Review

Review: 2 ธันวาคม 2569 (2026-12-02), เฉพาะ ODS; ไม่อ่าน SmartTemp
เป้าหมาย: ตรวจ coverage และแก้สมมติฐานใน [Parity Plan](ODS_PARITY_PLAN.md) ก่อนพัฒนา

## หลักฐานและวิธีตรวจ

โหลด HTML สาธารณะใหม่จาก [ODS category](https://docs.gmtech.co.th/category/ods--one-data-system), เดินลิงก์ `/ods/` ใน sidebar จนครบ 28 หน้า แล้วอ่านเฉพาะ main content. ไม่พึ่งหน้า search snippet. พบ image references 101 จุด รวม 100 source images ที่ไม่ซ้ำตาม URL/embedded source (อาจมีภาพหน้าตาคล้ายกันแต่คนละไฟล์). ตรวจภาพทั้งหมดผ่าน contact sheets 13 ชุด และขยายภาพที่มีประเด็นสำคัญ

ข้อจำกัด: การตรวจ contact sheet คือการดูโครงสร้าง/องค์ประกอบ ไม่เท่ากับ OCR/อ่านอักษรทุกตัวที่ความละเอียดเต็ม. ไม่ได้ login ระบบต้นแบบในรอบนี้; screenshot ไม่พิสูจน์ mutation/สิทธิ์ server/สูตร/real-time. บางภาพเก่ามี trial banner ถึงกันยายน จึงยังไม่ถือว่าคู่มือตรง deployed app ธันวาคมทั้งหมด

ใช้ไฟล์ชั่วคราวเพื่ออ่านเท่านั้น ไม่ commit ภาพหรือเนื้อหาคู่มือเต็มชุดที่มีตัวอย่างข้อมูลบุคคล. ตำแหน่งไฟล์ชั่วคราวไม่ใช่ dependency ของแผน; index ด้านล่างเป็น URL ต้นทางที่กลับไปตรวจได้

## Source coverage

| Page (ทุก path อยู่ใต้ docs.gmtech.co.th) | จุดอ้างอิงภาพ | ผลอ่าน |
|---|---|---|
| /ods/overview | 0 | อ่านข้อความครบ |
| /ods/getting-started | 2 | อ่าน + ดูภาพ |
| /ods/faq | 0 | อ่าน; มี placeholder เรื่อง integration |
| /ods/affiliation | 0 | อ่านดัชนี |
| /ods/features | 0 | อ่านดัชนี |
| /ods/tenant | 0 | อ่านดัชนี |
| /ods/affiliation/getting-started | 12 | อ่าน + ดูภาพ |
| /ods/affiliation/dashboard | 5 | อ่าน + ดูภาพ |
| /ods/affiliation/employees | 10 | อ่าน + ดูภาพ |
| /ods/affiliation/shift-types | 4 | อ่าน + ดูภาพ |
| /ods/affiliation/finance | 9 | อ่าน + ดูภาพ |
| /ods/affiliation/report | 5 | อ่าน + ดูภาพ; ภาพหนึ่งอ้างซ้ำในหน้า |
| /ods/affiliation/settings | 0 | อ่าน; อาศัยภาพใน getting-started ประกอบ |
| /ods/features/personnel | 0 | อ่านข้อความครบ |
| /ods/features/scheduling | 0 | อ่านข้อความครบ |
| /ods/features/leave | 0 | อ่านข้อความครบ |
| /ods/features/supplies | 0 | อ่านข้อความครบ |
| /ods/features/finance | 0 | อ่านข้อความครบ |
| /ods/features/reports | 0 | อ่านข้อความครบ |
| /ods/features/administration | 0 | อ่านข้อความครบ |
| /ods/tenant/getting-started | 6 | อ่าน + ดูภาพ |
| /ods/tenant/dashboard | 6 | อ่าน + ดูภาพ |
| /ods/tenant/schedule | 8 | อ่าน + ดูภาพ; ขยาย multi-shift selector |
| /ods/tenant/leave | 6 | อ่าน + ดูภาพ |
| /ods/tenant/supplies | 13 | อ่าน + ดูภาพ รวม embedded PNG; ขยาย annual-plan/issue |
| /ods/tenant/finance | 8 | อ่าน + ดูภาพ; ขยาย opening components |
| /ods/tenant/report | 7 | อ่าน + ดูภาพ; พบ preview/category anomaly |
| /ods/tenant/administration | 0 | อ่านข้อความครบ |

จำนวนภาพคือ references ต่อหน้า ไม่ใช่จำนวนฟังก์ชัน. Source URLs ของทั้ง 28 หน้าเชื่อมใน Parity Plan หมวดดัชนี

## สิ่งที่รอบสองช่วยปิดและสิ่งที่ยังเปิด

| Finding | สิ่งที่เห็น | ผลต่อการวางแผน |
|---|---|---|
| MR-01 | Cell เวรมี multi-checkbox และตัวอย่างรวม 2 ผลัด | ออกแบบหนึ่งวันหลาย assignments; ยังต้องตรวจ overlapping/overnight attribution จริง |
| MR-02 | มีเมนูแสดง/ซ่อนอัตราและผู้ตรวจ พร้อม totals count/hour คนละคอลัมน์ | เพิ่ม S09/S10 ไม่รวมเป็นคำว่า matrix อย่างเดียว |
| MR-03 | Attendance เป็น tab แยก พร้อม checkbox ฉ11 รายบุคคล | เพิ่ม S11; ผล checkbox ต่อคำนวณยัง VERIFY |
| MR-04 | แผนเบิกมีข้อความต้องลบเพื่อแก้หลังล็อก | GAP-04 ชัดระดับภาพ; การลบ/ย้อน transaction จริงยังต้องตรวจ |
| MR-05 | Finance opening แยก 3 ค่าและวันอ้างอิง | เพิ่ม F09; เครื่องหมายและสูตรไม่อนุมานจาก label |
| MR-06 | Finance มี plan combined, equipment/building และ proposal-to-department คนละ tab | เพิ่ม F10/F11; tab ที่ไม่เปิดในภาพต้องดู actual UI |
| MR-07 | Revenue master อยู่ affiliation; tenant form ระบุแก้ได้เฉพาะจำนวนเงิน | field ownership ต้องแยก แม้ prose tenant บางตอนบอกกำหนดรายการได้ |
| MR-08 | Report list/count กับ preview บางภาพไม่สัมพันธ์กัน | ห้ามใช้ screenshot เป็น golden correctness; ต้องดาวน์โหลดไฟล์จริง |
| MR-09 | Delete direct affiliation employee ต่างจาก revoke granted staff | identity/membership/person deletion แยก use cases |
| MR-10 | Request transfer มี tabs สถานะ แต่รายละเอียด step ยืนยันไม่ครบ | คง transfer ใน scope; ไม่อ้าง schema membership เป็น feature เสร็จ |
| MR-11 | Phone Login มี scope selector; prose บางหน้าอ้าง email | ให้น้ำหนักขั้นตอน+ภาพสำหรับ hypothesis แต่ต้องตรวจ Login จริงก่อนปิด DEC-02 |
| MR-12 | ภาพ receipt/issue ไม่แสดง lot/expiry ครบ แม้ feature prose ระบุ | requirement lot/FIFO คงอยู่; hidden form/price allocation ยังต้องดู |
| MR-13 | ภาพไม่มีค่ากฎวันลาทุกกรณี/รูปแบบรายงานครบทุกหน้า | ตัวเลข quota ในภาพเป็น sample config; ไม่ hard-code หรือถือเป็น legal rule |

ภาพหลักที่กลับไปตรวจได้:

- [Multi-shift selector](https://docs.gmtech.co.th/assets/images/sd02-8df716b40f9fd453393f2c5067ce14a3.png) จาก [คู่มือตารางเวร](https://docs.gmtech.co.th/ods/tenant/schedule)
- [Opening balance components](https://docs.gmtech.co.th/assets/images/fn03-1effa4a72d8b1b78651a5baee337245b.png) จาก [คู่มือการเงินหน่วยงาน](https://docs.gmtech.co.th/ods/tenant/finance)
- [Save-and-lock annual plan](https://docs.gmtech.co.th/assets/images/sp12-897fca947ee51083a3cc0443800d97c4.png) จาก [คู่มือวัสดุ](https://docs.gmtech.co.th/ods/tenant/supplies)
- [Report preview/category example](https://docs.gmtech.co.th/assets/images/rp05-f4850d08a50757210a6f329a96dddb54.png) จาก [คู่มือรายงาน](https://docs.gmtech.co.th/ods/tenant/report)

## สิ่งที่ต้องทำก่อนอ้างว่า specification freeze

1. ตรวจ reference app/version ที่ใช้อ้างอิงจริง และเก็บ field/default/options/validation ทุก form ที่ภาพไม่แสดง
2. ทดลอง Staff/Admin แยก scope และผู้ยื่น/ผู้อนุมัติ เพื่อปิด action matrix; หน้าตาเดียวกันไม่พิสูจน์สิทธิ์
3. เตรียมหลายผลัด/ข้ามคืน/วันหยุด/ลา/พื้นที่/อายุงาน และหลาย lot/ราคา/finance edition เป็น golden fixtures
4. เก็บ PDF จริงทุก template พร้อม parameters/signers/page count และเปรียบเทียบผลเงินกับต้นทาง
5. ปิด ownership decisions ของ Portal/Special/ODS ตามงานที่จะเริ่ม ไม่จำเป็นต้องตัดสิน integration ที่ยังพักทั้งหมดพร้อมกัน

ผลรอบนี้ทำให้แผนมี coverage ที่ชัดขึ้น แต่ไม่ใช่การรับรองว่า reference หรือระบบเราทำงานครบ 100%. Application code/database/integration delivery ไม่ถูกเปลี่ยนในรอบ review
