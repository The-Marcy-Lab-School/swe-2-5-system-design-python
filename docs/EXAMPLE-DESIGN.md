# Example Design: Pet Adoption Center

This is a finished design document for the Pet Adoption Center, the system designed in the System Design lessons. Use it as a model for what each section of your own `DESIGN.md` should hold. Your design for the repair café will have different classes and different rules, so follow the format and the kind of reasoning, not the answers.

The Pet Adoption Center's requests:

> - Each shelter location needs a way to accept new pets to be put up for adoption and keep track of them.
> - Adopters need some way to apply for pet adoption.
> - The shelter needs a way to review applications and approve or reject them.
> - Adopters keep calling to ask which pets they have applied for, so each adopter should see a list of their own applications every time they log in.
> - Staff type phone numbers every which way, like (718) 555-0142, 718.555.0142, or 7185550142, so every adopter's phone number has to be stored the same way, as ten digits.
> - Once a pet is adopted, nobody else can adopt it.
> - An adopter can withdraw an application while it is pending or approved. If an approved application is withdrawn, the pet goes back up for adoption.

## 1. Class diagram

```mermaid
classDiagram
    class Shelter {
        +city: str
        -_pets: list
        -_adopters: dict
        -_applications: list
        +add_pet(pet) None
        +add_adopter(adopter) None
        +available_pets() list
        +apply(adopter, pet) Application
        +applications_for(pet) list
        +approve(application) None
        +reject(application) None
        +withdraw(application) None
    }
    class Pet {
        +name: str
        +species: str
        +age: int
        +available: bool
    }
    class Adopter {
        +name: str
        +email: str
        +phone: str
        +applications: list
    }
    class Application {
        +adopter: Adopter
        +pet: Pet
        -_status: str
        +status: str
        +approve() None
        +reject() None
        +withdraw() None
    }
    Shelter --> Pet : holds many
    Shelter --> Adopter : holds many
    Shelter --> Application : holds many
    Application --> Adopter : refers to one
    Adopter --> Application : holds many
    Application --> Pet : refers to one
```

## 2. What each class owns

**`Shelter`**

- **Owns:** its city, every pet up for adoption there, every registered adopter, and every application
- **Can do:** accept a pet, register an adopter with their phone number stored as ten digits, list the available pets, take in an application, list the applications for a pet, and approve, reject, or withdraw an application
- **Non-public:**
  - `_pets`: if any code could remove a pet from this list, a pet could disappear while its applications are still pending, and those adopters would be waiting on a pet the shelter no longer lists.
  - `_adopters`: every adopter has to come in through `add_adopter()`, which stores their phone number as ten digits. If any code could add an adopter directly, their number could be stored as `(718) 555-0142`, and a search for `7185550142` would never find them.
  - `_applications`: if any code could add an application to this list, it could be for a pet that has already been adopted, because only `apply()` checks that the pet is still available.
  - `available_pets()` and `applications_for(pet)` each hand back a new list, so code that changes the list it gets back can't change the shelter's pets or applications.

**`Pet`**

- **Owns:** its name, species, age, and whether it is still available
- **Can do:** nothing; it only holds facts
- **Non-public:** none

**`Adopter`**

- **Owns:** their name, email, phone number, and their own applications
- **Can do:** nothing; they only hold facts
- **Non-public:** none

**`Application`**

- **Owns:** the adopter who applied, the pet they applied for, and the application's status
- **Can do:** be approved, rejected, or withdrawn, each only from the right status
- **Non-public:**
  - `_status`: only `approve()`, `reject()`, and `withdraw()` may change it, so a status is always one of the four in the table below. If any code could set it, an application could jump from `'rejected'` straight to `'approved'`. `status` is a read-only property, so other code can still read it.

## 3. Relationships

- `Shelter -> Pet`, one-way. It answers "which pets are up for adoption here?" in one step. A pet never needs to find its shelter.
- `Shelter -> Adopter`, one-way. It answers "which adopter has this email?" in one step, because `_adopters` is a dictionary keyed by email.
- `Shelter -> Application`, one-way. It answers "which applications are there for this pet?" by searching one list.
- `Application -> Pet`, one-way. It answers "which pet is this application for?" in one step. The question "who has applied for this pet?" goes the other way, and the shelter answers it with `applications_for(pet)`.
- `Application <-> Adopter`, bidirectional. `application.adopter` answers "who applied?", which staff ask when they review an application. `adopter.applications` answers "which pets have I applied for?", which every adopter asks every time they log in. `Shelter.apply()` keeps the two sides in step: it adds each new application to the shelter's `_applications` and to the adopter's `applications`.

## 4. Design strategies

**Coordinator:** `Shelter`

- **Collections it owns:** `_pets`, `_adopters`, and `_applications`
- **Rules it enforces:** an application is only for a pet at this shelter that is still available; once one application for a pet is approved, every other pending application for that pet is rejected and the pet is no longer available; when an approved application is withdrawn, the pet becomes available again; and every adopter's phone number is stored as ten digits

**Status-driven behavior:** `Application`

- **Statuses:** `'pending'`, `'approved'`, `'rejected'`, and `'withdrawn'`

**Intermediary:** `Application`

- **Connects:** an adopter and a pet
- **Data that belongs to the pairing:** the status. Whether an application is pending or approved belongs to this adopter applying for this pet. It is not a fact about the adopter alone, who may have several applications, or about the pet alone, which may have several applicants.

**Status-by-method table.**

**`'pending'`**

- `approve()`: moves to `'approved'`
- `reject()`: moves to `'rejected'`
- `withdraw()`: moves to `'withdrawn'`

**`'approved'`**

- `approve()`: refused
- `reject()`: refused
- `withdraw()`: moves to `'withdrawn'`

**`'rejected'`**

- `approve()`: refused
- `reject()`: refused
- `withdraw()`: refused

**`'withdrawn'`**

- `approve()`: refused
- `reject()`: refused
- `withdraw()`: refused

**Creator.**

- `Shelter.apply(adopter, pet)` creates each `Application`. At a shelter, an adopter fills out a form, but the shelter's staff take it in, check that the pet is still available, and file it with the pet's other applications. So the shelter object creates the application too, and it can check the pet before the application exists.

## 5. One design decision you struggled with

I had to decide whether the reference between `Application` and `Adopter` should point one way or both ways. With a one-way reference, only `application.adopter` records who applied, and the shelter answers "which pets has this adopter applied for?" by searching its one list with a method such as `applications_from(adopter)`. That keeps only one place to update, but every adopter asks that question every time they log in, so the shelter would search its whole list on every login. With a bidirectional reference, `adopter.applications` answers it in one step, but there are two places that have to agree, so any method that removes an application or moves it to another adopter has to change both. I chose the bidirectional reference because the question is asked so often, and I made `Shelter.apply()` the one place that adds an application to both sides.
