# Source QA — al-mazar (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 86 |
| blocks | 2467 |
| source → extracted chars | 343,213 → 343,245 (0.0% lost) |
| print page markers | 332 |
| footnote refs / bodies | 513 / 514 |

## Blocking (0)

- none

## Warnings (8)

- duplicate chapter title x2: زیارة علي بن الحسین علیهما السلام
- duplicate chapter title x3: زیارة الشهداء
- duplicate chapter title x2: زیارة العبّاس علیه السلام
- 146 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 1 footnote reference(s) with no body (first: ch-013: ['2'])
- 2 orphan footnote body(ies) (first: ch-013: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
