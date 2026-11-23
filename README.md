# C++ Class Review Kit

*Compiled by Randall Desmond, rdesmond@rmd3.com, by directing Claude AI.*

A set of six PDFs for reviewing a C++ class to make sure it is sound: memory-safe, exception-safe, thread-safe, well-designed and maintainable. The set starts with a 73-item checklist in priority order. Companion guides explain why each item matters, which problems the checklist prevents, how to detect those problems with tools, and how well AI code reviewers handle them.

## The documents

| File | Pages | What it is | Use it when |
|---|---|---|---|
| `cpp_class_review_checklist.pdf` | 4 | The checklist: 73 items in 8 priority sections, with tick boxes and fields for class, reviewer and date. | Doing a review. Print it or fill it in. |
| `cpp_class_review_checklist_annotated.pdf` | 9 | The same checklist with a "Why it matters" explanation under each item. | Learning the checklist, or when a reviewer or author asks why an item matters. |
| `cpp_class_review_checklist_benefit_harm.pdf` | 17 | The annotated checklist plus a two-column table under each item: the **benefit** of following the rule and the **harm** of not following it. | Teaching, onboarding, or making the case for a rule in a team discussion. |
| `cpp_class_review_problems_prevented.pdf` | 4 | The 13 underlying problems the checklist protects against, ranked worst to least bad, each with a "Prevented by" list of checklist items. | Seeing the big picture, or deciding where to focus a review with limited time. |
| `cpp_class_review_detection_guide.pdf` | 11 | How each item (Part A) and each problem (Part B) can be caught: at compile time, at run time with special build flags, while debugging, and after a crash. Includes specific compiler warnings, clang-tidy checks, sanitizers and debugger techniques. | Setting up CI, choosing tools, or investigating a bug. |
| `cpp_class_review_ai_reviewers.pdf` | 4 | How well current AI code reviewers handle each checklist item and problem, their common failure modes, and how to use them well. Written November 2026, with sources. | Deciding how to fit AI review into your process. |

## How the documents fit together

- **Item numbers (1–73) are the same in every document.** The three checklist editions are identical apart from the extra material, so you can review with the short version and look up an item in the annotated one.
- **Problem numbers (1–13) are the same** in the problems guide, Part B of the detection guide and the AI reviewers guide. Each problem keeps the same colour throughout, from dark red (worst) to slate blue (least bad).
- Cross-references point back to the checklist: for example, "Prevented by: 1, 3, 4, 5…" lists checklist item numbers.

## The checklist's priority sections

1. **Critical:** Resource ownership and memory safety (items 1–14)
2. **High:** Class invariants, construction and exception safety (15–24)
3. **High:** Interface design and const-correctness (25–37)
4. **Medium-high:** Concurrency and thread safety (38–44)
5. **Medium:** Inheritance and polymorphism (45–52)
6. **Medium:** Performance and efficiency (53–59)
7. **Standard:** Modern C++ practice and code hygiene (60–67)
8. **Standard:** Testing and documentation (68–73)

Work from top to bottom. Items within each section are also in priority order. The checklist ends with a suggested sign-off rule:

- Priority 1–2 items must pass before the code is merged.
- Priority 3–5 failures need either a fix or a written reason.
- Priority 6–8 items can be tracked as follow-up work.

Concurrency (section 4) only applies to classes used from more than one thread. When it applies, treat it as near the top: data races are the second-worst problem in the problems guide.

## Suggested ways to use the set

- **For a single review:** use the plain checklist. If an item is unclear, look it up in the annotated edition.
- **For a team standard:**
  - Adopt the checklist and its sign-off rule.
  - Turn on the compile-time checks and sanitizer builds from the detection guide in CI, so that people review only what tools can't check.
  - Use the benefit and harm edition when onboarding new team members.
- **When short on time:** review the items that guard against problems 1–5 in the problems guide.
- **With an AI reviewer:** give it the checklist and ask it to cite item numbers. Point it at the items tools can't check. See the AI reviewers guide for where it helps and where it doesn't.

## Notes

- The checklist targets modern C++ (C++17 and later) and mentions C++20, C++23 and C++26 features where relevant.
- Tool names, flags and check names were accurate as of November 2026. Compilers and analysers change, so check the current documentation for your toolchain.
- The benchmark figures in the AI reviewers guide mostly come from vendors and individual teams, not peer-reviewed studies. Treat them as a rough guide; they will date quickly.
