# Principle of Conceptual Modeling
2026/11/15 - Version 3.8.0
> [!IMPORTANT]
> This document is an excerpt of the "System of Conceptual Modeling" section from the top article of the note.com membership "[Ordo Forma Est](https://note.com)", titled "[Questioning the Universality of the Form of Conceptual Modeling — As a Starting Point for Dialogue and Discussion](https://note.com)", which has been further refined to incorporate subsequent reflections.

> [!NOTE]
> Both note.com and github.com provide incomplete rendering for TeX. To compensate for this, a [PDF Version](Conceptual-Modeling-Principle.pdf) is available, and referring to it is recommended.

## System of Conceptual Modeling

I will enumerate the system of conceptual modeling reached as of August 2026, modeled after the style of Ludwig Wittgenstein's *Tractatus Logico-Philosophicus*. When referring to a specific item, I would appreciate it if you could specify it according to its index level, such as "2-9-2".

## 1. Objects of Modeling
1. This world is posited as a coexistence of multiple (infinite) Fields of Sense, grounded in Markus Gabriel's New Realism.
   1. At the initial stage, this framework is grounded in the coexistence of multiple Fields of Sense of New Realism; however, through the refinement of mathematical formalisms via Category Theory, the refined formalism conversely becomes the mathematical foundation for New Realism.
   1. Consequently, at that stage, New Realism—being one particular philosophical discourse—is relativized as one of the subjects to which the formalism applies, shifting from being the theoretical ground of conceptual modeling to serving as a kind of explanatory convenience.
1. Within each Field of Sense, "Objects (*Mono*)" manifest themselves accompanied by meaning.
1. Conceptual modeling models the semantic structure of Objects (*Mono*).
   1. In conceptual modeling, a "**Model**" refers to the "**Semantic Structure**" of the object being modeled.
      1. A model is the semantic structure existing within the target object.
      1. In this principle, "model" does not refer to notations themselves, such as mathematical formulas, program code, or UML diagrams.
      1. Those are representational forms for expressing semantic structures, not the models themselves.
      1. However, when viewed from the perspective of their own semantic structures and their relations to other entities, they are treated as models of a specific Field of Sense.
1. From the observation of the real world, distinct Fields of Sense are semantically unrelated, yet they manifest with certain correspondence relations.
   1. Correspondence relations between distinct Fields of Sense are also semantic structures, and hence models.
1. Therefore, conceptual modeling encompasses both the modeling formalism for each individual Field of Sense and the formalism for modeling correspondence relations between Fields of Sense.
   1. The modeling formalism itself is also a semantic structure, and hence a model.

## 2. States of Fields of Sense

1. The state of a Field of Sense is described by Objects (*Mono*) and the semantic relations between them.
1. An Object (*Mono*) is accompanied by multiple "Instantaneous Property Values" whose values are determined that characterize it; an Object (*Mono*) associated with multiple property values is called an "**Instance**".
1. The "**Identity**" of an Object (*Mono*) within that Field of Sense is described by the value of one, or two or more, of the property values associated with the Instance.
1. A semantic relation between Objects (*Mono*) is described between two Instances and is accompanied by character-string "**Phrases**" at both ends.
1. A semantic relation connecting two Instances accompanied by semantic phrases at both ends is called a "**Semantic Link**".
1. The existence of a Semantic Link is expressed by making the value of a property value associated with one of the connected Instances equal to the value of the property value (or multiple property values) describing the identity of the Instance on the opposite side.
1. When explicitly referring to a model describing the state of a Field of Sense, it is called an "**Instance Model**".
   1. An Instance Model is described as a collection of Instances templated on Conceptual Classes defined in a Conceptual Information Model, and Semantic Links between two Instances templated on Relationships.
   1. The values of the property values of the Instances constituting an Instance Model are determined.
1. Where no contextual misunderstanding arises, the "State of a Field of Sense" may simply be referred to as a "**Field of Sense**".
1. Regarding the manifestation of Objects (*Mono*) accompanied by meaning within a Field of Sense, conceptual modeling posits that for each Field of Sense there exists a "**Semantic Schema**"—that is, a schema model—and that they manifest in accordance with its constraints.
   1. Human thought and cognition, consciously or unconsciously, confer meaning using pre-acquired schemas as yardsticks.
   1. Halting immediately prior to associating a specific schema corresponds to the phenomenological *Epoché*.
1. A schema describing a semantic structure is called a "**Conceptual Domain**", or simply a "**Domain**".
1. A model that rigorously describes a Conceptual Domain is called a "**Conceptual Model**".

## 3. Conceptual Models

1. **Overview of Conceptual Models**: Comprises the Conceptual Information Model, State Model, and Data Flow Action Model.
1. **Conceptual Information Model**: Describes concepts, classifications, and associations using **Conceptual Classes** (possessing Properties and Relationships) and **Relationships**.
   1. *Properties & Instances*: Properties hold unique names within their class and are constrained by Domain Data Types; instances and semantic links are templated on these classes and relationships.
   1. *Relationships*: Defined between two Conceptual Classes as a mathematical *Relation*. They require multiplicity (`1`, `0..1`, `1..*`, `*`) and semantic phrases at both ends, and can be categorized into standard **Binary**, **Is-As** (super/sub classifications), and **Associative** (via Associative Classes) relationships.
   1. *Propositional Sentences*: The state of a Field of Sense is expressed through propositional sentences derived from relationship definitions (Binary, Is-a, and Associative). Sentences are evaluated as True, False, or meaningless depending on their alignment with the Instance Model.
1. **Data Types**: Encompasses primitive mathematical and formal types—such as Numerical Types (Integer, Real, Complex with operators), Character String Types (finite sequences with monoid/string operators), Unique-ID, and Reference types.
   1. *User-Defined Data Types*: Can be created within a Field of Sense as extensions of primitive types, Enumerated Data Types, or Structured Data Types containing named child elements.
   1. *External Definitions*: Complex or foundational types (e.g., time, date-time, rigorous real numbers) may reference definitions from other Fields of Sense.
