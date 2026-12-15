# Source QA — man-la-yahduruh-al-faqih (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 719 |
| blocks | 27092 |
| source → extracted chars | 3,924,294 → 3,938,175 (0.0% lost) |
| print page markers | 2487 |
| footnote refs / bodies | 9521 / 9509 |

## Blocking (0)

- none

## Warnings (10)

- duplicate chapter title x4: هوية الكتاب
- duplicate chapter title x6: صلاة أخرى للحاجة
- duplicate chapter title x2: ( صلاة أخرى للحاجة )
- duplicate chapter title x4: تعريف مرکز
- duplicate chapter title x3: فهرس الموضوعات
- 82 paragraph(s) shorter than 12 chars — check for fragments
- 97 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست المقدمة; فهرست الكتاب; تعريف مرکز
- 34 footnote reference(s) with no body (first: ch-012: ['7'])
- 22 orphan footnote body(ies) (first: ch-012: ['2'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
