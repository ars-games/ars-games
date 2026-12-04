# ARS REDUX

**A four-axis role-playing architecture, symbolic programming language, interactive narrative system, and extensible game framework.**

Original system designer: **Michael Stuart (m.A.R.S.)**  
Project state: **Architectural consolidation**  
Status snapshot: December 3, 2026

## Start here

**ARS REDUX** is Michael Stuart’s (m.A.R.S.) original four-axis role-playing design, begun before modern language models. Body and Soul balance one another, as do Mind and Heart, with Life bringing the four together. Games can use the same foundation at different levels of mechanical detail.

**ARX** brings that design into interactive storytelling. A scene can offer different choices when you return because the world has changed or your character has learned something. The Storyteller keeps track of those changes, and the storybook introduces the notation as you play.

Start with the [ARS design overview](#overview), or step into [Twin Suns](https://github.com/ars-games/Twin-Suns) through the Corovan encyclopedias and the player character booklet. This is a public preview of the design and world material. A complete playable engine has not been released here.

<p align="center">
  <img src="https://raw.githubusercontent.com/ars-games/Twin-Suns/4040171584dc28d824f49e806682525f944d1cfc/Media/Urhrir%20taken%20prisoner.jpg" width="480" alt="Pencil drawing of three figures, with a rope binding the central figure’s wrists." />
</p>

<p align="center"><em>Is he being freed or is he being imprisoned? In ARS, perception is everything.</em></p>

---

## Overview

ARS REDUX brings together a general-purpose role-playing and simulation architecture, a structured model of beings and their capabilities, a scalable descriptive system, and a symbolic approach to interactive storytelling.

The project is organized around complementary systems and applications:

| System | Purpose |
| --- | --- |
| **ARS** | Role-playing and simulation architecture: beings, abilities, descriptors, objects, movement and state. |
| **ARX** | Story engine and symbolic grammar: narrative flow, choices, conditions, events and player interaction. |
| **Loom Engine** | Conceptual integration architecture connecting engine operations, world state, story specification and experienced narrative. |
| **Storybook** | Specialized derivative of ARX with an established base-language canon and a Storyteller-governed Ledger. |
| **Mecha-A Game** | Generic Human and Mecha game framework built on shared ARS structures. |

These systems are accompanied by **Twin Suns — The Lonely Moon Chronicles**, an extensive authored interactive narrative that demonstrates the relationship between role-playing mechanics and storytelling.

ARS REDUX is a human-authored design corpus supported by authoritative canon records, structured specifications, machine-readable schemas, grammar prototypes and narrative manuscripts. This README describes the documented architecture; it is not a claim of a qualified, end-to-end software release.

## ARS — The four-axis architecture

Life governs and balances all. The four Foundational Aspects form two balanced pairs: Body and Soul, Mind and Heart.

| Aspect | Governs | Balances |
| --- | --- | --- |
| Life | All | All |
| Body | Physical | Soul |
| Mind | Mental | Heart |
| Heart | Emotional | Mind |
| Soul | Metalogical | Body |

### Balance quadrangle

The current authoritative player-character model defines sixteen Balance positions across four dimensions.

| Aspect | Power | Depth | Versatility | Sense |
| --- | --- | --- | --- | --- |
| Body | Strength | Fitness | Coordination | Perception |
| Mind | Concentration | Memory | Reason | Awareness |
| Heart | Drive | Discipline | Personality | Empathy |
| Soul | Presence | Essence | Luck | Intuition |

### Scalable rulesets

The current player-character canon preserves distinct ruleset-detail variants.

| Detail variant | Representation |
| --- | --- |
| Simulation | 20 abilities across the four aspects |
| Advanced Balanced | 16 abilities across the four aspects |
| Advanced | 13 abilities across the four aspects |
| Elementary | 7 abilities across the four aspects |
| Basic | Life, Body, Mind, Heart, Soul |
| Fundamental | Life |

Folding supports compatibility among games with different detail levels; composition supports operation across those levels. Distinct configurations retain their own identities.

### Being and character model

The being model separates identity, health, characteristics, capabilities, possessions, knowledge and recorded events into distinct domains.

```text
being
├── being_core
├── being_health
├── being_traits
├── being_mutations
├── being_innate_abilities
├── being_skills
├── being_equipment
│   ├── worn
│   ├── accessories
│   └── inventory
└── meta
    ├── knowledge
    ├── in_transpired_events
    ├── descriptors
    └── statuses
```

The architecture also distinguishes the health and wound model of a being from the damage taxonomy used for items.

## Canonical game structures

Three distinct canonical layers organize the character and game architecture:

```text
ARS
├── Being and Ability Canon
├── Player Character Canon
└── Mecha-A Game Canon
```

The Being and Ability Canon records Life, the four aspects, derived structures, balance relationships and Ability configurations. The Player Character Canon supplies player-facing identity, attributes, combat, Magic and Psionics, activities, health, equipment and advancement. Mecha-A Game applies shared ARS interfaces within a specialized game framework.

### Authoritative Being and Ability structure

The Being model covers persons of any race or type, including robots. It records Race (Type, Idiotype and Variation), Physical Bodily Details (Mass and Structure), and Life. Physical detail includes Physique (State), Size, Stature, Breadth, Depth, appendages and systems for operation.

The active aspect hierarchy is represented separately from the Balance quadrangle:

```text
Body
├── Strength
├── Fitness
├── Agility / Dexterity
│   ├── Reflexes
│   ├── Coordination
│   └── Speed
└── Perception

Mind
├── Concentration
├── Intelligence
│   ├── Reason
│   ├── Knowledge
│   └── Memory
├── Ingenuity
└── Awareness

Heart
├── Faith
│   ├── Drive
│   └── Discipline
├── Personality
└── Empathy

Soul
├── Presence
├── Essence
├── Luck
└── Intuition
```

Knowledge measures Learning, Education and Experience.

| Aspect | Derived abilities | Open for Use |
| --- | --- | --- |
| Body | Might, Mobility, Prowess | Senses, Move, Fortitude |
| Mind | Intellect, Psyche, Creativity | —   |
| Heart | Determination, Attention, Eloquence, Understanding, Will | Wisdom, Insight, Willpower |
| Soul | Focus, Sixth Sense | —   |

### Player Character Canon

The authoritative active player-character model (`ARS-PC-MODEL-001`) covers player-facing creation, representation, advancement and play values. Its sheet fields include Name, Legendary Feat Points, Traits, Mutations, Skills, Equipment, Armor, Weapons and Techniques.

### Shared value records

The character model defines a broad default representation for applicable attributes, skills, measures, resources and derived values:

```text
Base · Modifiers · Working Total · Measure · Status · Meta
```

Folding and composition support character representations at different levels of detail, including sixteen-, eight-, six- and four-Ability configurations, twelve-stat characters and full-detail combat RPG configurations.

### Combat, activities and character capabilities

```text
Combat
├── Accuracy
│   └── Tracking
└── Posture
    └── Momentum [Measure]
```

Magic and Psionics use parallel structures for power, resistance, skills and quadrangles. Their skill domains include accuracy, offence, defence and utility. Their respective focus and resource structures preserve the distinction between magic and psionic activity.

Actions and Activities distinguish initiative, interrupt resistance, interrupt ability and concurrent actions, with action durations ranging from instant to planned/staged. Interrupt domains include Physical (gross and fine), Mental, Spiritual and Emotional; every attack carries an interrupt-scale requirement.

Stamina spans short-, medium- and long-term endurance and recovery. Healing includes recovery rate. Reach distinguishes horizontal, lateral and vertical dimensions. Carrying Capacity includes lift, push, carry, drag and encumbrance-related measures. Size is a recorded factor in Might, Mobility, Stride and Reach.

### Character advancement

The active advancement canon specifies 3–5 Development Points per adventure. A documented three-point example permits one new profession, two new talents, or three new interests.

| Development category | Time |
| --- | --- |
| Profession | 6 months |
| Hobby | 12 months |
| Interest | 18 months |

Traits apply immediately except mutations; mutations, skills and abilities take time to develop.

## Mecha-A Game

Mecha-A Game (`ARS-MECHA-A-GAME-001`) is recorded as an authoritative active canon. It defines a generic Human and Mecha game framework built on shared ARS structures.

### Human and Mecha aspect models

| ARS aspect | Human Base Attribute | Mecha Base Attribute | Associated Mecha fields |
| --- | --- | --- | --- |
| Body | Physique | Chassis | Type, Size |
| Mind | Psyche | CPU | System Type |
| Heart | Drive | Engine | Engine Type |
| Soul | Spirit | Autonomy | OS  |

Mecha Mark is associated with Life. Human Integrity uses Light, Heavy, Critical and Mortal wounds. Mecha Hit Points represent Chassis Integrity; the Integrity / Hit Points structure is distinct from Base Attributes and Advanced attributes.

| Domain | Human | Mecha |
| --- | --- | --- |
| Advanced attributes | Might, Mobility, Attention, Vigor, Ingenuity, Will, Focus, Luck | Power, Mobility, Calculation Speed, Machine Intelligence |
| Advanced resource | Stamina Points | —   |

Human roles comprise Officer, Specialist, Pilot, Mechanic, Operator and Infantry. This membership does not imply a command hierarchy or progression.

### Mecha-A scales

| Scale | Ordered members |
| --- | --- |
| Ability — 5 | Negligible → Terrible → Average → Great → Amazing |
| Skill — 7 | Apprentice → Trained → Junior → Veteran → Senior → Master → Grand-Master |

Unskilled is separately represented, with an associated value of `-5`; it is not classified as a modifier. These are Mecha-A-specific scales, not replacements for the general ARS descriptor architecture.

### Size and equipment

Chassis Size measures the underlying chassis; Fully Equipped Size includes equipment. The target Mecha size structure contains twelve positions across four major categories: Tiny (human-sized), Small, Medium and Large, each with small, medium and large subdivisions.

## Descriptors and scales

The descriptor architecture provides three documented representations of scale information in version 1.3, dated September 21, 2026.

| Representation | Purpose | Illustrative expression |
| --- | --- | --- |
| Simple | Compact presentation and broad comparison | Poor → Average → Great |
| Complex | Detailed lexical grades, stages and modifiers | Below Average → Average → Above Average |
| Absolute | Tier, rank, refinement and source numeric metadata | `Dexterity::High::Average-High` |

These representations serve different resolutions of description. A compact expression intentionally omits information retained by the more detailed representations.

## Objects, movement and equipment

### Object architecture

The object working specification (`0.3.0-working-draft`, September 19, 2026) defines a common MetaObject foundation, including descriptive metadata, identity, provenance and controlled API access.

```text
MetaObject
├── Name
├── Description
├── UUID
├── hexdocID
└── proto
    ├── available_api_registry
    └── toolbelt
```

The specification distinguishes mutable descriptive properties from immutable assigned UUIDs and restricted provenance identifiers. Its documented design requirements include safe-copy semantics, explicit sentinel values, default surface isolation and API registry restrictions.

Objects are not automatically exposed through player-facing text, displays, prompts, choices or other access surfaces. Surface exposure is governed separately.

### Temporal movement

Movement is represented through a temporal relationship between origin, present location and destination.

```text
place_from_where → place_where → place_to_where
```

The model distinguishes actual, possible, counterfactual, unknown, inferred and blocked relationships. Movement cost is specified as a separate, non-destructive adapter over the temporal structure.

The object architecture also documents thirteen flow classifications, eighteen ordered combat posture states and twelve controlled postures.

### Item and equipment taxonomy

Seven documented catalogs provide 83 descriptive entries across the following domains:

| Catalog | Entries |
| --- | --- |
| Item types | 15  |
| Item rarity | 11  |
| Damage grades | 11  |
| Weight grades | 11  |
| Size grades | 11  |
| Material conditions | 11  |
| Damage types | 13  |
| **Total** | **83** |

Equipment specifications additionally cover weapon specialization, armor coverage, damage reduction, damage soak, equipment and adapter slots, use effects and conditional properties.

## ARX — Story engine and symbolic grammar

ARX encompasses more than a scripting language. It establishes a structured relationship between the authored story, its symbolic presentation, the Storyteller Executor and the Player.

The grammar organizes reusable primitives into constructs, which can be applied within narrative content.

```text
Atoms → Constructs → Grammar → Storybook
```

Documented grammar domains include:

| Domain | Representative constructs |
| --- | --- |
| Metadata and narrative | Titles, authorship, narrative events and presentation |
| Narrative and directive flow | Read, pause, prompt, navigate, return, loop, halt |
| Time and conditions | Timers, cycles, delayed triggers, if, when, where, else |
| Logic and state | AND, OR, NOT, comparisons, declare, set, get, change, reset |
| Nodes and choices | Start, end, label, entry, exit, display, select, resolve |
| Checks and effects | Four-axis tests, apply, gain, lose, change |
| Events | Trigger, resolve, queue, cancel |
| Knowledge and marks | Learn, reveal, require, gain, spend |
| Entities and world | Characters, actors, factions, world state |

### Human-readable and machine-oriented representations

ARX distinguishes the near-parseable, human-facing storybook from its machine-oriented markup representation. The readable storybook prioritizes narrative comprehension and meaningful interaction without requiring every expression to behave like conventional programming syntax.

### Learning through narrative

ARX also provides an instructional approach to symbolic and computational concepts. Found-document framing, recovery metadata, symbolic expressions, hidden knowledge and section navigation introduce these concepts within the experience of a story.

The player learns through participation rather than through a separate programming manual.

## Storybook — A specialized ARX language

Storybook is a specialized derivative of the greater ARX programming language and simulator. Its base-language canon connects narrative expression to a defined operational model:

| Storybook element | Programming role |
| --- | --- |
| Story | Program |
| Section | Function |
| Ledger | Authoritative data and memory |
| Storyteller (S.T.) | Authority over the Ledger and game-state resolution |
| Player | Participant in the narrative and its available choices |

Consequences execute in written order. The expression `and then` makes this sequence explicit. Conditions, choices, transfers, Marks and state changes are connected through the language's pseudocode.

### Language semantics

- `N of` and `exactly N of` express exact cardinality; `at least N of` expresses a lower bound.
- Strict and inclusive comparisons are distinguished, as are assignment and change.
- Counts operate as ladders: the first counted entry increments the count to 1. Count expressions include `for N Times`, `until N Times`, `up to N Times`, `at least N Times` and `at most N Times`.
- Tense and contextual wording can carry operational or knowledge-bearing implications.
- Function-call attachments such as `by`, `with`, `by way of` and `under` can carry contextual labels or variables, whose behavior is governed by their applicable definitions.

### The Ledger, Knowledge and Marks

The Ledger records game state, placement and possession under Storyteller authority. Entries can serve as variables, switches and gates. Knowledge acquisition remains part of a character's history, while retrievability is a separate state that supports forgetting and remembering. Player notes remain a distinct personal record.

Hidden conditions, unmet choices and roll resolution may be withheld from the Player while outcomes are disclosed. Marks support accumulation with a zero floor and no upper cap, selective disclosure, and Trait development across modules. Opposing Traits may coexist; exclusive Traits may compete according to their rules.

### Physical state and world progression

Possession, placement, equipment, item availability and physical condition are distinct. Item use requires the item to be in hand. Clearing a value sets it to zero; clearing a variable deletes it; clearing a Mark removes that Mark.

The souls-like death model retains Items, Knowledge and Marks while Events roll back and the Storyteller resets states in the Ledger. World Events and time can progress beyond the Player's immediate view, including events capable of bringing the game to an ending elsewhere.

### Documented normalization pilot

A two-episode pilot retains original source, parsing candidates, reversible source encoding and normalized canonization representations. The saved validation report records:

| Evidence | Recorded result |
| --- | --- |
| Source paragraph records | 58, including one context paragraph |
| Exact source matches | 58 / 58 |
| Exact reversible decoding | 58 / 58 |
| Traceably normalized records | 21  |
| Unique token entries | 25, including 12 glyph identities |
| Read-aloud fields checked | 4   |
| Normalization repeatability | Same results on reapplication |
| JSON format and reference checks | Passed |

The October 4, 2026 synchronization preserved all 48 original normalization-pass identities and archived 24 previous file versions. This is evidence of source-preserving normalization and reproducibility within the documented pilot, rather than proof of a complete story runtime.

## Twin Suns — The Lonely Moon Chronicles

### Storybook One: The Keep at Water's Edge

Twin Suns is an extensive interactive manuscript incorporating exploration, investigation, combat, diplomacy, relationships, trade, factions, hidden information and alternative resolutions.

The opening Flight Ship sequence demonstrates skill-dependent choices, conditional consequences, knowledge acquisition and rewards for independent player initiative. The player can act on information rather than merely selecting from explicitly prompted options.

The readable manuscript's table of contents includes material through page 327, including the Omni Actions section.

Named expansions:

- **Elalilelothor and the Dream**
- **The Hidden Forrest**
- **Nora and the Lunar Flower**

## Loom Engine — Integration architecture

The Loom model treats engines as threads, the story as the specification for their arrangement, and narrative as the resulting experience.

```mermaid
flowchart TD
    A[ARS / Game engine] --> D[Loom integration concept]
    B[Runtime engine] --> D
    C[World state] --> D
    S[ARX / Story specification] --> D
    D --> N[Experienced narrative]
    N --> P[Player viewscreen]
    N --> T[Storyteller viewscreen]
    N --> R[Creator viewscreen]
```

*Conceptual illustration of the documented architectural distinctions, not an implemented dependency graph.*

The model preserves distinctions between runtime operation, game mechanics, world state, story specification, narrative experience and the respective viewscreens.

## Documented project state

| Area | Evidence represented in the project materials |
| --- | --- |
| Four-axis architecture | Established foundation |
| Balance quadrangle and ruleset-detail variants | Authoritative active player-character model |
| Being and object models | Structured working specifications |
| Descriptor and scale architecture | Documented v1.3 representations |
| Temporal motion and equipment | Structured models and taxonomies |
| ARX symbolic grammar | Grammar inventory and prototypes |
| Storybook base language | Established canon; documented two-episode normalization pilot |
| Player Character Canon | Human-readable and machine-readable canonical structures |
| Mecha-A Game | Authoritative active framework |
| Canon regeneration and validation | Recorded deterministic regeneration and structural checks |
| Interactive narrative | Substantial authored manuscript |
| Instructional storytelling | Demonstrated and prototyped in source material |
| Loom Engine | Conceptual integration architecture |

The project distinguishes documented design, working specifications and narrative demonstrations from verified software behavior.

## Provenance and validation

The project maintains readable canon, structured records, generation sources, source manifests, SHA-256 provenance hashes and author decision records. Historical versions and corrections are retained separately from active canon.

Recorded validation of the character and Mecha-A canonical artifacts includes JSON and Python parsing, required fields and identifiers, scale membership, role membership, target sizes, canonical references, provenance hashes, authority boundaries and deterministic regeneration. These results concern the documented artifacts and generation processes, not an end-to-end gameplay certification.

The Storybook canon, normalization ledger, author decision records, orientation and pilot validation records provide a separate evidence trail for language and narrative normalization.

## Authorship and contribution boundaries

Michael Stuart (m.A.R.S.) is the original system designer. Authorial decisions govern canon. Lattice's recorded contribution is bookkeeping and secretarial work, including transcription, organization, provenance and schema maintenance, cross-references and structural validation, with no design authorship or decision authority.

## Design principles

- Preserve the original human-authored canon and the distinctions between its systems.
- Keep descriptions, mechanics, state and narrative conceptually distinct.
- Represent knowledge and transpired events separately from general world state.
- Govern access to objects and information through explicit surface bindings.
- Support different resolutions of description and ruleset complexity.
- Recognize independent player initiative as a meaningful part of interactive storytelling.

---

**Original system design: Michael Stuart (m.A.R.S.)**

**[ BALANCE HELD ]**
