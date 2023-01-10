The building block view shows the static decomposition of the system
into building blocks (modules, components, subsystems, classes,
interfaces, packages, libraries, frameworks, layers, partitions, tiers,
functions, macros, operations, data structures, ...) as well as their
dependencies (relationships, associations, ...)

This view is mandatory for every architecture documentation. In analogy
to a house this is the *floor plan*.

Maintain an overview of your source code by making its structure
understandable through abstraction.

This allows you to communicate with your stakeholder on an abstract
level without disclosing implementation details.

The building block view is a hierarchical collection of black boxes and
white boxes (see figure below) and their descriptions.

**Level 1** is the white box description of the overall system together
with black box descriptions of all contained building blocks.

**Level 2** zooms into some building blocks of level 1. Thus it contains
the white box description of selected building blocks of level 1,
together with black box descriptions of their internal building blocks.

**Level 3** zooms into selected building blocks of level 2, and so on.

### Level 1: Whitebox Overall System ###

Here you describe the decomposition of the overall system using the
following white box template. It contains

-   an overview diagram
-   a motivation for the decomposition
-   black box descriptions of the contained building blocks. For these
    we offer you alternatives:
    -   use *one* table for a short and pragmatic overview of all
        contained building blocks and their interfaces
    -   use a list of black box descriptions of the building blocks
        according to the black box template (see below). Depending on
        your choice of tool this list could be sub-chapters (in text
        files), sub-pages (in a Wiki) or nested elements (in a modeling
        tool).
-   (optional:) important interfaces, that are not explained in the
    black box templates of a building block, but are very important for
    understanding the white box. Since there are so many ways to specify
    interfaces why do not provide a specific template for them. In the
    worst case you have to specify and describe syntax, semantics,
    protocols, error handling, restrictions, versions, qualities,
    necessary compatibilities and many things more. In the best case you
    will get away with examples or simple signatures.

---

ADD OVERVIEW DIAGRAM HERE

##### Motivation #####
Add text explanation

##### Contained Building Blocks #####
Add description of contained building blocks (black boxes)

##### Important Interfaces #####
Add description of important interfaces

| Subsystem | Responsibility |
| ------ | ------------------------------------------------------------------------|
| Blackbox 1 | ... |

#### Blackbox 1 ####

Here you describe \<black box 1\> according the the following black box
template:

-   Purpose/Responsibility
-   Interface(s), when they are not extracted as separate paragraphs.
    This interfaces may include qualities and performance
    characteristics.
-   (Optional) Quality-/Performance characteristics of the black box,
    e.g.availability, run time behavior, ....
-   (Optional) directory/file location
-   (Optional) Fulfilled requirements (if you need traceability to
    requirements).
-   (Optional) Open issues/problems/risks

---

##### Purpose / Responsiblity #####
Add text here

##### Interfaces #####
Add text here

##### Quality/Performance Characteristics #####
Add text here

##### Directory/File Location #####
Add text here

##### Fulfilled Requirements #####
Add text here

##### Open Issues / Problems / Risks #####
Add text here

#### Blackbox 2 ####
...

### Level 2 ###

Here you can specify the inner structure of (some) building blocks from
level 1 as white boxes.

You have to decide which building blocks of your system are important
enough to justify such a detailed description. Please prefer relevance
over completeness. Specify important, surprising, risky, complex or
volatile building blocks. Leave out normal, simple, boring or
standardized parts of your system

#### Whitebox 1 ####
...describes the internal structure of *building block 1*. See Level 1 for reference

#### Whitebox ... ####

### Level 3 ###

Here you can specify the inner structure of (some) building blocks from
level 2 as white boxes.

When you need more detailed levels of your architecture please copy this
part of arc42 for additional levels.

#### Whitebox ... ####
...
