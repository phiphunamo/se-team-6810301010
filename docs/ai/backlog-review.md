# Review of docs/ai/backlog-draft.md
Reviewer: phiphunamo. Checked against docs/intent/product.md and SMART.

| บรรทัดในร่าง | ปัญหา | ตัดสิน: แก้ ตัด หรือเก็บ |
|---|---|---|
| S1 Browse products | ตรง Proposed outcome ข้อแรก ทดสอบได้ มี sad path สองข้อ | เก็บ เป็น Issue ลำดับ 1 points:2 |
| S2 Add to cart | ตรง intent ข้อ "put them in a cart" sad path เรื่องเกินสต็อกวัดได้ | เก็บ ลำดับ 2 points:2 |
| S3 Pay with PromptPay QR | การเชื่อมต่อภายนอกจุดเดียวของ intent แต่ 15 นาทีเป็นการเดาของร่าง (open question 3) | แก้: ถาม customer proxy ว่ารอได้นานเท่าไร ลำดับ 3 points:3 |
| S4 Add and edit products | บทบาทที่สอง (admin) ตรงปัญหาสต็อกผิด | เก็บ ลำดับ 5 points:3 |
| S5 See orders and mark shipped | ตรงปัญหาออเดอร์หายในแชต | เก็บ ลำดับ 4 points:2 |
| S6 Check my order | ตรง "A customer can check where the order is" sad path ไม่เปิดเผยข้อมูลคนอื่น | เก็บ ลำดับ 6 points:2 |
| S7 Customer account | intent ไม่ได้ขอ และตอบ open question 1 แทนลูกค้า | ตัด จนกว่า customer proxy จะตอบ |
| S8 Product reviews | intent ไม่ได้ขอ | ตัด |
| S9 Discount codes | intent ไม่ได้ขอ | ตัด |
| S10 Sales report | intent ไม่ได้ขอ และไม่มี sad path | ตัด |
| Assumption 2 (ตัดสต็อกตอนจ่ายเงิน) | ตอบ open question 2 แทนลูกค้า | แก้: ถาม customer proxy |

Kept: ร่างแยก story ที่ intent ไม่ได้ขอ (S7 ถึง S10) ออกมาเองและเขียนว่า NOT IN INTENT ทำให้ตัดได้ง่าย
Counts: แก้ 2 ตัด 4 เก็บ 5
Customer proxy: <ใครยืนยัน story ทั้งหก เมื่อใด>
