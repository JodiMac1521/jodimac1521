# Right answer, wrong formula: Should AI draft the feedback?

**Decision work sample · Fictional EdTech exercise**

**The decision.** Start with instructor-written feedback for known error patterns. Test rubric-based AI drafts for unfamiliar errors, with the instructor controlling scores and release.

## A concrete test case

An adult learner builds a budget sheet. Their total looks right because they typed the numbers directly into the formula. Change one input and their answer doesn’t update. The useful feedback points them to the formula and asks them to change an input to check it. “Correct total” alone misses the lesson.

## The workflow

```mermaid
flowchart TD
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
