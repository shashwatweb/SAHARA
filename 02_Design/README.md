# 02 – Project Design

This document describes the design of the SAHARA frontend prototype and the intended direction of the platform. Diagrams distinguish the current static prototype from proposed future functionality.

## 1. High-Level Architecture

```mermaid
flowchart TD
    U[Student / Visitor] --> UI[Web Interface]
    UI --> H[Home Section]
    UI --> M[Marketplace Section]
    UI --> C[Community Section]
    UI --> A[About Section]
    UI --> JS[JavaScript]
    JS --> B[Browser DOM]
    B --> UI
```

**Current implementation:** HTML, CSS and JavaScript run in the user's browser. There is no server, database, API or persistent user account system in this prototype.

## 2. Page / Module Structure

| Section | Purpose in current prototype |
|---|---|
| Home | Introduces the student community and platform purpose |
| Marketplace | Describes buying, selling, lending and exchanging resources |
| Community | Introduces the student question-sharing concept |
| About | Explains the purpose of SAHARA |

The navigation links move to the corresponding sections on the same page.

## 3. User Navigation Workflow

```mermaid
flowchart TD
    S([Start]) --> P[Open SAHARA webpage]
    P --> H[View Home section]
    H --> N{Choose navigation link}
    N -->|Marketplace| M[View Marketplace section]
    N -->|Community| C[View Community section]
    N -->|About| A[View About section]
    N -->|Home| H
    M --> N
    C --> N
    A --> N
```

## 4. Context-Level Data Flow (Conceptual)

```mermaid
flowchart LR
    Student[Student / Visitor] -->|Opens page and selects links| System[SAHARA Frontend]
    System -->|Displays page sections| Student
```

The current prototype does not collect or store marketplace listings or community questions. A future version may add forms and a backend to process this information.

## 5. Design Notes
- A single-page layout keeps the prototype simple to navigate.
- The navigation uses in-page section links.
- CSS provides a warm beige visual theme and a responsive layout for smaller screens.
- JavaScript currently logs a welcome message and navigation selections in the browser console.

## 6. Planned Design Extensions
A later version may include separate marketplace and community interfaces, validated forms, persistent storage, user authentication and moderation. These are proposed extensions and should not be described as implemented in the current prototype.
