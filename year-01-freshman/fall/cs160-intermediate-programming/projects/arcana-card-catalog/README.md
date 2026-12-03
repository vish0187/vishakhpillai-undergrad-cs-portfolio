<div align="center">

# Arcana Card Catalog

### A Java collection manager growing from my CS160 inheritance project

**Java · OOP · Inheritance · Polymorphism**

🟡 **Independent Extension · In Development**

[CS160 Home](../../README.md) · [Coursework Origin](../../coursework/mystical-creature-cards/README.md)

</div>

---

## Why this project

In CS160 Program 2, I modeled collectible cards using a three-level inheritance hierarchy:

```text
CollectorCard → FantasyCard → CreatureCard
```

The course test program also placed all three object types into one `CollectorCard[]`, which showed how related objects can be handled through a shared base type.

**Arcana Card Catalog** extends that exact idea into a small application for organizing and exploring a collection of cards.

## Coursework → Extension

| What I built in class | What I plan to add independently |
|---|---|
| Card inheritance hierarchy | Collection management |
| Constructors and `super` | Add/remove catalog operations |
| Getters and setters | Search and filtering |
| Overridden `toString()` | Consistent card display |
| Mixed `CollectorCard[]` | Polymorphic catalog operations |

The left column is completed coursework. The right column is the portfolio extension and will only be marked complete when implemented.

## Planned Experience

```text
                    ┌──────────────────┐
                    │   Card Catalog   │
                    └────────┬─────────┘
                             │
             ┌───────────────┼───────────────┐
             ▼               ▼               ▼
       Add / Remove        Search          Browse
             │               │               │
             └───────────────┼───────────────┘
                             ▼
                  ┌─────────────────────┐
                  │ CollectorCard model │
                  └──────────┬──────────┘
                             │
                       FantasyCard
                             │
                       CreatureCard
```

## Target v1.0

The first meaningful version will aim to:

- maintain a collection of different card types
- add and remove cards
- search cards by title
- filter creature cards by element
- display all cards through their shared base type
- demonstrate overridden behavior across the hierarchy
- provide a clean command-line interface
- include automated tests for catalog operations

## Why this is useful portfolio work

This project lets me demonstrate OOP through behavior rather than just definitions. The goal is to show why inheritance and polymorphism can be useful when multiple related object types need to coexist in one application.

It also gives me room to practice collection handling, searching, program structure, testing, and user-facing CLI design as those skills develop in CS160.

## Build Roadmap

- [x] **Course foundation** · Design and implement the three-level inheritance model
- [x] **Course validation** · Pass the CS160 grading suite (34/34)
- [ ] **v0.1** · Recreate/preserve my original source from my actual submission
- [ ] **v0.2** · Introduce a catalog abstraction
- [ ] **v0.3** · Add search and filtering
- [ ] **v0.4** · Add catalog operations and tests
- [ ] **v0.5** · Build a clean CLI
- [ ] **v1.0** · Add examples, documentation, and a real demo

## Demo

> 🚧 The portfolio will show a real demo after the independent application is runnable. No mock interface is being presented as completed work.

## Technical Story

The important progression is:

```text
Classes
   ↓
Inheritance
   ↓
Overriding
   ↓
Polymorphic collection
   ↓
Reusable catalog behavior
   ↓
Usable application
```

That progression is the reason this project belongs in the portfolio.

---

<div align="center">

**Origin: CS160 Program 2 · Mystical Creature Cards**

The coursework and independent extension remain separately documented.

</div>
