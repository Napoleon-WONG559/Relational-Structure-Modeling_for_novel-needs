# Revised Framework for Product-related Need

Below is the framework that integrates the **Expectation Structure perspective** with the more rigorous formulation of **Relational Organization as Typed Dependency Structures**. The revised framework now clearly focuses on the feasibility of dataset construction and viability of empirical experimental validation.


## 1. Core Theoretical Shift

The central theoretical insight is:

> Product needs are not isolated feature requests or preference statements.

Instead:

> Product needs are structured expectation systems that describe how users expect a product to achieve desired outcomes within specific usage situations and under specific constraints.

This shifts the theory of needs from:

* feature-centric thinking,
* preference-centric thinking,

to:

* expectation-structural thinking.

The framework is designed specifically for product-domain data such as:

* product specifications,
* customer reviews,
* product generations,
* historical product evolution.

---

# 2. Definition of a Product Need

A product need is defined as:

N = (U,F,C,R)


where:

| Component | Meaning                 |
| --------- | ----------------------- |
| (U)       | Usage Contexts          |
| (F)       | Functional Expectations |
| (C)       | Constraints             |
| (R)       | Relational Organization |

The first three components represent the semantic content of the need.

The fourth component represents the organizational structure connecting them.

---

# 3. Semantic Components

## 3.1 Usage Context Space (U)

Usage contexts describe the situations in which users expect the product to be used.

They answer:

> "Where, when, and under what circumstances is the product expected to operate?"

Examples:

| Context Type    | Example                       |
| --------------- | ----------------------------- |
| environment     | office, home, outdoor         |
| activity        | gaming, commuting, fitness    |
| mobility        | stationary, mobile            |
| social setting  | individual, collaborative     |
| expertise level | beginner, professional        |
| usage intensity | occasional, daily, continuous |

Example review:

> "I use this smartwatch while trail running."

Extracted context:

U = {Trail Running}

---

## 3.2 Functional Expectation Space (F)

Functional expectations represent the desired capabilities or outcomes users expect from the product.

They answer:

> "What should the product accomplish?"

Examples:

| Functional Expectation | Example               |
| ---------------------- | --------------------- |
| tracking               | monitor workouts      |
| communication          | instant messaging     |
| automation             | automatic logging     |
| intelligence           | AI assistance         |
| synchronization        | cross-device syncing  |
| performance            | high-speed processing |

Example review:

> "The watch automatically tracks my workouts."

Extracted expectation:

F = {Automatic Tracking}

---

## 3.3 Constraint Space (C)

Constraints define the conditions under which a solution remains acceptable.

They answer:

> "What costs, burdens, or tradeoffs are unacceptable?"

Constraints are not goals.

Instead:

> Constraints specify optimization boundaries.

Examples:

| Constraint Type  | Example                          |
| ---------------- | -------------------------------- |
| battery          | all-day battery life             |
| physical         | lightweight                      |
| cognitive        | easy to use                      |
| attention        | non-distracting                  |
| privacy          | minimal data collection          |
| financial        | affordable                       |
| interoperability | compatible with existing devices |

Example review:

> "I don't want to charge it twice a day."

Extracted constraint:

C = {Long Battery Life}

A useful distinction:

F can be regarded as *Optimization Targets*,
while C can be regarded as *Optimization Boundaries*

---

# 4. Relational Organization (R)

## Core Idea

The semantic components alone do not constitute a complete need.

A need emerges when contexts, expectations, and constraints become organized into a coherent structure.

Therefore:

> Relational Organization captures how usage contexts, functional expectations, and constraints depend on, enable, reinforce, or conflict with one another.

This is the source of organizational complexity and novelty.

---

## Formal Definition

![image](./img/relational_organization.png)

---

# 5. Relation Types

To ensure consistent annotation and dataset construction, relation types should be predefined.

Possible relation types include:

| Relation Type     | Meaning                            |
| ----------------- | ---------------------------------- |
| enables           | context enables function           |
| requires          | function requires condition        |
| depends_on        | one expectation depends on another |
| reinforces        | components strengthen each other   |
| conflicts_with    | expectation violates constraint    |
| substitutes       | replaces previous behavior         |
| automates         | function reduces user effort       |
| synchronizes_with | real-time coordination             |
| integrates_with   | combines multiple functions        |
| reduces           | alleviates a constraint            |

These relations are intended to be finite and annotatable.

---

# 6. Example of a Product Need

Consider the review:

> "I use this smartwatch during marathon training because it automatically tracks my performance and syncs everything to my phone without requiring manual input."

---

## Usage Context

U={
Marathon Training
}

---

## Functional Expectations

F={
Automatic Tracking,
Phone Synchronization
}

---

## Constraints

C={
Low Manual Effort
}

---

## Relational Organization


(Marathon Training,
Automatic Tracking,
enables)


(Automatic Tracking,
Low Manual Effort,
automates)


(Phone Synchronization,
Automatic Tracking,
reinforces)


The complete need becomes:

N=(U,F,C,R)

where (R) is a typed dependency graph connecting the semantic components.

---

# 7. The Central Hypothesis

The framework's central hypothesis is:

> The most important source of novel product needs is not the emergence of entirely new functions, but the emergence of new dependency structures connecting usage contexts, functional expectations, and constraints.

Thus:

> Product needs are expectation structures.

And:

> Novel product needs are expectation structures whose typed dependency organizations deviate significantly from historically dominant need structures.
