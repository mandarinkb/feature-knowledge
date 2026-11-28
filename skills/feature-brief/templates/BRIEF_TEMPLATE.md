# <CR-XXXX: ชื่อ feature> หรือ <api-/job-/lib-ชื่อ component>

| | |
|---|---|
| Status | DRAFT (before implement) / IMPLEMENTED / RELEASED |
| Spec | `<path to DBA spec .md>` (version/date) |
| MR | <GitLab MR link> |
| Owner | <dev> |
| Verified at | `<commit sha>` (<date>) |

## สรุป
<3–5 บรรทัด: เปลี่ยนอะไร เพื่อใคร ผลที่ผู้ใช้เห็น>

## Entry points
| Type | Name | Code | Trigger / route |
|---|---|---|---|
| HTTP | `POST /api/v1/...` | `internal/.../handler.go:42` | |
| Lambda | `crm-xxx-job` | `cmd/xxx/main.go:15` | EventBridge `rate(15 minutes)` / SQS `xxx-queue` |

## Data
| Table / column | Change | Migration / query |
|---|---|---|
| `customers.status` | new value `INACTIVE` | `migrations/2026xxxx_xxx.up.sql` |

## Rules
| ID | Rule | Spec | Code | Test | Status |
|---|---|---|---|---|---|
| R1 | <input → condition → outcome> | spec §2 "…" | `internal/.../service.go:88` | `TestXxx_Inactive` | MATCH |

Status: SPEC (not built yet) · MATCH · DIFFERS · NOT-IMPLEMENTED · UNTESTED · AMBIGUOUS · NOT-IN-SPEC

<!-- ส่วนด้านล่างนี้สำหรับ brief ของ component เดิม (mode C) ถ้าเป็น feature ใหม่ให้ลบออก -->

## As-is: พฤติกรรมเดิม (ก่อน <CR แรกที่บันทึก>)
| ID | Behavior | Code | Test |
|---|---|---|---|
| E1 | <พฤติกรรมเดิม> | `internal/.../service.go:40` | `TestXxx` / ✗ (characterization test เพิ่มใน CR-XXXX) |

## Callers / blast radius
| Caller | Uses | Affected by CR-XXXX? |
|---|---|---|
| `internal/billing/...:77` | `pricing.Calc()` | no: only reads `Total` |
| `crm-report-job` | table `customers.status` | yes: new value `INACTIVE` |

## CR-XXXX: change table
| Rule | Before | After | Source | Test |
|---|---|---|---|---|
| E3 | <เดิม> | <ใหม่> | spec §2 | `TestXxx_Inactive` (แก้) |
| E1, E2 | — | unchanged | — | ผ่านโดยไม่ได้แก้ test |
| N1 | — | <ใหม่> | spec §3 | `TestXxx_SkipLog` (ใหม่) |

## Edge cases
| Case | What happens | Where | Tested |
|---|---|---|---|
| `email` เป็น NULL ใน DB | ข้าม ไม่ส่งแจ้งเตือน | `service.go:120` | ✗ |
| Lambda ถูก retry (SQS ส่งซ้ำ) | <idempotent? ทำซ้ำได้ไหม> | | |

## Decisions & interpretations
| Date | Question | Decision | By |
|---|---|---|---|

## Open questions
- <สิ่งที่ spec ไม่ได้บอก และยังไม่มีคำตอบ>

## Out of scope / known limitations

## QA FAQ
| Date | Question | Answer | Evidence | Verified at |
|---|---|---|---|---|

## Changelog
| Date | CR / MR | Change |
|---|---|---|
