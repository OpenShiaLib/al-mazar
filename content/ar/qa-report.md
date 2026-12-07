# Source QA — al-mazar (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 87 |
| blocks | 2881 |
| source → extracted chars | 343,220 → 343,250 (-0.009% lost) |
| print page markers | 332 |
| footnote refs / bodies | 513 / 511 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x2: زیارة علي بن الحسین علیهما السلام
- duplicate chapter title x3: زیارة الشهداء
- duplicate chapter title x2: زیارة العبّاس علیه السلام
- 197 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 2 footnote reference(s) with no body (first: ch-006: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
