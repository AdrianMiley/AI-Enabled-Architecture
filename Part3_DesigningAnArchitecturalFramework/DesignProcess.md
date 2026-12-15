---
title: The Initial Design Process
parent: Designing An Architectural Framework
layout: default
nav_order: 2
---
#   The Initial Design Process

```mermaid
flowchart TB
    Perspectives[Define Perspectives]
    subgraph Artefacts[Define Architectural Artefacts]
        Products[Define Products]
        Patterns[Define Patterns]
        Practices[Define Practices]
    end
    Principles[Define Principles]
    Prompts[Develop Prompts]

    Perspectives --> Artefacts
    Products --> Patterns
    Products --> Practices
    Patterns <--> Practices

    Artefacts <--> Prompts
    Artefacts <--> Principles
```

The first step in designing an Architectural Framework is to decide what Perspectives need to be supported by the Architectural Framework being created.

Once the Perspectives have been agreed the next step is to decide what Products are going to be produced and maintained as part of the Architecture.

Once the Products are agreed we then define Practices and Patterns that we want the Products to adhere to. Practices and Patterns are usually designed concurrently

In parallel to defining Artefacts we should also be defining Principles and Prompts as we discover them. 
