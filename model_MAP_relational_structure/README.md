# Relational Structure Modeling for novel needs
This repository records the relational structure modeling for needs object.

## Inspiration from our previous attempt

Our previous formulation of needs focuses on the content(e.g. intention, scenario, etc.) of the needs. However, it is difficult to distinguish the ordinary needs and novel needs based on their content without considering the socio-technical context. Therefore, we attempt to formulate novel needs from a perspective that considers the relation between needs and socio-technical context. Therefore, we introduce **relational structure model** for novel needs. We hope to distinguish ordinary needs and novel needs based on their discriminative relaitonal structure.


# 1. Motivation: Core Theoretical Shift

The central theoretical insight is:

> Novelty is not an intrinsic property of a need itself.

Instead:

> Novelty is a relational property emerging from the structural relationship between a need and the historically stabilized socio-technical system.

This implies that:

* needs are not isolated entities,
* needs are not simple attribute-based vectors,
* needs are not merely psychological states.

Rather:

> A need is an emergent relational configuration.

And:

> Novelty is the degree of structural deviation between a relational configuration and the stabilized core of ordinary needs.

This formulation transforms the theory of needs from:

* attribute-based thinking,

to:
* relational-structural thinking.

---

# 2. The Simplified Configuration Space

To make the theory operationalizable, the configuration space should be simplified to three irreducible subspaces:

![image](./img/config_space_definition.png)

Where:

| Symbol        | Subspace           | Meaning                                      |
| ------------- | ------------------ | -------------------------------------------- |
| (\mathcal{M}) | Motivational Space | fundamental human motivational tensions      |
| (\mathcal{A}) | Affordance Space   | technologically enabled action possibilities |
| (\mathcal{P}) | Practice Space     | socially stabilized behavioral routines      |

These three subspaces are sufficient because:

* motivations explain WHY humans desire;
* affordances explain WHAT becomes possible;
* practices explain HOW activities become stabilized socially.

Novel needs emerge through reconfiguration across these three domains.

---

# 3. Definition of the Three Subspaces

## 3.1 Motivational Space (\mathcal{M})

Motivational space represents relatively stable human motivational potentials.

Possible dimensions:

| Dimension   | Meaning                             |
| ----------- | ----------------------------------- |
| belonging   | desire for social connection        |
| autonomy    | desire for self-control             |
| competence  | desire for effectiveness            |
| security    | desire for safety/stability         |
| recognition | desire for visibility/status        |
| stimulation | desire for novelty/excitement       |
| meaning     | desire for existential significance |

Important property:

> Motivations are relatively stable historically.

They are not usually novel themselves.

---

## 3.2 Affordance Space (\mathcal{A})

Affordances are NOT object properties.

Instead:

> Affordances are possible action-relations enabled between humans and environments.

Possible affordance dimensions:

| Affordance Dimension        | Relational Possibility                   |
| --------------------------- | ---------------------------------------- |
| instant connectivity        | human ↔ human real-time synchronization  |
| persistent memory           | human ↔ information continuity           |
| algorithmic personalization | system ↔ individual adaptation           |
| virtual embodiment          | body ↔ virtual environment coupling      |
| ubiquitous access           | human ↔ continuous availability          |
| real-time coordination      | distributed synchronization              |
| AI interaction              | human ↔ intelligent system collaboration |

Important property:

> Affordances are historically dynamic.

Technological evolution changes the affordance space.

---

## 3.3 Practice Space (\mathcal{P})

Practice space represents socially stabilized routines and activity structures.

Possible dimensions:

| Practice Dimension | Meaning                         |
| ------------------ | ------------------------------- |
| synchronization    | synchronous ↔ asynchronous      |
| mobility           | fixed ↔ mobile                  |
| persistence        | temporary ↔ continuous          |
| social visibility  | private ↔ public                |
| frequency          | occasional ↔ habitual           |
| integration        | isolated ↔ ecosystem-integrated |
| dependency         | optional ↔ indispensable        |

Important property:

> Practices stabilize relational configurations into ordinary social behavior.

---

# 4. Definition of a Need

A need is NOT:

* a feature vector,
* a preference,
* or an isolated motivation.

Instead:

![image](./img/need_definition_1.png)
![image](./img/need_definition_2.png)

The nodes (V) come from:

* motivations,
* affordances,
* practices.

The relations (E) describe:

* reinforcement,
* dependency,
* mediation,
* stabilization,
* transformation.

Thus:

> A need is a structured graph of couplings among motivations, affordances, and practices.

---

# 5. Structure of a Relational Configuration

A need can be represented as:

![image](./img/need_representation.png)

Where:

| Component | Meaning                         |
| --------- | ------------------------------- |
| (M_i)     | motivational nodes              |
| (A_j)     | affordance nodes                |
| (P_k)     | practice nodes                  |
| (R)       | relational structure among them |

The relational structure (R) contains:

* dependencies,
* feedback loops,
* mediations,
* stabilizations.

Novelty emerges from:

* emergence of new relational structures,
  not merely new individual components.

---

# 6. Examples of ordinary and novel needs before internet becomes popular

## Ordinary Need: Need for Periodic Text-Based Knowledge Acquisition

This need represents a historically stabilized knowledge-oriented relational configuration characteristic of pre-digital societies.

---

### Relevant Motivational Dimensions

| Motivation           | Role                                             |
| -------------------- | ------------------------------------------------ |
| hunger for knowledge | desire to understand and learn                   |
| competence           | desire for intellectual effectiveness            |
| meaning              | desire for cognitive and existential orientation |

---

### Relevant Affordance Dimensions

| Affordance                    | Relational Possibility            |
| ----------------------------- | --------------------------------- |
| reading books                 | access to accumulated knowledge   |
| physical libraries            | localized knowledge storage       |
| written language              | durable symbolic transmission     |
| individual study environments | concentrated cognitive engagement |

---

### Relevant Practice Dimensions

| Practice                          | Structure                         |
| --------------------------------- | --------------------------------- |
| scheduled learning                | episodic knowledge acquisition    |
| solitary reading                  | individually organized cognition  |
| linear knowledge progression      | sequential information navigation |
| geographically constrained access | localized information dependency  |
| delayed feedback                  | slow intellectual interaction     |

---

### Relational Configuration


> Curiosity
<->
Textual Knowledge Access
<->
Periodic Study
<->
Competence Development
<->
Meaning Formation


---

### Structural Characteristics

| Property            | Characteristics                |
| ------------------- | ------------------------------ |
| temporal structure  | periodic                       |
| synchronization     | largely asynchronous           |
| information access  | limited/localized              |
| mediation           | direct text-human interaction  |
| feedback intensity  | weak/slower                    |
| dependency          | low infrastructure dependence  |
| social coordination | minimal                        |
| stabilization       | historically institutionalized |

---

## Novel Need: Need for Continuous Networked Knowledge Engagement

This need represents a modern socio-technical relational configuration emerging within digital network societies.

---

### Relevant Motivational Dimensions

| Motivation           | Role                                    |
| -------------------- | --------------------------------------- |
| hunger for knowledge | desire for continuous understanding     |
| competence           | desire for adaptive effectiveness       |
| recognition          | desire for visible expertise            |
| stimulation          | desire for cognitive novelty            |
| anxiety reduction    | desire to avoid informational exclusion |

---

### Relevant Affordance Dimensions

| Affordance                 | Relational Possibility               |
| -------------------------- | ------------------------------------ |
| internet connectivity      | continuous information access        |
| search engines             | real-time information retrieval      |
| algorithmic recommendation | adaptive knowledge exposure          |
| social platforms           | participatory knowledge exchange     |
| mobile access              | ubiquitous cognitive connectivity    |
| AI interaction             | human-system collaborative cognition |

---

### Relevant Practice Dimensions

| Practice                          | Structure                            |
| --------------------------------- | ------------------------------------ |
| continuous information monitoring | persistent cognitive engagement      |
| multi-source navigation           | distributed information processing   |
| participatory learning            | collaborative knowledge production   |
| asynchronous interaction          | globally distributed coordination    |
| rapid updating                    | continuous knowledge revision        |
| ecosystem integration             | platform-dependent learning routines |

---

### Relational Configuration

> Curiosity
<->
Persistent Connectivity
<->
Continuous Information Updating
<->
Algorithmic Recommendation
<->
Networked Knowledge Participation
<->
Adaptive Competence


---

### Structural Characteristics

This configuration could not exist prior to digital network infrastructures.

| Property            | Characteristics                |
| ------------------- | ------------------------------ |
| temporal structure  | continuous                     |
| synchronization     | globally networked             |
| information access  | effectively unlimited          |
| mediation           | algorithmic/platform-mediated  |
| feedback intensity  | recursive/immediate            |
| dependency          | high infrastructure dependence |
| social coordination | large-scale distributed        |
| stabilization       | rapidly evolving               |

## Implication of changes in these two relational structure on our needs

> (1) Technical innovation transforms our manner of acquiring knowledge: From reading book to accessing internet, and further to asking AI.

> (2) Changes our habits of searching knowledge: From investigating table of content or asking teachers to using search engine.

> (3) Changes our tempo of learning: From slow-paced(only when you have a book) to fast-paced(whenever you access internet).

> (4) Makes our desire for knowledge more urgent: Before, we retain 2 to 3 questions for a period and periodically read books for answers. Now, we search internet or ask AI once we have a question.

> (5) Changes our habits of collecting knowledge: From collecting different books that record different knowledge to searching different key words on the internet all at once.

> a lot more ......

---

# 7. Ordinary Needs vs Novel Needs

## Ordinary Needs

Ordinary needs are:

* historically stabilized,
* institutionally normalized,
* culturally familiar,
* deeply routinized relational configurations.

Their relational structures:

* are dense,
* stable,
* widely diffused,
* low uncertainty.

---

## Novel Needs

Novel needs are:

* newly emergent relational configurations.

They arise when:

* new affordances reorganize motivational-practice couplings.

Novel needs are:

* weakly stabilized,
* structurally unusual,
* historically contingent,
* often uncertain and evolving.

---

# 8. Definition of the Core of Ordinary Needs

The “core” of ordinary needs is:

> The historically stabilized high-density region of relational configurations repeatedly reproduced within society.

Formally:
![image](./img/core_ordinary_need.png)

Characteristics:

* repeated historically,
* socially normalized,
* low uncertainty,
* highly routinized.

Examples:

* eating,
* friendship,
* shelter,
* family bonding,
* transportation.

---

# 9. Novelty as Structural Distance

Novelty is defined as:
![image](./img/novelty_definition.png)

Where:

* (N) = examined need configuration,
* (Core(S_t)) = stabilized relational core.

Importantly:

> Distance is NOT simple geometric distance.

Instead:

> Distance measures structural deviation between relational configurations.

---

# 10. What Does Structural Deviation Mean?

Structural deviation includes differences in:

| Structural Property    | Example                           |
| ---------------------- | --------------------------------- |
| coupling patterns      | new motivational-affordance links |
| mediation structure    | algorithmic vs direct interaction |
| temporal organization  | continuous vs periodic            |
| dependency structure   | ecosystem dependence              |
| feedback intensity     | recursive reinforcement           |
| synchronization scale  | local vs global                   |
| practice stabilization | experimental vs routinized        |

Thus novelty is:

* relational,
* topological,
* dynamic,
  rather than merely feature-based.

---

# 11. The Deepest Insight of the Model

The deepest implication of this framework is:

> Human nature changes slowly.

But:

> Relational configurations between humans, technologies, and practices change rapidly.

Therefore:

> Novel needs are not fundamentally new human motivations.

Instead:

> Novel needs are newly emergent socio-technical configurations of historically persistent motivational potentials.

This allows the theory to explain:

* continuity of human motivations,

while simultaneously explaining:
* radical historical novelty.
