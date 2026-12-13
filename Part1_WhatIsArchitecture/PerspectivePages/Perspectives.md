---
title: What Are Perspectives?
parent: What Is Architecture?
layout: default
nav_order: 3
---
# What Are Perspectives?

The [Zachman Framework](https://zachman-feac.com/zachman/about-the-zachman-framework) is probably the most widely recognized work focussing almost exclusively on defining a structured way of viewing and defining an enterprise from different perspectives and aspects i.e. it's an Ontology for classifying Artefacts that are created and maintained during the lifecycle of an Organization, Application or System.
I'll freely admit that I'm a big fan of it if only to start a discussion regarding what needs to be included when designing an Architectural Framework.

| Perspective (Role)          |               What |                 How |                Where |                      Who |               When |                      Why |
|-----------------------------|-------------------:|--------------------:|---------------------:|-------------------------:|-------------------:|-------------------------:|
| Contextual (Identification) |     Inventory list |     Major processes |        Locations map |                Org units |     Business cycle |           Business goals |
| Conceptual (Definition)     |  Business entities |        Value chains |           Site model |         Stakeholder list |        Event model |      Business objectives |
| Logical (Representation)    | Logical data model |       Process flows |   Distribution model | Roles & responsibilities |       Timing rules |           Business rules |
| Physical (Specification)    |    Physical schema |  Application design |     Network topology |            System owners |          Schedules | Implementation rationale |
| Detailed (Configuration)    |  Table definitions |        Code modules | Deployment artifacts |     Component interfaces | Transaction timing |        Detailed policies |
| Functioning (Instantiation) |       Runtime data | Executing processes |     Production sites |             Active users |   Operational logs |        Measured outcomes |

Of course not every column and row are applicable to all organizations and all systems development approaches. For example with many agile development methodologies we might only have three layers...
- The **Contextual Layer** that defines the Business Requirements
- The **Logical Layer** (which is really badly named)
- 


