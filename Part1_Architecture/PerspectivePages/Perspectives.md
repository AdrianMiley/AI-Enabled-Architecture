---
title: What Are Perspectives?
parent: What Is Architecture?
layout: default
nav_order: 3
---
# What Are Perspectives?

In general Architecture (such as building construction, software engineering, and systems design) the Architectural Perspectives are the specific viewpoints or lenses used to describe a complex system to different stakeholders.

Because a single blueprint cannot effectively show everything at once, Architects separate designs into distinct perspectives so each group sees only what matters to them:
- Stakeholder-Specific: A homeowner looks at room layouts and aesthetics (conceptual view), a structural engineer looks at load-bearing walls (structural view), and an electrician looks at wiring diagrams (technical view).
- Managing Complexity: Dividing a design into separate perspectives keeps models clean, prevents information overload, and makes large projects easier to plan and build.
- Cross-Cutting Concerns: In software and systems engineering (such as the ISO/IEC/IEEE 42010 standard), perspectives also address system-wide qualities like security, performance, scalability, and cost across every layer of a design.
- Ensuring Alignment: While each perspective looks different, they all describe the exact same end product, ensuring every team builds toward a unified goal without conflicting designs.

In ICT Architecture, the Architectural Perspectives also serve as standardized ways of describing a complex system so that different engineering, business, and operational stakeholders can evaluate whether the system meets their specific needs.

Although there are many Architectural Frameworks that include Perspectives the most famous and, I think, most easily understood is [The Zachman Framework](ZachmanFramework) which organizes Perspectives into Abstraction Levels or Stages and the Interrogative Questions that should be answered by each Abstraction Level.
In its entirety the Zachman Framework divide an Enterprise or System into 36 core views encapsulating to varying degress of detail...
- Context / Enterprise View: Shows how the system interacts with users, external systems, and the broader environment (for business leaders and product owners).
- Functional / Logical View: Describes the system's core capabilities, components, and data flows without tying them to specific hardware (for systems analysts and developers).
- Information / Data View: Focuses on how data is structured, stored, and moved across the system (for database architects and data engineers).
- Deployment / Physical View: Maps software and components onto actual hardware, servers, networks, and cloud infrastructure (for infrastructure and DevOps engineers).
- Operational View: Covers how the system will be run, monitored, backed up, and maintained in production (for IT operations and support teams).

As well as the "*Perspectives of External Stakeholders*" the set of Perspectives should also include the potential [Architect Roles](../People) involved in specifying and implementing the Architecture. For example...
- A Data Architect will look at the Data that needs to be persisted and specify appropriate Data Storage Solutions according to the Data Usage needs.
- A Security Architect will look at who is performing what functions and possibly define a Security Architecture to ensure those restrictions apply to the Operational Application.
- An Application Architect will look at functions within a specific functional area and how those functions interact with other functional areas in order to produce an appropriate Application Design.

Understanding and defining the different perspectives allows Architects to separate designs into distinct purpose-specific views with an appropriate level of detail.
Each Perspective will have different requirements when it comes to interacting with the Architecture that is being maintained.

## Quality Perspectives

In modern systems architecture (especially via Rozanski & Woods' Software Systems Architecture), the term "perspective" specifically refers to a set of activities and guidelines used to ensure a system exhibits a specific non-functional quality across all the views above:
- Security Perspective: Ensuring authentication, authorization, and data protection are baked into every layer.
- Performance and Scalability Perspective: Designing for response times, throughput, and handling load spikes.
- Availability and Resilience Perspective: Planning for fault tolerance, failover, and disaster recovery.
- Evolution Perspective: Ensuring the system can be easily updated, maintained, and adapted to future changes.

This is really the "How Well" aspect of traditional Architecture that should be covered by the [Patterns](../PatternsPages/Patterns), [Practices](../PracticesPages/Practices) and [Processes](../ProcessesPages/Processes) that should be applied as development progresses from Conceptual Requirements through to Operational Deploym,ent.
