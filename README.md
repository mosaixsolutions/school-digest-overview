# School Digest

Gathers assignments and grades from several school systems and turns them into one short email or text. Built with
Claude Code for busy families.

![School Digest daily text and email, example data](images/digest.png)

*Every name, class and grade shown is made up.*

## What a parent sees

- **What needs attention:** missing work and low grades come first.
- **What is coming:** tests, quizzes and homework for the week ahead.
- **What to ask:** one good question per subject, in place of "how was school?"

## How it works

```mermaid
flowchart TB
  A["School calendars and grades"] --> B["Code sorts dates, grades and alerts"]
  B --> C["AI writes topic notes and questions"]
  C --> D["Code builds the email or text"]
  D --> E["Parent or student"]
```

| Decision | Reason |
|---|---|
| **Code handles facts** | Dates, grades and alerts must be right every time. |
| **AI handles wording** | A model explains the topic and suggests a question. |
| **Names stay private** | Children's names are removed before any text reaches the model. |
| **It runs unattended** | A scheduled cloud job sends each edition and raises an alarm on failure. |

## Why the code is private

The project works with student records, so this page shows the design without the integrations.

## Rights

Shared for viewing only; see [LICENSE](LICENSE).
