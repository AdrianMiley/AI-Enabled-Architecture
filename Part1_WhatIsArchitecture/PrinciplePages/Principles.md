---
title: What Are Principles?
parent: What Is Architecture?
layout: default
nav_order: 4
---
# What Are Principles?

ICT Architectural Principles are high-level, enduring rules and guidelines that govern how an organisation selects, designs, builds, and manages its technology systems.

They act as a bridge between broad business strategy and day-to-day technical decisions. 
Rather than dictating specific software brands or coding languages, they set out the fundamental values an organisation agrees to follow so its IT landscape stays coherent, cost-effective, and aligned with its goals.

##  Why Organisations Use Them

the benefit of defining a set of Principles are...
- **Consistent decision-making**. When teams evaluate new software or design a system, principles provide an objective checklist, preventing ad-hoc choices or favouritism.
- **Preventing technical debt**. Rules around open standards and modularity stop departments from buying isolated systems that cannot communicate with each other.
- **Governance**. Technical Design Authorities (TDAs) or Architecture Review Boards use them to approve or reject project proposals.

##  How a Principle is Structured

Under industry-standard frameworks a well-written Architectural Principle is broken down into four main parts:
- **Name** : A short, memorable title (e.g., Reuse Before Buy, Buy Before Build).
- **Statement** : A clear, unambiguous rule describing what must be done.
- **Rationale** : The business benefit of following the rule (why it matters).
- **Implications** : The practical impact, costs, or trade-offs required to carry it out.

Principles may also be structured into a hierarchy of principles where we might have variations of some core principle that is applicable in some scenarios under certain circumstances.
In these cases we would then also have:
- **Parent Principle** : The name of another Principle that this Principle is refining.
- **Selection Criteria** : The conditions under which this refining Principle is applicable.
 

##  Common Principle Domains & Examples

Although Principles can be presented simply as a list of item Organisations typically group them principles into Subject Areas that broadly identify where the Principle is applicable and, consequently, who might be interested in it. For example:

| Subject Area      | Focus Area                                                      | Common Principle Examples                                                         |
|-------------|-----------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Business    | Aligning IT with organisational outcomes and value.             | "Business Continuity is critical"; "No Breaking Changes"                               |
| Data        | Managing information as a secure, shared, and reliable asset.   | "Data is an asset"; "Single source of truth"; "Consistent data definitions" |
| Design | Designing software for usability, integration, and longevity.   | "Loosely coupled systems"; "Design For Change".         |
| Technology  | Managing infrastructure, hosting, security, and vendor lock-in. | "Reuse before buy"; "Buy before Build"; "Security by design".    |

However, it's worth noting that Subject Area is not a mutually exclusive grouping and any Principle could be grouped into many Subject Areas.

## The Principles Of Defining Principles

Just forming a statement of intent and calling it an Architectural Principle doesn’t generally lead to a good principle.

Instead, like most things that require explanation, Principles have a clear set of characteristics that can be objectively defined as being “good” rather than “bad”.
For want of a better phrase these are the Principles of Defining Principles and those described here are the most significant traits.

| Principles are...                                     | Summary Intent|
|-------------------------------------------------------|-|
| [Succinct](SuccinctPrinciples)                        | Cannot be summarized in a single easily understandable sentence.|
| [Unambigous](UnabiguousPrinciples)                    | States exactly what is required and when the Principle is applicable.|
| [Consistent](ConsistentPrinciples)                    | Principles do not conflict with each other.|
| [Appropriate](AppropriatePrinciples)                  | Principles should support business needs and only impact the business is a good way.|
| [Robust](RobustPrinciples)                             | They stand the test of time and unlikely to break or need to be rescinded later.|
| [Quantifiable](QuantifiablePrinciples)                | Success criteria can be defined and compared to the actual deployment to ensure correct application.|
| [Platform Independent](PlatformIndependentPrinciples) | Do not rely on proprietary technology in order to be achieved.|
