# Mystical Creature Cards

**CS160 · Program 2 · Completed Coursework · 34/34**

[← CS160](../../README.md) · [Independent extension →](../../projects/arcana-card-catalog/README.md)

## Assignment

Program 2 focused on **single inheritance in Java** through a three-level card hierarchy:

```text
CollectorCard
     │
     ▼
 FantasyCard
     │
     ▼
 CreatureCard
```

### Required model

**CollectorCard**
- `title`
- `image`
- constructor + getters
- overridden `toString()`

**FantasyCard extends CollectorCard**
- `genre`
- `universe`
- constructor + getters
- overridden `toString()`

**CreatureCard extends FantasyCard**
- `element`
- `creatureID`
- `specialSkill`
- constructor + getters/setters
- overridden `toString()`

The exercise also required using `super` appropriately when constructing inherited objects.

## Polymorphism in the test program

The supplied test program stores a `CollectorCard`, `FantasyCard`, and multiple `CreatureCard` instances together in a `CollectorCard[]`:

```java
for (CollectorCard card : cards) {
    System.out.println(card);
}
```

Each object produces the appropriate representation for its runtime type. This was an early practical example of using a common superclass interface with specialized subclasses.

## Result

**34 / 34 · All tests passed**

The grading suite checked expected output, getters, CreatureCard setters, and multiple hidden tests.

## What I learned

- single inheritance
- superclass/subclass relationships
- constructor chaining with `super`
- inherited state and behavior
- method overriding
- using a base-class reference for subclass objects
- designing related classes around a shared abstraction

## Source note

This portfolio entry documents the assignment and verified result from my course record. The uploaded record does not expose the complete source for all three submitted classes, so I have not reconstructed or invented that code here.

## Independent extension

The same domain model is a good foundation for a real collection-management program. I am extending the idea as **Arcana Card Catalog** while keeping the course assignment itself unchanged and clearly attributed.

[**Explore Arcana Card Catalog →**](../../projects/arcana-card-catalog/README.md)
