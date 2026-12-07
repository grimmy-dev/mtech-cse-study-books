# M.Tech CSE study books

These are my study books for the M.Tech CSE continuous internal evaluation (CIE) tests. There is one Markdown book per subject for each test, and each one covers that test's syllabus and stops there.

I want to answer a question that describes a real situation, not repeat a page from memory. So every book explains the idea first, works problems step by step, and ends each topic with scenario problems that map an everyday situation to the concept. My first operating systems book ran to 64 pages of notes I could read but not use, which is why the books now look the way they do.

I wrote these with Claude as a study aid. Every fact carries a citation to a prescribed textbook, the facilitator slides or an official source.

## How a book is laid out

Each book reads like a short textbook, in the same order:

1. **Sources, contents and a coverage map** that links every syllabus topic to its section and source.
2. **One section per topic**, which opens with a one-line key idea, then gives the concept in plain paragraphs. Hard topics get more explanation than easy ones.
3. **Formulas** in a block, each with a table that names every symbol.
4. **Problems** in a code block each, written as given, steps and answer.
5. **Figures** from the textbook or the slides, each with its source and a short "How to read it" note.
6. **Scenario problems** that take a real situation and walk from the situation to the rule to the answer.
7. **A practice paper** in the test's pattern, and a **revision appendix** with a formula sheet, key terms and a figure index.

## Read the textbooks too

These books are the minimum for a test, not the subject. When you have time, read the textbook for depth:

1. Pick a topic you found thin or hard.
2. Follow its citation, such as `[H p.346]`, to that page. The source table at the top of each book maps every tag to its book and gives the page offset for the PDF.
3. Read the whole section around that page, not only the cited paragraph. The examples and figures in between are where the depth is.
4. Do the end-of-chapter problems for that section, then come back to the practice paper in the study book.

The textbooks are not in this repo. Buy or borrow your own copy, or use the free editions listed in the source tables where one exists.

## Layout

```
semester_1/
  semester_1_syllabus.pdf
  CIE1/
    <subject>.md     one study book per subject
    img/             figures for all subjects; each name starts with a subject prefix
```

A CIE folder is self-contained. To share one test's material, zip that folder.

## Semester 1, CIE 1

| Subject | Code | Scope | Book |
| --- | --- | --- | --- |
| Advanced Data Structures | MCE312IA | Unit I; Unit II without maximum flow | `semester_1/CIE1/advanced_data_structures.md` |
| Advanced Operating Systems | MCE313IB | Unit I; Unit II up to two-phase locks | `semester_1/CIE1/advanced_operating_systems.md` |
| Advanced Cloud Native Systems and Distributed Computing | MCE314TA | Units I and II | `semester_1/CIE1/cloud_native_distributed_computing.md` |
| Applied Machine Learning | MCE315AB | Units I and II | `semester_1/CIE1/applied_machine_learning.md` |
| Linear Algebra and Probability Theory | MMA211TB | Unit I; random variables from Unit IV | `semester_1/CIE1/linear_algebra_probability.md` |
| AI for Engineers | MCS216TB | Unit I | `semester_1/CIE1/ai_for_engineers.md` |
| Intellectual Property Rights | HSS217TA | Unit I | `semester_1/CIE1/intellectual_property_rights.md` |

## Sources and checks

- Worked problems come from a textbook or the slides, with the page or slide cited. A script recomputed every number. Where a source prints a wrong digit, the book says so next to it and gives the checked value.
- Scenario problems are mine. They apply the cited rules to everyday situations; any number in them is there to illustrate, not taken from a source.
- Where the slides were thin, I filled gaps only from open-licence textbooks and official documentation (for example Erickson's *Algorithms*, Morin's *Open Data Structures*, OSTEP, grpc.io, the Indian Patents Act and WIPO booklets). Each book's source table names them.

## Limits

- A citation is only as good as my check of it. If a page does not match, open an issue.
- Where no source I had covered a topic, the book says so and leaves it out. For example, the IPR book does not cover Bayer v. Natco, because none of my sources describe it.

If you would like to contribute, you are welcome.
