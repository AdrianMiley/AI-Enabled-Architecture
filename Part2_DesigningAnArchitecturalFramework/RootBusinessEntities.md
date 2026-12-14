---
title: Root Business Entities
parent: Designing An Architectural Framework
layout: default
nav_order: 3
---
# Root Business Entities

Domain-Driven Design uses entities to represent concepts with identity and an aggregate root to define a consistency boundary. The following candidate roots model the architecture-framework domain described in [What Is Architecture?](../Part1_WhatIsArchitecture/WhatIsArchitecture.md), including its [perspectives](../Part1_WhatIsArchitecture/PerspectivePages/Perspectives.md), [principles](../Part1_WhatIsArchitecture/PrinciplePages/Principles.md), [patterns](../Part1_WhatIsArchitecture/PatternsPages/Patterns.md), [practices](../Part1_WhatIsArchitecture/PracticesPages/Practices.md), [processes](../Part1_WhatIsArchitecture/ProcessesPages/Processes.md), [products](../Part1_WhatIsArchitecture/ProductsPages/Products.md), and [prompts](../Part1_WhatIsArchitecture/PromptsPages/Prompts.md).

```mermaid
classDiagram
    class Framework {
        <<Business Entity>>
        +frameworkId: FrameworkId
        +name: String
        +scope: String
    }

    class Requirement {
        <<Business Entity>>
        +requirementId: RequirementId
        +statement: String
    }

    class Perspective {
        <<Business Entity>>
        +perspectiveId: PerspectiveId
        +audience: StakeholderRole
        +concern: String
    }

    class Principle {
        <<Business Entity>>
        +principleId: PrincipleId
        +name: String
        +statement: String
        +rationale: String
        +implications: String
    }

    class Pattern {
        <<Business Entity>>
        +patternId: PatternId
        +name: String
        +problem: String
        +solution: String
    }

    class Practice {
        <<Business Entity>>
        +practiceId: PracticeId
        +name: String
        +qualityStandard: String
    }

    class Process {
        <<Business Entity>>
        +processId: ProcessId
        +name: String
        +desiredOutcome: String
    }

    class Product {
        <<Business Entity>>
        +productId: ProductId
        +name: String
        +artifactType: String
    }

    class Prompt {
        <<Business Entity>>
        +promptId: PromptId
        +name: String
        +instruction: String
    }

    Framework "1" --> "0..*" Requirement : aligns to
    Framework "1" --> "0..*" Perspective : defines
    Framework "1" --> "0..*" Principle : adopts
    Framework "1" --> "0..*" Pattern : catalogs
    Framework "1" --> "0..*" Practice : establishes
    Framework "1" --> "0..*" Process : describes
    Framework "1" --> "0..*" Product : specifies
    Framework "1" --> "0..*" Prompt : standardizes

    Requirement "0..*" --> "0..*" Principle : informs
    Requirement "0..*" --> "0..*" Pattern : addressed by
    Perspective "0..*" --> "0..*" Product : frames
    Principle "0..*" --> "0..*" Pattern : constrains
    Pattern "0..*" --> "0..*" Product : guides
    Practice "0..*" --> "0..*" Product : assesses
    Process "0..*" --> "0..*" Product : produces
    Prompt "0..*" --> "0..*" Product : helps create
```

The relationships are references between candidate aggregate roots, not claims that one root owns another. The source material describes the concepts and their broad connections but does not define transaction boundaries, lifecycle rules, or invariants; validate those details with domain stakeholders before treating these boundaries as an implementation model. Stakeholder roles are shown as perspective attributes rather than managed entities, consistent with Part 1's treatment of people as outside the architecture itself.

---

This file was generated using the [Create Root Business Entities prompt](../Part3_ArchitectureForArchitecture/Prompts/CreateRootBusinessEntities.md).