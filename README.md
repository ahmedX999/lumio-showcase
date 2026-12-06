# Lumio by Zuryen

An exam-preparation companion built on **your own course material**. Add your slides and
notes, ask questions and get answers that cite the exact page, practise the topics you are
weakest at, review flashcards on a schedule, and sit a timed mock exam.

**Live app:** <https://lumio.zuryen.de> (invitation only, English and French)

> This repository is a **showcase**: what Lumio does and how it is built. The source code
> is private.
>
> The screenshots come from a local build with a sample document and a stand-in model,
> so the answers simply quote the page and the app shows a "demo mode" notice. Screens
> that depend on real AI output (topics, quizzes, mock exams) are described below instead
> of shown with placeholder text.

| Cited answer | The cited page |
|---|---|
| ![A cited answer](screenshots/04-cited-answer-light.png) | ![The source page](screenshots/05-source-page-light.png) |

## The idea

General assistants already answer questions. What a student preparing an exam lacks is the
loop that connects everything: what to study next, proof of having learned it, and a way
to check every claim against the page it came from.

Lumio never claims to predict an exam. It says "not in your material" when the material
does not answer, and only then offers a clearly labelled general answer.

## What it does

- **Courses with an exam date**, and files in PDF, PowerPoint or Word, up to 300 pages each.
- **Cited answers.** Every claim points to a document and page. Click a citation and the
  page opens beside the answer as a picture, with its text behind a tab.
- **An honest "not in your material."** The student chooses whether to see a labelled
  general-knowledge answer.
- **Scans and pictures are read too.** Scanned pages are recognised on the student's own
  device, and pages with figures can be read by AI in the background, always marked
  "Read by AI. Check it against the picture."
- **A topic map** for each course, found automatically and fully editable.
- **Diagnostic and practice quizzes** built from weak and unseen topics: multiple choice
  graded by rule, short answers graded against the source, hints first and a solution last.
- **Flashcards with spaced review.** Cards come from the topics or are written by the
  student, and a scheduler decides when each comes back.
- **Mastery per topic,** shown only when there is enough data to mean something.
- **Timed mock exams** written from the material, with each question double-checked by a
  second pass, a clock that the server enforces, and results per topic.
- **Dispute a grade or report a bad question,** and it stops counting.
- **Delete anything,** a document, a course or the whole account, including derived data.
- **Daily allowance** shown to the student, and an interface in English and French.

## Screens

| | Light | Dark |
|---|---|---|
| Sign-up from an invitation | ![](screenshots/01-sign-up-light.png) | ![](screenshots/01-sign-up-dark.png) |
| Course, materials and the panel | ![](screenshots/03-materials-light.png) | ![](screenshots/03-materials-dark.png) |
| Cited answer | ![](screenshots/04-cited-answer-light.png) | ![](screenshots/04-cited-answer-dark.png) |
| The cited page | ![](screenshots/05-source-page-light.png) | ![](screenshots/05-source-page-dark.png) |

| Not in your material | First visit |
|---|---|
| ![](screenshots/06-not-in-material-light.png) | ![](screenshots/02-home-empty-light.png) |

## Architecture

A modular monolith: one API service that also runs the background jobs. Replacing a
provider means writing one adapter.

```mermaid
flowchart LR
    Student(["Student's browser<br/>React app<br/>PDF viewer + on-device OCR"]) -->|HTTPS, session cookie| API
    Student -->|short-lived signed links| Files
    subgraph Backend["API service"]
        API["api: routes"] --> Services["services: use cases"]
        Services --> Domain["domain: mastery, grading,<br/>quotas, scheduling"]
        Worker["worker loop<br/>same process"] --> Services
    end
    Services --> DB[("PostgreSQL + pgvector")]
    Services --> Files[("Object storage<br/>uploaded files")]
    Services --> AI["AI models<br/>embeddings and writing"]
    Services --> Mail["Zuryen Mail"]
```

### From upload to a searchable course

```mermaid
flowchart LR
    Up["Browser uploads directly<br/>to storage"] --> Check["Check type by content,<br/>size, pages, archive expansion"]
    Check --> Extract["Extract text page by page<br/>in a time-limited process"]
    Extract --> Scan{"Page has<br/>no text?"}
    Scan -->|yes| OCR["Read on the device,<br/>or by AI in the background"]
    Scan -->|no| Chunk
    OCR --> Chunk["One passage per page,<br/>long ones split"]
    Chunk --> Embed["Embeddings<br/>stored with the passage"]
    Embed --> Ready["Ready to ask about"]
```

### Answering a question

```mermaid
sequenceDiagram
    actor S as Student
    participant A as API
    participant DB as PostgreSQL
    participant M as AI model
    S->>A: question
    A->>A: rewrite follow-ups into a standalone question
    A->>DB: vector search + keyword search, this course only
    DB-->>A: candidate passages
    A->>A: merge by reciprocal rank fusion, keep the best
    alt nothing relevant
        A-->>S: "Not in your material" + offer a labelled general answer
    else evidence found
        A->>M: question + passages (marked as data, not instructions)
        M-->>A: streamed answer with passage labels
        A->>A: drop labels that were not in the context,<br/>map the rest to document and page
        A-->>S: answer with citations that open the page
    end
```

### The study loop

```mermaid
flowchart LR
    Material["Course material"] --> Topics["Topic map"]
    Topics --> Diag["Diagnostic"]
    Diag --> Practice["Practice on weak topics"]
    Practice --> Cards["Flashcards, spaced review"]
    Cards --> Mastery["Mastery per topic"]
    Mastery --> Mock["Mock exam"]
    Mock --> Mastery
    Mastery -->|weakest first| Practice
```

### Background jobs without a queue service

Jobs live in a table and are claimed with a lease. Work is cut into small, repeatable
steps, so a restart picks up where it stopped without duplicates.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running: claimed with a lease
    Running --> Queued: lease expires or a step fails<br/>(tried at most 3 times)
    Running --> Done: all steps finished
    Running --> Failed: out of tries, reason kept
    Done --> [*]
    Failed --> [*]
```

### Layers

```mermaid
flowchart TB
    Api["api<br/>HTTP routes and schemas"] --> Services
    Services["services<br/>use cases"] --> Domain["domain<br/>entities and rules, no frameworks"]
    Services --> Ports["ports<br/>interfaces for storage, models, email, clock"]
    Adapters["adapters<br/>SQL, object storage, AI providers, parsers, email"] -.implement.-> Ports
```

`domain`, `ports` and `services` import no framework, driver or provider, and a test
enforces it.

## Engineering highlights

- **Citations you can trust.** The server discards any citation the model invents, and maps
  the valid ones to a real document and page. A page's text and its picture are both shown.
- **Hybrid retrieval.** Vector and keyword search merged by reciprocal rank fusion, with
  English and French language configurations, scoped to one student's course first.
- **Prompt-injection aware.** Document text is marked as data, models get no tools or
  actions, and output is shown as plain text, never raw HTML. A scanned page that tells the
  reader to ignore its instructions is transcribed, not obeyed.
- **Isolation tested on every endpoint** with two-user tests. Another student's object
  answers "not found".
- **Fair use.** Per-student and global daily allowances, shown to the student, so one
  person cannot use up the day for everyone.
- **Spaced repetition** with a standard, open scheduling algorithm, and review that needs no
  AI call at all, so it works even when the model is busy.
- **An evaluation set** for retrieval, answers and grading, kept separate from the unit
  tests.
- **Typed end to end.** OpenAPI contract with generated frontend types, strict typing in
  both languages, accessibility checks in light and dark in every browser test.
- **Portable infrastructure.** Plain PostgreSQL, S3-compatible storage, configuration only
  through environment variables, and nothing persistent on local disk.
- **Infrastructure as code.** Docker for containerization, Terraform for provisioning, Ansible for configuration and Kubernetes for orchestration.

## Tech stack

| Area | Choices |
|---|---|
| Backend | Python, FastAPI, Pydantic, SQLAlchemy Core, Alembic, psycopg |
| Data | PostgreSQL with pgvector, S3-compatible object storage |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Router and Query, i18next |
| Documents | pdf.js, Tesseract.js (in the browser), pypdfium2, python-pptx, python-docx |
| Learning | FSRS spaced-repetition scheduler |
| Quality | pytest, Ruff, mypy, Bandit, pip-audit, Vitest, Playwright, axe |
| Infrastructure | Docker, Kubernetes, Terraform, Ansible |
| Hosting | Cloudflare (website and AI), Render (API) |

## Status

Invitation-only preview. Milestones 0 to 5 (accounts, cited answers, practice, review, mock
exams, scans) and AI-read picture pages are live. Next: a security and privacy review before
more testers are invited.

## About

Part of the Zuryen family of products. Built by [@ahmedX999](https://github.com/ahmedX999).

Copyright © Zuryen. All rights reserved. The text and screenshots here may be shared with
credit. The source code is not published.
