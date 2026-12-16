---
title: What Is Architecture?
layout: default
nav_order: 3
---
#   What Is Architecture?

ICT Architecture is the intentional design, structure, and governance of an organization's technology ecosystem. 

##  The Purpose of Architecture

Just as traditional Buildings Architecture dictates how a building is planned, constructed, and adapted over time, IT architecture defines how Technology is organized and connected to support business goals.
At its core, it serves as the bridge between business strategy and technical execution and addresses the big-picture structural decisions that determine whether a technology landscape is resilient, scalable, and adaptable to change. 

Organizations, and especially very large Organizations, rarely struggle from a lack of technology. 
Instead, they struggle when systems evolve in isolated silos, creating duplicated data, fragile point-to-point integrations, and rising operational costs.

The intent of ICT Architecture is to prevent this fragmentation by establishing a shared vision—mapping out how people, processes, information, and technology work together as a cohesive whole.

Beyond blueprints and diagrams, modern ICT architecture is also an ongoing practice of decision-making and trade-off management where every architectural choice involves balancing competing quality attributes—such as speed to market versus long-term maintainability, raw performance versus cloud cost, or open flexibility versus strict compliance. 

Architects guide these choices through clear principles, reusable patterns, and collaborative practices like Architecture Decision Records (ADRs) and design reviews. Rather than acting as an ivory-tower bottleneck, effective architecture provides clear guardrails that empower engineering teams to move fast while maintaining system-wide coherence.
Different [Architecture Roles](People.md) apply this discipline at varying levels according too the [Perspective](PerspectivePages/Perspectives) 

Ultimately, good IT architecture is measured by how well it enables an organization to launch new capabilities faster, absorb regulatory or market shifts smoothly, and evolve its technology safely without jeopardizing the entire business whilst things are changing.

##  Architectural Frameworks

There are many Architectural Frameworks, such as The Zachman Framework and The Open Group Architecture Framework (TOGAF), that provide a comprehensive framework for developing and governing an Enterprise Architecture at all stages in its lifecycle from conception through to retirement (or a significant sub-set of those stages).

However, many of the artefacts defined in these frameworks are predominantly management activities and the traditional Architects role of setting design patterns and drafting the application framework plays only a small role in this.

As many, many other people have previously noted, IT Architecture is predominantly a collection of rules and patterns that an Architect has applied to solve a particular problem.
This is the real Architectural Framework and at the root of all these Architecture Frameworks are some common concepts commonly referred to as "_The Pillars or 'P's' 's of Architecture_" (it's unclear who first used this term) which are...
-  **Purpose**
-  **[Perspectives](PerspectivePages/Perspectives)** - Different views of the architecture from different stakeholder roles
-  **[Patterns](PatternsPages/Patterns)** define reusable solutions to common architecture problems
-  **[Principles](PrinciplePages/Principles)** define guiding rules that the developed solution should conform to
-  **[Practices](PracticesPages/Practices)** define best practices and quality standards that should be applied to the solution
-  **[Processes](ProcessesPages/Processes)** define the various activities and tasks performed during the architecture process
-  **[Products](ProductsPages/Products)** define the various kinds of artifacts and deliverables created as outputs from the architecture processes

In the world of AI, particularly Generative-AI, I would now also add "**[Prompts](PromptsPages/Prompts)**" to that list to define standardized instructions that are passed to an AI for completing predefined tasks.  

##  What Architecture Is Not

As well as defining what Architecture is it's also important to define what it is not (applying the "_separation of concerns_" principle) 
there are other P's that could be included e.g. Plans, People, Platforms, Parts etc. but these I think are predominantly the focus of other disciplines rather than being part of the Architecture itself.
For example...
- **Plans** in particular tend to be produce by Architects but are really Project Management topics and dictated by the development approach being taken. The Plan shoudl really only dictate when something is done but not what is being done or how it will be done.
- **Platforms** cover specific proprietary Technology Platforms such as Amazon Web Services, Microsoft Azure, Databricks and such like. 
Although these have their own "Architectures" they tend to be very product specific using their own platform specific language. 
Platforms are, of course, very important but they tend to be more relevant to the Development Engineers (and poosibly a Solution Architect) than the Application Architecture itself. The specific Technology Platform should not change what an application does and the outcomes it produces.
- **People** usually means individual people who are involved in managing a Project which is an Organizational issue and subject to staff changes. People are distinctly separate from the Roles that are primarily defined in Processes and *may not be People at all*.  
- **Parts** are really just some kind of **Product** and it's a design decision to decide whether a particular Application will be designed and deployed as a single whole or as a set of Components ("*the Parts of the Whole*") individually maintained and released independently from each other.
- **Policies** are a sub-set of **Principles** specifically defined by a regulatory environment e.g. "*GDPR Applies*" is a Principle backed up by legislation. In essence Policies can be dealt with as "Must Have" Principles. Whether legislation, and the related Policies, subsequently change is beyond the control of Architecture but introduction of the appropriate Principles is what is being managed within the Architectural Framework. 

Consequently, as all of these (and others) are better defined elsewhere and the choices made for each of them should not actually affect the Architecture itself then I think it's reasonable to place t5hem out of scope. 

