---
title: What Is Architecture?
layout: default
nav_order: 3
---
#   What Is Architecture?

ICT Architecture is the intentional design, structure, and governance of an organization's technology ecosystem. 
Just as physical architecture dictates how a building is planned, constructed, and adapted over time, IT architecture defines how software applications, data, infrastructure, and security controls are organized and connected to support business goals. 

Rather than focusing on the granular details of writing code or configuring individual servers, IT architecture addresses the big-picture structural decisions that determine whether a technology landscape is resilient, scalable, and adaptable to change.

At its core, IT architecture serves as the critical bridge between business strategy and technical execution. 
Organizations rarely struggle from a lack of technology; instead, they struggle when systems evolve in isolated silos, creating duplicated data, fragile point-to-point integrations, and rising operational costs. 
IT architecture prevents this fragmentation by establishing a shared vision—mapping out how people, processes, information, and technology work together as a cohesive whole.

To manage complexity across an enterprise, IT architecture typically operates across four interconnected domains:
- **Business Architecture**: Defines how the organization operates, including its core capabilities, value streams, and strategic objectives, ensuring technology investments directly serve measurable business outcomes.
- **Data and Information Architecture**: Establishes how data is modeled, stored, governed, and shared across the enterprise so teams can trust and use information effectively.
- **Application Architecture**: Maps out the portfolio of software systems, how individual applications are structured internally, and how they communicate through APIs, events, and integration patterns.
- **Technology and Infrastructure Architecture**: Covers the underlying hardware, cloud platforms, networks, and security foundations required to run applications reliably, efficiently, and safely.

Beyond blueprints and diagrams, modern IT architecture is an ongoing practice of decision-making and trade-off management. 
Every architectural choice involves balancing competing quality attributes—such as speed to market versus long-term maintainability, raw performance versus cloud cost, or open flexibility versus strict compliance. Architects guide these choices through clear principles, reusable patterns, and collaborative practices like Architecture Decision Records (ADRs) and design reviews. Rather than acting as an ivory-tower bottleneck, effective architecture provides clear guardrails that empower engineering teams to move fast while maintaining system-wide coherence.

Different architectural roles apply this discipline at varying levels of zoom. Enterprise Architects focus on long-term strategic alignment across the entire organization; Solution Architects design end-to-end systems to solve specific business problems; and Software or Technical Architects concentrate on code structure, frameworks, and technical implementation within individual products.

Ultimately, good IT architecture is measured not by the thickness of its documentation, but by the agility it unlocks. By providing a clear, deliberate structural foundation, it enables an organization to launch new capabilities faster, absorb regulatory or market shifts smoothly, and evolve its technology safely without tearing down the entire house to remodel a single room.


It's tempting to call this a Meta-Architecture (in the same way we refer to Metadata as Data about Data) but the "meta" prefix tends to frighten people more than it should.

There are many Architectural Frameworks, such as The Zachman Framework and The Open Group Architecture Framework (TOGAF), that provide a comprehensive framework for developing and governing an Enterprise Architecture at all stages in its lifecycle from conception through to retirement (or a significant sub-set of those stages).

However, many of the artefacts defined in these frameworks are predominantly management activities and the traditional Architects role of setting design patterns and drafting the application framework plays only a small role in this.

As many, many other people have previously noted, IT Architecture is predominantly a collection of rules and patterns that an Architect has applied to solve a particular problem.
This is the real Architectural Framework and at the root of all these Architecture Frameworks are some common concepts commonly referred to as "_The P's of Architecture_" (it's unclear who first used this term) which are...
-  **[Perspectives.md](PerspectivePages/Perspectives.md)** - Different views of the architecture from different stakeholder roles
-  **[Patterns](PatternsPages/Patterns.md)** define reusable solutions to common architecture problems
-  **[Principles](PrinciplePages/Principles.md)** define guiding rules that the developed solution should conform to
-  **[Practices](PracticesPages/Practices.md)** define best practices and quality standards that should be applied to the solution
-  **[Processes](ProcessesPages/Processes.md)** define the various activities and tasks performed during the architecture process
-  **[Products](ProductsPages/Products.md)** define the various kinds of artifacts and deliverables created as oputputs from the architecture processes

##  Out of Scope

There are other P's that could be included e.g. Plans, People, Platforms, Parts etc. but these I think are predominantly the focus of other disciplines rather than being part of the Architecture itself.
For example...
- **Plans** in particular are really Project Management topics and dictated by the development approach being taken. The Plan shoudl really only dictate when something is done but not what is being done or how it will be done.
- **Platforms** are, of course, also very important but they tend to be more relevant at the Technical Architecture level rather than the Application Architecture level and do not (or should not) change what an application does and the outcomes it produces.
- **People**

Consequently, as all of these are better defined elsewhere and the choices made for each of them should not actually affect the Architecture itself then I think it's reasonable to place t5hem out of scope. 
