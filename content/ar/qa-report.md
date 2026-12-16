# Source QA — al-mazar (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 86 |
| blocks | 1871 |
| source → extracted chars | 293,557 → 293,558 (0.0% lost) |
| print page markers | 332 |
| footnote refs / bodies | 511 / 511 |

## Blocking (0)

- none

## Warnings (6)

- duplicate chapter title x2: زیارة علي بن الحسین علیهما السلام
- duplicate chapter title x3: زیارة الشهداء
- duplicate chapter title x2: زیارة العبّاس علیه السلام
- 72 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
