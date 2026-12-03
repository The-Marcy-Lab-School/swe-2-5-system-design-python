# Design: Kingsbridge Repair Café

The organizer's description is in the [README](../README.md), and [`EXAMPLE-DESIGN.md`](EXAMPLE-DESIGN.md) shows a finished design document for a different system. Fill in all five sections below. Write it so that another developer could build the café's system from this document without asking you a single question.

## 1. Class diagram

Write the diagram in [Mermaid Live](https://mermaid.live) and paste its text into the code block below. Give every attribute its type and every method its return type, mark each one `+` public or `-` non-public, and label every relationship.

```mermaid
classDiagram
    class YourFirstClass {
        +an_attribute: str
        +a_method() None
    }
```

## 2. What each class owns

Copy this block once for each class in your diagram. Under **Non-public**, give one sentence for each non-public attribute/method (indicated with `-`) in that class saying what would go wrong if any code could reach it directly. For a non-public collection, also say what a method that reports on it hands back. Write "none" for a class with only public attributes/methods.

**`CLASS_NAME`**

- **Owns:** [the data this class holds]
- **Can do:** [the jobs this class performs]
- **Non-public:** [each `-` attribute/method, and what would go wrong if it were public]

## 3. Relationships

One bullet per relationship: which class refers to which, whether the reference is one-way (`->`) or bidirectional (`<->`), and the question that direction answers in one step. For a bidirectional reference, also say which object keeps the two sides in step.

- [Your relationships here]

## 4. Design strategies

**Coordinator:** [Your class name]

- **Collections it owns:** [your answer]
- **Rules it enforces:** [your answer]

**Status-driven behavior:** [Your class name]

- **Statuses:** [your answer]

**Intermediary:** [Your class name]

- **Connects:** [the two objects]
- **Data that belongs to the pairing:** [your answer]

**Status-by-method table.** Copy this block once for each status. Under each status, give one bullet for every method that can change the status, saying whether that method moves the object to a new status from here or is refused.

**`[A status]`**

- `[a_method()]`: [moves to a status, or refused]

**Creator.** For each connection, name the object that creates it, the method that does it, and the real-world action that choice mirrors.

- [Your answer here]

## 5. One design decision you struggled with

The options you saw, what each would have made easier or harder, and how you settled it. A decision about something you chose _not_ to build counts.

[Your decision here]
