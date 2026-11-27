# M.Tech CSE study books

These are my study books for the M.Tech CSE continuous internal evaluation (CIE) tests. There is one Markdown file per subject for each test. Each one covers the syllabus for that test and stops there. My first operating systems book ran to 64 pages, which was too long to revise from, so every book now aims for coverage without repetition.

I wrote these with Claude as a study aid. I checked every fact against a prescribed textbook, the facilitator slides or an official source, and each fact carries a page or slide citation.

## Read the textbooks too

These books are the minimum for a test, not the subject. When you have time, read the textbook for depth:

1. Pick a topic you found thin or hard.
2. Follow its citation, such as `[H p.346]`, to that page in the textbook. The source table at the top of each book maps every tag to its book and gives the page offset for the PDF.
3. Read the whole section around that page, not only the cited paragraph. The examples and figures in between are where the depth is.
4. Do the end-of-chapter problems for that section, then come back to the "Exam practice" questions in the study book.

The textbooks are not in this repo. Buy or borrow your own copy, or use the free editions listed in the source table where one exists.

## Layout

```
semester_1/
  CIE1/
    <subject>.md     one study book per subject
    img/             figures for all subjects, each name starts with a subject prefix
```

A CIE folder is self-contained. To share one test's material, zip that folder.

## Semester 1, CIE 1

| Subject | Code | Book |
| --- | --- | --- |
| Advanced Operating Systems | MCE313IB | `semester_1/CIE1/advanced_operating_systems.md` |
| Advanced Data Structures | MCE312IA | `semester_1/CIE1/advanced_data_structures.md` |
| Advanced Cloud Native Systems and Distributed Computing | MCE314TA | `semester_1/CIE1/cloud_native_distributed_computing.md` |
| Applied Machine Learning | MCE315AB | `semester_1/CIE1/applied_machine_learning.md` |
| Linear Algebra and Probability | MMA211TB | `semester_1/CIE1/linear_algebra_probability.md` |
| AI for Engineers | MCS216TB | `semester_1/CIE1/ai_for_engineers.md` |
| Intellectual Property Rights | HSS217TA | `semester_1/CIE1/intellectual_property_rights.md` |

## How each book is built

- Paragraphs with the key terms and facts in bold, and tables only where they compress facts.
- Worked examples come only from a textbook or the slides, with the page cited. There are no invented numericals.
- Figures are crops of textbook figures or slide pages, cited by figure number.
- Each book ends with test-style questions with split marks and a short revision appendix.

## Limits

- A citation is only as good as my check of it. If a page does not match, open an issue.
- Where a source was unreachable, the book says so. For example, the case facts in the IPR book are not yet verified against court records.

**IF you would like to contribute to this repo, you are always welcomed :)**
