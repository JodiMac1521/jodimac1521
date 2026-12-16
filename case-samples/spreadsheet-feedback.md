# Right answer, wrong formula: Should AI draft the feedback?

**Decision work sample · Fictional EdTech exercise**

**The decision.** Start with instructor-written feedback for known error patterns. Test rubric-based AI drafts for unfamiliar errors, with the instructor controlling scores and release.

## A concrete test case

An adult learner builds a budget sheet. Their total looks right because they typed the numbers directly into the formula. Change one input and their answer doesn’t update. The useful feedback points them to the formula and asks them to change an input to check it. “Correct total” alone misses the lesson.

[Download the one-page V2 PDF](./spreadsheet-feedback-v2.pdf)

## A useful hint beats “correct total”

**Illustrative submission:** B2 is 40 and B3 is 60. The learner types `=40+60` in B4. It correctly shows 100, but if B2 changes to 45, B4 stays at 100. Feedback I’d give: “Change the first input. What happens to your total? Check whether your formula points to the cells that hold the amounts.”

## The workflow

```mermaid
flowchart TD
    classDef default fill:#fff0e3,stroke:#e79956,color:#142b42,rx:8,ry:8;
    A["Learner submits sheet"] --> B["Check the total, formula, and response to an input change"]
    B --> C{"Known error pattern?"}
    C -->|Yes| D["Use instructor-written feedback"]
    C -->|No| E["AI drafts feedback from the rubric"]
    D --> F["Instructor checks feedback and controls grade and release"]
    E --> F
    F --> G["Learner revises and retries"]
```

## How I’d decide

Compare the feedback bank and AI drafts on the same de-identified practice submissions. Check whether each correctly identifies the error and gives the learner a next step without giving away the answer. In a small instructor-reviewed trial, track correction on the next attempt and instructor review time.

**Decision rule:** Keep the feedback bank unless AI helps learners fix errors it misses without creating more instructor work. No student data, deployment, or results are represented in this sample.
