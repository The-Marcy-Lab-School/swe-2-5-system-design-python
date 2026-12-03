# Rubric: System Design

Your instructor grades `docs/DESIGN.md` by reading it against this rubric. Read the rubric before you start, and again before you submit, so that you can check your own work the way your instructor will.

## Points

- Each of the five sections of `DESIGN.md` is worth 3 points, for 15 points.
- Writing quality, across the whole file, is worth 3 points.
- The total is **18 points**. You complete the assignment with 14 points or more.

## How each section is scored

Your design is judged against the organizer's description, not against one correct design. Many different designs meet every rule in the description. A design whose classes, names, statuses, or reference directions differ from a classmate's still earns full marks when it enforces every rule in the description and gives a reason for every decision the section asks about.

Each section below lists its asks. Your instructor marks each ask as addressed or not, then counts the defects in the section. A defect is any one of these:

- **An ask left unaddressed.**
- **A rule with no owner.** A rule from the organizer's description that no class in your design enforces, or that two classes each enforce half of. Each rule counts separately.
- **A misleading statement.** A statement or design choice that would lead a reader who believed it to get something wrong. For example, a reason for a `-` that names no consequence, such as "because it is private", or a status-by-method entry that allows a step the description forbids.
- **A term used incorrectly.**
- **Two sections that disagree.** For example, section 2 puts a collection in one class and the diagram puts it in another. This counts once, in the later section.

A mistake repeated within one section counts once. For example, missing types on four attributes is one defect.

A correct decision with a short reason costs no points. Your instructor may name a fuller reason in their feedback so that you can go further.

| Score              | What it takes                                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| **3 - Exemplary**  | No defects.                                                                                                                        |
| **2 - Proficient** | Exactly one defect.                                                                                                                |
| **1 - Developing** | Two or three defects.                                                                                                              |
| **0 - Incomplete** | Four or more defects, **or** the section is not attempted, **or** it shows a fundamental misunderstanding of the idea it is about. |

## The five sections

### 1. Class diagram

Asks:

- A class for each thing in the description that has facts or actions of its own.
- Every fact in the description stored as an attribute of some class.
- A data type on every attribute (int, string, list, etc...)
- A return data type on every method
- `+` or `-` on every attribute and method indicating public (`+`) or non-public (`-`)
- A label on every relationship.

### 2. What each class owns

Asks:

- An entry for every class in the diagram, naming the data it owns and what it can do.
- One sentence for every `-` in the diagram, saying what would go wrong if any code could reach it directly.
- For each non-public collection, what a method that reports on it hands back.

Missing reasons count as one defect however many are missing. A method that hands back the collection itself is a misleading statement, because any code that receives the collection could then change it without the class's rules running.

### 3. Relationships

Asks:

- One bullet for every relationship in the diagram.
- Whether each relationship is one-way or bidirectional.
- The question each direction answers in one step.
- For a bidirectional relationship, the object that keeps both sides in step.

### 4. Design strategies

Asks:

- The coordinator, with the collections it owns and the rules it enforces.
- The status-driven class, with its statuses.
- The intermediary, with the two objects it connects and at least one piece of data that belongs to the pairing rather than to either object.
- The status-by-method list: an entry for every status, a bullet under each status for every method that changes the status, and every bullet agreeing with the organizer's description.
- For each connection, the object that creates it, the method that does it, and the real-world action that choice mirrors.

Every rule in the organizer's description needs an owner, and each rule with no owner is a separate defect in this section. Finding the rules is part of the assignment, so read the description one sentence at a time and point to the class and method that keeps each rule.

### 5. One design decision you struggled with

Asks:

- At least two options.
- What each option would make easier or harder.
- The reason that settled it.

A decision that is not about your design, such as which tool you used to draw the diagram, leaves the first ask unaddressed.

## Writing quality

Writing quality is scored once for the whole file, from 0 to 3 points, by counting how many of two kinds of mistake appear:

- **Proofreading.** A slip you would fix on sight once it was pointed out: a misspelling, a missing or duplicated word, an unclosed backtick, or a Mermaid block that does not draw. This kind counts when such slips appear in more than one section, or more than twice within one section.
- **Clarity.** A sentence that contradicts another statement in the file, or whose meaning is still wrong once its grammar is fixed.

| Score              | What it takes                             |
| ------------------ | ----------------------------------------- |
| **3 - Exemplary**  | Neither kind of mistake appears.          |
| **2 - Proficient** | One kind of mistake appears.              |
| **1 - Developing** | Both kinds of mistake appear.             |
| **0 - Incomplete** | The file cannot be understood as written. |

Before you submit, view `docs/DESIGN.md` on github.com to check that your diagram draws, then read the file once for typos and once to check that every section agrees with your diagram.
