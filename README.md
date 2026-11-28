# Feature Knowledge Skills

Claude Code skills ที่ช่วยให้นักพัฒนาเข้าใจงาน CR ที่ทำเอง และตอบคำถาม QA หรือหาสาเหตุบัคได้เร็ว โดยอ้างอิงหลักฐานจากโค้ดจริง ออกแบบมาสำหรับ stack **Go + MySQL + AWS Lambda** บน GitLab

แนวคิดหลักคือใช้ **skill กลาง 2 ตัวกับทุก CR** และเก็บความรู้ของแต่ละ CR เป็นไฟล์ brief ใน repo ของงาน ไม่ทำ skill แยกต่อ feature

| Skill | ใช้เมื่อ | ผลลัพธ์ |
|---|---|---|
| `feature-brief` | ก่อนเริ่มทำ CR ใหม่จาก spec ของ DBA (mode A), หลัง implement เสร็จ (mode B) หรือ**ก่อนแก้ API, job หรือ lib เดิม** (mode C) | `docs/features/<CR-id>.md` ที่มีกฎแต่ละข้อชี้ไปยังโค้ดและ test, edge case, การตัดสินใจ และ FAQ พร้อมสรุปการไหลของงานหลักและคำถามทดสอบความเข้าใจให้ตัวคุณเอง |
| `feature-qa` | QA ถามหรือมีคนแจ้งบัค | คำตอบที่ตรวจกับโค้ดปัจจุบันแล้ว, verdict (BUG / AS-SPECIFIED / SPEC-GAP / DATA/ENV / CANNOT-TELL), ข้อความที่ส่งให้ QA ได้ทันที และการเพิ่มคำถามนั้นลงใน FAQ ของ brief |

## ติดตั้ง

```bash
mkdir -p ~/.claude/skills
cp -R skills/feature-brief skills/feature-qa ~/.claude/skills/
```

ต้องติดตั้งทั้งสองตัวไว้ข้างกัน เพราะ `feature-qa` อ่านไฟล์อ้างอิงจาก `../feature-brief/references/`

## วิธีใช้

```text
อ่าน spec ใน docs/spec/CR-1234.md แล้วทำ brief ก่อนเริ่มงาน
```
→ ได้กฎ R1, R2, … และรายการคำถามที่ spec ยังไม่ตอบ ให้อ่านและตอบก่อนเริ่มเขียนโค้ด

```text
implement เสร็จแล้ว อัปเดต brief ของ CR-1234
```
→ แต่ละกฎจะชี้ไปที่ `file:line` และ test จริง พร้อมสถานะ MATCH / DIFFERS / UNTESTED …

```text
CR-1240 ต้องแก้ POST /api/v1/notify ให้ข้ามลูกค้า INACTIVE ตาม docs/spec/CR-1240.md
ช่วยสรุปของเดิมก่อนแก้
```
→ mode C จะได้ผลดังนี้:
1. กฎเดิม E1, E2, … ว่าของเดิมทำงานอย่างไร พร้อม `file:line`
2. รายชื่อผู้ที่เรียกใช้อยู่ (blast radius)
3. ตาราง before → after ที่ระบุชัดว่าข้อไหน**ต้องเหมือนเดิม**
4. หยุดให้คุณตรวจ แล้วจึงเขียน characterization test ล็อกของเดิมไว้ ค่อยแก้ และไล่ดู diff ทีละแถวของตาราง

brief จะเก็บต่อ component เช่น `docs/features/api-customer-notify.md` CR ที่มาแก้ภายหลังจะเพิ่มส่วนของตัวเองต่อท้ายไว้

```text
QA ถามว่า ลูกค้าที่ไม่มี email ทำไมไม่ได้รับแจ้งเตือน (CR-1234)
```
→ ได้ verdict, ข้อความสำหรับ QA, หลักฐานสำหรับคุณ และ FAQ ใน brief จะถูกอัปเดต

## ตั้งค่าที่เก็บ brief (ถ้าไม่ใช้ค่าเริ่มต้น)

ค่าเริ่มต้นคือ `docs/features/` ถ้าต้องการเก็บที่อื่น ให้เพิ่มบรรทัดนี้ใน `CLAUDE.md` ของ repo งาน:

```markdown
feature briefs: docs/cr/
```

## ข้อควรระวัง

- ห้ามใส่ข้อมูลลูกค้าจริงหรือ credential ลงใน brief ให้ใช้ชื่อ field และตัวอย่างที่สมมติขึ้น
- `feature-qa` สืบสวนแบบอ่านอย่างเดียว ไม่เขียน DB และไม่แก้ทรัพยากรบน AWS
- brief ควรอยู่ใน MR เดียวกับโค้ด
