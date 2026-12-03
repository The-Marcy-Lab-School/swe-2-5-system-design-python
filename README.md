# System Design: Diagrams and Decisions

Design a system from a stakeholder's description before any of it is written, and give a reason for every decision.

**Practicing:** class diagrams, public and non-public members, one-way and bidirectional references, coordinators, status-driven behavior, intermediary classes, creator responsibility

- [AI Use on This Assignment](#ai-use-on-this-assignment)
- [Setup](#setup)
- [Before You Start](#before-you-start)
  - [Syntax to recognize](#syntax-to-recognize)
- [Design the Repair Café](#design-the-repair-café)
- [Submitting](#submitting)
- [Good luck!](#good-luck)

## AI Use on This Assignment

**Tutor mode, for this whole quarter.** The AI explains, questions, quizzes, and critiques, and you write every line you submit.

For this assignment that means asking it to find a rule in the brief that no class in your diagram enforces, to tell you which responsibility in your design is ambiguous, or to argue for the reference direction you rejected. Do not ask it to draw the diagram or to write any part of `DESIGN.md`. You will defend every line of `DESIGN.md` out loud, and in Mod 3 you will hand a design document like this one to a model and judge what it builds. A design you did not reason through gives you nothing to judge it against. Paste this at the start of a chat and it will hold for the rest of the conversation:

> You are acting as a tutor. Your job is to question my design decisions, point out rules from the brief that my design does not enforce, and explain the concepts I need to know — but do not draw my diagram or write any part of my design document. Ask me guiding questions to make sure I am thinking critically, and tell me when my reasoning is wrong or imprecise.

You own every line you submit, and you will be asked to explain it.

## Setup

Clone your repository in `development/mod-2` and then `cd` into it. Make a draft branch before you start.

```sh
git clone [your_repo]
cd [your_repo]
git checkout -b draft
```

Draw your diagrams in [Mermaid Live](https://mermaid.live). When a diagram is done, copy its text into the markdown file as a code block marked `mermaid`. GitHub draws the diagram from that text when you view the file on github.com.

Push before it is finished. Your instructor grades this against [`RUBRIC.md`](RUBRIC.md), so treat submitting as a checkpoint rather than a finish line and come back to improve it.

## Before You Start

Skim this section before you read the lessons, so you know what to look for in them.

This assignment is all design, and you write no code. You submit one file, `DESIGN.md`, which has the same sections as the design document your project asks for, so this assignment is practice for that document.

[`EXAMPLE-DESIGN.md`](EXAMPLE-DESIGN.md) is a finished design document for the Pet Adoption Center, the system designed in the lessons. Read it before you start your own, so you know what each section should hold.

<details>
<summary><strong>Ideas to look for</strong> — the ideas behind the questions, if you want them up front</summary>

| Idea                                                                                                                                                                                                                                                          | Lesson |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| **System design** is deciding which classes exist, what each is responsible for, and how they relate — before writing code. A diagram is where those decisions get recorded.                                                                                  | 2.8    |
| Three questions turn a description into classes. The things in the system are your classes. The facts about each thing are its attributes. The actions in the system, and the thing that performs each one, are its methods.                                  | 2.8    |
| On a class diagram, `+` marks a public attribute or method and `-` marks a non-public one. Every `-` needs a reason you can say in one sentence: what would go wrong if any code could reach it directly.                                                     | 2.8    |
| A reference between two classes points one way or both. Each direction makes one question easy to answer, and pointing both ways gives you two places to keep in step.                                                                                        | 2.8    |
| A class with more than four responsibilities has more than four reasons to change. Method names carrying a prefix, like `invoice_total`, are the signal: the prefix is doing the work a class name should do.                                                 | 2.8    |
| Every system has a **coordinator** — one object that owns the collections and is the only place the rules about changing them live. A method that reports on a collection returns a **new list**, so handing out the answer does not hand out the collection. | 2.9    |
| **Status-driven behavior** means an object holds a status and each method checks it before acting, so an invalid step is refused rather than performed.                                                                                                       | 2.9    |
| A **status-by-method table** says what each method does from each status: it moves the object to a new status, or it is refused. Every entry is one test. | 2.9 |
| Data belonging to a pairing rather than to either side needs a class of its own — an **intermediary**, holding a reference to both plus the data of the connection.                                                                                           | 2.9    |
| **Creator responsibility** is deciding which object creates a connection. The entity that performs the action in the real world is usually the answer.                                                                                                        | 2.9    |

</details>

### Syntax to recognize

A class diagram written in Mermaid. Each attribute has a type and each method has a return type:

```mermaid
classDiagram
    class Venue {
        -_reservations: list
        +reservations() list
        +book(attendee, event) Reservation
    }
    class Reservation {
        +attendee: Attendee
        +event: Event
        -_status: str
        +pay() None
    }
    Venue --> Reservation : holds many
```

GitHub draws the diagram above from this text, which is what you write in Mermaid Live:

```plaintext
classDiagram
    class Venue {
        -_reservations: list
        +reservations() list
        +book(attendee, event) Reservation
    }
    class Reservation {
        +attendee: Attendee
        +event: Event
        -_status: str
        +pay() None
    }
    Venue --> Reservation : holds many
```

A status-by-method table, written as a list. Each status gets a bold heading, and each method gets a bullet saying what it does from that status:

```markdown
**`'reserved'`**

- `pay()`: moves to `'paid'`
- `check_in()`: refused

**`'paid'`**

- `pay()`: refused
- `check_in()`: moves to `'checked_in'`

**`'checked_in'`**

- `pay()`: refused
- `check_in()`: refused
```

## Design the Repair Café

The Kingsbridge Repair Café is a free repair event held every Saturday at a community center in the Bronx. Neighbors bring broken things, and volunteer fixers repair them. Here is how the café's organizer describes what she needs:

> "When a neighbor arrives, someone at the front desk takes their name and a phone number we can text, and writes up a ticket for each thing they brought: what it is, what's wrong with it, and whether it's electrical, clothing, or furniture. One person can check in at most three items in a day (otherwise the line gets backed up). Tickets are tracked in a list of jobs to be picked up until a fixer takes one. Each fixer has a list of skills, and only a fixer who does electrical work can take an electrical item — that's a safety rule, not a preference. A fixer works on one item at a time. When they finish, they write a note about what they did, mark the item either fixed or not fixable, and record how many minutes it took, and then we text the owner. If an owner has to leave before their item comes back from the fixer, they can withdraw it, but only while it's still waiting. At the end of the day I need to see which tickets are still waiting, and I post a sign showing how many items we fixed and how much volunteer time that took, written like '6 h 45 min'."

Design this system in `DESIGN.md`, which has five sections:

1. **Class diagram** — every class, every attribute with its type, every method with its return type, every attribute and method marked `+` or `-`, and every relationship labeled.
2. **What each class owns** — for each class, the data it owns, what it can do, and one sentence for every `-` saying what would go wrong if any code could reach it directly.
3. **Relationships** — one line per relationship: which class refers to which, whether the reference is one-way or bidirectional, and the question that direction answers in one step.
4. **Design strategies** — the class that is your coordinator, your status-driven class, and your intermediary; the status-by-method table; and which object creates each connection.
5. **One design decision you struggled with** — the options you saw, and how you settled it.

Each section is worth 3 points, and writing quality across the whole file is worth 3 more. [`RUBRIC.md`](RUBRIC.md) lists what each section is checked for.

Every rule in the organizer's description needs a class that enforces it. Before you submit, read the description one sentence at a time and point to the class and method that keeps each rule.

## Submitting

```sh
git add -A
git commit -m "your message"
git push
```

Pushing tells GitHub to check how many sections of `DESIGN.md` still hold their placeholder text, which you can see in the **Actions** tab. Your instructor reads what you wrote and replies on your pull request, so open a pull request to your instructor for feedback.

## Good luck!

Every system you build from here starts as a design like this one, and your project's `DESIGN.md` asks for most of the same decisions. You got this!
